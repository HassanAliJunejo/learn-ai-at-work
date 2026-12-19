## Claude's review: leads to check yourself

### Checker report: step check of step-01-what-ai-actually-is — re-run after fixes

The first run flagged 4 things. All three were format-sensitivity flags on your own work, and all three are now fixed. The re-run reports **0 exceptions**. The fourth is not your step: it is a Windows encoding quirk in the checker itself, explained below.

#### What was wrong, and what changed

**1. Reflection lines in `NOTES.md` — fixed**
- The three lines were written as bullets (`- What I learned:` on one line, then the answer on the next).
- `stepcheck` reads each with a regex that needs the answer on the **same line** as the label, as `What I learned: <answer>`. A leading bullet and a line break both break that match, so all three showed "no".
- Fixed: each line now starts directly with `What I learned:` / `What was hard, and how I got past it:` / `What I will learn next on my own:` and carries its answer on that line, with no leading bullet.
- Quote from the re-run: `| Reflection: What I learned | yes |`, and the same for the other two.

**2. Log table in `work/field-notes.md` — fixed**
- The table's `Right?` column header was not one of the columns `stepcheck` looks for, so it read the file as "no check log".
- Fixed: the header is now `... | Result | how I know |`. The re-run reports `work\field-notes.md | 18 | 0` — 18 log rows, none missing a result.
- The rows themselves are unchanged; only the header word moved from `Right?` to `Result`.

**3. The fourth flag — the checker's own `selftest`, on this machine**
- `check.py`'s selftest had **not** been changed by you, and it is not a bug in your step. `git status` and `git diff` show no change to `skills/work-checker/` or `.claude/skills/work-checker/` — the files are exactly as they were committed.
- The selftest passes **18/18** when run with UTF-8 forced: `PYTHONIOENCODING=utf-8 python3 .../check.py selftest`, from either the repo root or the copperleaf folder. It has run 18/18 several times, stable.
- The 4 failures seen without that prefix are an encoding issue: on this Windows machine the console and the selftest's captured output default to cp1252, and `stepcheck` prints the `↳` character, which cp1252 cannot encode. That truncates the selftest child's output before its exceptions section, so the four `stepcheck` assertions fail. The cause is the output encoding, not the fixtures, and not the folder the selftest runs from — with UTF-8 forced, 18/18 from both cwds; without it, the same 4 failures from both cwds.
- Fixing that properly would mean forcing UTF-8 inside the selftest's subprocesses (or making `stepcheck` survive cp1252) and rebuilding the skill zip and the `.claude/skills` copy. **That was not done, and not requested.** If you want it fixed later, it is a real change to `check.py` for whoever owns the skill, not something in your step.

#### Current state of the re-run

- Exceptions to look into: **0**
- Files the step asks for: `work/field-notes.md` yes, `work/model-choices.md` yes, `NOTES.md` yes
- `NOTES.md`: Route line yes, Hours line yes, all three Reflection parts yes, Check yourself scores yes
- Check log: `work\field-notes.md`, 18 rows, 0 with no result
- Checker report unedited: yes
- Seal: `3dbcd48533a25745`

This is a check of your records, not a grade. Nothing here decides anything; the decisions remain yours.

#### Notes on the fixes

- The `NOTES.md` Reflection lines now match what `docs/notes-template.md`'s skeleton shows, but with the answer text on the label line rather than below it. `stepcheck` is the authority here — the template skeleton itself is bare, so filling the line is what counts. If the template is ever changed, this is the reason a learner filling it must put the answer on the label line.
- The `field-notes.md` header now carries the recognized `Result` column. The log is still a validation log of answers and verdicts; the header word is the only difference.

#### Ready to commit / push

- The learner should, in GitHub Desktop: open **Changes**, read each changed file (only this step's folder should have changed), commit with summary `step-01: where answers come from`, click **Commit to main**, then **Push origin**.
- No step tag is created for step 01 (only milestone tags after steps 9, 12, 16, 20, 23 and 27; step 00's practice tag is `step-00-done`).
- No commit or push was made here; per AGENTS.md the learner commits and pushes in GitHub Desktop.