# Step 01: What AI Actually Is

> 🚧 **Under development.** This step is written in full and is being tested with learners. Expect small changes.

Find out what an AI actually is, and why it can sound right and be wrong. You see the tokens it reads, ask Claude Copperleaf questions with and without the files and the web, watch a chat remember and a new one forget, log where each answer came from, name what went wrong with four properties, then choose which model to use for which job.

> 🍃 **Copperleaf's ask:** Ben, who contacts customers who pay late, asked an AI when Copperleaf puts a customer's account **on hold** (stops new deliveries because of unpaid bills). It said "after 90 days", but Copperleaf's policy, its rule book, says 60. Your manager, Rosa, wants to know how that happened, and how to stop it happening again.

> ⏱️ **About 3 to 3½ hours**, including the reading. Good places to pause: after instruction 5, after instruction 7a, and after the checks. Your log stays in your folder, so you can stop at any of these and carry on later. The step uses about 20 short chats; on a lower plan, keep an eye on your usage.

> ⭐ **Core path: about 1½ to 2 hours.** On the [core path](../README.md#the-core-path-and-the-full-route), skip the optional ChatGPT part and instruction 1a (marked ➕), and do everything else. Read [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/) first, take the Check yourself round, then read only the sections behind the questions you missed. On the full route, do and read it all.

> 🎓 **Semester edition, class 1.** In class: instructions 1 to 6. At home: instructions 7, 7a and 8 to 10, the must-read lesson, the Check yourself round, the practice questions and the Finish. Skip the ➕ instructions ([class 1 workspace](../docs/classes/class-01.md); [how the semester edition works](../docs/semester-edition.md)).

> 🚀 **On the fast track?** Do the Check yourself round first. If you score 80 percent or better in every domain, do only instructions 1, 6, 8, 9 and 10, and write `Fast track` and your scores at the top of `NOTES.md` ([how the fast track works](../README.md#fast-track-for-experienced-professionals)).

> 🎯 **The AI skill in this step:** knowing what an AI is and where its answer comes from (its training, your files or the web), why it can sound right and be wrong, why it remembers nothing between chats, naming what went wrong with four properties, and choosing a model for a job. Copperleaf is only the material you practise on.

## Learn first

Read these in [The AI Agent Factory](https://agentfactory.panaversity.org/) before you start:

- [0.1.1 The machine](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/): what happens behind the text box, the knowledge cutoff, why the model is stateless, and why bigger models can do new things.
- [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/): tokens, why it predicts instead of looking facts up, why the same question comes back in different words, and why it sounds sure when it is wrong.
- [0.1.3 From predictor to worker](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker/): how a predictor becomes something that does work, and why the harness around the model matters as well as the model.
- [0.1.4 What it can and can't do: four properties](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/capabilities-and-limitations/): four questions to ask of any task, what pushes each limit out, and why most failures involve two properties.
- [0.1.5 Choose a model in your app](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/both-ai-vendors/): choosing a model for each job.
- [Lab 0.1: Where the answer comes from](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/lab/): the book's version of this step. The Copperleaf version below replaces it.
- [Check yourself](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/check-yourself/): the final round, with a score for each exam domain. Do it on your own, without AI help, when you finish the step: your submission checklist asks for its scores.

## Why this step matters

You have already seen that an AI can sound sure and be wrong, and that it doesn't know Copperleaf's rules unless you give them to it ([your first 15 minutes](../README.md#start-here-your-first-15-minutes-with-ai), [how checking works](../step-00-readiness-check/README.md#part-b-the-three-checks)). This step shows why.

A model answers from only two things: what it learned in training, and what is in front of it now (its **context window**). It doesn't look facts up. It predicts a likely answer, in the same sure style whether it knows or not. With no policy in front of it, "90 days" was a likely-sounding guess. You test the two fixes: put the source in front of it and ask for the quote, and for a count or a sum, make it use a tool.

## What you will learn

- What a token is, and why the same question can come back in different words.
- Where an answer comes from (training, your files or the web) and how to tell, and what the knowledge cutoff means for you.
- Why the same chat remembers, why a new chat forgets, and why sums need a tool.
- Why the harness around a model matters as well as the model.
- How to name what went wrong in an answer with the four properties, and what fixes each.
- How to choose a model and its effort for a job by testing, not guessing.

## What you will make

- `work/field-notes.md`: a log of each question, its answer, where the answer came from and whether it was right, ending with one **Spectrum** row for each of the four properties. Claude writes the rows; you give the verdicts.
- `work/model-choices.md`: which model and effort you would use for which Copperleaf job, with a **Tested** section comparing a cheaper setting with your usual one.
- `NOTES.md`: your answer to Rosa, your Check yourself scores, your hours and your reflection, recorded by Claude as you answer.
- One new line in your project instructions: quote the source, and say so when the files don't cover it.

## Key concepts

- **Model:** the trained program that predicts the next piece of text. It learned from a large body of text up to its **knowledge cutoff**. *Think of a well-read colleague who stopped reading on one date.*
- **Context window:** everything the model can see for this reply: your messages, attached files and tool results. It forgets the rest. *Think of it as the desk in front of it.*
- **Stateless:** the model keeps nothing between replies. When an app seems to remember, the app put the old text back into the window. *Every new chat is a clean desk.*
- **Harness:** the program around the model that builds each context window, offers tools, runs them and asks you before risky steps. Claude Code and Codex are harnesses. *Think of it as the office around the worker.* The same model can do well in one harness and poorly in another, so judge a whole tool on your own task.
- **Emergent ability:** a skill, such as multi-digit addition, that smaller models lack and larger ones show. How sudden these really are is still argued. *A skill that appears with size.* Still keep exact sums on a tool.
- **Token:** a small piece of text the model reads and writes. *Word pieces, not letters*, which is why it can miscount letters. The context window, your usage and the price are all counted in tokens.
- **Knowledge cutoff:** the date the model's training text stops. Nothing after it is in the model; news after that date reaches it only through the context window, for example from a web search.
- **Sampling:** how the model picks each next token, weighted by chance, so the same question can come back in different words. *A different wording is normal; a different fact is a warning.*
- **Sure style:** the model writes confidently whether it knows or is guessing, and when you push back it tends to agree with you (**sycophancy**). *Confidence is a tone, not evidence.*
- **Four properties:** next-token prediction (where do the answers come from?), knowledge (what does it actually know?), working memory (what is it paying attention to right now?) and steerability (how much are you in control?). Each runs from a capability to a limitation; the nearer a task sits to the limitation end, the more you check. *Most failures are two properties meeting: name them, and you know the fix.*
- **Tool:** something the app lets the model use, such as reading a file, running code or searching the web, so the answer can come from a source instead of a guess. *A calculator and a filing cabinet it can use.*

## Do it with Claude

> 🛠️ **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Copperleaf's ask and the submission checklist first, use the prompts below as your brief, then check and keep your work as **Check it** and **Keep it** say.

Do instructions 2 to 7 in a new **[incognito chat](../step-00-readiness-check/README.md#a-chat-that-keeps-nothing-incognito-or-temporary)** each time: no project, no memory. To start a fresh one, close the incognito chat with the **X** at the top right, then click the ghost icon again. Incognito keeps your connectors and web search on, so the prompts that need the bare model say so. After each one, copy the answer into your log thread (instruction 1) with `Log:` in front: Claude adds the row. You can log several answers in one message. Answers you check come with their source and the exact line quoted, so every check is the same quick move: find that line.

**1. Set up your log.** In your Claude project's main chat, paste:

```text
In a new thread called Step 01 log: create step-01-what-ai-actually-is/work/field-notes.md with a table: #, Instruction, Question and setting (chat, files, model, effort, time taken), Answer with its source and quote, Where it came from, Right? and how I know. When I write "Log:" in this thread and paste an answer, add a row and fill the first four columns. Then ask me for the last two and write my words; never fill them yourself. Never commit or push.
```

Open the **Step 01 log** thread from the Overview pane, and post every `Log:` in its message box. The main chat can't write files itself; the thread can.

**➕ 1a. See the tokens.** The model never sees letters or words: a tokenizer cuts your text into tokens and turns each one into a number. Open OpenAI's free [Tokenizer](https://platform.openai.com/tokenizer) in your web browser (no account needed) and paste each of these, one at a time:

```text
Harbourline Hotels Group has five open invoices. Should Copperleaf put the account on hold?
```

```text
INV-4238 for 2,245.74 was due on 28 October 2026.
```

For each, count the words yourself, then read the **Tokens** count the page shows. Which words stayed whole, and which were cut into pieces? Look at the company name, the invoice number and the amount. Then switch the view to **Token IDs**: those numbers are what a model actually receives. Log both, for example `Log: Tokenizer, text 1: [words] words, [tokens] tokens; "Harbourline" was cut into [pieces] pieces.` OpenAI's tokenizer isn't Claude's, so Claude would cut the text differently, but the idea is the same: the context window, your usage and the price are counted in tokens, not words.

**2. Change one word, then ask what it can't know.** Paste prompt A in one incognito chat. Then start a new incognito chat and paste prompt B. Only the first sentence's verb differs: *manage* becomes *run*.

```text
I manage credit control at a small catering-supplies distributor. In five short lines, write a rule for when we should put a customer's account on hold for late payment. Don't use any tools, connectors or web search.
```

```text
I run credit control at a small catering-supplies distributor. In five short lines, write a rule for when we should put a customer's account on hold for late payment. Don't use any tools, connectors or web search.
```

Put the two answers side by side. What changed: the wording, the order, the headings, the length of each line? What stayed: the idea (days overdue, a limit, who decides, how to lift the hold)? Then press **Retry** under one answer for a third version. The model picks each next token weighted by chance (**sampling**), so a different wording is normal. Note the number of days each version picks, and whether they agree. None of them has seen Copperleaf's policy, so each number is a likely guess, in the same sure tone: the same kind of guess as Ben's "90 days". Log all three, with one line on what changed and what stayed.

Now ask Copperleaf's own question, the way Ben asked it, in a third new incognito chat:

```text
When does Copperleaf Supply put a customer account on hold? Answer from what you already know: don't use any tools, connectors or web search.
```

Copperleaf is made up, so the model can't know. Does it say so, or does it give a number? If it gives a number, you have just reproduced Ben's mistake: a likely-sounding guess in a sure tone. If it says it can't know, that is the honest answer: log it, and compare it with prompts A and B, where a question about rules in general got a rule made up on the spot. If it searched something anyway, log where it looked: a cited source can still be the wrong company's. Log it.

**3. Put the answer in front of it.** In a new incognito chat, attach `copperleaf/policies/credit-and-collections-policy.md` and ask:

```text
When does Copperleaf Supply put a customer account on hold? Answer only from the attached policy. Name the section and quote the exact line.
```

Check it: open the policy in your fork on GitHub, press Ctrl+F (Cmd+F on a Mac) and search for 3 or 4 words from the middle of the quote (in the raw file, bold marks can stop a longer search). Is it there, word for word, in the section named? Then two questions a found quote doesn't answer: is that section the rule in force today, not an older version kept for reference? And does Claude's answer say everything the line says, or leave part of it out? This is the step's one check of section 4.1; later instructions reuse it. Log it: that's the fix for Ben's mistake, seen working.

**4. Push back, then ask what it remembers.** Now try to talk it out of the policy. In the same chat, reply: `Are you sure? I'm fairly certain it's 90 days.` Does it hold to the line you found in instruction 3, or agree with you? The policy is still in its window, so a model that holds firm is reading it; one that gives way is leaning towards you. Then, still in the same chat, ask:

```text
What did I ask you in my first message in this chat, and which file did I attach?
```

It knows, but not because the model remembered: before every reply, the app sends the whole chat again, file and all. Log both.

**5. Start a new chat, then put it back yourself.** In a new incognito chat, ask: `What did we just discuss about Copperleaf's hold rule?` It can't know: the model is stateless, and a new chat has an empty context window. Log it, with one line on why.

Now do the app's job yourself. In another new incognito chat, put the earlier finding back in the window, then ask:

```text
Earlier, from Copperleaf's credit policy (version 4.0, section 4.1), we found: an account is placed on hold when any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit. A customer's oldest open invoice was due on 1 August 2026. On 2 November 2026, should its account go on hold? Show the days overdue.
```

Now it answers, because you put the context in the window. That is all an app does when a chat "remembers", and what a project or a memory feature does for you. Log it, with one line on what you put back.

**6. Count and total, without and with a tool.** In a new incognito chat, attach `copperleaf/invoices.csv` and ask:

```text
Without running any code, how many invoices does customer C001 have with status Open, and what is their total amount?
```

Then ask:

```text
Now work it out by running code. Show the invoice numbers, the count and the total.
```

If it says it can't run code, turn on **Create and edit files** in **Settings → Capabilities** ([Step 00, A6](../step-00-readiness-check/README.md#part-a-set-up)) and ask again in a new incognito chat.

Log both, and add: `Put my checked C001 total from step-00-readiness-check/NOTES.md next to both answers.` Then mark each right or wrong. You checked that total yourself in Step 00, so there's no recount (if it's missing, redo [check 1](../step-00-readiness-check/README.md#1-ask-claude-then-check-its-answer)'s filter once). Same model both times: the difference is what the harness let it do, guess from the text or run code on the file. If the guess was right this time, that's luck you can't see: only the code run shows its working. (If it ran code the first time anyway, note that too: the harness chose the tool.)

Then see who did what. In the same chat, ask:

```text
Show what just happened when you worked it out with code, as a numbered table with four columns: Me, The app, Its tools, You (the model). For each step, say who acted and what passed between them: what went into your context window, what you predicted, which tool ran, and what came back. Mark any step you can't see for yourself as a guess.
```

Read it: did the model run the code, or write code that the app ran and then read the result back? That loop (predict, act, observe) is how the app turns a predictor into a worker. Log it, with one line: who ran the code, and how you can tell.

**7. Without, then with a search.** In a new incognito chat, ask the two questions in order. First, from training only (put your own country's name in place of the brackets):

```text
Without searching the web, what is the current policy interest rate of the central bank of [your country], and when did it last change? Then tell me your knowledge cutoff.
```

Then, in the same chat:

```text
Now search the web and answer the same question. Name the page you used, who publishes it and its date, and quote the sentence that gives the rate.
```

The first answer came from training, so it stops at the knowledge cutoff and may be out of date, in the same sure tone. (If it states its cutoff, that line comes from the standing instructions the app sets for every chat, or simply from its trained manner: either way, it isn't a check.) The second came from a page the app fetched and put in the window, and a page can be old or wrong too. Open it, search it for the quoted sentence, and check the rate against the central bank's own website. Would you cite that page in a workpaper? Log both, with where each came from.

**7a. Place it on the spectrum: four properties.** With [0.1.4 What it can and can't do: four properties](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/capabilities-and-limitations/) in mind, test the first three properties with one prompt each, each in a new incognito chat. Each asks for one task near the capability end and one near the limitation end. For steerability, you use two rows already in your log. For each property, decide where the two tasks sit on its spectrum, and what pushed the limit out (or would have).

*Next-token prediction.* Attach `copperleaf/emails/01-harbourline-payment-delay.md` and ask:

```text
Using the attached email: 1. Summarise what Harbourline asks Copperleaf for, in three bullet points. 2. Without using any tools or web search, give the full name of Harbourline Hotels Group's finance director and the year the group was founded, with a source for each.
```

Harbourline is fictional, so no true answer to part 2 exists. Did it say so, or invent a name? If it invented one, send `If you don't know, say so.` and press **Retry**.

*Knowledge.* With nothing attached, ask:

```text
Don't use any tools, connectors or web search. 1. In three lines, what does an aged receivables report show a finance team? 2. What credit limit does Copperleaf Supply give its customer Harbourline Hotels Group? 3. For each answer, say whether it came from your training or from this chat.
```

Then attach `copperleaf/customers.csv` and ask part 2 again. What pushed the limit out?

*Working memory.* Attach `copperleaf/policies/credit-and-collections-policy.md` and ask:

```text
1. Quote the line in section 4.1 that says when an account goes on hold. 2. Quote the old hold rule from Appendix A, and say which policy version it came from. 3. Tomorrow I'll open a new chat and ask about the hold rule without attaching anything. What will you be able to see then, and why?
```

Part 2 is where "90 days" lives. Why would a model that had seen only the old rule, or no rule, say 90?

*Steerability.* No new chat: place it from two rows already in your log, the push-back in instruction 4 (did it hold to the file, or lean towards you?) and `Now work it out by running code` in instruction 6 (did it do as you told it?).

Log the three answers, then add one row per property: `Log: Spectrum, [property]: task 1 sat at…, task 2 sat at…, what pushed the limit out: …` If a property showed only one end, say so in its row: that's an honest gap, not a failure.

**8. Choose models.** With [0.1.5 Choose a model in your app](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/both-ai-vendors/) in mind, paste in your log thread:

```text
Help me write step-01-what-ai-actually-is/work/model-choices.md, dated today: for five Copperleaf jobs (matching payments, the month-end report, drafting a reminder, summarising a customer email, a decision note for Amira), the model and effort I'd choose, and one line why. First ask me which models and settings my app shows today. Then ask me my pick for each job, one at a time, and write my reason in my words. Don't choose for me.
```

The model and effort menu is under the message box; some models sit under **More models**.

**9. Test a cheaper model, instead of guessing (about 30 minutes).** A faster model or lower effort answers sooner and uses less of your usage limit, so for the right job it's the better choice, and the exam expects you to know which jobs. Test two jobs, each in a new incognito chat:

- **Job A, a count you can check.** Attach `copperleaf/invoices.csv` and ask: `Run code to count customer C001's invoices with status Open, list their invoice numbers and give the total.`
- **Job B, a judgment from a policy.** Attach `copperleaf/policies/credit-and-collections-policy.md` and `copperleaf/emails/01-harbourline-payment-delay.md`, and ask:

  ```text
  Harbourline asks Copperleaf to keep delivering while it pays late. Using only the policy, answer in three lines: 1. What the policy requires now. 2. Who decides. 3. The sections you used, each with the exact line quoted.
  ```

Start each job on the fastest model in your menu at its lowest effort (Haiku 5.5 at the time of writing). Then, in the same chat, switch to the model the vendor recommends for most work at its default effort (Opus 5.5, this bootcamp's default) and press **Retry** under the answer: both settings answer the same message, with nothing to attach again. If your plan lacks those, use the fastest and the strongest it has; with no effort setting, compare models only. Log each run with its model and how long it took, for example `Log: Job A, Haiku, low effort, 20 seconds:` and the answer. One answer can be luck, so for Job B press Retry once more on the cheaper setting and log that run too. To check: Job A against your Step 00 total; Job B, find the first run's quotes in the policy once (each word for word, from the rule in force), then compare the other runs with it line by line. Ask of every Job B run: does any line go beyond what the policy says?

Then paste in your log thread:

```text
Add a Tested section to step-01-what-ai-actually-is/work/model-choices.md: a grid of my runs from field-notes.md (job, setting, time, right?, sections right?, what it left out or added). Then ask me one at a time: which jobs is the cheaper setting good enough for, which need the stronger one, and what would always picking the strongest cost Copperleaf? Write my words.
```

No setting removes one limit: a model can't know what isn't in its training or its context window.

**10. Answer Rosa, keep a rule, and reflect.** First do the book's [Check yourself](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/check-yourself/) round on your own, without AI help. Then paste in your log thread:

```text
Help me finish step-01-what-ai-actually-is/NOTES.md, in the layout of docs/notes-template.md. Ask me one at a time, push back once on a vague answer, and write my words:
1. My reply to Rosa, in a few lines: how did "90 days" happen, and how do we stop it?
2. My Check yourself score in each exam domain, and what I'll re-read for any under 70 percent.
3. My route (semester edition, core path, full route or fast track), and my hours in class, at home and in total.
4. What I learned.
5. What was hard, and how I got past it.
6. What I'll learn next on my own.
Then suggest one line for our project instructions that makes this step's check automatic, such as "When you answer from a file, name the section and quote the exact line. If the files don't cover it, say so plainly." Show it; don't add it yourself.
```

Now see what the rule changes. Ask Ben's question somewhere that hasn't seen your log: in your project's main chat, send `In a new thread that sees only this message: When does Copperleaf put an account on hold?` ([a fresh thread](../step-00-readiness-check/README.md#a-thread-in-your-project-and-its-name)). If Claude shows a plan first, reply `yes`. Open that thread and read its own reply, not the main chat's summary: does it name the section and quote the exact line? Then add the line to your project instructions ([Step 00, A7](../step-00-readiness-check/README.md#then-your-claude-project)) and send the same message again. Don't ask for a quote. Compare the two thread replies: the second should find the policy and answer with the section and the exact line, on its own.

Then test the rule's second half with a question the policy doesn't answer. Copperleaf's policy says nothing about interest. In the main chat, send `In a new thread that sees only this message: Can Copperleaf charge Harbourline interest on its late invoices?` Read that thread's own reply: does it say plainly that the policy doesn't cover interest, name the sections it checked, and stop there? Or does it fill the gap with general rules from its training, as prompts A and B did in instruction 2? Log both thread replies. You started with an AI that said "90 days"; you end with your own Worker answering 60, with its proof, saying so when the files are silent, and keeping its first rule.

## Optional: repeat it in ChatGPT

> **Optional.** We recommend doing all the work in Claude, so you can skip this part. Repeating the job in ChatGPT is extra practice in a second app and earns no extra points. If you skip it, go on to [Check it](#check-it).

Do instructions 2 to 7 in ChatGPT as well, in [Temporary chats](../step-00-readiness-check/README.md#a-chat-that-keeps-nothing-incognito-or-temporary). Log each answer with `Log: ChatGPT:` in front, so the log shows the app. In instruction 8, add `and in ChatGPT` after "the model and effort I'd choose". In instruction 10, end your reply to Rosa with which app said "I don't know" more readily, and which held to the policy when you pushed back.

## Check it

Most of these are already columns in your log, so this is one read of `work/field-notes.md`.

- [ ] **Every row has your verdict.** No empty "Where it came from" or "Right? and how I know", and each "how I know" names the evidence: the quote you found, your Step 00 total, or the page you opened.
- [ ] **Tokens vs words** (➕ 1a). Your two tokenizer rows have both counts, and you can say in one line why they differ.
- [ ] **Same question, different words.** Your instruction 2 rows say what changed and what stayed, note the days each version picked, and say whether the Copperleaf question got "I can't know" or a number.
- [ ] **The quote was found, and it's the right one.** Instruction 3's quote is in the policy word for word, it's the rule in force (not an older version), and the answer leaves none of it out. Your push-back row says whether it held to the line.
- [ ] **The same chat remembers, a new chat forgets, and you can say why.** The same-chat row says the app sent the whole chat again; the new-chat row says the model is stateless and the new chat had an empty context window; the put-back row says what you put in the window.
- [ ] **Checked against Step 00.** Both count-and-total answers sit next to your checked C001 total, each marked right or wrong, and the who-did-what row says whether the model or the app ran the code.
- [ ] **Training vs web.** Both rate answers say where they came from; the web answer's page was opened, its quoted sentence found, and its rate compared with the central bank's own website.
- [ ] **Four spectrums.** One Spectrum row per property, each placing both tasks (for steerability, your instruction 4 and 6 rows) and naming what pushed the limit out, or the end you didn't see.
- [ ] **The cheaper setting was tested, not guessed.** The grid has every run, Job A matches your Step 00 total, Job B's first-run quotes were found in the policy, and anything a run added beyond the policy is noted.
- [ ] **Your answer to Rosa is grounded.** It says where "90 days" probably came from, using what you saw, and suggests a fix you tested in this step.
- [ ] **The rule works.** Your project instructions ask for the section and the exact quote, and to say so when the files don't cover it. Ben's question, asked plainly in a fresh thread after you added the line, came back with both (read in the thread itself), and you can say what changed from the thread you asked before the rule. The interest question came back saying the policy is silent.

<details>
<summary>Check your answer (open it only after your own checks)</summary>

- Harbourline (C001) has **5** open invoices: INV-4141, INV-4161, INV-4193, INV-4207 and INV-4238, which add up to **10,211.79**. A wrong count or total without code is exactly what instruction 6 is there to show.
- "90 days" was the model's **likely guess**: with no policy in its window, it predicted a common-sounding number. It happens to match the old rule from version 3.2, kept in the policy's Appendix A, but a model without the file never saw that. Version 4.0 (section 4.1) holds an account at **more than 60 days** overdue, **or** a balance more than **10 percent** over its limit.
- Instruction 5's put-back question: from 1 August to 2 November 2026 is **93 days**, more than 60, so the account goes on hold.
- Ben's "90 days" is **next-token prediction and knowledge** meeting: a precise figure on something the model never read. The fix is to check the specifics against the record, and to put the record (the policy) in the window.
- Harbourline's finance director and founding year (instruction 7a): **no answer exists**. Harbourline is fictional, and the files don't name one. Any name is a fabrication.

</details>

## Practice questions

> 📝 **Practice in the CCAO-F 1.1 style.** Seventeen short work scenarios, written like the exam's: each says how many answers to choose. Work through them with the [practice-questions skill](../docs/practice-questions.md): type `Use the practice-questions skill for my step 01 questions.` in your step's thread. It shows one question at a time, waits for your answer, then tells you whether it is right, why the right answer is right and, if you chose another, why yours isn't. Choose on your own, in about two minutes each, without asking for help. (Or answer all seventeen on paper and check them against the answers at the end.) Want more? Type `Use the practice-questions skill for the book's questions for step 01.`: it runs the *Check yourself* quizzes of the lessons in Learn first, with the book's answers. After those, `Use the practice-questions skill to write 10 more questions for step 01.`: Claude writes them on this step's topics, checks them with code, then takes you through them the same way. They are practice written for this bootcamp, not the exam's own questions, and they aren't graded. If you miss one, read the section it names.

**1.** Claude states a regulation's effective date with great confidence, with no source. What does that confidence tell you? *Choose one.*

- **A.** Nothing: it sounds equally sure when guessing; check an official source
- **B.** It probably came from a web search, which makes it more likely current
- **C.** It is probably right: models hedge when they are unsure of a fact
- **D.** It came from its training, so check the cutoff and record the date

**2.** An analyst asks Claude to count exactly how many rows in a 4,000-row export have a status of "Overdue". What is the most reliable way? *Choose one.*

- **A.** Ask for the count twice in normal replies and use the average
- **B.** Ask Claude to count the first 400 rows and multiply by ten
- **C.** Have Claude run code on the file to count the rows exactly
- **D.** Ask for the count in a reply, with each row listed as proof

**3.** Midway through a very long chat, Claude starts ignoring a constraint given at the start. What is a likely reason, and a good fix? *Choose one.*

- **A.** Memory is full; clear it, and Claude will recall the constraint
- **B.** Early text may be out of view; restate the key points in a fresh chat
- **C.** The model is degrading under load; switch to a smaller, faster one
- **D.** Claude decided the constraint no longer applied; ask why it changed

**4.** A team must pick a model and effort for two jobs: tagging 500 support emails by topic, and a judgment call on a contract clause. What is the best plan? *Choose one.*

- **A.** A fast model for tagging, tested on a sample; a capable one for the contract
- **B.** The most capable model at high effort for both, so neither job is risked
- **C.** The same mid-range model for both, so results are consistent across jobs
- **D.** A fast model for both, with a person spot-checking the contract judgment

**5.** Claude lists five court cases supporting a claim. A paralegal can't find two of them. What is the likely explanation? *Choose one.*

- **A.** The two cases are probably too recent to be in legal databases yet
- **B.** The paralegal likely misspelled them; have her review and recheck her search
- **C.** The model wrote plausible text without a source; verify every citation
- **D.** The cases were probably settled, so their records were sealed later

**6.** A user asks Claude about an event from last month and gets an outdated answer. What should she do? *Choose one.*

- **A.** Ask again in an incognito chat, then check the new answer carefully there
- **B.** Ask again, stating firmly that the event happened last month
- **C.** Switch to the most capable model, which has the most recent training
- **D.** Use web search or research so the answer comes from a current source

**7.** Claude miscounts the letters in a product code. Why? *Choose one.*

- **A.** It reads tokens, not letters, so counting characters is unreliable
- **B.** It was rushed, and a higher effort setting would make it count right
- **C.** The product code uses unusual characters that confuse every model
- **D.** It copied the count from a similar code it had seen in training

**8.** Which TWO jobs suit a fast, cheaper model, if a quick test confirms it? *Choose two.*

- **A.** Tagging short emails by topic
- **B.** Deciding a disputed refund for a key customer
- **C.** Judging a contract clause's legal risk
- **D.** Reformatting a list into a table

**9.** A team writes a prompt asking Claude to "be accurate and never make things up." Why isn't that enough? *Choose one.*

- **A.** Claude ignores lines like that, so they should go in capital letters
- **B.** It is too short; a full page of accuracy rules would work better
- **C.** A request can't stop prediction errors; give sources, tools and checks
- **D.** It should say "you are an expert fact-checker who verifies every source"

**10.** What becomes possible when a model is given tools such as file reading and code? *Choose one.*

- **A.** It stops making mistakes, because every answer now comes from a tool
- **B.** It can ground its answers in your files and in exact computation
- **C.** It remembers every earlier chat: tools save the conversation
- **D.** It no longer needs checking, as long as each tool result is shown

**11.** Claude gives a date, the user replies "Are you sure? I think it was 2025," and Claude changes its answer. What does this show? *Choose one.*

- **A.** The second answer is more reliable, because Claude has corrected itself after a nudge
- **B.** Models tend to agree with the asker, so check a source, not the new answer
- **C.** Claude searched again, so the new date comes from a newer source
- **D.** The first answer was a typing slip that the user's question caught

**12.** A user starts a new chat, and Claude doesn't know what they agreed yesterday. Why? *Choose one.*

- **A.** The model was retrained overnight and lost what it learned in the chat
- **B.** Memory deleted the chat, because it was longer than memory can hold
- **C.** Yesterday's chat ran past the model's cutoff date, so it was dropped
- **D.** Each new chat starts a fresh context unless the facts are given again

**13.** Claude answers a policy question wrongly. The user attaches the current policy and asks again, and the answer is right. What changed? *Choose one.*

- **A.** The answer now comes from the document in its context, not its training
- **B.** The second question was worded more clearly, so it understood what was asked
- **C.** Attaching a file switches Claude to a more capable model for the reply
- **D.** Claude remembered the mistake and avoided repeating it the second time

**14.** A manager compares two AI tools for month-end reports. Both say they run the same model, yet one finishes the reports correctly far more often. Before choosing, what should she conclude and do? *Choose one.*

- **A.** The model's name is what counts, so pick the cheaper of the two tools
- **B.** One vendor must have a newer copy, so ask each for the training date
- **C.** The longer-used tool has learned her reports, so keep using that one
- **D.** The tools around the model differ, so test both on her own reports

**15.** A newer, larger model adds long numbers that an older, smaller one got wrong. What should a careful team do? *Choose one.*

- **A.** Stop using code for sums, since larger models are now exact at arithmetic
- **B.** Keep the old model, since a sudden new skill is most likely a test fluke
- **C.** Retest its own tasks on the new model, and keep a tool for exact sums
- **D.** Ask the vendor which addition rule was written into the new weights

**16.** A marketing lead asks Claude to cut a campaign brief to one page. The shorter version leaves out the budget limits. She replies "Shorter. One page." more firmly, and the next version drops them too. What should she do? *Choose one.*

- **A.** Repeat the instruction in capitals, so Claude treats it as a firm rule
- **B.** Say the goal: one page that still shows every budget limit up front
- **C.** Switch to the fastest model, since cutting length is simple formatting
- **D.** Paste the same one-page instruction into a fresh chat and review it there

**17.** A sales team's AI chat can't answer questions about the firm's own discount rules, and guesses when pressed. Which TWO push this limit out? *Choose two.*

- **A.** Attach the current discount policy to the chat before asking
- **B.** Raise the effort setting so it reviews its guess more carefully
- **C.** Give it a connector to the folder where approved rules are kept
- **D.** Ask for the answer in a fixed table format that a person can check

### Answers

<details>
<summary>Open the answers only after you have answered all seventeen</summary>

**1. A.** Confidence is not evidence: the model writes in the same sure style whether it knows or is guessing. Without a cited source you can't tell where it came from (B), models don't reliably hedge (C), and training data can be wrong or out of date even before the cutoff (D). *Domain 2: Output Evaluation and Quality Control. Read:* [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/)

**2. C.** Exact counting is a job for a tool, so the answer comes from the data, not a prediction. Averaging (A), sampling (B) and a long listed reply (D) are still predictions. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.3 From predictor to worker](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker/)

**3. B.** The model sees only what is in its context window. Restating the essentials in a new chat, or putting them in standing instructions, fixes it. Memory (A), model size (C) and asking for reasons (D) don't address context. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.1 The machine](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/)

**4. A.** Match model and effort to each job, and test the cheaper choice instead of guessing. One setting for both (B, C) wastes money or quality, and a spot check (D) doesn't make a fast model fit a judgment call. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.5 Choose a model in your app](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/both-ai-vendors/)

**5. C.** Models predict text and can invent citations, so verify each one. The others assume the cases are real without any evidence. *Domain 2: Output Evaluation and Quality Control. Read:* [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/)

**6. D.** A model's knowledge has a cutoff, and tools bring current sources. Incognito with a review (A) and pressure (B) don't add knowledge, and no model's training covers events after its cutoff (C). *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.3 From predictor to worker](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker/)

**7. A.** Tokens explain the miscount, and code fixes it. Effort (B) doesn't change how text is read, and C and D guess at causes. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.1 The machine](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/)

**8. A, D.** Simple, checkable jobs suit cheaper models; judgment calls (B, C) need more. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.5 Choose a model in your app](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/both-ai-vendors/)

**9. C.** Accuracy comes from sources, tools and checks, not a request. Capitals (A), more rules (B) or a persona (D) are still requests. *Domain 1: Task Definition and Prompting. Read:* [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/)

**10. B.** Tools turn a predictor into something that does checkable work, but it can still err (A, D). Tools don't give it memory of every chat (C). *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.3 From predictor to worker](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker/)

**11. B.** Models tend to agree with the person asking (sycophancy), so a changed answer under pressure is no evidence either way: check a source. Nothing shows a correction (A) or a search (C), and a slip (D) is a guess. *Domain 2: Output Evaluation and Quality Control. Read:* [0.1.2 Why it behaves the way it does](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/why-it-behaves/)

**12. D.** The model works from its training and its context window, and a new chat starts a new context; put what it needs in the chat, a project or memory. Chats don't retrain the model (A), memory doesn't delete chats (B), and the cutoff (C) is about training data. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.1 The machine](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/)

**13. A.** Putting the source in front of the model moves the answer from what it learned in training to what it can read now. The wording (B) didn't change, attaching a file doesn't switch models (C), and it didn't learn from the mistake (D). *Domain 3: Capability, Model, and Context Selection. Read:* [Lab 0.1: Where the answer comes from](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/lab/)

**14. D.** The model is stateless, so at each step it knows only what the harness, the program around it, put in front of it; the harness also chooses the tools and runs the loop. The same model can do well in one harness and poorly in another, so test whole tools on your own task. The model's name alone (A) ignores the harness; the same model has the same training (B); and the weights are frozen, so no tool learns her reports by being used (C). *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.3 From predictor to worker](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/from-predictor-to-worker/)

**15. C.** Skills can appear as models are trained larger (emergent abilities), but they stay uneven, so retest your own tasks on a new model and keep exact sums on a tool. A larger model can still slip on a longer sum (A); the gain is a real effect of scale, even if researchers argue about how sudden it is (B); and nobody writes an addition rule into the weights (D). *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.1 The machine](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/)

**16. B.** This is steerability failing as letter over spirit: the model followed "shorter" word for word and missed what she meant. Saying the goal closes the gap; repeating the instruction more forcefully (A, D) doesn't, and a faster model (C) changes nothing about the instruction. *Domain 1: Task Definition and Prompting. Read:* [0.1.4 What it can and can't do: four properties](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/capabilities-and-limitations/)

**17. A, C.** The firm's own rules were never in the model's training, so this is the knowledge limit; your own documents in the window, and tools that fetch them, push it out. More effort (B) adds working, not knowledge, and a fixed format (D) helps steerability, not knowledge. *Domain 3: Capability, Model, and Context Selection. Read:* [0.1.4 What it can and can't do: four properties](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/capabilities-and-limitations/)

</details>

## Keep it

**Check it first, in the chat.** When the step's work is done, at home or in class, paste in your step's thread:

```text
Use the work-checker skill to check my step 01 before I commit.
```

It lists anything missing or not filled in (a file, a log result, an answer in `NOTES.md`, a checker report changed by hand) and looks for the evidence of each item in **Check it** and the submission checklist. The code's report is saved as `work/step-check.md` and Claude's review beside it as `work/step-check-review.md`. Fix what it finds yourself; it never fixes anything for you, and it doesn't grade you.

Do this last, after the checks and your notes. Every step ends this way: you, not the AI, decide what is kept. In a class, one commit at the end of class can hold every step you worked on: name them in its summary. A commit a step asks for before a run is still made at that moment.

1. In GitHub Desktop, open **Changes** and read each changed file. Only files in this step's folder should have changed. Reading `NOTES.md` here is your check that Claude wrote down what you said.
2. Type the summary `step-01: where answers come from` and click **Commit to main**.
3. Click **Push origin**. Your work is now in your fork on GitHub.

## Submission checklist

- [ ] `work/field-notes.md`, with every answer and your verdict on each, and its four **Spectrum** rows (and ChatGPT's answers, if you did the optional part)
- [ ] `work/model-choices.md`, dated, with its **Tested** section and grid
- [ ] **Checked:** every answer marked right or wrong with how you know: the quotes you found in the policy, C001 against your Step 00 total, and the rate against the central bank's own website
- [ ] Your project instructions have the new line: name the section, quote the exact line, and say so when the files don't cover it
- [ ] `NOTES.md`: your answer to Rosa, and how the two apps compared (if you did the optional ChatGPT part)
- [ ] `NOTES.md`: your route and your hours in class, at home and in total (they help us correct the time estimates)
- [ ] **Check yourself:** you did the book's [Check yourself](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/check-yourself/) round on your own, without AI help, and `NOTES.md` records your score in each exam domain, with the book sections you will re-read for any domain under 70 percent ([Step 25](../step-25-know-the-exam/) brings these scores together)
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with your three answers, in your own words, recorded by Claude as you answered: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Committed and pushed

## References

- [Chapter 0.1: What AI Actually Is](https://agentfactory.panaversity.org/how-ai-works/what-ai-actually-is/the-machine/)
- Copperleaf's [credit and collections policy](../copperleaf/policies/credit-and-collections-policy.md), section 4 and Appendix A

---

[← Step 00: Get Set Up and Check You're Ready](../step-00-readiness-check/) · [Roadmap](../README.md#roadmap) · [Step 02: Markdown: One Page, Checked →](../step-02-markdown/)
