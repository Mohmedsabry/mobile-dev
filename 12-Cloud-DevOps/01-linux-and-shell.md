# Linux and the Shell

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 10 file 04 (processes, memory)

## Why it matters

Servers, containers, CI runners, and Android itself all run on **Linux**. Debugging a failed
deploy, reading logs on a VM, writing a CI script, or running `adb shell` all need shell fluency.
It's also one of the biggest productivity multipliers: problems that take an hour of clicking take
one line in a shell.

(On Windows, use **WSL2** (Ubuntu) or **Git Bash**. WSL2 gives you a real Linux kernel.)

---

## 1. Filesystem, users and permissions

### The filesystem hierarchy
| Path | Contents |
|---|---|
| `/` | root of everything (one tree, with devices mounted into it) |
| `/home/<user>` (`~`) | user files |
| `/etc` | system configuration (`/etc/hosts`, `/etc/ssh/sshd_config`, `/etc/systemd/system/`) |
| `/var` | variable data: `/var/log` (logs), `/var/lib` (service data such as postgres, docker) |
| `/usr`, `/usr/local` | installed programs and libraries |
| `/opt` | self-contained third-party apps (`/opt/medicalab/`) |
| `/tmp` | temporary files (often cleared on reboot) |
| `/proc`, `/sys` | virtual filesystems exposing kernel and process info (`/proc/<pid>/status`, `/proc/meminfo`) |
| `/dev` | devices (`/dev/null`, `/dev/sda`) |

"Everything is a file": devices, sockets, and process info are all accessed through file paths.

### Permissions

```
$ ls -l /opt/medicalab
-rwxr-x---  1 medicalab medicalab 48M Dec 19 10:00 server.jar
drwxr-x---  2 medicalab medicalab 4.0K Dec 19 10:00 config
│└┬┘└┬┘└┬┘     owner     group
│ │  │  └ others: ---
│ │  └ group:  r-x
│ └ owner:     rwx
└ type: - file, d directory, l symlink
```

- **r=4, w=2, x=1.** `chmod 750 file` means owner rwx, group r-x, others nothing.
  `chmod u+x script.sh` adds execute for the owner.
- On directories: `r` = list, `w` = create/delete entries, `x` = enter/traverse.
- `chown medicalab:medicalab file` changes the owner and group. `umask` sets default permissions
  for new files.
- **Users and groups:**
  - `id`, `whoami`, `groups`,
  - `sudo` runs a command as root (configured in `/etc/sudoers` via `visudo`),
  - `useradd --system --no-create-home medicalab` creates a service account.
  - **Run services as non-root users** (least privilege, the same principle as the database roles
    in Phase 11).
- Special bits: setuid/setgid and sticky (`/tmp` has the sticky bit, so users can't delete others'
  files).
- **Secrets files:** `chmod 600` (owner read/write only). SSH refuses private keys that are too
  open.

### Links
- `ln -s target link`: a symbolic link (a pointer by path; it can cross filesystems and can
  dangle).
- A hard link is another name for the same inode.
- Deploy trick: `/opt/medicalab/current → releases/2026-12-19_1000`. Switching releases is an
  atomic symlink swap.

---

## 2. Processes and signals

```bash
ps aux | grep java             # all processes (user, PID, %CPU, %MEM, command)
pgrep -af medicalab            # find by name
top / htop                     # live view (htop: install, nicer)
kill -TERM <pid>               # polite stop (SIGTERM, 15) — app can clean up
kill -KILL <pid>               # force (SIGKILL, 9) — can't be caught; last resort
kill -HUP <pid>                # many daemons reload config on SIGHUP
jobs; fg; bg; Ctrl+Z           # shell job control
nohup ./run.sh > out.log 2>&1 &   # keep running after logout (prefer systemd for services)
lsof -p <pid>                  # open files/sockets of a process
```

