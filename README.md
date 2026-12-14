# NovaTech AI Customer Support System

An AI-powered customer support automation for a demonstration electronics retailer, built with n8n, OpenAI, Supabase and Telegram.

**Portfolio project · Functional MVP · 6 workflows · 87 nodes · December 2026**

## Overview

The system handles routine customer questions, retrieves company policies using retrieval-augmented generation (RAG), checks orders against customer-specific database records, and escalates cases to a human operator when necessary. A separate operator bot supports ticket management and two-way communication. A centralized error workflow logs unexpected failures and alerts the operator.

The goal is to reduce repetitive support work while maintaining a human escalation path, conversation context and operational visibility. NovaTech is a fictional store; its policies, orders and test interactions are demonstration data. No measured business savings are claimed.

## Architecture

![NovaTech system architecture](docs/architecture.svg)

See [architecture and routing details](docs/architecture.md) for the customer flow, database relationships and failure handling.

## Key features

- **Message intake:** Telegram trigger, text validation, customer registration, persistent message storage and duplicate detection using a database uniqueness constraint.
- **AI classification:** structured output with eight intent categories (warranty, order status, delivery, payment, returns, product, complaint and other).
- **RAG knowledge base:** policy ingestion, 1536-dimensional OpenAI embeddings, pgvector similarity search and top-three document retrieval. The answer model returns `answer` and `needs_human`.
- **Human handoff:** complaints and insufficient knowledge create a support ticket; complaints receive high priority. One active ticket routes subsequent customer messages to the operator. Multiple active tickets trigger manual review.
- **Operator interface:** authorized private Telegram chat; view tickets, send replies, inspect conversation history and control ticket status.
- **Order integration:** search by customer ID and optional order number; list up to five orders or show details. A 15-minute conversation state supports short numeric follow-up messages.
- **Monitoring:** unexpected message-save errors are raised rather than silently ignored. The error workflow records execution details and sends an alert with database-log status.

## Workflow inventory

| Workflow | Nodes | Responsibility |
| --- | ---: | --- |
| [01 - Customer Message Intake](workflows/01-customer-message-intake.json) | 36 | Entry point, classification, routing, ticket creation and replies |
| [02 - Knowledge Base Ingestion](workflows/02-knowledge-base-ingestion.json) | 5 | Manual import of demo policies into the vector store |
| [03 - Knowledge Base Answer](workflows/03-knowledge-base-answer.json) | 8 | Retrieval and grounded answer generation |
| [04 - Operator Ticket Management](workflows/04-operator-ticket-management.json) | 28 | Access control, operator commands, replies and ticket history |
| [05 - Order Status Integration](workflows/05-order-status-integration.json) | 6 | Customer-scoped order lookup and formatting |
| [06 - Error Handling & Monitoring](workflows/06-error-handling-monitoring.json) | 4 | Centralized failure logging and notifications |

## Technology stack

| Technology | Role |
| --- | --- |
| n8n | Workflow orchestration, conditional routing and sub-workflows |
| OpenAI API | Intent classification, grounded answers and embeddings |
| Supabase / PostgreSQL | Persistent customer, message, ticket, order and error records |
| pgvector | Vector storage and similarity search |
| Telegram Bot API | Customer and operator interfaces |
| JavaScript / SQL | Custom business logic, constraints, queries, functions and triggers |

## Operator commands

| Command | Action |
| --- | --- |
| `/tickets` | List active tickets |
| `/ticket 4` | View details of ticket 4 |
| `/reply 4 <message>` | Send a reply to the customer |
| `/history 4` | View the latest 10 conversation entries |
| `/resolve 4` | Mark an open or in-progress ticket as resolved |
| `/close 4` | Close a resolved ticket |

Ticket lifecycle: `open → in_progress → resolved → closed`. An open ticket can also be resolved directly. The workflow rejects invalid transitions, such as closing an unresolved ticket.

