# PR Understanding Check

Before submitting a significant pull request, help me verify that I understand the changes I have made through AI-assisted development.

Inspect the current diff, relevant code and available test results. Then ask me these five questions without revealing the answers first:

1. What exactly did I change?
2. How does it work?
3. Why did I choose this solution?
4. Under what circumstances can it fail?
5. How did I verify that it works?

Let me answer in my own words without looking at the code. Then compare my answers against the actual implementation.

- Identify factual errors, gaps in understanding and unsupported assumptions.
- Distinguish tests that actually ran from tests merely proposed.
- If I misunderstand something, explain it using the relevant code and verify my understanding with a follow-up question.
- Finish with READY or NOT READY, strictly in terms of my understanding of the changes.

Be concise but rigorous. Focus on meaningful technical decisions and their consequences, not memorization of individual lines. Do not modify the code or submit the PR for me.

The goal is not to restrict AI-generated code, but to ensure that I can take engineering responsibility for its quality and behavior.
