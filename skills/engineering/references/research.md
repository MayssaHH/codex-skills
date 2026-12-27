# Research workflow

## Agree on the question

State the question, why this experiment would help, and what outcome would change the interpretation. Inspect existing evidence before proposing new computation. Identify the comparison, controls, data version and splits, model settings, metric, treatment of missing results, and important confounders as relevant. Recommend a method and explain meaningful alternatives. Resolve scientific ambiguities with the user before changing the protocol or starting new experiments. Honor prior decisions without asking twice.

## Choose compute deliberately

- Check the approved target and actual constraints. Compare local machines, AWS, RunPod, hosted APIs or other available resources on suitability and total cost. Never assume a particular provider, GPU, account, permission or budget. Use existing resources where they fit.
- Estimate runtime and spend from workload size, throughput, memory, tokens, rate limits, storage and transfer as relevant. State uncertainties. Establish what can be run, where the data may go, and stop limits before paid work. Use timeouts, request limits and bounded retries where useful. A spending estimate is not a hard cap.
- Match optimizations to evidence. Consider batching, streaming, bounded concurrency, avoiding redundant transfers, and caching deterministic work with correct keys. Verify any change in precision or execution order for scientific impact. Never silently substitute a model, dataset, scoring rule or cheaper provider.

## Run and verify

1. Reuse a shared pipeline. Give configurations clear identifiers such as `E001_baseline`. Give repeated executions distinct run IDs. Prefer configurations over duplicate scripts or branches. Isolate fundamentally different implementations when appropriate.
2. For expensive or uncertain runs, pilot a small representative sample within authorization. Check IDs, outputs, failures, scoring, throughput, memory, projected cost and resume behavior as relevant. Use the pilot to validate feasibility. Keep exploratory findings separate from conclusions.
3. Proceed to the full run automatically if it is included in the agreement, checks pass and projected usage fits limits. Otherwise explain the decision needed. On failure, inspect logs and existing checkpoints before retrying. Preserve prior results and avoid duplicate charges.
4. Record the exact source revision and any local differences, config, inputs, models, seeds where applicable, runtime, hardware, timestamps, status, costs when available, and artifact locations. Reuse the project's tracker or a small run record. Preserve reproducibility without logging secrets or private payloads.
5. Report the real job ID and status where available. Verify completion from logs and artifacts, check coverage, duplicates and failures, and explain limitations and alternative interpretations. Release resources created for the run when authorized, verify shutdown, and flag anything still billable. Leave shared infrastructure intact.
