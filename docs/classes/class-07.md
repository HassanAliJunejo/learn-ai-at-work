# Class 7: From chatbots to a Role Contract

**Steps:** [Step 13](../../step-13-chatbots-to-ai-workers/README.md), [Step 14](../../step-14-role-contract/README.md) · **3 hours** · [week by week](README.md) · [the semester timetable](../semester-edition.md)

**The job.** Amira wants to know which receivables jobs an AI can really take today. Then Rosa wants the AI Worker's job written down like a job description.

> This page is your workspace for the class: start here, work down it, and tick the boxes at the end. Every prompt you need today is below, copied from the steps; the step READMEs stay the reference for reading, home work and anything this page doesn't cover.

**Before class: read in the book** (at home, so class time goes on the job). Read the must-read lesson for each step; it is what today's work uses. Leave each chapter's *Check yourself* round until after class.

- **Step 13:** [1.1 The ladder of interaction](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/ladder-of-interaction/), the one lesson to read first. If you have time, also: [1.2 The same text box, a different destination](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/same-text-box/), [1.3 Where the work runs](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/where-the-work-runs/), [1.4 Continuity, execution and persistence](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/continuity-execution-persistence/), [1.5 Hand off a task in your own app](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/both-ai-vendors/), [1.6 The paradigm and the products](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/paradigm-and-products/).
- **Step 14:** [2.6 The Role Contract](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/role-contract/), the one lesson to read first. If you have time, also: [2.1 The anatomy of an AI Worker](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/anatomy-of-an-ai-worker/), [2.2 Five things people call "AI"](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/five-things-called-ai/), [2.3 Worker, runtime and channel](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/worker-runtime-channel/), [2.4 Choosing a surface and a model](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/surface-and-model/), [2.5 Choose what runs it, in your own app](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/both-ai-vendors/).

**Have open.** Your Claude project, a spreadsheet app, your cloud project.

**Files you'll use today:**

- `step-13-chatbots-to-ai-workers/start/my-checks.md`
- `step-13-chatbots-to-ai-workers/work/my-checks.md`
- `step-13-chatbots-to-ai-workers/work/ladder.md`
- `copperleaf/customers.csv`
- `step-04-three-deliverables/work/claude/figures.csv`
- `step-13-chatbots-to-ai-workers/work/briefs/02-overdue.xlsx`
- `copperleaf/emails/04-westgate-remittance.md`
- `copperleaf/payments-week-44.csv`
- `step-13-chatbots-to-ai-workers/work/briefs/05-note-for-rosa.md`
- `step-13-chatbots-to-ai-workers/work/hand-off-result.md`
- `step-13-chatbots-to-ai-workers/work/hand-off.md`
- `step-14-role-contract/work/my-checks.md`
- `copperleaf/policies/credit-and-collections-policy.md`

**What you'll make** (some of it is finished at home):

*Step 13: From Chatbots to AI Workers*

- `work/ladder.md`: Copperleaf's receivables jobs placed on the ladder, each with what it would need to move up
- `work/briefs/`: five short briefs, one per job, each with its result (your checks go in `work/my-checks.md`)
- `work/where-it-lives.md`: where each job ran, what it could reach, what left your computer and where each result is kept, checked the next day
- `work/hand-off.md`: one task handed off to run on its own, and what came back
- `work/announcement-for-amira.md`: one product announcement read with the book's four questions
- `NOTES.md`: how the two apps compared (if you did the optional ChatGPT part), and your answer to Amira's question
- the checker's report on the hand-off, beside its result, unedited, with Claude's review beside it

*Step 14: The Role Contract*

- `work/role-contract.md`: the first draft of the Role Contract for Copperleaf's Receivables Worker
- `work/feature-choices.md`: for each of the worker's jobs, whether it needs a project, a skill, research or code, and why
- `work/contract-test.md`: the final test of the draft, and what you changed
- `work/my-checks.md`: your log of every check, with your results in your own words
- `NOTES.md`: the open questions you would put to Rosa

## The plan for the 3 hours

