# Contribution: Menu Bar keyboard accelerators

**Contribution Number:** [1]

**Student:** Vedanshi Verma

**GitHub Username:** vedanshi009

**Issue:** https://github.com/OpenChemistry/avogadrolibs/issues/1040

**Pull Request:** Not opened yet.

---

## Toolkit

**Unit 5: Building and refining my issue scout**

I upgraded my issue-selection tool into an issue scout and created a search strategy based on my interests in Python, AI/ML, and data processing. My three queries returned 279 unique issues, but the top five candidates came from only two repositories. To improve the diversity of the results, I added a limit on the number of issues per repository and clarified my label exclusions. After grading several issues from the official Issue Selection site, I also added a single-repository scope check to identify contributions that would require changes across multiple repositories.

**Unit 6: Voice guard and repository memory**

I consolidated my existing voice guides, added rules for upstream communication, and installed the voice guard. The wiring test successfully blocked a comment command without a body, confirming that the hook was working. I also created a repository memory file containing the project's contribution guidelines, build requirements, AI policy, and relevant source files. While investigating the issue, I found that the menu actions were distributed across several plugins and that some of the suggested accelerators could conflict.

**Unit 7: Ship-gate and gate manifest**

I used plan-check to evaluate my proposed solution and testing strategy. The initial rejection helped me identify gaps in my scope and testing approach, which I addressed before receiving an accepted verdict. 

**Unit 8: PR-monitor and playbook**

Pending completion.

---

## Why I Chose This Issue

I initially wanted to work on a small Python bug related to AI/ML or data processing. I used my issue scout to search GitHub based on these preferences and then explored issues from the official CodePath Issue Selection site. Many issues labeled as good first issues were already claimed, had existing pull requests, or involved more work than I expected. I eventually expanded my search to include C++ and other languages I was comfortable with.

My scout accepted Avogadro issue #1040 because the repository was actively maintained, the issue appeared unclaimed, and a collaborator had provided a detailed list of missing keyboard accelerators. The issue was also linked to the project's [accessibility roadmap](https://github.com/OpenChemistry/avogadrolibs/issues/3186). I chose to focus on the Analyze menu because it provided a more manageable starting point. I wanted to learn how keyboard navigation works in Qt applications while contributing to an accessibility improvement.

One limitation I noticed was that passing my rubric did not necessarily mean an issue would be easy to implement. Avogadro passed all four checks, but its development environment and testing requirements could still make the contribution challenging. I learned that the scout helps narrow down the options, but the final decision still requires manual investigation.

**Claim comment:** https://github.com/OpenChemistry/avogadrolibs/issues/1040#issuecomment-7261837364

**Toolkit**

- Tool: issue-scout, using my customized search strategy and rubric.
- What it produced: An initial scan of 279 unique issues and individual verdicts on candidates from the official Issue Selection site. Avogadro #1040 passed all four checks: viable-repo, not-claimed, clear-actionable-ask, and single-repo-scope.
- Difficulties: The initial results lacked repository diversity. Several issues labeled as good first issues were already claimed or involved unclear and extensive changes. The scout also did not fully account for development environment complexity.
- What changed: I refined my ranking filters, clarified excluded labels, added a single-repository scope check, and considered implementation and testing requirements before making my final selection.

---

## Understanding the Issue

**Problem Description**

Several menu commands in Avogadro do not have keyboard accelerators. This makes it harder for users to navigate and access certain commands using only their keyboard, affecting the accessibility and usability of the application.

**Expected Behavior**

Users should be able to navigate the menu and select commands using their associated accelerator keys. Each accelerator should be clearly indicated and should not unnecessarily conflict with another command in the same menu.

**Current Behavior**

According to the issue discussion, several commands across the application's menus are missing keyboard accelerators. My source-code investigation at commit `4bc77ed48` confirmed that Vibrational Modes, Create Surfaces, Molecular Orbitals, Plot Spectra, Plot Conformer Data, and the QTAIM submenu and its actions are missing mnemonic markers.

The main Analyze menu already uses `&Analyze`, and the Properties submenu uses `&Properties`. The Molecular action inside Properties also has an accelerator. The issue refers to the menu as "Analytic," but the source code uses "Analyze." I have confirmed the missing markers in the source, but I have not tested the behavior in a running application.

