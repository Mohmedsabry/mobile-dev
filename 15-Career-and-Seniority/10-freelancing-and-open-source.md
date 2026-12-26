# Freelancing and Open Source: Clients, Contracts, Pricing and First Contributions

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 03 (communication), 04 (portfolio) and 08 (negotiation) of this phase, Phase 9 file 04 (Git)

## Why it matters

Both paths build a career outside your job:
- **Freelancing** gives you extra income, and teaches scoping, pricing and dealing with clients.
- **Open source** gives you public proof of your skill, code review from strong engineers, and contacts.

Both also take time and energy. With a full-time job and this study plan, **do one small thing at a
time**. One finished contribution is worth more than ten started ones.

> This file is general information, not legal or tax advice. Rules differ by country. Check contracts
> and taxes with a local professional.

---

## Part A: Freelancing

### 1. Check your job contract first

- Does it allow side work? Do you need written permission?
- Is there a **non-compete** clause? Another medical app could be a conflict.
- Who owns what you build in your free time?
- Never use your employer's code, designs, accounts, devices or patient data for a client.

If something is unclear, ask in writing before you accept a project.

### 2. Finding clients

| Source | Good | Bad |
|---|---|---|
| People you know, former colleagues | trust already exists; best quality | slow to build |
| Platforms (Upwork, Mostaql and others) | many jobs, and platform rules for payment | strong price competition, fees |
| Agencies that need extra developers | steady work, no selling | lower rate |
| Your blog, talks and open source | clients come to you | takes a long time |

**Choose a niche.** "Android developer" competes with everyone. "Android and KMP for healthcare and
booking apps, in Arabic and English" is much easier to remember and recommend.

### 3. Scope before price

Ask these before giving any number:
1. What problem does this solve, and for whom?
2. What must be in the first version? What can wait?
3. Who provides the design, backend, content and store accounts?
4. Which platforms, languages and OS versions?
5. Who approves the work, and how fast do they answer?
6. What's the deadline, and why that date?

Then write a short scope with a list of **what isn't included**. Most arguments come from things nobody
wrote down. If requirements are vague, sell a small **paid discovery phase** first.

### 4. Pricing

**Find your minimum hourly rate:**

```
(yearly income you need + costs + tax) / hours you can actually bill

Example: (24,000 + 3,000 + 3,000) / 1,000 h = 30 per hour
```

You can't bill every hour. Finding clients, meetings, invoices and holidays take a large share, so
1,000–1,200 billable hours is a common full-time estimate. The example numbers only show the method. Use
your own.

| Model | Use when | Risk |
|---|---|---|
| **Hourly / daily** | requirements change | the client worries about the total |
| **Fixed price** | the scope is clear and small | you pay for bad estimates, so add 20–30% buffer |
| **Retainer** (fixed monthly) | maintenance and support | define the limit of hours |

Agree on the **currency**, who pays transfer fees, and how you'll be paid before you start.

### 5. The contract

Even a small job needs a written agreement with:
- scope, exclusions and deliverables,
- price, currency and **payment schedule** (for example 30–40% up front, then milestones),
- how changes are priced,
- how many rounds of revisions, and what counts as accepted,
- **ownership moves to the client after full payment**,
- confidentiality, and who is responsible for personal data,
- a warranty period for bugs (for example 30 days), then paid maintenance,
- how either side can end the project.

For a health app, never accept real patient data for testing. Ask for fake data.

### 6. Running the project

- Send a short update every week: done, next, blocked.
- Show a working build early and often.
- **New request?** Say: "Happy to do it. It adds 3 days and costs X. Should I add it, or swap it with
  something?"
- Publish under the **client's** Play and App Store accounts, not yours.
- Hand over the code, keys and a README. Then ask for a review and a referral.

**Red flags:** "it's simple, like Uber", unpaid test projects that look like real work, no written
scope, refusing a deposit, pressure to start today, or payment "after we get investors".

---

## Part B: Open source

### 7. Your first contribution

1. **Choose a project you already use**, such as a library in Pro. You know its problems.
2. **Check that it's alive:** recent commits, and maintainers who answer pull requests.
3. Read `CONTRIBUTING.md`, the code of conduct and the license.
4. **Start small:** a documentation fix, a missing test, a clear bug report with a sample project.
5. For anything bigger, **open or comment on an issue first**. Don't surprise maintainers with 800
   lines.