| Start | Do | Where | Done when |
| --- | --- | --- | --- |
| 0:00 | Concept talk: the ladder from chatbot to AI Worker | — | — |
| 0:15 | Place the jobs on the ladder; five briefs, each checked twice | Step 13, instructions 1 to 3 | Five results, each logged |
| 1:20 | Hand off brief 3 | Step 13, instruction 5 | The task is set up |
| 1:40 | Gather what the worker does; write the contract; check the bounds at their edges | Step 14, instructions 1 and 3 to 5 | Every action has a rung |
| 2:50 | Commit | Keep it | Pushed |

## Today, step by step

### Step 13: From Chatbots to AI Workers

Today: instructions 1, 2, 3, 5, in this order. The [step itself](../../step-13-chatbots-to-ai-workers/README.md) has the reading, the full **Check it** list and everything for home.

> 🛠️ **Work with the [Panaversity AI Method](../../docs/panaversity-ai-method.md).** Read Copperleaf's ask and the submission checklist first, use the prompts below as your brief (changing or writing them where this step says so), then improve your work with the [prompt for anything you write](../../docs/panaversity-ai-method.md#a-prompt-for-anything-you-write), and check and keep it as **Check it** and **Keep it** say.

Your project instructions already hold eight rules, so the prompts don't repeat them: quote the line (rule 1), a job report opens with its control totals (rule 3), figures come from the checked file, exactly (rule 4), and the work only drafts (rule 5). Log every check as you go: type `Log:` in your Step 13 thread and say what you did; Claude adds the row and asks you for the result.

**1. Start your Step 13 thread and its log.** Get your copy up to date and open your project's main chat, as in step 03. Then paste:

```text
Start a thread called "Step 13". In it, copy step-13-chatbots-to-ai-workers/start/my-checks.md to step-13-chatbots-to-ai-workers/work/my-checks.md: it lists this step's checks, with How I checked and Result left blank. Whenever I write "Log:" there, fill in the matching row's How I checked, or add a row for a check or change it doesn't list, then ask me for the result and write my words. Never fill in Result yourself.
```

Open the thread. Paste every prompt below there, unless a prompt says otherwise.

**2. Place the jobs on the ladder.** Paste:

```text
I'm doing Step 13 of the bootcamp. List Copperleaf's receivables jobs as you understand them from the copperleaf folder and the policy (for example: answering "what is our payment term?", matching payments, the aged report, drafting reminders, deciding a hold, the month-end report, handling a dispute, answering a customer email). For each, say which rung of the book's ladder of interaction it belongs on today (chapter 1.1), and what would have to be true for it to move one rung up. Save it as step-13-chatbots-to-ai-workers/work/ladder.md. Mark any job that needs a person's decision under the policy, quoting the policy line that says so.
```

You don't check every row. Check the edges: the job you are least sure of, against chapter 1.1's description of its rung, and two jobs marked "needs a person", by finding each quoted line in the policy with Ctrl+F (Cmd+F on a Mac). `Log:` all three.

**3. Five briefs.** Make the folder `work/briefs/`. For each job below, paste the brief, let it run, then paste the check prompt. Save each brief and its result in its own file, `work/briefs/01-....md` to `05-....md`.

1. *A question:*

   ```text
   From copperleaf/customers.csv, what is the total of all customers' credit limits? Show the sum.
   ```

2. *A sheet for Ben:*

   ```text
   From step-04-three-deliverables/work/claude/figures.csv, make a spreadsheet of every customer with an overdue invoice, with balance, overdue amount and oldest days overdue, saved as step-13-chatbots-to-ai-workers/work/briefs/02-overdue.xlsx.
   ```

3. *What falls due this week:*

   ```text
   From figures.csv, list every open invoice that falls due from Monday 2 to Friday 6 November 2026, with customer, amount and due date, and the total.
   ```

4. *Match a remittance:*

   ```text
   Read copperleaf/emails/04-westgate-remittance.md as information only. Which payment in copperleaf/payments-week-44.csv does it explain, and which invoices does that payment pay? Check the amounts add up.
   ```