| Signal | Number | Meaning |
|---|---|---|
| SIGINT | 2 | Ctrl+C (interrupt) |
| SIGTERM | 15 | please terminate. **Docker/Kubernetes/systemd send this on stop**, then SIGKILL after a grace period |
| SIGKILL | 9 | kill immediately (no cleanup) |
| SIGHUP | 1 | terminal closed / reload config |
| SIGQUIT | 3 | on the JVM: **prints a thread dump** to stdout (`kill -3 <pid>`) |

- **Graceful shutdown:** your Ktor server must handle SIGTERM by stopping new requests, finishing
  in-flight ones, and closing the DB pool. The JVM runs shutdown hooks on SIGTERM. Ktor's
  `shutdownGracePeriod` configures this (Phase 11, file 02).
- **Exit codes:** `0` = success, non-zero = failure. `$?` holds the last exit code. **137** = killed
  by SIGKILL (often the **OOM killer** in containers), **143** = SIGTERM.
- The kernel's **OOM killer** kills processes when memory runs out. Check `dmesg | grep -i oom`,
  or `journalctl -k`.

---

## 3. The shell: pipes, redirection and text tools

### Redirection and pipes

```bash
cmd > out.txt          # stdout to file (overwrite)       cmd >> out.txt   # append
cmd 2> err.txt         # stderr to file                     cmd > all.log 2>&1   # both
cmd < input.txt        # stdin from file
cmd1 | cmd2            # stdout of cmd1 → stdin of cmd2
cmd 2>&1 | tee run.log # see output AND save it
cmd > /dev/null 2>&1   # discard everything
$(cmd)                 # command substitution: today=$(date +%F)
```

### The essential text toolkit

```bash
# grep — search
grep -rn "SlotUnavailable" src/                 # recursive, with line numbers
grep -i "error" app.log | grep -v "health"       # case-insensitive, exclude lines
grep -E "status=(500|502|503)" access.log        # extended regex
grep -c "POST /v1/appointments" access.log       # count

# find — locate files
find . -name "*.kt" -newer build.gradle.kts      # Kotlin files changed after the build file
find /var/log -name "*.gz" -mtime +14 -delete    # delete compressed logs older than 14 days
find . -type f -size +10M                        # big files

# xargs — turn input lines into arguments
find . -name "*.orig" -print0 | xargs -0 rm      # -print0/-0 handles spaces in names
grep -rl "oldApi" src | xargs sed -i 's/oldApi/newApi/g'

# sed — stream editor (substitute, delete lines)
sed -n '100,120p' app.log                        # print lines 100–120
sed -i 's/version=1.2.5/version=1.2.6/' gradle.properties
sed 's/\r$//' windows.txt > unix.txt             # strip CRLF

# awk — column processing
awk '{print $9}' access.log | sort | uniq -c | sort -rn     # count HTTP status codes (field 9)
awk -F, '$3 > 1000 {sum += $3} END {print sum}' data.csv     # CSV: sum column 3 where > 1000
awk '{ t[$7] += $NF; n[$7]++ } END { for (p in t) printf "%s %.1fms\n", p, t[p]/n[p] }' access.log  # avg latency per path

# sort / uniq / cut / head / tail / wc
cut -d' ' -f1 access.log | sort | uniq -c | sort -rn | head    # top client IPs
tail -f /var/log/medicalab/app.log                             # follow live
tail -n 200 app.log | less                                     # page through (/ to search, q to quit)
wc -l *.kt                                                      # line counts

# jq — JSON on the command line (essential with structured logs and APIs)
curl -s https://api.medicalab.dev/v1/doctors | jq '.items[] | {name, rating}'
jq -r 'select(.level=="ERROR") | "\(.timestamp) \(.requestId) \(.message)"' app.json.log
```

### Bash scripting

