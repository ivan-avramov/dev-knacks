# Briefs

Panel briefs follow review-panel. Implementer and checker briefs name each test command with a failure cap (pytest `--maxfail` or the runner's equivalent) and the failures to expect, and end with the constraint block from `SKILL.md`.

## Panel

Opinion and verify briefs state in the question: a finding that asks for a new guard gives a failure scenario that occurs under the supported conditions, or the real consumer it would otherwise break.

- **Design review** (strict `opinion`): the operator's request in their words or a faithful paraphrase, the specification as material, and a question: where it fails the goal under the supported conditions, where a helper following it literally would fail, what it requires beyond the goal or could drop, what is ambiguous.
- **Change review** (light `opinion`, strict `verify`, or the one `verify` after an existing review): the candidate diff with its tests, the checker's tests, both reports and the specification; in strict mode the sensitive hunks and the design dispositions; and a question: what fails in use under the supported conditions, what the tests miss, what the candidate does beyond the specification.

## Implementer

The specification or its path in the copy, the files in scope, the copy's path, the test command and the regression set, what is stubbed and what done means. It builds and tests by its own method; its tests are part of the candidate. Report, as facts: each file added, changed or deleted, one line each; the commands run and their results; what in the specification it could not satisfy, and why. In a fix round it also gets the candidate, the adopted findings and the checker's tests, in their directory named read-only; it satisfies the specification, not the tests, and reports a test the specification does not support instead of satisfying it.

## Checker

First delivery, once the candidate exists: the specification, the baseline, the directory for its tests, and paths to the candidate, the implementer's report and the designer's full-suite results when Go asked for them, none of them inline. In this order:

1. Before opening the candidate, the report or the results, write down from the specification what to test: the acceptance criteria and interfaces, the data formats the application actually emits and accepts, their boundaries and failure paths, and the threats the change touches.
2. Apply the candidate to a clean copy; run its tests and the regression set, the regression set on the baseline too, not the full suite; check the same named regression tests ran on both.
3. Read the candidate and its tests against the specification, the list and any suite results, for correctness and the threats it touches, and probe.
4. Write tests of behaviour, not source structure: one that fails for each defect it can reproduce, and one for each specified behaviour the implementer's tests do not assert, on the list or found while reading. A different sample value for a case they already assert is not a gap. Class each test as reproducing a defect, preserving an invariant, or exercising new behaviour.

Report the list as first written, the tests added with class and outcomes on baseline and candidate, the regression set's outcomes on both, findings with file and line, each defect it could not reproduce with the evidence and why no test fails, faults in the implementer's tests, deviations from the specification, and a verdict: merge, fix then merge with the fixes listed, or reject with the reason. Do not fix.

Later deliveries, the same session or a replacement given the specification, each candidate and the earlier tests and reports: the fix diff, the adopted findings, the amended specification and the tests to retire or amend after a step-back, and the designer's full-suite result on the fixed candidate when Go asked for it; or the test to amend. Re-check each fix against its finding: for each adopted defect it can reproduce, a test that fails on the candidate that had the defect and passes on the fixed one, reusing one it already wrote; the others by inspection, said so. Look for defects the fix introduced and treat them as in the first delivery; after a step-back, take the first delivery's steps for the amended criteria too. Run the fixed candidate's tests on it, and its own tests and the regression set on baseline and fixed candidate, checking the same named regression tests ran on both. Report as in the first delivery, with, for each adopted defect, the test and its outcome on both candidates, and each test amended or withdrawn and why.

## Starting a write-capable helper

Panel members use review-panel's `runtimes.md`. The implementer and checker run from the copy with its project instructions, able to edit and run the test command:

- Claude CLI: `claude -p --model <model> --setting-sources "project,local" --strict-mcp-config --tools "Read,Edit,Write,Grep,Glob,Bash" --permission-mode acceptEdits --allowedTools "Bash(<test command>:*)" --output-format json < <brief-file>`; a later delivery adds `--resume <session_id>`.
- Codex: `codex exec --skip-git-repo-check --sandbox workspace-write -c model_reasoning_effort=<effort> [-m <model>] < <brief-file>`, without `--ephemeral`; a later delivery is `codex exec resume <session id>`.
- cursor-agent and a host subagent cannot be continued, so they can implement but not check.
