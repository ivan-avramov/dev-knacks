Remove duplicate tests from this repository.

Background: changes here were built by a method in which two models each wrote tests for the same acceptance criteria: one from the specification before the code existed (the independent set), one while implementing (the implementer set). Both sets landed, so many tests exist twice. Find the repeats and delete them, losing no checked behaviour.

## What counts as a repeat

- A test, or one collected case of a parametrized test, is a repeat when every check it makes about the code under test is also made by tests that stay, on the same setup and on the same input or an equivalent one.
- A staying test counts only if it runs and passes on the baseline in every configuration where the repeat ran. A skipped or expected-to-fail test covers nothing.
- Inputs are equivalent only when you can say in one sentence why they exercise the same behaviour, from the input's structure, what the code does to it and the contracts of what the code calls. The absence of a stated distinction is not a reason. A sample value that appears in a test name or id does not by itself make a separate case.
- Usually one staying test covers a repeat. Several may cover it together when each makes its checks on the same setup and input. A check whose meaning depends on one execution (two fields agreeing, events in order, state before and after) needs a single covering test.
- It is not a repeat if it alone: asserts an exact message, error code, field, key set, ordering or count; reaches a different branch, boundary or failure path; enters through a different interface (command line against function, public against internal); runs under a different configuration, platform or fixture state; or pins a named past bug.
- When unsure, it is not a repeat.

## Which one goes

- Delete only a test whose checks are all covered by tests that stay. If A covers B and B does not cover A, B goes, whatever its origin.
- When each covers the other, origin decides: keep the independent test. Establish origin from git history, test directories and names, and any specification or run record the commits cite, and say what convention you found before deleting anything. Origin unknown or the same: keep the one in the repository's main test location; if still equal, the older.
- Delete only; never rewrite or merge tests. Removing an entry from a parameter list is allowed only when every collected case that entry produces is a repeat; otherwise keep the entry.

## Method

1. Work on a new branch from the current default branch, in a clean tree. Touch test files and test-only helpers, nothing else.
2. Split the tests into areas you can run separately, and take a baseline of each area with the command you will use to verify it later, using the repository's own commands: every collected case with its parameters and outcome; the run time; and whatever coverage of non-test code the repository can measure reproducibly, per line and per branch where available, kept as the set of covered lines and branches, not a total. Say which measurements are unavailable.
3. Give every area a first pass before going deep in any one. Shortlist cheaply before reading closely: for each operation and setup, look across all its tests, whatever they assert, using names, text or structural matches, and per-test coverage where the runner records it (a case whose covered lines are a subset of another's). These signals rank candidates; they exclude nothing. In a large group take the closest matches first.
4. Judge each shortlisted case against the definitions by reading the tests.
5. Leave alone: cases that fail, are skipped or are expected to fail on the baseline; cases the documentation or CI names individually; generated tests. A file or directory that CI or the documentation invokes is open to pruning, but the invocation must still work afterwards.
6. Delete the repeats, then helpers, fixtures and data files that nothing else uses.
7. After each batch, run every area it touches, including other users of any shared fixture or data, and compare each with its own baseline: remaining cases must keep their outcomes, and every line and branch that area covered must still be covered. Look into a difference before blaming a deletion; if a deletion caused it, restore that test and record it as kept. Where no coverage can be measured, the same definitions apply and the reading carries the proof: say so in the report.
8. Commit each batch. The commit message lists each deleted case with the test or tests that cover it, and one line of why, including why the inputs are equivalent where they differ. Do not push.
9. At the end, collect every area again and account for each baseline case: it is either still collected, matched by its parameters and not by its position, or listed as deleted in a commit message. Run the whole suite once if that is feasible. Run the test commands CI and the documentation name that can run locally, and list those you could not run, with the reason.

## Report

- The origin convention found.
- Counts: test cases and test lines before and after, per area; suite time before and after; covered lines and branches before and after.
- Near misses: a few representative ones, each with what the second test adds; the rest counted by reason.
- Cases you could not decide, left in place for me.
- Areas or groups you did not examine.
- Measurements that were unavailable, commands you could not run, and anything that stopped you.
