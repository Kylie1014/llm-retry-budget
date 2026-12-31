# llm-retry-budget

**Every retry costs money. This queue knows when to stop.**

A missed greeting is fine. A lost memory isn't.
So each job gets its own budget and deadline, and the queue
decides whether another retry is worth it.

## Why I built this

While building an AI companion app, I found that chat was only part
of the LLM workload. Each conversation also triggered background jobs:
summaries, memory extraction, check-in messages.

They failed silently, and retrying all of them the same way wasted money.
A missed greeting is fine. A lost memory isn't.

So I built a queue where each job decides if a retry is worth paying for.

> 🚧 Work in progress. Benchmarks coming soon.
