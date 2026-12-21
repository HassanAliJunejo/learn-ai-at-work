# The Quratulain Zero-Cost AI Workflow

*How to do this bootcamp's work with AI for $0 of new spending. Based on the workflow of **Quratulain Bilal**, a Panaversity learner who finished a whole bootcamp for $0.*

Quratulain finished a whole Panaversity bootcamp without paying for anything new. What got her there was not a clever tool but a way of working: free AI, the free plans of every service, checks that don't depend on the AI, and careful work by hand wherever a paid plan would automate a step. We call it **the Quratulain Zero-Cost AI Workflow**. This guide shows how to use it in this bootcamp.

> [!NOTE]
> **How this fits this bootcamp.** This bootcamp already has a free route (see [What it costs: two routes](../README.md#what-it-costs-two-routes)). This workflow is how to do the free route well. You don't need a coding agent here: you work in ordinary chats. For keeping your costs low, read [Affordable AI for Knowledge Work](affordable-ai.md).

> [!TIP]
> **Start here.** Five things, then read the rest when you need it:
>
> 1. Read [What zero cost means here](#what-zero-cost-means-here): what is free in this bootcamp, and what isn't.
> 2. Get your free AI ready: [In this bootcamp](#in-this-bootcamp) says how.
> 3. Copy the [`NOTES.md` template](#how-to-use-notesmd) into your step's folder, and write your plan before you ask the AI for anything.
> 4. After every change, run a check that doesn't depend on the AI, and paste the exact failure back.
> 5. Write down anything you did by hand or skipped, then commit the work yourself in GitHub Desktop.

## Contents

- [What zero cost means here](#what-zero-cost-means-here)
- [Words you need](#words-you-need)
- [The idea in one line](#the-idea-in-one-line)
- [The six habits](#the-six-habits)
- [The free tools](#the-free-tools)
- [An optional agent: OpenCode with a free model](#an-optional-agent-opencode-with-a-free-model)
- [Set up your free AI safely](#set-up-your-free-ai-safely)
- [The loop for every step](#the-loop-for-every-step)
- [What free costs you](#what-free-costs-you)
- [How to use `NOTES.md`](#how-to-use-notesmd)
- [Checklist for each step](#checklist-for-each-step)
- [In this bootcamp](#in-this-bootcamp)

## What zero cost means here

- **What you spend:** $0 of new spending.
- **What you build with:** the free plans of claude.ai and ChatGPT, in ordinary chats, with Copperleaf's files attached; GitHub Free and GitHub Desktop to store your work.
- **How the work is checked:** Copperleaf's own files and policy, and the pass-or-fail checks you write for each job.
- **What you can't do for free:** scheduled, triggered and connected work. On the free route you run the same instruction by hand and label it **simulated**, and the bootcamp grades it that way.

## Words you need

- **Free plan and usage limit:** the free version of an AI app such as claude.ai or ChatGPT. It allows a limited number of messages per few hours; when you hit the limit, you wait for it to reset or switch to the other app.
- **`NOTES.md`:** the notes file in each step's folder: your plan, problems and results, and the AI's memory of the step ([how to use it](#how-to-use-notesmd)).
- **Check:** anything that proves the work is right without asking the AI: the source file a figure came from, the policy clause a decision relies on, or a pass-or-fail check you wrote before the work.
- **Diff:** the list of lines a change added or removed. GitHub Desktop shows it before you commit.
- **Commit and push:** saving a checked change in Git, then sending it to your fork on GitHub. You do these yourself, never the AI.
- **Simulated:** done by hand to show how it would work, because the free plan can't run it for real. Always labelled as simulated.

## The idea in one line

**Let the free AI do the work, but never take its word that the work is right: check it yourself, and when a check fails, show the AI exactly what failed.**

Free AI models make more mistakes than paid ones, and they often say "done, it works" when it doesn't. So the AI's own report is never your proof. Your proof is a check that doesn't depend on the AI:

- **The source files.** Every figure the AI gives you must match the row it came from, and every decision must match the policy clause it relies on.

When a check fails, don't tell the AI "it's broken, fix it". Paste the exact error, or the exact wrong figure and the right one, and ask it to fix that. Working this way, Quratulain's free tools cost her more hours but not lower quality, because every step still had to pass its checks before she submitted it. Keep the same checks and you can do the same.

## The six habits

Each habit is one thing you do, with an example.

1. **Write your plan down before the AI starts.** Before you ask for any work, write in `NOTES.md` ([how](#how-to-use-notesmd)) what you want, how you will know it's right, and what the AI must not touch. Start each new chat by asking the AI to read that file, so it always knows the plan, even if you switch to another free model.
   *Example: "Read NOTES.md. Then tell me your plan for this step. Don't change anything yet."*
2. **Ask for one small piece at a time.** Not the whole step at once: one table, one email, one section of a report. Check that piece before you ask for the next one. Small pieces are easier to check, and free models make fewer mistakes on them.
3. **When something is wrong, show the AI exactly what is wrong.** Don't say "it doesn't work, fix it". Copy the exact error message, or point to the exact wrong figure and the right one. Tell the AI not to change your check to make it pass.
   *Example: "Your report says the total is 4,200, but the rows in the source file add up to 3,850. Recalculate it from the file and show me the rows you used."*
4. **Never take the AI's word for it. Check it yourself.** The AI will often say "done, it works" when it isn't. Run the check yourself: open the source file or the policy. Believe what the check shows, not what the AI says.
5. **If the free plan can't do something automatically, do it by hand and say so.** Some things need a paid plan to run on their own, such as a scheduled job or a connector. Do them by hand instead, and write down what you did and what happened, including anything that failed the first time.
6. **Write down everything you skipped.** If the free route can't do something at all, note it in `NOTES.md`: what you skipped, what you did instead, and what that can't prove. Then the grader sees an honest gap, not a hidden one.

## The free tools

What a paid route would use, and the free substitute that does the same job in this bootcamp.

| What it's for | What a paid route would use | What you use for free | Cost |
| --- | --- | --- | --- |
| Doing the work with AI | Claude Pro or ChatGPT Plus | The free plans of claude.ai and ChatGPT, in ordinary chats | $0 |
| A second opinion | A second paid plan | The other app's free plan | $0 |
| Storing your work | GitHub paid | GitHub Free, with GitHub Desktop | $0 |
| Scheduled, triggered and connected work | A paid plan's scheduled tasks and connectors | The same instruction run by hand and labelled **simulated** | $0 |

### Check before you rely on it

Free plans and free models change often. The numbers here are as of December 2026. Before you start, check each service you need at its official page, and know your fallback.

| Service | Free allowance (December 2026) | Where to check today | If it's gone or too small |
| --- | --- | --- | --- |
| Claude's free plan | Chats with file uploads, with a usage limit that resets every few hours | [Claude plans](https://claude.com/pricing) | Switch to ChatGPT until the limit resets |
| ChatGPT's free plan | Chats with file uploads, with a usage limit | [ChatGPT plans](https://chatgpt.com/pricing) | Switch to Claude until the limit resets |

Write the date you checked, and anything that changed, in your Step 00 `NOTES.md`.

## An optional agent: OpenCode with a free model

*As of 20 December 2026. Free models, offers and prices change every few weeks, and we update this section when they do.*

No step needs it, but some learners like an agent that works on the files in a folder on their own computer. OpenCode Desktop does that, with a free model, and needs no paid plan.

**The free hosted route (easiest).**

1. Download OpenCode Desktop: <https://opencode.ai/desktop>
2. Open a folder in it and type `/models`.
3. Choose **DeepSeek V4.1 Flash 1214 Free**. OpenCode lists it as free for a limited time, with zero retention and nothing used for training ([OpenCode Zen](https://opencode.ai/docs/zen/)).
4. Point it at your files and tell it what you need.

**The local route (full privacy).** For work that must never leave your laptop:

1. Download Ollama: <https://ollama.com/download>
2. In a terminal, run `ollama run muse-glimmer-1.5`. The download is about 19 GB. When the chat prompt appears, type `/bye` to leave it; Ollama keeps running in the background.
3. In OpenCode, type `/models` and choose `ollama/muse-glimmer-1.5:30b`.

Nothing you type leaves your computer, and after the download it works without internet. It needs a strong computer: Ollama says a 32 GB Mac or a 24 GB graphics card. On a 16 GB laptop, use the hosted route.

**What it can and can't do.** OpenCode works on files. It can summarise reports, draft emails and memos, clean CSV data, compare documents, and make Word, Excel and PowerPoint files you open yourself or upload to Google Drive to edit as Docs, Sheets or Slides. It has no artifacts and no documents that update in the chat. Claude's free plan has both (artifacts, and Claude's own Docs, Sheets and Slides, per [Claude plans](https://claude.com/pricing)), so for this bootcamp's chats, the free plans of Claude and ChatGPT stay the main route.

**How free compares with a paid model.** Claude Opus 5.5, the paid comparison, costs $4 per million input tokens and $20 per million output tokens ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)). On the vendors' own tests, the free hosted model comes close on much everyday work and the paid model still leads on long, hard tasks. Don't trust any table on its own: give a new model a job you have already done, whose right answer you know, and check its work against Copperleaf's files.

## Set up your free AI safely

1. **Give it the rules and your notes.** A chat can't see your folder. Start each chat by attaching the step's `README.md`, your `NOTES.md` and the files the step names, and ask the AI to read them first.
2. **Mind where your work goes.** A free chat app may use what you send it to improve its models. Check the app's data settings, and never paste passwords, keys or real people's private information. Copperleaf is a made-up company, so its files are safe to share.
3. **Save the work yourself.** Copy what the AI makes into `work/` and check it there. The AI never commits or pushes: you do that in GitHub Desktop.
4. **Keep `NOTES.md` current.** Free plans hit usage limits, and you will switch apps mid-step. If `NOTES.md` holds the plan, the decisions and the last problem, either app can pick up the work in one read.

## The loop for every step

### 1. Specify

Read the step's `README.md` and the lessons it links. Ask the AI for a plan, not the work: what it will make, what it will touch and how you will check it. Write the agreed plan into `NOTES.md`.

An example plan prompt:

```text
Read this step's README and NOTES.md, and the Copperleaf files attached. Before drafting anything, tell me which files you will use, which figures you will work out, and three pass-or-fail checks I can run to prove the result is right. Plan only, no draft yet.
```

### 2. Build

One change at a time, with a check after each. When a check fails, paste the exact evidence back. Read every part that touches money or people's data yourself before you accept it.

An example error prompt:

```text
Your overdue total for Harbourline is 4,200, but the rows in invoices.csv add up to 3,850. Recalculate it from the file, list the rows you used, and don't change anything else in the report.
```

### 3. Check

Run every check you wrote for the job yourself: open the source file, find the rows, and compare. A free model will often say the numbers are right; the file decides, not the model.

### 4. Improve, check and commit

These are steps 4 and 5 of the [Panaversity AI Method](panaversity-ai-method.md), and they work on free tools too:

1. A failed check means the step isn't done, whatever any grade says.
2. Ask the AI to grade the work out of 10 with evidence and improve it in rounds toward 9.5 (the [end-of-step prompt](panaversity-ai-method.md#a-prompt-for-anything-you-write)). Expect more rounds on a free model.
3. At milestones, get a second AI's review: ChatGPT's free plan if you have it, or else a fresh Claude chat that has never seen the work.
4. Do the milestone work your bootcamp requires, and end `NOTES.md` with your three [reflection](take-charge-of-your-own-learning.md#after-each-step-reflect) lines.
5. Read the diff in GitHub Desktop, then commit and push it yourself (and tag it at the end of a milestone).

## What free costs you

**What the free route can't do here.**

1. **Scheduled, triggered and connected work** runs only by hand on free plans. Label every such run **simulated**; presenting it as live fails the step.
2. **Usage limits.** A long job may hit the free plan's limit halfway. Break it into smaller pieces, keep `NOTES.md` current, and finish in the other app if you need to.
3. **Fewer features.** Some features of paid plans, such as projects and connectors, may be missing or limited on free plans. Check early which ones your steps need.

**What it costs in time.** Most of this would disappear with a paid plan and a top model, which is why the $0 claim is honest only when it names its price in hours:

1. **Waiting or switching** when you hit a usage limit, and re-explaining the context each time.
2. **Out-of-date suggestions**, caught only because a check or the official docs disagreed.
3. **Mistakes that take several rounds** of pasted evidence, where a paid model might need one.
4. **Reading every change yourself**, because free-model output is never trusted on sight.
5. **Doing by hand** what a paid plan would do automatically.

Quratulain's rough estimate, from her own work rather than a benchmark: 30 to 40% more rounds on the hard steps.

**What free didn't cost her: correctness.** Every step she built for $0 still passed all its checks before she submitted it. The bar was the same; only the time to reach it was longer. That is her experience, not a promise: a beginner who skips the checks will get weaker work from a free model than from a paid one.

**When to pay.** If a deadline is tight, one month of a paid plan would likely save you time. With flexible deadlines, free works. Panaversity does not provide AI subscriptions: you choose, buy and manage your own.

## How to use `NOTES.md`

`NOTES.md` is a plain text file in each step's folder. It is your notebook for that step and the AI's memory of it. A free chat forgets everything when it ends or hits its usage limit, and you will often switch apps, so anything that matters must be written in this file, not left in the chat.

**Where it lives.** One `NOTES.md` in each step's folder, for example `step-03-.../NOTES.md`. If it isn't there, create it. The bootcamp grades it, so its own required items (such as a link or your reflection) also go in it, where the step's submission checklist says.

**When you write in it.**

| When | What you write | Who writes it |
| --- | --- | --- |
| Before you ask the AI for anything | What you are building, how you'll know it's done, and what the AI may and may not do (the first three parts of the template below) | You. The AI can suggest, but you decide |
| After you agree a plan with the AI | The plan: the pieces, in order | The AI drafts it; you read and correct it |
| Each time something fails | What failed, the exact error or wrong figure, and what fixed it | The AI drafts it; you check it |
| When you skip something or do it by hand | What, why, and what you did instead | You |
| At the end of the step | Your three reflection lines | You, in your own words |

**How the AI uses it.** Start every new chat, and every switch to another model, with:

```text
I've attached NOTES.md and the step's files. Read NOTES.md first, then tell me in three lines where we are and what the next piece is. Don't write anything else yet.
```

When a piece is done, end with:

```text
Write the lines I should add to NOTES.md: what we just did, anything that failed and how we fixed it, and the next piece. I'll paste them in myself.
```

**A template to copy.** Paste this at the top of the step's `NOTES.md` and fill in the first three parts yourself before the AI does any work:

```markdown
## Step NN plan

### What I'm building
One sentence, in the client's words.

### How I'll know it's done
- The checks that must pass (figures that must match the source, decisions that must match the policy)
- What I'll keep as proof (the source rows, the policy clauses, screenshots)
- Grade target: 9.5 out of 10, but any failed check means not done

### What the AI may do
- Use: only the files I attach, and Copperleaf's policy
- Ask me first: before assuming anything the files don't say
- Never: invent a figure, a name or a policy rule
- Stop and tell me if: a figure doesn't match its source, or a decision needs a rule the policy doesn't have

### The plan
The pieces, in order, and any decisions and why.

### Problems and fixes
Which model I used, what failed (the exact error or wrong figure), and what fixed it.

### Done by hand or skipped
What, why, and what I did instead.
```

## Checklist for each step

- [ ] I read the step's README and its lessons before asking for work.
- [ ] The plan is in `NOTES.md`, and the AI reads it back each session.
- [ ] I made one change at a time, with a check after each.
- [ ] I pasted exact evidence back and never let the AI change a check to pass.
- [ ] I checked the result outside the model, not just in its summary.
- [ ] I checked every figure and every decision against its source myself.
- [ ] The step's checks and submission checklist pass.
- [ ] I graded and improved the work in rounds, with a second AI's review at milestones.
- [ ] Anything I did by hand or skipped is labelled in `NOTES.md`, with its free substitute and its limit.
- [ ] No keys, passwords or private data went to a model or into git.
- [ ] `NOTES.md` ends with my reflection, and I committed and pushed in GitHub Desktop (tagged at the end of a milestone).

## In this bootcamp

**Your free agent.** The free plans of Claude and ChatGPT, in ordinary chats. Attach the files a step names (or a zip), and save what the AI makes into `work/` yourself, as Step 00 shows. A coding agent such as OpenCode is optional and not needed for any step ([An optional agent](#an-optional-agent-opencode-with-a-free-model)).

**Your checkers.** Copperleaf's own files and policy. Every figure the AI gives you must match the row it came from, and every decision must match the policy clause it relies on. Write a few pass-or-fail checks for each job before you ask for it, such as "every overdue amount matches `invoices.csv`", and run them yourself.

**Paste the exact evidence back.** Not "the numbers are wrong", but which number is wrong and where the right one comes from, for example: "The overdue total for Harbourline doesn't match `invoices.csv`. Recalculate it from the file and list the rows you used."

**Do by hand what a paid plan automates, and label it.** Scheduled and triggered work and connectors are *simulated* on the free route: you run the same instruction by hand and label it **simulated**. That is this workflow's fifth habit, and the bootcamp's grading already expects it. Presenting a simulated run as a live one fails the step.

**The second app.** Optional. We recommend doing all the work in Claude; repeating a job in ChatGPT's free plan is extra practice and earns no extra points.

**Milestones.** At steps 9, 16, 20, 23 and 24, record the project defence ([SUBMITTING.md](../SUBMITTING.md)), and get a second AI's review (ChatGPT, or a fresh Claude chat) as part of the Dr. Gilsdorf method.

---

*Written by Quratulain Bilal and edited by Panaversity. Back to the [bootcamp README](../README.md).*
