# Independent review

Used by `/a1b2:plan` on the plan and by `/a1b2:build` on the finished diff.

Reviewers are fresh agents. They get the document or the diff, the project folder and the purpose of the work, but not your opinion of it: an agent that is handed a conclusion tends to confirm it. They only read and report. They change nothing.

The `reviews` preference says how many:

- `full`: reviewer, then devil's advocate, then judge, one after the other.
- `single`: the reviewer only.
- `none`: no agents. Reread the work yourself against the verdict rule, and say in the report that nobody else checked it.

If you cannot start agents here, do it as with `none`.

## The verdict rule

Put this in every prompt, because without it a reviewer always finds one more reason not to start:

> Verdict NOT READY only for something that would give a wrong result, break what works today, lose or expose data, or miss a stated goal. Show the proof: file and line, or the exact steps. Everything else is MINOR. MINOR points never block. If you are not sure, go and read the code before you write it down. An empty list is a good answer.

## Reviewer

> Here is [the plan / the diff] and here is what it is for: [purpose, goals, what would make it a failure]. Read it, then read the code it touches. Look for wrong assumptions about how the code works today, callers nobody mentioned, cases that will happen and are not handled, and parts that do more than was asked. List each finding with the symptom a user would see, the proof and the smallest fix. [verdict rule]

## Devil's advocate

> Here is the work, and here is a reviewer's report. Argue against both. Against the work: why might this be the wrong thing to build, what simpler way would do, what will its users hate about it? Against the report: which findings are wrong, exaggerated or impossible in practice? Back every point with evidence. [verdict rule]

## Judge

> Here is the work, the reviewer's report and the devil's advocate's reply. Check the disputed points yourself in the code. For each one decide: fix now, note as minor, or drop, with one line of reason. Then give the final verdict. [verdict rule]

## Afterwards

Check the serious findings yourself before you change anything, because reviewers make mistakes too. Fix what holds. Write the minor points into the plan, or name them in the report. Run a second round only after a NOT READY, and only on what changed.

In the report give one line per finding that mattered, starting from the symptom, and say what you did about it.
