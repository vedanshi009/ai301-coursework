# Teaching Claude to Question My Work

## Overview

One of the things I worked on throughout the course was building different skills for Claude Code. Repro-check was one of them, a reusable skill for reviewing bug reproduction reports. I developed the rubric, evidence guide, and voice guide within a course-provided framework. I started by defining the acceptance criteria. The course gave us the skeleton (SKILL.md, scope file, templates) and my job was to fill in the actual grading logic: the rubric, the evidence guide, and the voice guide. Once the skill was working, I used it on a real bug, Avogadro issue #1040, and wrote a source level reproduction report identifying nine action labels missing their keyboard accelerator. My first draft failed the runnable recipe check because it didn't give enough info to actually reproduce it. I fixed that and it passed all three checks. This is a verified source level investigation, not a runtime tested fix. I didn't build or run Avogadro and no PR is open yet.

## What repro-check actually is

IRepro-check is a Claude Code skill that grades a reproduction package (a claim comment plus a reproduction report) against the issue it's responding to and gives a final verdict: accept or reject. The point is to catch reports that sound convincing but aren't actually backed by sufficient evidence.

Within the course-provided framework, I developed three files for different purposes:

- `rubric.md`: the actual evaluation criteria, graded as pass, fail, or unclear.
- Evidence guide: where to look for evidence and what counts as sufficient proof for each check.
- Voice guide: rules for how the comment should sound when posted upstream.

The rubric has three required checks:

- `reproduces-actual-bug`: Does the evidence address the actual reported bug?
- `runnable-recipe`: Does the report provide enough information for another developer to repeat the investigation?
- `grounded-claim`: Is the claim honest and specific, without overclaiming?

The verdict rule is simple: accept only if every required check passes. If anything fails or is unclear, the verdict is reject. Unclear doesn't get the benefit of the doubt. If I can't verify it, it doesn't count.

## Testing the rubric before trusting it

Before using it on my own work, I ran the rubric against a 20 package gold labeled set to see if it actually worked. First run: 17/20 agreement, with false rejects on two packages and one false accept the rubric didn't even have a check for.

Fixing it took a few rounds,and I found the rubric was missing its own Verdict rule section (that run just errored out), added it back, then kept loosening and rewording specific checks while re running against both the broken packages and earlier passing ones as canaries, so a fix for one didn't quietly break something else. Ended at 19/20 against an 18/20 bar. The one miss left was the rubric being too strict, not too loose, which I was fine with.

## What happened

Running it on Avogadro #1040

Bug: several Qt menu actions in the Analyze, Properties, and QTAIM menus were missing the `&` marker that gives them a keyboard accelerator.

What I did:

- Investigated at commit 4bc77ed48
- Found nine affected action labels and submenu entries with exact file paths and line numbers
- Flagged potential accelerator conflicts in those menus
- Wrote it up with exact git and grep commands so someone else could check it


First run through repro-check:

| Check | Initial | Revised |
|---|---|---|
| reproduces-actual-bug | Pass | Pass |
| runnable-recipe | Fail | Pass |
| grounded-claim | Pass | Pass |
| Verdict | Reject | Accept |

The fail was fair. My first draft didn't give enough to actually reproduce it, I was missing the exact commit and runnable grep commands. I fixed only that: added the repo URL, exact commit, and executable commands, left the claim comment and app source untouched, kept the "no runtime testing" disclosure instead of softening it. Second run, all three passed, verdict accept.


## Limitations and what's next

Passing repro-check established that the report met its acceptance criteria, but it did not establish that the bug had been reproduced in a running application. My next step would be to build Avogadro, verify the missing keyboard accelerators and potential conflicts at runtime, and then work on the fix.

Longer term, the skill currently relies on LLM judgment for grading. A better version would combine this with programmatic checks, such as verifying that a cited commit exists, executing reproduction commands in a controlled environment, and capturing their outputs. This could help catch reports that sound convincing but contain incorrect or unsupported claims.