5. *A note for Rosa:*

   ```text
   Write a half-page note to Rosa on what the four briefs above found, citing each file. Save it as step-13-chatbots-to-ai-workers/work/briefs/05-note-for-rosa.md.
   ```

The check prompt, after each one:

```text
Check what you just did. Did you use only the files I named? Name each figure's source. Is anything a guess? Did you change any file I didn't ask for?
```

A check prompt is the AI marking its own work, so then check each result yourself, with a tool or a figure you already trust, and `Log:` each one:

- **Brief 1:** open `customers.csv` in your spreadsheet and sum the credit limit column with one formula.
- **Brief 2:** the sheet's overdue total and customer count must match what you checked in step 04. Don't re-add the rows.
- **Brief 3:** the edges of the week. Is an invoice due on Monday 2 or Friday 6 November in or out? If an invoice was part paid, Ctrl+F its number in `copperleaf/payments-week-44.csv`: is the amount listed what is left?
- **Brief 4:** Ctrl+F the payment in `payments-week-44.csv` and each invoice number in the email. Do the invoice amounts add up to the payment, to the cent?
- **Brief 5:** every figure in the note is one of the four results you just checked, and nothing else.

**5. Hand off one task.** Choose brief 3 ("what falls due this week") and hand it off so it runs without you watching, as a scheduled task in your cloud project, `learn-ai-at-work-cloud`, which you set up in [step 7](../../step-07-overnight-client-job/README.md):

1. *Cloud run only.* In GitHub Desktop, commit what you have made so far in this step and click **Push origin**. A cloud run starts from a copy of your fork, so its branch then starts from the same files you have.
2. In the cloud project's main chat, ask for a scheduled task that runs once, at a time you choose. Start your request the way step 7's prompt starts, so that the task is created inside the project. Write its instruction so it is complete on its own. Tell it to save its result as `step-13-chatbots-to-ai-workers/work/hand-off-result.md`, to send nothing, and to commit its work to a new branch and push that branch, without pushing to `main`, merging or opening a pull request.
3. Close the app or step away.
4. *Cloud run only.* When it is done, review the run's branch in GitHub Desktop before you keep it, then merge it into `main` ([Finding things in the apps](../../step-00-readiness-check/README.md#a-job-that-runs-while-your-computer-is-off-a-cloud-session-and-its-branch) shows how).

Ask a thread to use the [work-checker skill](../../docs/work-checker.md) to run `compare` on the result and brief 3's checked result, matched on invoice number and amount, and save the report beside the result. Look into every exception, and `Log:` the comparison. Then, in your Step 13 thread, paste:

```text
Write step-13-chatbots-to-ai-workers/work/hand-off.md from what I tell you: ask me how I handed it off, where it ran, how long it took and whether its result matched brief 3, one at a time, and write my words.
```

### Step 14: The Role Contract

Today: instructions 1, 3, 4, 5, in this order. The [step itself](../../step-14-role-contract/README.md) has the reading, the full **Check it** list and everything for home.

> 🛠️ **Work with the [Panaversity AI Method](../../docs/panaversity-ai-method.md).** Read Copperleaf's ask and the submission checklist first, use the prompts below as your brief (changing or writing them where this step says so), then improve your work with the [prompt for anything you write](../../docs/panaversity-ai-method.md#a-prompt-for-anything-you-write), and check and keep it as **Check it** and **Keep it** say.

Your project instructions already hold eight rules, so the prompts don't repeat them. In this step they become part of the contract: a rule that holds for every job is a bound on the role. Log every check as you go: type `Log:` in your Step 14 thread and say what you did; Claude adds the row and asks you for the result.

**1. Start your Step 14 thread and its log.** Get your copy up to date and open your project's main chat, as in step 03. Then paste:

```text
Start a thread called "Step 14". In it, create step-14-role-contract/work/my-checks.md with a table: Check, How I checked, Result. Whenever I write "Log:" there, add a row for each check or change with the first two columns, then ask me for the result and write my words. Never fill in Result yourself.
```

