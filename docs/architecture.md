# System architecture

![System architecture](architecture.svg)

The diagram summarizes logical component interactions, not every n8n node. Workflows 01 and 04 communicate with both Telegram bots: intake sends ticket notifications to the operator and staff replies are delivered through the customer bot. Workflow 06 sends error alerts to the operator bot. The two Supabase boxes in the diagram represent logical data groups inside one database.

## Customer request routing

```mermaid
flowchart TD
    A[Customer Telegram message] --> B{Non-empty text?}
    B -->|No| N[Text-only notice]
    B -->|Yes| C[Find or create customer]
    C --> D[Save message]
    D -->|Duplicate| X[Stop duplicate]
    D -->|Other save error| E[Raise error]
    E -.-> M[06 Error Handling]
    D -->|Saved| F{Active tickets}
    F -->|One| G[Link message and notify operator]
    F -->|Multiple| H[Manual review notification]
    F -->|None| I{Valid order-number state?}
    I -->|Yes| O[05 Order Status]
    I -->|No| J[AI intent classification]
    J -->|Order status| O
    J -->|Policy or product question| K[03 Knowledge Base Answer]
    J -->|Complaint| T[Create ticket and notify operator]
    J -->|Other| P[General support menu]
    K --> L{Needs human?}
    L -->|Yes| T
    L -->|No| R[Send AI answer]
    O --> S[Update conversation state and send result]
```

Ticket creation and routing are implemented within workflow 01, not in a separate workflow. Workflow 02 is manually run to populate the knowledge base; workflow 03 retrieves from that store when needed. Workflow 05 does not depend on the LLM for order formatting or customer ownership checks.

## Data relationships

```mermaid
erDiagram
    CUSTOMERS ||--o{ MESSAGES : sends
    CUSTOMERS ||--o{ SUPPORT_TICKETS : opens
    CUSTOMERS ||--o{ ORDERS : owns
    SUPPORT_TICKETS o|--o{ MESSAGES : includes
    SUPPORT_TICKETS ||--o{ OPERATOR_REPLIES : includes
```

`documents` and `error_logs` are separate tables without foreign keys to these entities. The `ticket_conversation_history` view uses `UNION ALL` to combine linked customer messages and operator replies. An AFTER INSERT trigger on `support_tickets` links the first customer message to the new ticket. See `../database/schema.sql` for actual column types and constraints.

## Conversation state

When multiple orders are returned, workflow 01 saves `awaiting_order_number` and an expiry timestamp 15 minutes ahead. A numeric message within that window routes directly to workflow 05. A failed specific-order lookup during an active window preserves the original deadline. A successful lookup clears the state. When the deadline is expired, numeric input is classified normally. This state is persisted in Supabase across independent Telegram-triggered executions; a Wait node is not required.

## Error handling

Workflow 01 uses the error output of `Save Customer Message`. The duplicate constraint is distinguished from other database errors. Duplicates terminate that branch; unexpected errors reach `Raise Message Save Error`. Workflow 06 uses Error Trigger, normalizes failure details, tries to store an `error_logs` row and sends a Telegram alert. The alert explicitly distinguishes a confirmed database log from an unconfirmed one. The original workflow settings assign 06 to 01 and 04; review the error settings for all imported workflows.

## Demo order data

After a test customer has been registered, replace `0` with that test customer's ID and execute the example below in the **new test database**. Do not commit a real Telegram ID or run this against the original project. It creates fictional orders only. If the ID does not exist, the foreign key prevents the insert. Use a private chat to test.

```sql
INSERT INTO public.orders
    (order_number, customer_id, product_name, status, total_amount,
     currency, delivery_provider, tracking_number, estimated_delivery)
VALUES
    (10001, 0, 'Demo laptop', 'shipped', 30000.00,
     'UAH', 'Demo carrier', 'DEMO10001', CURRENT_DATE + 3),
    (10002, 0, 'Demo headphones', 'processing', 2500.00,
     'UAH', 'Demo carrier', NULL, CURRENT_DATE + 5);
```

Ask the customer bot for the order list, then send `10001` within 15 minutes. Use another test account to verify that it cannot retrieve those orders.

## Diagram source

`architecture.dot` is the editable Graphviz source. To regenerate the SVG with Graphviz installed:

```sh
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
