# Design principles

These are the default rules for this project. Follow them unless the user approves an exception.

## How to use this document

- Each principle has a stable ID. Use the ID when you refer to a principle (for example, "this conflicts with P9").
- If a change conflicts with a principle, stop. Name the principle and the conflict, and ask the user. Continue only after the user approves. Record the approved exception in [Exceptions](#exceptions).
- To add, change or retire a principle, get the user's approval first.
- Do not delete a retired principle. Set its status to **Retired** and give the reason. Do not use its ID again.
- The requirements and the Stakeholder decisions are in [`docs/requirements/`](requirements/). If a principle and a requirement do not agree, the requirement is correct. Tell the user about the difference.

## Scope

### P1. The prototype has the four required features and a working chat

The prototype implements these features:

- Safety and PII protection.
- Confirmation of destructive operations.
- Resilience.
- Observability.

The prototype also has a CLI agent. The agent generates SQL for BigQuery at run time, keeps the conversation context and builds reports with action items. The design documents describe the other requirements. The prototype does not implement them.

### P2. Bonus features are cheap and come last

Do a bonus feature only when it is cheap and only after the required features are done. Possible bonus features: persona from YAML, a small Golden Bucket, an Executive profile in YAML, an eval script, a hosted mode on GCP (Cloud Run, Firestore and IAP, see P21). The design and the documentation are more important than bonus features.

### P3. Mock what is missing, and say so

We create our own report library and manager-to-brand mapping. The Golden Bucket is a bonus (P2), and the prototype does not have it. The Stakeholder decisions about access, PII and tools are in [Stakeholder decisions](requirements/decisions.md). Write all other assumptions in [HLD §3](design/hld.md#3-assumptions-and-starting-values).

## Architecture

### P4. Two levels of architecture

- A logical architecture that does not name vendors.
- A physical architecture on GCP with specific services.

### P5. Managed services for commodity parts, our code for the core

Use managed services for infrastructure: compute, storage, secrets and monitoring. Write our own code for guardrails, SQL validation, the confirmation flow and context assembly.

### P6. Ports and adapters

The core uses shared interfaces: `LLMClient`, `Warehouse`, `ReportStore`, `KnowledgeStore`, `Tracer`, `SessionStore` (conversation state and pending confirmations) and `ConfigStore` (the access mapping; in the design, also the Persona and the Executive profiles). The prototype uses local adapters. Production uses GCP adapters. Thus the system is easy to extend, and it runs on any machine.

The agent framework is also an adapter. The framework runs the agent loop: LLM calls, tool calls and memory. Our own functions make all safety decisions: SQL validation, the brand scope, masking and the check of the confirmation reply. These functions do not import framework types.

### P7. Gemini is the default LLM

Other LLM providers are only optional adapters.

### P20. The CLI is a thin client

The core gives a turn API: one call takes a user message and returns the answer. The CLI only sends messages and shows answers. Other channels, such as a web chat or a chat bot, can use the same API. The prototype has only the CLI.

### P21. The turn service is stateless in production

In production, the service keeps no state in memory between turns. Each turn loads the session state from a store and then saves it: the conversation, the pending confirmations and the user preferences. Thus any instance can process the next turn, and a restart does not lose a confirmation.

```mermaid
sequenceDiagram
    participant U as User
    participant I1 as Instance 1
    participant I2 as Instance 2
    participant S as Session store
    U->>I1: Request to delete reports
    I1->>S: Save the pending confirmation
    I1->>U: Preview and expected reply
    U->>I2: Expected reply
    I2->>S: Load the session and the pending confirmation
    I2->>U: Result
```

The prototype is one CLI process, so it keeps the state in memory. The README lists this simplification. But each turn of the prototype also loads its state and saves it, through the store interfaces (P6). Thus the hosted mode on GCP (a bonus, P2) needs only new adapters, and no change to the core.

## User experience

### P22. Answers are transparent

The user can see how the agent made each answer: the SQL, the brand scope that the agent applied, the assumptions and the `trace_id`.

## Security

### P8. Security is in the code and in the data layer, not in the prompt

Use more than one layer of protection:

```mermaid
flowchart LR
    Q[User question] --> IC[Input classifier]
    IC --> SV[SQL validation]
    SV --> AF[Access filter]
    AF --> M[Masking]
    M --> OC[Output check]
    OC --> A[Answer]
```

SQL validation permits only `SELECT` and only the allowed tables and columns. It makes sure that each query has a `LIMIT` and does not scan more bytes than the limit.

### P9. The LLM never sees raw PII

- Do not select or show names, email addresses, street addresses, postal codes or exact coordinates.
- You can show a single customer by `user_id` or by a stable pseudonymous ID.
- A row-by-row list of customers with a filter on attributes such as age is a risk ("show all customers aged 25 from Boston"). These filters act as quasi-identifiers. Block such a list, or give an aggregate.
- The validator must identify the two cases:
  - Row-by-row output of customers with demographic filters: not permitted.
  - Aggregates on the same attributes: permitted.

### P10. Access is by brand only, and the mapping is in the configuration

- Each manager owns one or more brands and sees only these brands. The CEO sees all data. Categories do not control access.
- The manager-to-brand mapping is in a configuration file or in a separate access table. The dataset does not contain this mapping.
- Customer and order data are visible only through purchases of products in the scope. Metrics such as spend and churn use only the brands of the manager.
- Implementation:

```mermaid
flowchart LR
    OI[order_items] --> S["Scoped base CTE<br/>order_items ⨝ products<br/>filtered by brands"]
    P[products] --> S
    S --> O[Join with orders]
    S --> U[Join with users]
```

- The agent does not query the raw tables directly. The agent can get `orders` and `users` only through a join with the scoped CTE.
- In an order with items from different brands, only the items in the scope count.
- In production, use BigQuery row-level security or authorized views.

### P11. The LLM only plans destructive actions, and the code does them

```mermaid
sequenceDiagram
    participant LLM
    participant Code
    participant User
    participant Store
    LLM->>Code: Plan of the action
    Code->>User: Preview and expected reply
    User->>Code: Expected reply
    Code->>Code: Check the Executive, the session and the hash of the report IDs
    Code->>Store: Soft delete
    Code->>Store: Write the audit log entry
```

## Knowledge

### P12. Three knowledge sources with different roles

| Source | Role |
| --- | --- |
| Schema description | What the data contains. |
| Metric catalog (in YAML; the industry name is "semantic layer") | Deterministic metric definitions, relations and synonyms. |
| Golden Bucket | Examples of how analysts interpreted questions, and the report style. |

### P13. Review adds entries to the Golden Bucket

```mermaid
flowchart LR
    D[Successful dialog] --> C[Candidate trio]
    C --> R{Analyst review}
    R -->|Approved| T[Tag with Metric catalog metrics]
    T --> GB[Golden Bucket]
    R -->|Rejected| X[Discard]
```

A trio is Question → SQL query → Analyst report. The metric tags make Trio retrieval accurate.

## Reliability and cost

### P14. Self-correction always has limits

- First, do a dry run. It is free.
- Then do not more than 2–3 correction attempts.
- If the result is empty, find the cause (for example, check the real values of the filter columns). Do not only try again.
- Set budgets for tokens and for bytes scanned.

### P15. External calls have retries and a fallback, and the interface does not stop

- Use backoff for 429 and 5xx responses.
- Use timeouts.
- Use a fallback model.
- An error handler wraps each turn of the conversation.

### P16. Observability from the first day

- A trace for each turn.
- Spans for LLM calls, tools and guardrails.
- Structured logs.
- Metrics that we define before we start.
- You can examine a dialog by its `trace_id`.

## Flexibility

### P17. Configuration, not code

The persona, the instructions and the access rights are in external files. The system reads them again at run time. A change does not need a new deployment.

## Quality

### P23. Tests prove the required features

Each of the four required features (P1) has automated tests. Examples:

- Safety: a red-team set of questions that try to get PII, data of other brands or answers that are not analysis.
- Confirmation: a delete without the exact expected reply does nothing, and a user cannot delete the reports of a different user.

## Documentation and delivery

### P18. The rationale has different depths

- Production decisions: alternatives and trade-offs in a "Key decisions" table.
- Prototype: one line for each component, and an honest list of simplifications.
- Components outside GCP: why we do not use the native GCP equivalent, and where the component runs (inside the perimeter).
- Framework: why we selected it and how much experience we have with it. Be honest.

### P19. The project runs on a different machine

- uv is the only dependency manager, because the customer prefers it. Use `pyproject.toml` and `uv.lock`. Install with `uv sync`.
- There is no `requirements.txt` for `pip`. The problem statement mentions `pip`, but on 2026-11-16 the Stakeholder confirmed that uv is sufficient.
- Supply `.env.example`, step-by-step instructions and an example run.
- Do not hardcode dates. The data is synthetic and it changes.

### P24. The documentation has one source

- `docs/` holds all documentation. The detailed docs are for engineers and agents. They are read on github.com.
- `docs/site/` holds the simple docs for quick readers and Executives. A GitHub Action publishes only `docs/site/` to GitHub Pages.
- The `sync-simple-docs` skill writes `docs/site/`. Home, How it works and Key decisions are derived. They own no numbers, values or rules, and they agree with the HLD and the ADRs. Get started, the Executive guide and the Demo tour own the install steps, the CLI commands and the demo scenarios.
- Each page must read correctly on github.com.
- Do not copy content between the README, the detailed docs and the simple docs. Use links.

### P25. Each requirement is traceable

A coverage table maps each requirement of the problem statement to a design section, the code, a test and a demo scenario. For a requirement that is only in the design, the table says that there is no code.

## Exceptions

Record each approved deviation from a principle here.

| Date | Principle | What changed | Why | Approved in |
| --- | --- | --- | --- | --- |
| 2026-11-16 | P17 | The prototype keeps the Persona (the tone) and the instructions in code (`src/dca/core/context.py`). Only the access mapping (`executives.json`) is an external file. The system reads it again on each call. | `persona.yaml` is a bonus (P2, AC-R8.3) that is not done. | Chat with the user, 2026-11-16 |
