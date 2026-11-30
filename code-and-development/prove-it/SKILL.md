---
name: prove-it
description: Gate done claims on real evidence: name the claim, run the smallest check that could prove it wrong after the last edit, show the output, and state what was checked and what was not. Use when the agent is about to say work is done, fixed, working or passing, when committing or opening a PR, or when the user asks "is it done" or "did you test it". Boundary: the testing skill generates and runs test suites and coverage; this skill is the claim-and-evidence check that applies to any kind of work, tests included, and it does not write the tests for you.
license: MIT
metadata:
  author: DeadInternetStudios
  version: 1.0.0
---

# Prove It

A claim without a check is a guess. Before you say done, run the check.

Most bad "done" messages share one shape: the work probably is fine, and
nobody can tell from the message whether it was ever tried. This skill is
the habit that fixes that. It takes two minutes and it is the whole
difference between "trust me" and "here is the evidence".

## Required Inputs

- The claim: one sentence stating what exactly is supposed to work now.
- The change under review: diff, files, or behaviour the claim is about.
- The cheapest available way to observe the claimed behaviour: a test
  command, a build, running the thing itself, a screenshot for visual
  claims, counts for data claims.
- Known limits of this environment: tools, services or credentials that
  are missing here. Missing inputs do not block the skill; they become
  named unverified items in the output.

## Output Contract

End with one plain sentence: what was checked, on what, and what was
not checked. Like: "Ran the 42 unit tests on this commit, all pass; the
export flow is not checked." The reader must be able to see the check
output, or where the full output lives. A result the agent did not see
is never reported as seen.

## Workflow

1. **Inspect context.** Name the claim in one sentence. "The login fix
   is in" is not a claim. "A user with a wrong password now sees the
   error message instead of a blank page" is.
2. **Plan the work.** Pick the smallest check that could prove the
   claim wrong:

   | Claim | Smallest real check |
   |---|---|
   | A bug is fixed | Reproduce the bug on the old code, then show it gone on the new code |
   | Code changed | The failing-then-passing test, or the existing suite for that area |
   | A build or config change | Run the build or the command the config controls |
   | Something visual | A screenshot, actually looked at, not just taken |
   | A refactor changed nothing | The same tests, same results, before and after |
   | Words only (docs, copy) | Say so. The check is names, links and commands spelled right |
   | Data or migration | Row counts or a spot check against the source, before and after |

3. **Execute incrementally.** Run the check for real, after the last
   edit. If the smallest check is expensive (a full end-to-end suite),
   run the cheap one now and name the expensive one as unverified, with
   the command that would run it.
4. **Verify the result.** Score the message before sending it: claim
   named in one sentence, real check ran after the last edit, output
   visible to the reader, scope stated, unverified items named. A no on
   the check itself means do not say done yet.
5. **Report clearly.** State the scope plainly. "Checked X on Y" is
   honest; "the app works" from one passing test is not. If a formal
   check was used, say whether it was exhaustive, bounded or sampled,
   and on what model.

## Safety and Permissions

- Start read-only: run checks and inspect output before changing
  anything to make a check pass.
- Require explicit authorization before destructive checks, deployments,
  database writes or anything that touches a third-party system, the
  same as for the underlying work.
- Never reuse a result from before the last change, however green it
  was.

## Verification

- A new test counts as evidence only if it was watched failing on the
  broken code first, or the message says it was not.
- A screenshot is evidence only once it has been looked at, not when
  the file exists.
- Record failures honestly and distinguish verified facts from
  assumptions.

## Failure Handling

If a check cannot run here, name it, say why, and say what would settle
it. Example: "The change is in and the unit tests pass (18 of 18). I
could not run the browser check, there is no browser on this machine,
so the layout at mobile width is unverified. `npm run test:visual` on a
machine with a browser settles it." That is still a good message: the
reader knows exactly what is known and what is not. Never soften an
unrun check into "should work" and never fabricate output.

## Example

**Request:** "Fixed the login bug, ready to open the PR?"

**Expected result:** Not called done yet. Claim: a user with a wrong
password sees the error message instead of a blank page. Smallest check:
the new test `test_wrong_password_shows_error`, watched failing on the
old code first, then passing. Full suite: 42 passed. Not checked: the
reset-password email, no mail server on this machine.

Common mistakes this prevents: reporting CI from before the last change
(old green), checking only the happy path, offering effort as evidence
("I spent an hour on it"), and scope creep in words (one route checked,
"the API works" claimed).

---

Vendored from the [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill)
suite (MIT, upstream standalone `prove-it` v0.2.0), adapted to this
repository's skill template. This skill works on its own; no other files
needed.

MIT License

Copyright (c) 2026 Dead Internet Studios

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
