# llm-retry-budget

**Every retry costs money. This queue knows when to stop.**

A missed greeting is fine. A lost memory isn't. So each job gets its own retry budget and deadline, and the queue decides whether another retry is worth paying for.

| | Before (naive retries) | After (budget-aware queue) |
|---|---|---|
| High-value job success rate | `__%` | `__%` |
| P95 latency (high-priority) | `__s` | `__s` |
| Cost per 1K completed jobs | `$__` | `$__` |
> 🚧 Work in progress. Benchmarks coming soon.

## Why I built this

While building an AI companion app, I found that chat was only part of the LLM workload. Each conversation also triggered background jobs: summaries, memory extraction, and check-in messages.

They failed silently, and retrying all of them the same way wasted money and starved important work. A missed greeting is fine. A lost memory isn't.

So I built a reliability layer where each job carries a **budget and a deadline**, and the queue enforces whether another retry is worth it.

## What it protects against

- **Wasted spend on low-value retries**: Jobs are tiered by value (`greeting` vs. `memory`). Low-value jobs drop or stop early once their retry budget or deadline is exhausted.
- **Noisy neighbors & quota exhaustion**: Per-job-type / caller rate limits and concurrency caps so bulk background jobs don't starve critical extractions.
- **Duplicate charges on timeouts**: Request-level idempotency and an explicit `UNKNOWN_TIMEOUT` state before retrying when an upstream call times out.
- **Retry storms**: Bounded backoff with jitter, circuit breaking on 429/503 spikes, and DLQ isolation for failed high-value jobs.

## Architecture

```text
Caller -> Gateway (idempotency + assign budget/deadline) -> SQS -> Worker (quota / circuit / budget check) -> Mock/Real LLM
                                                                -> DLQ (replayable for critical jobs)
                                                         DynamoDB (state machine + cost ledger)

