# Benchmark task reviews

I'm learning to judge and design tasks for AI coding agents. For each review, I take one task from a public benchmark and ask: is it clear, is it fair, and does its grader really check what the task asks for?

## Reviews

| Task | Benchmark | Verdict | Main finding |
|---|---|---|---|
| [bn-fit-modify](bn-fit-modify.md) | Terminal-Bench 2 | Fix it | The task says to set Y to 0, but a fake sample file with Y = 999 in every row passed all 9 tests |
| [scikit-learn-13142](scikit-learn-13142.md) | SWE-bench Verified | Keep, with a small fix | A solution that ignores the `n_init` setting completely still passed all 56 tests |

## How I review a task

1. **Purpose:** read only the instruction, then write down what a solution must and must never do.
2. **Prompt vs tests:** list what is checked but not stated, and stated but not checked.
3. **Solution and environment:** read the reference solution and the Dockerfile.
4. **Reference run:** confirm that the reference solution passes.
5. **Grader check:** submit a wrong solution and a cheating solution. Both should fail.
6. **Agent runs:** run an AI agent on the task five times.
7. **Read the runs:** label each one as solved, exploited the grader, agent's fault, or environment's fault.
8. **Write-up:** report the result with a confidence interval, and what I would change.

## How I used AI

I did these reviews with Claude Code, an AI coding assistant.

- **My part:** I wrote the first notes on the purpose, tests and solution, proposed most of the ideas for the wrong and cheating solutions, started the agent runs, labelled each run before seeing the assistant's labels, and decided the verdict.
- **Claude Code's part:** it explained code, ran the reference solution, wrote and ran the wrong and cheating solutions, and checked my facts. It also pointed out issues I had missed, including that the values of Y are never checked in bn-fit-modify, and suggested the solution that ignores `n_init` in scikit-learn-13142, building on my point that a fix must not break that setting.
- **The writing:** I drafted the write-up, Claude Code revised it, and I approved the final version. Claude Code drafted this README.

The agent being tested was also Claude Code, running Claude Sonnet 5.5.

I left out my working notes, the agent transcripts and the fake solutions because they contain the task's answer. I'm happy to walk through them on request.
