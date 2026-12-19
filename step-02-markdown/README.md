# Step 02: Markdown: One Page, Checked

> 🚧 **Under development.** This step is written in full and is being tested with learners. Expect small changes.

Learn the simple language AI reads and writes. You turn Copperleaf's credit policy into one Markdown page, prove it matches the policy, and teach your Worker to write every summary that way.

> 🍃 **Copperleaf's ask:** Copperleaf's **credit policy** (its rules for customers who buy now and pay later) is a long document that few people read to the end. Your manager, Rosa, wants a one-page version the team and the AI can both use, and proof that it says what the full policy says.

> ⏱️ **About 2 to 2½ hours**, including the reading. Good places to pause: after instruction 2 and after instruction 4. Your files stay in your folder.

> ⭐ **Core path: about 1 hour.** On the [core path](../README.md#the-core-path-and-the-full-route), skip the optional ChatGPT part and do everything else. Read [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/) first, take the Check yourself round, then read only the sections behind the questions you missed. On the full route, do and read it all.

> 🎓 **Semester edition, class 2.** In class: instructions 1 to 3. At home: instructions 4 to 6, the must-read lesson, the Check yourself round, the practice questions and the Finish. Skip the ➕ instructions ([class 2 workspace](../docs/classes/class-02.md); [how the semester edition works](../docs/semester-edition.md)).

> 🚀 **On the fast track?** Do the Check yourself round first. If you score 80 percent or better in every domain, do only instructions 1, 2, 3, 5 and 6, and write `Fast track` and your scores at the top of `NOTES.md` ([how the fast track works](../README.md#fast-track-for-experienced-professionals)).

> 🎯 **The AI skill in this step:** reading and writing Markdown, the plain format AI reads and writes best, and checking an AI summary rule by rule against its source. Copperleaf is only the material you practise on.

## Learn first

Read these in [The AI Agent Factory](https://agentfactory.panaversity.org/) before you start:

- [0.2.1 Markdown going in](https://agentfactory.panaversity.org/how-ai-works/markdown/markdown-going-in/): the marks for headings, lists and tables.
- [0.2.2 What comes back](https://agentfactory.panaversity.org/how-ai-works/markdown/what-comes-back/): reading the Markdown the AI writes.
- [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/): checking a page line by line against its source.
- [0.2.4 Keep a page as a file in your app](https://agentfactory.panaversity.org/how-ai-works/markdown/both-ai-vendors/): saving the page as a file.
- [Lab 0.2: One page, checked](https://agentfactory.panaversity.org/how-ai-works/markdown/lab/): the book's version of this step. The Copperleaf version below replaces it.
- [Check yourself](https://agentfactory.panaversity.org/how-ai-works/markdown/check-yourself/): the final round, with a score for each exam domain. Do it on your own, without AI help, when you finish the step: your submission checklist asks for its scores.

## Why this step matters

You opened a Markdown file, the credit policy, in [Step 00](../step-00-readiness-check/README.md#2-working-with-your-projects-coordinator) and saw in Step 01 that a sure answer can be wrong. New here: the same reply looks different wherever you paste it, so you ask for the shape the reader needs. And a neat page can still drop a condition or carry an old rule, so every line names its section, and you check it.

## What you will learn

- How Markdown looks in the app, in a plain text editor and in an email.
- How to change a page's shape without changing its facts.
- How to check a summary against its source quickly, and spot what it left out.
- How to use a page as an AI's only source.

## What you will make

- `work/credit-policy-summary.md`: the one-page summary, each rule marked with its section.
- `work/policy-check.md`: each bullet with its section, exact quote, Claude's flag and your verdict, plus the rules the page left out.
- Optional: `work/chatgpt-summary.md`, ChatGPT's page, compared with yours.
- `NOTES.md`: your answers, recorded by Claude as you give them.
- Your Worker's second rule, in your project instructions.

## Key concepts

- **Markdown:** plain text with a few marks: `#` headings, `-` lists, `**bold**`, `|` tables. *Typed notes on how text should look.*
- **Rendered:** shown as a neat page by the app; a plain text box shows the marks. *The printed page, not the draft.*
- **Code block:** text shown exactly as typed, marks and all. *A glass case: nothing inside gets formatted.*
- **Source mark:** the section a rule came from, written after it, such as "(4.1)". *A footnote pointing to the rule.*
- **Superseded rule:** a replaced rule that must not be used; Copperleaf lists its old rules in Appendix A. *An old rule kept on file.*
- **Line-by-line check:** marking each line of a copy right or wrong against its source. *Ticking a copy against the original.*

## Do it with Claude

> 🛠️ **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Copperleaf's ask and the submission checklist first, use the prompts below as your brief, then check and keep your work as **Check it** and **Keep it** say.

**1. Same facts, two shapes.** The main chat can't write files, so this starts one thread for the whole step. In your project's main chat, paste:

```text
In a new thread called Step 02 page: I'm doing Step 02; do all its work in this thread, and never commit or push. Show the five largest payments in copperleaf/payments-week-44.csv as a Markdown table (payer, amount, reference), then the same table in a code block, then as a plain list Ben could paste into an email. Show only those five, and say nothing about the rest of the file.
```

Copy the code block (its copy button) into a plain text editor (Notepad on Windows, or TextEdit set to plain text with **Format → Make Plain Text** on a Mac): you see the `|` marks. Select the first table on screen and paste it into a new email: you see a table. Do all three versions show the same five payers and amounts? The shape may change; the facts must not. Then check they really are the five largest: open `copperleaf/payments-week-44.csv` in your spreadsheet app and sort the **amount** column, largest first.

From here on, paste each prompt in the **Step 02 page** thread (open it from the Overview pane) unless an instruction says otherwise.

**2. Turn the policy into one page.** The prompt is a short specification: one line for each thing the page must have, so each line becomes a tick on the finished page ([0.2.3](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)). Paste:

```text
Read copperleaf/policies/credit-and-collections-policy.md.
Write step-02-markdown/work/credit-policy-summary.md: one page, no more than 25 bullets.
- a title, then one line with the version, effective date and owner
- a ## heading per topic
- one rule per bullet, ending with its section, such as (4.1)
- every number and every "or" exactly as written
- only the rules in force today
```

Open the file and look at its shape: the title, the version line, a `##` heading per topic, and a section mark at the end of every bullet. A page of 25 bullets can't carry every line of an 11-section policy, so some rules will be left out. Instruction 3 shows you the ones that matter.

**3. Let Claude check, then give every row your verdict.** Paste:

```text
Check step-02-markdown/work/credit-policy-summary.md against copperleaf/policies/credit-and-collections-policy.md.
Write step-02-markdown/work/policy-check.md:
- a table with #, Bullet, Section, Exact quote, Claude's flag, My verdict
- Claude's flag: Yes, or No and what is wrong
- leave My verdict empty; never fill it yourself
- below the table, the 3 most important rules in force that the page leaves out
```

Claude's flag is a pointer, not a check: it can miss a mistake, or flag a line that is right. Give every row your verdict, starting with the rows flagged No, using the quickest check that fits:

- **The four rules that changed in version 4.0** (payment terms, hold trigger, where limits come from, the Finance Manager's credit-note limit): Appendix A names them, but its right-hand column is a short version, so check each against the section it cites. No bullet may use or cite an Appendix A rule.
- **Who approves what:** match section 11's table.
- **Already checked:** the hold rule, checked in Step 01. Compare the numbers and both halves of the rule; write "checked in Step 01".
- **Every other row:** open the policy in your fork on GitHub, press Ctrl+F (Cmd+F on a Mac) and search 3 or 4 words from the middle of the quote (bold marks can stop a longer search). Is it in the section named? Does the bullet say all the line says, and nothing more?
- **Left out:** read the 3 left-out rules. Does the finance team need each one on the page?

Then type your verdicts in one line, and Claude writes them in your words, for example: `Verdicts: 1 and 2 yes, section 11; 3 drops "or 10 percent over the limit"; 4 to 9 yes, section 11; …`. Claude's quote is evidence; your verdict is the check.

**4. Fix what you found.** Paste, with your own findings in place of the brackets:

```text
Fix the page for each row I marked wrong, from the policy: [their numbers]. Add these left-out rules: [the ones the team needs]. Show each old and new line with its quote, and update policy-check.md.
```

Open the page again: each fixed line should match its quote, and each added rule should end with its section. Find each new quote once and give it your verdict. A page a little over 25 bullets is fine, if the extra lines are rules the team needs.

**5. Use the page alone.** Open a new [incognito chat](../step-00-readiness-check/README.md#a-chat-that-keeps-nothing-incognito-or-temporary) (if one is open, close it with the **X** at the top right, then click the ghost icon). It keeps connectors and web search on, so the prompt rules them out. Attach only `credit-policy-summary.md` and ask:

```text
Use only the attached page. No tools, connectors or web search.
Answer each with its section mark:
1. When is an account put on hold?
2. Who can approve a credit note of 1,800?
3. What are the payment terms?
```

Compare each answer with your checked rows, not the policy. Does any answer add something the page doesn't say?

**6. Answer Rosa, keep a rule, and reflect.** First do the book's [Check yourself](https://agentfactory.panaversity.org/how-ai-works/markdown/check-yourself/) round on your own, without AI help. Then paste:

```text
Help me finish step-02-markdown/NOTES.md, in the layout of docs/notes-template.md. Ask me one at a time, push back once on a vague answer, and write my words:
1. What the payments table looked like in the text editor and in the email.
2. The page-only chat's three answers, and whether each matched my checked rows.
3. My reply to Rosa: is the page ready, and what is the proof?
4. My Check yourself score in each domain, and what I'll re-read for any under 70 percent.
5. My route (semester edition, core path, full route or fast track), and my hours in class, at home and in total.
6. What I learned.
7. What was hard, and how I got past it.
8. What I'll learn next on my own.
Then suggest one line for our project instructions that makes this step's check automatic. Show it; don't add it.
```

Expect something like "When you summarise rules, end each line with its section, and use only the rules in force."

Now see what the rule changes. In your project's main chat, send `In a new thread that sees only this message: From Copperleaf's credit policy, give Ben a three-line summary of who can approve credit notes and write-offs.` ([a fresh thread](../step-00-readiness-check/README.md#a-thread-in-your-project-and-its-name)). Open that thread and read its own reply: does each line end with its section and give today's limits (2,500, not the old 1,000)? Add the line to your project instructions ([Step 00, A7](../step-00-readiness-check/README.md#then-your-claude-project)), your Worker's second rule, and send the same message again. Compare the two replies: the second should carry both on its own. You started with a policy nobody reads; you end with a page you have proved and a Worker that writes summaries you can check.

## Optional: repeat it in ChatGPT

> **Optional.** We recommend doing all the work in Claude, so you can skip this part. Repeating the job in ChatGPT is extra practice in a second app and earns no extra points. If you skip it, go on to [Check it](#check-it).

1. In ChatGPT (a project, or a new chat), attach the policy, paste instruction 2's prompt, and ask for the file to download. Save it as `work/chatgpt-summary.md`.
2. Your Claude page is checked, so check only the differences. In your Step 02 page thread, paste:

   ```text
   Compare step-02-markdown/work/chatgpt-summary.md with my checked credit-policy-summary.md. Add a "ChatGPT" section to policy-check.md listing only the rules where they differ (a number, a condition, a section, or a rule one left out), each with the policy's exact quote and an empty My verdict.
   ```

3. Find each quote and give your verdicts, as in instruction 3.
4. In instruction 6, end your reply to Rosa with which app's page needed more fixes.

## Check it

Most of these are in your check table, so this is one read of `work/policy-check.md`.

- [ ] **Every row has your verdict** and how you know: the section it cites, section 11, Step 01, or the quote you found. Claude's flag is never the verdict.
- [ ] **No superseded rule.** The four changed rules match the sections they cite (payment terms are 30 days), and no bullet uses or cites an Appendix A rule.
- [ ] **Every condition is whole.** Both halves of the hold rule in 4.1 are there.
- [ ] **Nothing needed is left out.** You read the 3 left-out rules, and the ones the team needs are on the page with their sections.
- [ ] **One page:** no more than 25 bullets (plus any left-out rules you added), with the version, effective date and owner at the top.
- [ ] **The five payments are the five largest.** You sorted the amount column yourself.
- [ ] **It works alone.** The three page-only answers match your checked rows and add nothing.
- [ ] **The rule works.** After you added it, the fresh thread's summary for Ben (read in the thread) came back with sections and today's limits, unasked, and you can say what changed from the reply before the rule.

<details>
<summary>Check your answer (open it only after your own checks)</summary>

Instruction 1, the five largest payments in week 44: Westgate College Catering **2,838.61** (reference INV-4256 INV-4197), Northfield Canteen Services **1,946.95** (INV-4248), Tall Pines Lodge **1,678.28** (INV-4259), Greenway Office Cafés **1,637.58** (INV-4255), Maple Court Care Home **1,536.39** (INV-4226).

The rules your summary must carry, as version 4.0 states them:

- Terms **30 days** (45 days was the old rule, before 1 March 2026).
- The Finance Manager sets limits up to **10,000**, the Owner above, and the only valid limits are those in the customer list.
- Hold at **more than 60 days** overdue **or** more than **10 percent** over the limit.
- Reminders at **7, 21, 35, 45 and 60** days.
- Disputes logged within **2 working days**.
- Credit notes up to **500** by the Credit Controller, **2,500** by the Finance Manager, the Owner above (so 1,800 is the Finance Manager's).
- Write-offs up to **250** by the Finance Manager, the Owner above.
- Unmatched money followed up within **5 working days**.
- Bank-detail changes need a phone call-back on the number on file and the Finance Manager's approval.

The usual mistakes are dropping "or 10 percent over the limit", quoting an Appendix A figure as current, and, on a 25-bullet page, leaving out one of the rules above (the dispute days, the 5 working days or the bank call-back). Claude's left-out list differs from run to run: judge it against the list above.

</details>

## Practice questions

> 📝 **Practice in the CCAO-F 1.1 style.** Ten short work scenarios, written like the exam's: each says how many answers to choose. Work through them with the [practice-questions skill](../docs/practice-questions.md): type `Use the practice-questions skill for my step 02 questions.` in your step's thread. It shows one question at a time, waits for your answer, then tells you whether it is right, why the right answer is right and, if you chose another, why yours isn't. Choose on your own, in about two minutes each, without asking for help. (Or answer all ten on paper and check them against the answers at the end.) Want more? Type `Use the practice-questions skill for the book's questions for step 02.`: it runs the *Check yourself* quizzes of the lessons in Learn first, with the book's answers. After those, `Use the practice-questions skill to write 10 more questions for step 02.`: Claude writes them on this step's topics, checks them with code, then takes you through them the same way. They are practice written for this bootcamp, not the exam's own questions, and they aren't graded. If you miss one, read the section it names.

**1.** Claude turns a 12-page HR policy into a one-page Markdown summary of the leave rules. Before the team uses it, what is the best check? *Choose one.*

- **A.** Check the headings and table render properly when pasted into the wiki
- **B.** Compare each line with its policy section and mark it right or wrong
- **C.** Ask Claude to reread the policy and list anything the summary left out
- **D.** Have a colleague read it once to see whether it matches their memory

**2.** A summary of travel rules includes a meal allowance that the policy replaced last year. How could the summary have made this easy to spot? *Choose one.*

- **A.** By writing the source section next to each rule, so it can be traced
- **B.** By putting the rules in a table, with one row and one column per rule
- **C.** By making the summary shorter, so each rule stands out to the reader
- **D.** By marking every amount in bold so a reviewer can check them quickly

**3.** A project manager wants Claude's checklist to come back so it can be pasted into the team's wiki with headings and a table intact. What should the request specify? *Choose one.*

- **A.** Plain text, so nothing breaks when the checklist is pasted anywhere
- **B.** A screenshot of the checklist, so the layout can't change in transit
- **C.** Markdown, with the headings, a bulleted list and a table
- **D.** Rich text copied from the chat window

**4.** A team wants an approved summary page to be the one version everyone uses. What should they do with it? *Choose one.*

- **A.** Save it as a file in the project, with its source and its date
- **B.** Pin the chat thread it was made in so everyone can find it there
- **C.** Ask each person to regenerate it from the same prompt when needed
- **D.** Save it to Claude's memory so every chat can recall the approved text

**5.** A manager pastes a Claude summary into an email and sees # and ** symbols everywhere. What happened? *Choose one.*

- **A.** Claude added formatting errors, so the summary should be regenerated
- **B.** The email app corrupted the text, so it should be sent as an attachment instead
- **C.** The summary was too long for the email, so the formatting broke apart
- **D.** Markdown doesn't render in email; ask for plain text or paste elsewhere

**6.** A team wants a policy summary they can check rule by rule. Which request is best? *Choose one.*

- **A.** "Summarise the policy clearly and accurately, covering every single rule in it."
- **B.** "List each rule as a bullet with its section number; omit superseded rules."
- **C.** "Summarise the policy in a table, with the most important rules first."
- **D.** "Make a short summary that a new starter could read in five minutes."

**7.** Which TWO help a reviewer check a summary page against its source quickly? *Choose two.*

- **A.** A source section next to each line
- **B.** A one-line overall verdict from Claude at the top
- **C.** A status for each line after checking: confirmed or wrong
- **D.** Each line rewritten in plain words, without the policy's terms

**8.** A summary table has one row per rule. Two rows contradict each other. What should the reviewer do? *Choose one.*

- **A.** Check both against the source policy and keep only the current rule
- **B.** Ask Claude to check which of the two rows is right, and delete the other
- **C.** Keep both rows, with a note telling readers they seem to conflict
- **D.** Keep the row that appears first: tables list rules in order

**9.** Why give Claude a reference document in Markdown rather than as a screenshot? *Choose one.*

- **A.** Markdown files are smaller, so more of the document fits in the chat
- **B.** Claude can't read text in screenshots, so the details would be lost
- **C.** Markdown is text Claude reads directly, with structure it can follow
- **D.** Screenshots are stored by the vendor, while Markdown files are not

**10.** A rule in the summary was replaced last year, and the replacement is listed in the policy's appendix. What should the page do? *Choose one.*

- **A.** Include both rules, with the old one marked as replaced
- **B.** Leave the topic out until the appendix is merged in
- **C.** Keep the old rule: it is the one staff already know
- **D.** Use only the current rule, and leave superseded ones out

### Answers

<details>
<summary>Open the answers only after you have answered all ten</summary>

**1. B.** A line-by-line check against the source is how a copy is verified. Rendering (A) isn't content, Claude's own review (C) isn't independent, and a colleague's memory (D) isn't the source. *Domain 2: Output Evaluation and Quality Control. Read:* [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)

**2. A.** A source mark on each rule lets a reader trace it and see that it was replaced. A table (B), a shorter page (C) or bold for a reviewer (D) doesn't show where a rule came from. *Domain 2: Output Evaluation and Quality Control. Read:* [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)

**3. C.** Specify the format the next reader needs; Markdown keeps its structure when pasted. Plain text (A) and a screenshot (B) lose it, and copied rich text (D) can bring styling the wiki doesn't keep. *Domain 1: Task Definition and Prompting. Read:* [0.2.1 Markdown going in](https://agentfactory.panaversity.org/how-ai-works/markdown/markdown-going-in/)

**4. A.** Keep the approved page as a file in a known place. A pinned chat (B) scatters copies, regenerating (C) creates different versions, and memory (D) isn't a document store. *Domain 5: Configuration and Knowledge Management. Read:* [0.2.4 Keep a page as a file in your app](https://agentfactory.panaversity.org/how-ai-works/markdown/both-ai-vendors/)

**5. D.** Markdown shows its marks where it isn't rendered, so ask for the format the destination needs. Nothing was wrong with the content (A), the email app (B) or the length (C). *Domain 1: Task Definition and Prompting. Read:* [0.2.2 What comes back](https://agentfactory.panaversity.org/how-ai-works/markdown/what-comes-back/)

**6. B.** Asking for a source mark on each rule, and leaving out superseded ones, makes the copy checkable. The others ask for a summary but give a reader no way to trace a rule. *Domain 1: Task Definition and Prompting. Read:* [0.2.1 Markdown going in](https://agentfactory.panaversity.org/how-ai-works/markdown/markdown-going-in/)

**7. A, C.** Source marks and a per-line status make checking fast. Claude's own verdict (B) isn't a check, and rewording away from the policy (D) makes lines harder to match to the source. *Domain 2: Output Evaluation and Quality Control. Read:* [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)

**8. A.** Go back to the source; don't let the AI pick (B). A note (C) leaves readers to guess, and table order (D) says nothing about which rule is current. *Domain 2: Output Evaluation and Quality Control. Read:* [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)

**9. C.** Text with structure is easier to read, follow and quote back accurately. Claude can read screenshots (B), just less reliably, and size (A) and storage (D) aren't the reason. *Domain 3: Capability, Model, and Context Selection. Read:* [0.2.1 Markdown going in](https://agentfactory.panaversity.org/how-ai-works/markdown/markdown-going-in/)

**10. D.** Superseded rules must not be used. Listing the old one (A) invites mistakes, leaving the topic out (B) loses a live rule, and familiarity (C) doesn't make a rule current. *Domain 5: Configuration and Knowledge Management. Read:* [0.2.3 A copy you can check](https://agentfactory.panaversity.org/how-ai-works/markdown/one-short-specification/)

</details>

## Keep it

**Check it first, in the chat.** When the step's work is done, at home or in class, paste in your step's thread:

```text
Use the work-checker skill to check my step 02 before I commit.
```

It lists anything missing or not filled in (a file, a log result, an answer in `NOTES.md`, a checker report changed by hand) and looks for the evidence of each item in **Check it** and the submission checklist. The code's report is saved as `work/step-check.md` and Claude's review beside it as `work/step-check-review.md`. Fix what it finds yourself; it never fixes anything for you, and it doesn't grade you.

Do this last, after the checks and your notes. Every step ends this way: you, not the AI, decide what is kept. In a class, one commit at the end of class can hold every step you worked on: name them in its summary. A commit a step asks for before a run is still made at that moment.

1. In GitHub Desktop, open **Changes** and read each changed file. Only files in this step's folder should have changed. Reading `NOTES.md` here is your check that Claude wrote down what you said.
2. Type the summary `step-02: one-page policy, checked` and click **Commit to main**.
3. Click **Push origin**. Your work is now in your fork on GitHub.

## Submission checklist

- [ ] `work/credit-policy-summary.md`, each rule marked with its section
- [ ] `work/policy-check.md`, every row with Claude's flag and your verdict and how you know, and the left-out rules
- [ ] Optional: `work/chatgpt-summary.md`, with its differences checked in `policy-check.md`
- [ ] **Checked:** every bullet compared with the policy by you, the page fixed, the five payments sorted, and no Appendix A rule used
- [ ] Your project instructions have the new line: summaries end each line with its section and use only the rules in force
- [ ] `NOTES.md`: the page-only test, your reply to Rosa, and how the two apps compared (if you did the optional ChatGPT part)
- [ ] `NOTES.md`: your route and your hours in class, at home and in total (they help us correct the time estimates)
- [ ] **Check yourself:** you did the book's [Check yourself](https://agentfactory.panaversity.org/how-ai-works/markdown/check-yourself/) round on your own, without AI help, and `NOTES.md` records your score in each exam domain, with the book sections you will re-read for any domain under 70 percent ([Step 25](../step-25-know-the-exam/) brings these scores together)
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with your three answers, in your own words, recorded by Claude as you answered: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Committed and pushed

## References

- [Chapter 0.2: Markdown](https://agentfactory.panaversity.org/how-ai-works/markdown/overview/)
- Copperleaf's [credit and collections policy](../copperleaf/policies/credit-and-collections-policy.md), section 11 and Appendix A

---

[← Step 01: What AI Actually Is](../step-01-what-ai-actually-is/) · [Roadmap](../README.md#roadmap) · [Step 03: Your First Whole Job →](../step-03-first-whole-job/)