## Database and security

The [database schema](database/schema.sql) reconstructs seven tables, five identity sequences, constraints, indexes, two SQL functions, a trigger and a conversation-history view. `match_documents` supports RAG retrieval; `link_initial_ticket_message` links the original customer message to its ticket. Row-level security is enabled on all seven tables; the portfolio schema restricts client grants and permits trusted backend access. The n8n server credential must remain private because the Supabase service role bypasses RLS.

The order workflow applies customer ownership filters and checks returned rows again in JavaScript. The operator trigger and authorization node restrict staff access. Duplicate messages are detected using `(chat_id, message_id)` uniqueness. The LLM prompts treat customer messages and retrieved documents as untrusted input.

## Setup

These exports are sanitized, inactive templates. Use a separate test environment, not the original live database.

1. Create a Supabase project and execute `database/schema.sql` once in its SQL Editor as the project database administrator. Ensure pgvector is installed in the `extensions` schema.
2. Create two Telegram bots (customer and operator) and configure their separate n8n credentials. Create OpenAI and server-side Supabase credentials in n8n. Never commit API keys or bot tokens.
3. Import all six workflows. Follow [workflow setup](docs/workflow-setup.md) for credential mapping, operator ID placeholders, model selection, sub-workflow references and error-workflow settings.
4. Run workflow 02 once to ingest the demonstration knowledge base. Repeated imports can duplicate documents.
5. Register a test customer by sending a message to the customer bot after configuring and enabling the intake workflow. Add only synthetic orders for that customer, if testing order tracking. See the [sample order instructions](docs/architecture.md#demo-order-data).
6. Verify sub-workflows, access restrictions and operator commands; enable the necessary Telegram triggers and publish only after reviewing the configuration. Do not activate the original and imported Telegram workflows against the same bot simultaneously.

## Testing results

Manual tests performed against the original configured demo on December 14, 2026:

| Scenario | Observed result |
| --- | --- |
| Unauthorized operator account | Access blocked |
| Customer requests another customer's order | No matching order returned |
| Duplicate message replay | Duplicate branch stops processing |
| Non-text message (photo, voice, sticker) | Text-only notice |
| Order conversation state expiry | Numeric input returns to normal classification |
| End-to-end ticket lifecycle | Complaint, handoff, replies, history, status validation, resolution, closure and return to AI support |
| Unexpected database-write error | Isolated test copy raises a foreign-key error; centralized log saved and Telegram alert delivered |

The sanitized exports were statically checked but were not redeployed into a fresh n8n instance. The reconstructed schema has not been execution-tested in a fresh Supabase project. These are manual functional tests, not automated CI, load testing or a production security audit.

## Known limitations and next steps

- Customer intake does not currently enforce private-chat-only access. Restrict customer bot usage to private chats before processing real order information.
- A single active ticket receives all subsequent customer messages, even if the topic changes.
- Duplicate prevention does not provide automatic recovery after a message has been stored but downstream processing fails. Operator reply delivery and database updates are separate operations.
- Error workflow assignments are present in the original exports for workflows 01 and 04; verify appropriate coverage for other workflows when deploying.
- Expired conversation state is ignored by the routing check; expiry is not a dedicated background cleanup process.
- Production use would require broader security review, retry/recovery design, concurrency tests, rate limiting, monitoring and a data-retention policy.

## Repository structure

```text
novatech-ai-customer-support/
├── workflows/        # Six sanitized n8n JSON exports
├── database/
│   └── schema.sql    # Schema only, no customer records
├── docs/
│   ├── architecture.svg
│   ├── architecture.dot
│   ├── architecture.md
│   └── workflow-setup.md
├── .gitignore
└── README.md
```

## Project focus

Designed and implemented as a practical AI automation portfolio project, with emphasis on workflow design, API integration, structured LLM output, RAG, database-backed conversation state, human-in-the-loop support and failure handling.