**Affected Components**

The issue primarily affects the Qt menu actions responsible for displaying commands and supporting keyboard navigation. The Analyze menu is assembled from plugins under `avogadro/qtplugins/`. The action labels are defined using `setText(tr(...))`, and the `menuPath()` functions determine where the actions appear.

The relevant files for my proposed contribution are:

- `avogadro/qtplugins/vibrations/vibrations.cpp`
- `avogadro/qtplugins/surfaces/surfaces.cpp`
- `avogadro/qtplugins/surfaces/orbitals.cpp`
- `avogadro/qtplugins/spectra/spectra.cpp`
- `avogadro/qtplugins/plotconformer/plotconformer.cpp`
- `avogadro/qtplugins/qtaim/qtaimextension.cpp`

I also inspected the molecularproperties, propertytables, and symmetry plugins to understand existing accelerators and possible conflicts. The main application menu bar is maintained in avogadroapp, a separate repository, so I am keeping my proposed changes within avogadrolibs.

**Toolkit**

- Tool: issue-scout, Claude Code, Git Bash, and manual review of the GitHub issue discussion.
- What it produced: A clearer understanding of the accessibility problem, the suggested accelerator letters, the exact source files, and the existing menu paths and mnemonics.
- Difficulties: The issue covers several menus, the action labels are spread across different plugins, and some proposed letters could conflict. The main application menu bar is also maintained in a separate repository.
- What changed: I narrowed my initial scope to the main Analyze menu and inspected its existing submenu structure before deciding how to approach the missing accelerators.

---

## Reproduction Process

**Environment Setup**

I forked Avogadro and cloned my fork locally. I used the following environment to investigate the issue:

- Operating system: Windows 11
- Repository: https://github.com/OpenChemistry/avogadrolibs.git
- Commit inspected: `4bc77ed48` (master at the time of inspection)
- Tools: Git, Git Bash, Visual Studio Code, PowerShell, GitHub CLI, and Claude Code
- Project: C++ and Qt

The working tree was clean when I checked it using `git status --short`. I found CMake 4.1.0 and Ninja in the local toolchain, but I could not verify a Qt installation. I did not install dependencies, build the application, or modify its source code. All reproduction results below are based on source-code inspection, not runtime testing.

**Steps to Reproduce**

Run the following commands in Git Bash.

1. Clone the repository:

   ```bash
   git clone https://github.com/OpenChemistry/avogadrolibs.git
   cd avogadrolibs
   ```

2. Check out the inspected commit and verify it:

   ```bash
   git checkout 4bc77ed48
   git rev-parse HEAD
   git status --short
   ```

   The commit hash should begin with `4bc77ed48`, and the status command should return no output in a clean checkout.

3. Find the action labels and inspect the output for missing `&` mnemonic markers:

   ```bash
   grep -rn 'setText(tr(' avogadro/qtplugins/{vibrations,surfaces,spectra,plotconformer,qtaim,molecularproperties,propertytables,symmetry}/*.cpp
   ```

4. Check the menu paths to confirm which actions belong to Analyze and its submenus:

   ```bash
   grep -rn -A3 'menuPath' avogadro/qtplugins/{vibrations,surfaces,spectra,plotconformer,qtaim,molecularproperties,propertytables,symmetry}/*.cpp | grep 'tr("'
   ```

   The relevant paths contain `tr("&Analyze")`. Compare the action labels and submenu names with the results below.

**Reproduction Evidence**

