I built the grading rubric for repro-check, a Claude Code skill that checks whether a bug reproduction report is actually ready to post upstream instead of just sounding confident.

[Read my technical write-up here](https://github.com/vedanshi009/ai301-coursework/blob/main/beat-3-portfolio/technical-writeup.md)

before i trusted it on anything, i ran it against a 20-package gold-labeled set to see if it actually matched real accept/reject calls. first pass was 17/20. i went back and forth tightening specific checks and re-running against both the packages that failed and the ones that already passed, so a fix in one spot didn't quietly break another. landed at 19/20.

then i used it for real. i was looking into avogadro issue #1040, where some menu items were missing the marker that gives them a keyboard shortcut. i found nine affected labels with exact file paths, wrote up how to reproduce it, and ran my own report through repro-check.

it rejected my first draft. the bug diagnosis checked out, but another developer couldn't actually follow my steps and land on the same result. i went back, added the exact commit and commands i'd left out, and it passed all three checks on the next run.

it's a strange feeling to build the thing that grades you and then watch it catch something real in your own work. this is still a source-level finding, not a fix i've built or tested live yet, but it changed how i think about ai-assisted work. knowing what to ask it is one skill. knowing what to actually accept from it is a different one.

#claudecode #opensource