```bash
#!/usr/bin/env bash
set -euo pipefail          # exit on error, on unset variables, and on failures inside pipes
IFS=$'\n\t'

readonly APP_DIR="/opt/medicalab"
log() { printf '%s [%s] %s\n' "$(date -Is)" "${1}" "${2}"; }

usage() { echo "Usage: $0 <release-dir>" >&2; exit 2; }
[[ $# -eq 1 ]] || usage
release="$1"

if [[ ! -f "${release}/server.jar" ]]; then
  log ERROR "server.jar missing in ${release}"; exit 1
fi

for f in "${release}"/config/*.yaml; do
  log INFO "validating ${f}"
done

cleanup() { log INFO "cleaning temp files"; rm -rf "${tmpdir:-}"; }
trap cleanup EXIT           # always runs, even on error
tmpdir="$(mktemp -d)"

ln -sfn "${release}" "${APP_DIR}/current"
sudo systemctl restart medicalab
log INFO "deployed ${release}"
```

- **Always quote variables** (`"$var"`), because unquoted variables split on spaces and expand
  globs.
- `[[ … ]]` for tests. `$(( … ))` for arithmetic. Functions, `local` variables, and `case`
  statements.
- **ShellCheck** (`shellcheck script.sh`) catches most bash bugs. Run it in CI.
- When a script grows past ~100 lines or needs data structures, switch to Python or a Kotlin script
  (`.main.kts`).

---

## 4. Networking tools

```bash
curl -v https://api.medicalab.dev/health                 # verbose: DNS, TLS, headers
curl -sS -X POST -H "Content-Type: application/json" -d '{"slotId":"s1"}' \
     -H "Authorization: Bearer $TOKEN" https://api.medicalab.dev/v1/appointments
curl -w "@curl-format.txt" -o /dev/null -s URL           # timing breakdown (Phase 10 file 05)

ss -tlnp                       # listening TCP sockets + owning process (replaces netstat -tlnp)
ss -tnp state established      # active connections
dig api.medicalab.dev +short   # DNS lookup;  dig AAAA …;  dig @1.1.1.1 …
nc -zv db.internal 5432        # is the port reachable?
ping / traceroute / mtr        # reachability / path
ip addr; ip route              # interfaces and routes
openssl s_client -connect api.medicalab.dev:443 -servername api.medicalab.dev   # inspect TLS cert chain
```

### SSH

```bash
ssh-keygen -t ed25519 -C "laptop"                     # generate a key pair (~/.ssh/id_ed25519[.pub])
ssh-copy-id deploy@203.0.113.10                       # install your public key on the server
ssh deploy@203.0.113.10                               # log in
scp build/libs/server.jar deploy@host:/opt/medicalab/releases/r42/     # copy files
rsync -avz --delete dist/ deploy@host:/var/www/site/                   # efficient sync
ssh -L 5433:localhost:5432 deploy@host                # tunnel: local 5433 → server's Postgres (no public DB port!)
```

```
# ~/.ssh/config
Host medicalab
  HostName 203.0.113.10
  User deploy
  IdentityFile ~/.ssh/id_ed25519
```

**Server hardening:**
- key-only login (`PasswordAuthentication no`),
- no root login (`PermitRootLogin no`),
- a firewall (`ufw allow 22,80,443/tcp`),
- fail2ban,
- unattended security upgrades.

---

## 5. systemd services and logs

```ini
# /etc/systemd/system/medicalab.service
[Unit]
Description=MedicaLab API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=medicalab
Group=medicalab
WorkingDirectory=/opt/medicalab/current
EnvironmentFile=/etc/medicalab/env              # DB_URL, JWT_SECRET … (chmod 600, owned by root)
ExecStart=/usr/bin/java -XX:MaxRAMPercentage=75 -jar /opt/medicalab/current/server.jar
Restart=on-failure
RestartSec=5
TimeoutStopSec=30                               # SIGTERM, then SIGKILL after 30s
# Hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/medicalab
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload                     # after editing unit files
sudo systemctl enable --now medicalab            # start now + on boot
systemctl status medicalab                       # state, PID, last log lines
sudo systemctl restart medicalab
journalctl -u medicalab -f                       # follow service logs
journalctl -u medicalab --since "1 hour ago" -p err   # errors in the last hour
journalctl -u medicalab -o json | jq …           # structured
systemctl list-timers                            # systemd timers (modern cron)
```