- **Commit showing reproduction:** None. I did not create a separate reproduction commit. The source inspected is available at [commit 4bc77ed48](https://github.com/OpenChemistry/avogadrolibs/commit/4bc77ed48).
- **Screenshots/logs:** No runtime screenshots were collected. The following source-code excerpts and inspection results provide evidence of the missing mnemonic markers.

**Labels without accelerators**

All paths below are relative to `avogadro/qtplugins/`.

| File | Line | Action label |
|---|---:|---|
| `vibrations/vibrations.cpp` | 32 | Vibrational Modes… |
| `surfaces/surfaces.cpp` | 118 | Create Surfaces… |
| `surfaces/orbitals.cpp` | 38 | Molecular Orbitals… |
| `spectra/spectra.cpp` | 29 | Plot Spectra… |
| `plotconformer/plotconformer.cpp` | 167 | Plot Conformer Data… |
| `qtaim/qtaimextension.cpp` | 41 | Molecular Graph… |
| `qtaim/qtaimextension.cpp` | 48 | Molecular Graph with Lone Pairs… |
| `qtaim/qtaimextension.cpp` | 55 | Atomic Charge… |
| `qtaim/qtaimextension.cpp` | 68 | QTAIM (submenu title) |

Examples of the current action labels:

```cpp
action->setText(tr("Vibrational Modes…"));
action->setText(tr("Create Surfaces…"));
m_action->setText(tr("Molecular Orbitals…"));
action->setText(tr("Plot Spectra…"));
m_displayDialogAction->setText(tr("Plot Conformer Data…"));
```

The menu paths confirm that these actions belong to Analyze or its submenus. The QTAIM submenu currently uses `tr("QTAIM")`, while the Properties submenu already uses `tr("&Properties")` (`molecularproperties/molecularproperties.cpp:60`). The Molecular action within Properties already uses `&Molecular…` (`molecularproperties/molecularproperties.cpp:38`).

**Potential accelerator conflicts**

These findings are based on reading the source labels, not on testing keyboard input in a running menu.

1. Analyze menu: P is already assigned to `&Properties` (`molecularproperties/molecularproperties.cpp:60`). Assigning P to Plot Conformer Data (`plotconformer/plotconformer.cpp:167`) would create a conflict.
2. Properties submenu: Atom Properties (`propertytables/propertytables.cpp:27`) and Angle Properties (`propertytables/propertytables.cpp:41`) would conflict if both were assigned A. Neither currently has that mnemonic marker.
3. QTAIM submenu: Molecular Graph (`qtaim/qtaimextension.cpp:41`) and Molecular Graph with Lone Pairs (`qtaim/qtaimextension.cpp:48`) would conflict if both were assigned M. Neither currently has that mnemonic marker.
4. The letters V, C, O, S, and Q considered in my reproduction report for Vibrational Modes, Create Surfaces, Molecular Orbitals, Plot Spectra, and QTAIM are distinct. They still need to be checked against the complete menu and confirmed before implementation.

- **My findings:** The source code confirms that the listed action labels are missing `&` mnemonic markers, supporting the issue description. I also found that the issue uses the name "Analytic," while the source uses "Analyze." I identified possible conflicts that need to be considered when choosing accelerator letters. I have not independently verified the behavior in a running application.

**Toolkit**

- Tool: repro-check, which I used to grade my claim comment and reproduction report.
- What it produced: The initial evaluation passed the grounded-claim and reproduces-actual-bug checks but rejected the report because runnable-recipe failed. After revising the report, all three checks passed and the verdict was `accept`.
- Difficulties: My initial report explained what I inspected but did not include enough executable commands for someone else to repeat the process. It also mentioned possible accelerator conflicts without showing the supporting evidence.
- What changed: I added the repository URL, commit checkout and verification commands, exact grep commands, and examples of potential conflicts with file paths. The commands were checked against the local checkout, and I clarified that the findings were source-only and runtime testing had not been performed.

---

## Solution Approach

**Analysis**

Qt allows keyboard accelerators to be defined by placing an ampersand before a character in a menu action's label. My investigation at commit `4bc77ed48` confirmed that the relevant `setText(tr(...))` labels and the QTAIM submenu's `menuPath()` string lack these markers.

The affected labels are defined across the vibrations, surfaces, spectra, plotconformer, and QTAIM plugins. The existing `&Properties` submenu already uses P, so any new mnemonic must account for that. Mnemonic letters need to be distinct within the same menu, and the submenu conflicts identified during reproduction also need to be considered if those submenus are changed later.

**Proposed Solution**

My proposed solution is to add the missing keyboard accelerators to a focused set of commands in the Analyze menu, following the suggestions provided in the issue discussion where appropriate.

I intend to keep the changes limited to keyboard navigation and accessibility. I do not plan to modify the functionality of the commands, redesign the menus, or address unrelated interface issues.

**Implementation Plan**

1. Review the existing accelerator letters and finalize a conflict-free mapping for the main Analyze menu.
2. Update the action labels in `avogadro/qtplugins/vibrations/vibrations.cpp`, `avogadro/qtplugins/surfaces/surfaces.cpp`, and `avogadro/qtplugins/surfaces/orbitals.cpp`.
3. Update the labels in `avogadro/qtplugins/spectra/spectra.cpp` and `avogadro/qtplugins/plotconformer/plotconformer.cpp`.
4. Update the QTAIM submenu title in `avogadro/qtplugins/qtaim/qtaimextension.cpp`. Keep the existing Properties accelerator and leave unrelated submenu actions unchanged in the initial contribution.
5. Repeat the source inspection and check the selected mnemonic letters for conflicts. Investigate adding a regression check based on `tests/qtplugins/pluginsmoketest.cpp`.
6. Build the modified application, verify keyboard navigation, and run the relevant project checks once the Qt build environment is available.
7. Review the changes to ensure that existing command functionality remains unaffected.

This is a preliminary implementation plan based on the source investigation. The final accelerator letters have not been decided, plan-check has not been run, and no source changes have been made.

**Toolkit**

- Tool: plan-check, which I used to evaluate my implementation plan and draft comment against the issue requirements and reproduction evidence.
- What it produced: The initial evaluation rejected my plan because it excluded the Properties and QTAIM subcommands and did not include a specific regression test. After revising the plan, all seven checks passed.
- Difficulties: My initial scope was too narrow compared to the maintainer's suggestions. I also found that source-code verification alone was not enough to establish whether the proposed fix would work.
- What changed: I expanded the plan to cover the missing accelerators in the Properties and QTAIM submenus, documented my proposed letter choices, and designed a regression test to check for missing and conflicting accelerators. I also identified a limitation in plan-check's procedure regarding reproduction evidence when no reproduction comment is posted upstream.

---

## Testing Strategy

I plan to verify the changes by comparing the source-code inspection results and keyboard navigation behavior before and after implementation. The baseline source inspection is complete, but I have not built or run the application.

My planned checks include:

- Re-running the grep commands from the Reproduction Process to confirm that the targeted labels have mnemonic markers after the fix.
- Confirming that the selected menu commands display their assigned keyboard accelerators in the running application.
- Verifying that the accelerators activate the correct commands.
- Checking for conflicts between accelerators within the same menu.
- Confirming that existing commands still work through normal mouse interaction.
- Investigating a regression check using `tests/qtplugins/pluginsmoketest.cpp` and running the relevant CTest checks once a build is available.

I will record the actual results and any testing limitations after implementation.

**Toolkit**

- Tool: plan-check and source-code inspection using grep.
- What it produced: A testing strategy covering missing accelerator markers, uniqueness within each parent menu, and keyboard navigation.
- Difficulties: My local Qt environment was not ready for building and running the application. My initial testing strategy also lacked a concrete before-and-after regression test.
- What changed: I designed a proposed regression test named `testAnalyzeMenuMnemonics` using the existing plugin smoke-test structure. The test has not been implemented or executed yet.

---

## Implementation Notes

I completed my issue scout setup and ran three search queries that returned 279 unique issues. After applying my ranking filters, 183 issues remained, and the top five passed my initial rubric.

I noticed that the results were concentrated in two repositories. I refined the search strategy to address this limitation and continued grading issues from the official CodePath Issue Selection site.

Several issues were rejected because contributors had already claimed them or because they required broader changes than their labels suggested. This helped me understand that checking an issue's assignee field alone is not enough to determine whether it is available.

After considering several repositories, I narrowed my selection to Avogadro and PowerGridModel. I reviewed their expected implementation scope and development requirements and ultimately chose Avogadro #1040.

I posted a comment on the issue expressing my interest in contributing to the keyboard accessibility improvements.

I consolidated my voice guides, installed the voice guard, and verified that the hook stopped a comment command without a body. I forked and cloned Avogadro and created `CLAUDE.local.md` to preserve the contribution guidelines, AI policy, build information, and relevant source files across sessions. The memory file is excluded from Git.

I inspected commit `4bc77ed48` and found missing mnemonic markers in several Analyze plugin actions. I also identified potential conflicts with existing accelerators and narrowed the proposed work to the main Analyze menu.

My first reproduction report was rejected because the inspection steps were not executable. I added exact commands, the repository URL, the inspected commit, and conflict evidence. The second repro-check evaluation accepted all three checks. No application source code was changed, and runtime testing remains pending.

I prepared my implementation plan and used plan-check to evaluate it. My first plan focused only on the main Analyze menu commands, but the evaluation pointed out that the maintainer's checklist also included the Properties and QTAIM subcommands.

I expanded the scope to include these submenus and selected accelerator letters based on the issue discussion and potential conflicts. I also designed a more specific regression testing strategy. After making these changes, all seven plan-check criteria passed.


**Toolkit**

- Tool: issue-scout, manual GitHub investigation, Claude Code, Git Bash, voice guard, and repro-check.
- What it produced: A record of accepted and rejected issues, a working voice guard, a repository memory file, source-code evidence, and an accepted reproduction report.
- Difficulties: Finding an available and manageable issue took longer than expected. My first reproduction report also lacked executable steps, and the Qt build environment remains unverified.
- What changed: I broadened my language preferences, narrowed the contribution scope, and revised the reproduction report to make the inspection repeatable.

---

## Pull Request

**PR Link:** Not opened yet.

**PR Description:** Pending implementation. The intended contribution is to improve keyboard accessibility by adding missing accelerators to selected Analyze menu commands.

**Maintainer Feedback:**

- November 29, 2026: Posted a comment expressing interest in working on the issue.
- Awaiting maintainer feedback.

**Status:** Pull request not opened yet.

**Toolkit**

- Tool: pr-precheck and PR-monitor, planned for use after implementation.
- What it produced: Pending.
- Difficulties: Pending.
- What changed: Pending.

---

## Learnings and Reflections

**Technical Skills Gained**

Through the issue selection process, I learned how to use GitHub CLI search queries, customize ranking filters, and evaluate open-source issues using a structured rubric. I also gained an initial understanding of how Qt menu accelerators work and how small interface changes can improve accessibility. I learned to trace action labels to their plugin files using grep, inspect menuPath() functions, and check possible mnemonic conflicts within the same menu. I also learned how to make a reproduction report repeatable by including the exact commit and commands.

**Challenges Overcome**

One of my biggest challenges was finding an issue that was both available and manageable. Many issues labeled as good first issues already had existing contributors or pull requests. Some issues also appeared simple from their titles but involved much larger implementation scopes.

Using my scout helped me identify these problems and eliminate unsuitable issues. However, I also learned that I needed to review the actual issue discussions and consider development requirements before making a final decision.

Another challenge was making my source investigation repeatable. My first repro-check verdict was reject even though the missing markers were confirmed. Adding the exact commands and conflict evidence resolved that problem. I also learned to distinguish source-level evidence from runtime reproduction.

**What I'd Do Differently Next Time**

 In addition to repository activity and claim status, I would consider the development environment, the availability of existing tests, and whether the proposed changes can be implemented independently.

I would also consider adding a way to flag issues with unresolved design decisions or unclear implementation boundaries. This could reduce the amount of manual screening needed and make the selection process more efficient.

Next time, I would record the exact commands and their output as I investigate, rather than reconstructing the reproduction steps afterward. I would also verify the build environment earlier.

---

## Resources Used

- [Avogadro Issue #1040: Menu Bar keyboard accelerators](https://github.com/OpenChemistry/avogadrolibs/issues/1040)
- [My claim comment](https://github.com/OpenChemistry/avogadrolibs/issues/1040#issuecomment-7261837364)
- [Avogadro Accessibility Roadmap](https://github.com/OpenChemistry/avogadrolibs/issues/3186)
- [AI301 Official Issue Selection Site](https://open-source-issue-tracker.onrender.com/)
- [GitHub CLI Issue Search Documentation](https://cli.github.com/manual/gh_search_issues)
- [CodePath Unit 5 Starter Materials](https://github.com/codepath/ai301-unit5-starter)
- [PowerGridModel Issue #122](https://github.com/PowerGridModel/power-grid-model-io/issues/122)
- [PowerGridModel PR #499](https://github.com/PowerGridModel/power-grid-model-io/pull/499)
- [Avogadro Build Documentation](https://avogadro.cc/develop/build.html)
- [CodePath Unit 6 Starter Materials](https://github.com/codepath/ai301-unit6-starter)
- [Avogadro source at the inspected commit](https://github.com/OpenChemistry/avogadrolibs/tree/4bc77ed48)
