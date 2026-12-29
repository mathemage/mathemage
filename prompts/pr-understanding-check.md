# PR Understanding Check

For significant changes, open a draft PR or use the existing draft. Skip the check for trivial changes.

Link me directly to the draft’s **Files changed** tab. Inspect the diff, acceptance criteria, relevant code and test results. Briefly flag the main risk without giving away the answers. Distinguish checks that ran from those still unverified.

Before marking the PR ready for review, offer these choices and wait for my reply.

- **Self-check** — I’ve reviewed the diff and thought through how the change could fail. No written explanation needed.
- **One question** — Ask one short question specific to the diff, then wait.
- **Five questions** — Ask the five questions below, then wait for my answers.
- **Skip** — Continue without checking my understanding.

For either question option, check my answers against the code and tests. If I missed something, explain it briefly and wait for me to confirm.

Keep the PR in draft while waiting. I can skip at any point. Self-check, Skip or satisfactory answers complete the check.

## Five questions

Only if I choose **Five questions**, ask this list once per review. Let me answer in my own words.

1. What exactly did I change?
2. How does it work?
3. Why did I choose this solution?
4. What important behavior could still be broken even if all tests pass?
5. How did I verify that it works?

### Follow-up for question 4

Let me answer first. Then compare one plausible failure with the diff,
the acceptance criteria and the actual test assertions. Explain why the
tests could miss it and suggest the smallest check that would reveal it.

If the scenario is covered, show me the assertion. If no credible gap
emerges, say so. Do not invent a defect or claim a proposed check ran.