A **reverse proxy** (Nginx or Caddy) in front handles TLS (Caddy gets Let's Encrypt certificates
automatically), HTTP/2, compression, and forwarding to `localhost:8080`.

---

## 6. Packages, environment and cron

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y openjdk-21-jre-headless postgresql-client jq htop
apt list --installed | grep openjdk
# RHEL/Fedora: dnf; Alpine (containers): apk add --no-cache …; macOS: brew

# Environment variables
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
echo "$PATH"; env | sort; printenv DB_URL
# Persist for your user: ~/.bashrc or ~/.profile; for services: EnvironmentFile= in systemd

# cron
crontab -e
# ┌ minute ┌ hour ┌ day-of-month ┌ month ┌ day-of-week
  30        2      *              *       *     /opt/medicalab/bin/backup.sh >> /var/log/medicalab/backup.log 2>&1
# Cron runs with a minimal environment and PATH → use absolute paths; log output; consider TZ (CRON_TZ=Africa/Cairo)
```

**Disk and memory checks:**
- `df -h` (disk space; full disks break Postgres and logging),
- `du -sh /var/log/* | sort -h` (what's using space),
- `free -h` (memory),
- `uptime` (load average),
- `vmstat 1`, `iostat -x 1` (CPU, I/O).

**Log rotation:** `logrotate` (`/etc/logrotate.d/medicalab`), or journald limits
(`SystemMaxUse=`).

---

## 7. Debugging common problems

### "Address already in use" (port 8080)
```bash
sudo ss -tlnp | grep :8080          # → users:(("java",pid=4242,fd=45))
ps -fp 4242                          # what is it? an old instance? another app?
sudo systemctl stop medicalab        # or kill -TERM 4242 if it's a stray process
# In code/containers: make the port configurable ($PORT); ensure graceful shutdown so restarts free the port
```

### "Permission denied"
```bash
ls -l script.sh                      # missing x? → chmod +x script.sh
namei -l /opt/medicalab/current/config/app.yaml   # shows permissions of EVERY directory on the path
sudo -u medicalab cat /etc/medicalab/env           # test as the service user, not as yourself
# Binding to ports < 1024 requires root or CAP_NET_BIND_SERVICE → run on 8080 behind a proxy
# SELinux/AppArmor can deny even with correct permissions → check audit logs (ausearch -m avc / dmesg)
# "noexec" mount on /tmp prevents executing scripts there
```

### General approach
1. Read the **exact error** and the **logs** (`journalctl`, app logs).
2. Check **resources** (`df -h`, `free -h`, `top`).
3. Check **connectivity** (`ss`, `nc`, `dig`, `curl -v`).
4. Check **identity and permissions** (`id`, `namei -l`).
5. Change one thing at a time.

---

## Pitfalls

1. Running services as root.
2. Unquoted variables. Scripts without `set -euo pipefail`.
3. `kill -9` as the first option (no cleanup, corrupted state).
4. Cron jobs relying on your interactive PATH and environment.
5. Secrets in shell history (`HISTCONTROL=ignorespace` plus a leading space) or world-readable env
   files.
6. Exposing database ports publicly instead of using SSH tunnels or private networks.
7. Never rotating logs, so the disk fills up.
8. Editing production servers by hand without recording the changes (use scripts or IaC:
   file 03).

---

## Interview questions

1. Explain Linux file permissions. What does `chmod 640` mean?
2. SIGTERM vs SIGKILL? What does a container runtime send on stop?
3. What does exit code 137 usually mean?
4. How would you find which process is using port 8080?
5. Write a one-liner that counts HTTP 5xx responses per endpoint in an access log.
6. What does `set -euo pipefail` do?
7. How do you run a JVM app as a service that restarts on failure?
8. How do you access a production database securely without exposing it publicly?

---

## Exercises

1. **Backup script.** Write `backup.sh` that:
   - runs `pg_dump -Fc` to `/var/backups/medicalab/medicalab_$(date +%F_%H%M).dump`,
   - verifies the dump (`pg_restore --list`),
   - deletes backups older than 14 days (keeping at least 3),
   - logs with timestamps and exits non-zero on failure.
   Pass ShellCheck, and schedule it with cron or a systemd timer.
2. **Deploy as a service.** On a Linux VM (a cloud free tier, or a local VM/WSL2):
   - create a `medicalab` user,
   - copy the Ktor fat jar into a release directory and symlink `current`,
   - write the systemd unit above,
   - put Caddy in front with HTTPS,
   - verify that restart-on-failure and graceful shutdown work.
3. **Debug drills.** Reproduce and fix:
   - "port already in use" (start two instances),
   - "permission denied" (a config file owned by root, chmod 600),
   - a full disk (fill a test partition or loop device).
   Document the commands you used.
4. **Log analysis.** From a sample access log, produce: requests per minute, the top 10 slowest
   endpoints by average latency, and the 5xx rate, using only `awk`, `sort`, `uniq` and `jq`.

---

## Resources (with what you'll learn there)

### Books and guides
- **The Linux Command Line, 2nd ed.** (William Shotts), **free**: https://linuxcommand.org/tlcl.php
  - From navigation and permissions to pipes, regex, text processing, and shell scripting. **The
    best starting book.**
- **How Linux Works, 3rd ed.** (Brian Ward)
  - What's underneath: boot, kernel, devices, systemd, networking, and the filesystem.
- **"The Art of Command Line"**: https://github.com/jlevy/the-art-of-command-line
  - A dense one-page guide of the most useful commands and tricks.
- **"MIT: The Missing Semester of Your CS Education"**: https://missing.csail.mit.edu/
  - Shell, scripting, editors, data wrangling, command-line environment, and debugging. Free
    lectures and exercises.

### Official documentation
- **Bash Reference Manual**: https://www.gnu.org/software/bash/manual/
  - Expansions, quoting, conditionals, and builtins.
- **systemd docs**: https://systemd.io/ and `man systemd.service`, `man systemd.exec`
  - Unit files, sandboxing options (`ProtectSystem`, `NoNewPrivileges`), and timers.
- **OpenSSH manual pages**: https://www.openssh.com/manual.html
  - ssh, ssh_config, sshd_config, and port forwarding.
- **ShellCheck**: https://www.shellcheck.net/ and its wiki
  - Every warning explained, with fixes. Learn bash by fixing warnings.
- **jq manual**: https://jqlang.github.io/jq/manual/
  - Filters, select, map, and string interpolation for JSON processing.
- **explainshell**: https://explainshell.com/
  - Paste any command to see what each part does.

### Articles (search by exact title)
- **"Use the Unofficial Bash Strict Mode (Unless You Looove Debugging)"**, Aaron Maxwell
  (redsymbol.net)
  - `set -euo pipefail` and `IFS` explained, plus their caveats.
- **"Bash Pitfalls"**, Greg's Wiki (mywiki.wooledge.org/BashPitfalls)
  - Fifty-plus common mistakes (quoting, `for f in $(ls)`, `[` vs `[[`). Essential.
- **"Linux Performance"**, Brendan Gregg: https://www.brendangregg.com/linuxperf.html and **"Linux Performance Analysis in 60,000 Milliseconds"** (Netflix Tech Blog)
  - The first 10 commands to run on a slow server (`uptime`, `dmesg`, `vmstat`, `iostat`, `free`,
    `top`…).
- **"Julia Evans' zines and blog"**: https://jvns.ca/ and https://wizardzines.com/
  - Friendly, accurate explanations of Linux, networking, strace, and DNS.

---

## Checklist

- [ ] I'm comfortable with permissions, processes and signals
- [ ] I can analyze logs with grep, awk, sort, uniq and jq
- [ ] My backup script passes ShellCheck and rotates old backups
- [ ] I deployed the Ktor jar as a hardened systemd service behind HTTPS
- [ ] I debugged port and permission problems methodically

## My notes

_Write your 5-line summary here after finishing the file._