6. Fork, create a branch, make **one focused change**, add a test, and run the project's checks.
7. In the pull request, explain the problem, the solution and how you tested it.
8. Reply politely to review. Slow answers are normal, because most maintainers are volunteers.

**Good bug reports are real contributions:** version, steps, expected and actual result, and the
smallest project that shows the bug.

**AI tools:** follow the project's rules on AI-written code. Submit only code you understand and have
tested. Maintainers get many low-quality generated pull requests, and they notice.

### 8. Publishing your own project

- Extract something small and useful from MedicaLab, such as a Compose component or a phone validation
  library.
- Add a README with a screenshot, install steps and a 10-line example. Add CI, a license and a
  changelog (Phase 9 file 05).
- **Not from work.** Code you wrote for your employer usually belongs to them. Get written permission.
- Check the Git history for keys and private data **before** making it public.
- Decide how much support you'll give, and write it down. "No longer maintained" is an honest answer.

### 9. Licenses in one table

| License | You can use it in a closed app? | Main duty |
|---|---|---|
| **MIT, BSD** | yes | keep the copyright notice |
| **Apache 2.0** | yes | keep notices, state changes; includes a patent grant |
| **MPL 2.0** | yes | share changes to its own files |
| **LGPL** | possible, with conditions that are hard on mobile | get advice |
| **GPL, AGPL** | normally not | share the source of the combined work |
| **No license** | **no** | public code without a license isn't free to use |

---

## Pitfalls

- Starting without a written scope or a deposit.
- Pricing by guessing, then working for half your rate.
- Saying yes to every small extra.
- Taking a freelance project during a busy work month and dropping your study plan.
- Breaking your job contract or reusing employer code.
- Opening large pull requests without asking first.
- Publishing a repository with secrets in its history.

---

## Interview questions

1. How would you handle a client who keeps adding small features?
2. When do you choose fixed price, and when hourly?
3. Tell me about an open source contribution. What did you learn from the review?
4. What makes a good bug report?
5. What is the difference between MIT, Apache 2.0 and GPL for a commercial app?
6. How do you choose a library to depend on?

---

## Exercises

1. **Contract check.** Read your job contract, and write down what it says about side work and
   ownership.
2. **Your rate.** Calculate your minimum rate with the formula, using your real numbers.
3. **Scope practice.** Write a one-page scope, with exclusions and a price, for "an app for a small
   dental clinic".
4. **License audit.** List the licenses of 10 libraries in Pro. Does any need action?
5. **First pull request.** Within one month, submit one small contribution to a library you use.
6. **Bug report.** Turn one library problem you've had into a report with a minimal sample project.

---

## Resources (with what you'll learn there)

### Open source
- **How to Contribute to Open Source** (GitHub's Open Source Guides): https://opensource.guide/how-to-contribute/
  - Finding a project, communicating and opening a good pull request.
- **The Legal Side of Open Source**: https://opensource.guide/legal/
  - Licenses, copyright and code written for an employer.
- **Choose a License**: https://choosealicense.com/
  - A simple comparison of common licenses.
- **Good First Issue**: https://goodfirstissue.dev/
  - Beginner-friendly issues in popular projects, by language.

### Freelancing
- **Mostaql**: https://mostaql.com/
  - A large Arabic freelance marketplace. Read real job posts to learn what clients ask for.
- **"F*ck You, Pay Me"** (Mike Monteiro, CreativeMornings talk, on YouTube)
  - Why contracts and deposits matter, told with humor and strong language.

### Books
- **"The Freelancer's Bible"** (Sara Horowitz)
  - Clients, contracts, pricing and money. The legal parts are written for the US.
- **"Working in Public"** (Nadia Eghbal)
  - How open source really works, and why maintainers' time is limited.

---

## Checklist

- [ ] I know what my job contract allows
- [ ] I can write a scope with exclusions, and I know my minimum rate
- [ ] I have a contract template with deposit, changes, ownership and exit terms
- [ ] I can handle scope changes politely and clearly
- [ ] I have made at least one open source contribution
- [ ] I understand the common licenses, and check them before using a library

## My notes

_Write your 5-line summary here after finishing the file._
