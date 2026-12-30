<picture>
  <source media="(max-width: 720px)" srcset="./backend-mobile.svg">
  <img src="./backend.svg" width="100%" alt="Abhishek Jaiswal — Backend Engineer working with Python, AI systems, and Node.js">
</picture>

I build Python and Node.js services for AI applications. One of the trickiest parts of that work is deciding when it’s safe to retry.

## Can you break my API?

In this simulation, a client submits one prompt. A Python worker picks up the job and calls an AI model. **Your goal is to trigger two model calls while keeping just one job in the database.**

<picture>
  <source media="(max-width: 720px)" srcset="./request-mobile.svg">
  <img src="./request.svg" width="100%" alt="One request with key orbit-42 goes through a Node.js API, a PostgreSQL jobs table and a Python worker. The worker makes one model call.">
</picture>

**Pick a failure to reveal what happens.**

<details>
<summary><kbd>A</kbd> &nbsp; <strong>Send two identical requests at once</strong></summary>

**One job, one model call.** Both requests use the same account and key. Only one insert wins. If the insert skips a row, the API reads back the existing job ID.

```sql
INSERT INTO jobs (
  account_id, request_key, prompt
) VALUES ($1, $2, $3)
ON CONFLICT (
  account_id, request_key
) DO NOTHING;
```

A unique constraint on the account and key lets PostgreSQL settle the race. A separate check could let both requests see an empty table before either inserts a row.

</details>

<details>
<summary><kbd>B</kbd> &nbsp; <strong>Change the prompt and reuse the same key</strong></summary>

**One job, one model call.** The API compares the new prompt with the one stored for `orbit-42`. They differ, so the retry gets an error and the original job keeps running.

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{"error": "request_key_reused"}
```

</details>

<details>
<summary><kbd>C</kbd> &nbsp; <strong>Stop the worker just after the model replies</strong></summary>

**You found the gap. One job can trigger two calls.**

1. The model finishes, but the worker stops before saving the answer.
2. When the first worker’s lease expires, another worker claims the job.
3. With no answer on record, it calls the model again.

<details>
<summary><strong>Bonus round · How would I prevent the second call?</strong></summary>

I’d pass the same job ID as an idempotency key to a provider that supports it and keep retries within its deduplication window.

If the provider can’t deduplicate calls, I’d check the original operation’s status before retrying. When that’s impossible, I’d mark the outcome as unknown and pause automatic retries. That trades a possible delay for a lower risk of paying twice.

</details>
</details>

---

<p align="center"><strong>My toolkit</strong></p>
<p align="center"><code>Python</code> &nbsp; <code>FastAPI</code> &nbsp; <code>Node.js</code> &nbsp; <code>TypeScript</code> &nbsp; <code>PostgreSQL</code> &nbsp; <code>LangGraph</code> &nbsp; <code>Qdrant</code></p>
