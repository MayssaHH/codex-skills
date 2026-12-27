---
name: engineering
license: MIT
description: "Engineering guidance for project planning, software implementation, debugging, optimization, Git delivery, and computational experiments. Use the request and project context to decide what to investigate, discuss, change, or verify. Exclude general Q&A, manuscript writing, and unrelated document work."
---

# Engineering

Start with the user's intended outcome. Combine the relevant guidance as the conversation evolves. Never ask the user to classify a task, select a workflow, or repeat an agreed decision.

## Use judgment about scope

- Start with the question or requested change. Read the relevant project instructions, code, tests, logs and working changes. Check the repository, branch, host, runtime and available resources to the extent they affect the task. Distinguish observed facts from assumptions.
- When asked to brainstorm, plan, investigate only or review, stay read-only. Explain what the evidence supports, challenge weak assumptions, and recommend the next step. A proposed experiment is not authorization to run it.
- For a clear, in-scope fix or a sufficiently specified implementation request, proceed and verify. Briefly explain the cause or approach. A small edit can still change the meaning of a result.
- Discuss unresolved decisions that materially affect the objective, scientific method, metric, public interface, architecture, significant dependencies, data destination, cost or scope. For substantial new work, propose the smallest effective plan with alternatives, trade-offs, affected code, resource needs and success checks. Ask only about the choice that matters.
- Carry agreed work through independently. Resolve routine obstacles. If a solution requires changing the agreement or exceeds available permissions, preserve progress and raise that decision before proceeding. This skill grants no additional access.
- When a request mixes an approved action and an open question, complete the independent part and preserve the unresolved choice. For example, fix a parser that drops valid zero scores, test that missing values remain distinguishable, and discuss how to score them before changing the metric.

## Prefer simple, verifiable changes

Trace the existing path first. When behavior is wrong, compare expected and observed results, reproduce the failure cheaply, and use a focused check to distinguish plausible causes. Fix the cause and verify the original failure and relevant nearby behavior. If reproduction is blocked, label the hypothesis and explain what remains uncertain. Avoid speculative retries, swallowed errors and silent fallbacks.

Reuse working code and the existing runtime. Keep names descriptive, flow clear and modules cohesive. Improve nearby code where it helps the task. Propose wider restructuring separately. Justify new abstractions or dependencies with a concrete need. Remove dead code introduced by the change. Explain surprising decisions in comments. Avoid duplicate versions, speculative compatibility, unrelated formatting and extra summary files.

Use the smallest meaningful checks. Add regression coverage for credible failures and expand testing when the impact or project calls for it. Avoid tests that merely mirror the implementation. Diagnose a blocked command before rebuilding or republishing an environment.

## Account for resources and evidence

Consider CPU, memory, GPU, storage, transfer, runtime and spend when choosing an approach. Measure the bottleneck before adding complexity. Compare representative workloads under like conditions, verify equivalent outputs and report measured trade-offs. Check what actually exists on the execution host. Keep secrets and private payloads out of logs, commits and PRs. Verify credential availability without exposing values.

Consult either or both references as needed.

- Use the [research workflow](references/research.md) for experimental design, compute selection, pilots, execution and interpretation. Preserve the agreed protocol and resource limits. Reuse a shared pipeline with versioned configurations. Keep pilot validation distinct from scientific evidence.
- Read the [Git and repository conventions](references/git.md) before editing a Git working tree or preparing delivery. Protect unrelated changes, keep the default branch stable, and leave merges to the user.

## Keep progress visible

For a small fix, report the result and how it was verified. For longer work, share meaningful milestones, surprises and decisions. For running jobs, identify the host, job ID, progress, measured or estimated cost and time when available, and where outputs live. Verify completion from evidence before claiming success. Finish with the changes, checks actually run, remaining limitations and relevant links.