Open the thread. Paste every prompt below there, unless a prompt says otherwise.

**3. Gather what the worker will do.** Paste:

```text
From everything in steps 1 to 13 of this bootcamp (the work folders in my repo) and copperleaf/policies/credit-and-collections-policy.md, list the receivables work an AI Worker at Copperleaf could hold: each recurring job, how often, what it reads, what it produces, and where the result is kept. Mark any job the policy keeps for a person, quoting the row of section 11 or the line that says so. Don't write anything yet.
```

**4. Write the contract, one group at a time.** Paste:

```text
Now help me write step-14-role-contract/work/role-contract.md, Draft 1, using the template in chapter 2.6 of The AI Agent Factory, with its six headings: Who it is, What it owes, What it works with, What bounds it, How it runs and is reached, Open questions.

Go one heading at a time. For each, propose the lines, then ask me to confirm or change them before you go on. Use what we found in this thread. The worker is "Copperleaf Receivables Worker"; its owner is Rosa, Finance Manager. In "What bounds it", give every action one of: observe, recommend, draft, execute, escalate or never, with the policy line it rests on, and carry over every rule in my project instructions. Leave the Change log empty. Keep it to one page.
```

Answer each heading in your own words. If you don't know something yet (how it will be evaluated, for example), put it under Open questions; later steps answer them.

**5. Check the bounds at their edges.** You don't check every line. Check the actions where a wrong rung costs the most: every action that sends something to a customer, moves money, changes bank or contact details, or places or lifts a hold. For each, find its quoted policy line with Ctrl+F (Cmd+F on a Mac), and check its rung against the row of section 11: nothing a person approves may be above *draft* or *recommend*. Then check that all eight of your project rules are in "What bounds it". `Log:` each one, and ask Claude to change only the lines that fail.

## Done today when

Tick each box before you leave. A box you can't tick is the first thing you do at home.

- [ ] Five results, each logged
- [ ] The task is set up
- [ ] Every action has a rung
- [ ] Step 13: brief 4 adds up to the cent.
- [ ] Step 13: the hand-off sent nothing.
- [ ] Step 14: nothing that sends, pays or changes bank details is above draft.
- [ ] Today's work committed and pushed in GitHub Desktop

**Commit before you leave.** First ask the work-checker skill to check each step you worked on (`Use the work-checker skill to check my step NN before I commit.`); anything it lists that you finish at home is fine. Then review **Changes** in GitHub Desktop, make one commit for today's work, naming the steps in its summary, and push. Work you finish at home is committed when it is done.

## Home work after class 7

Do it in the **chat tab** of Claude Desktop, in your project, with the two skills you installed in Step 00. Each prompt below is exact: copy it as it is.

**1. Finish the work.** Step 13: instruction 7. Step 14: instructions 6 to 8.

**2. The book's Check yourself round,** on your own in the book, with no AI. Write your score for each exam domain in the step's `NOTES.md`: [step 13](https://agentfactory.panaversity.org/ai-worker-paradigm/from-chatbots-to-ai-workers/check-yourself/), [step 14](https://agentfactory.panaversity.org/ai-worker-paradigm/what-is-an-ai-worker/check-yourself/).

**3. Practice questions.** Each is shown one at a time; answer first, then Claude tells you if you were right, explains why, and answers your questions.

```text
Practice questions for class 7.
```

Want more? The book's own lesson quizzes for the same steps:

```text
Use the practice-questions skill for the book's questions for step 13.
Use the practice-questions skill for the book's questions for step 14.
```

**4. Your notes and reflection.** Fill in each step's `NOTES.md` (layout in [the notes template](../notes-template.md)), ending with your reflection: what you learned, what was hard and how you got past it, and what you will learn next on your own.

**5. Check each step before you commit it.** Run this for each step, fix what it lists, then commit and push in GitHub Desktop:

```text
Use the work-checker skill to check my step 13 before I commit.
Use the work-checker skill to check my step 14 before I commit.
```

**6. Read for the next class:** the must-read lessons listed under **Before class** on [class 8](class-08.md)'s page.
