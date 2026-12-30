<picture>
  <source media="(max-width: 720px)" srcset="./backend-mobile.svg">
  <img src="./backend.svg" width="100%" alt="Abhishek Jaiswal — Backend Engineer working with Python, AI systems, and Node.js">
</picture>

## [CRAG](https://github.com/Abhishekj9621/CRAG) · When document search misses

I built a LangGraph workflow that grades each passage from Qdrant before it reaches Gemini. If none of the passages answer the question, the workflow rewrites the query and searches the web.

<a href="https://github.com/Abhishekj9621/CRAG/blob/main/graph.py">
  <picture>
    <source media="(max-width: 720px)" srcset="./crag-mobile.svg">
    <img src="./crag.svg" width="100%" alt="CRAG retrieves and grades passages. Relevant passages go straight to generation. Otherwise it rewrites the query and searches the web first.">
  </picture>
</a>

<details>
<summary><strong>Trace a question through both paths</strong></summary>

Imagine asking **“What does the TTL of a DNS record control?”**

- **Relevant results.** A guide explains DNS caching. CRAG keeps that passage and skips web search.
- **No relevant results.** The only passages discuss IP packet lifetimes. CRAG drops them, rewrites the query, and searches the web.

The caller can inspect `web_search_triggered`, `retrieval_source`, and `num_documents_used` in the result from `run_crag()`.

[Read the routing logic in graph.py →](https://github.com/Abhishekj9621/CRAG/blob/main/graph.py)

</details>

## Backend engineering

### [Nestflow](https://github.com/Abhishekj9621/airbnb-management-system) · Calendar sync

`Node.js` `TypeScript` `Prisma` `SQLite`

**Should a timeout cancel a booking?** A missing event can mean a cancellation or a failed sync. I track which feeds loaded successfully before checking their bookings against the combined set of event IDs.

<details>
<summary><strong>Walk through a partial sync</strong></summary>

Imagine a property with two rooms. The first calendar loads and the second times out.

- A booking tied to the first feed is eligible for cancellation if its ID is missing from all successfully loaded feeds.
- A booking tied to the second feed stays in place. Its calendar never loaded, so there’s no evidence the guest cancelled.

[Read syncPropertyFeeds in ical.ts →](https://github.com/Abhishekj9621/airbnb-management-system/blob/main/src/lib/ical.ts)

</details>

### [FlowForge](https://github.com/Abhishekj9621/flowforge-backend) · Authentication API

`Python` `FastAPI` `PostgreSQL` `JWT`

**What should a failed login reveal?** An unknown email and a wrong password both return the same error. The response tells the caller that login failed without revealing whether the account exists.

<details>
<summary><strong>Inspect the login response</strong></summary>

For either failure, the service returns HTTP `401` with the same response body.

```json
{
  "detail": "Invalid credentials"
}
```

After a successful password check, the service uses the user ID as the token’s `sub` claim.

[Read AuthService.login in Python →](https://github.com/Abhishekj9621/flowforge-backend/blob/main/app/services/auth_service.py)

</details>

---

<p align="center"><a href="https://github.com/Abhishekj9621?tab=repositories"><strong>Explore all repositories →</strong></a></p>
