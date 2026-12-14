# Workflow import and configuration

These six sanitized n8n exports describe a demonstration electronics retailer. They are inactive templates, not a live deployment. Credentials, original instance/workflow/webhook identifiers and the original operator Telegram ID were removed. Node IDs and graph connections are retained. Do not publish or activate until configuration and database setup are complete.

## Configuration order

1. Prepare the Supabase schema, constraints, database functions/triggers and view in a separate test project. Database SQL is not included in this archive. Use synthetic customers and orders only.
2. Import the six JSON files into a new n8n project. Create two separate Telegram bot credentials (customer and operator), an OpenAI credential, and a server-side Supabase credential. Keep all keys out of Git. Use a restricted backend credential where practical; never expose a service-role key to clients.
3. Assign the credentials using the node lists below. Both original customer-bot credential labels are treated as one customer bot role; confirm that all customer-facing nodes use the same intended bot. Select an available compatible chat model in both OpenAI chat model nodes if the exported model is unavailable. Keep the embedding configuration consistent (1536 dimensions).
4. Replace the disabled placeholder `0` with the authorized operator Telegram user/chat ID in every location listed below. In a private chat the user and chat IDs normally match. Retain the private-chat check and both trigger filters. Do not remove authorization to get a test working.
5. In workflow 01, reselect workflow 03 in `Call Knowledge Base Answer` and workflow 05 in `Call Order Status Integration`. Verify their input mappings. The placeholder workflow IDs are intentionally not resolvable.
6. In workflow settings, choose workflow 06 as Error Workflow for 01 and 04 (the original exports had these assignments). Consider assigning it to the other workflows as appropriate after testing.
7. Run workflow 02 once to ingest demo policies; avoid repeated imports of identical documents. Verify workflows 03 and 05, then test the two bots with separate Telegram users, including unauthorized access, duplicate messages and error handling. Publish only after successful testing.

## Operator ID locations

- 01: `Notify Support Operator`, `Notify Operator Follow-up`, `Notify Ambiguous Ticket` — Chat ID.
- 04: `Receive Operator Command` — Restrict to Chat IDs and User IDs; `Authorize Operator` — first condition right value.
- 06: `Send Error Alert` — Chat ID.

## Credential assignment

### 01-customer-message-intake

- **Customer Telegram bot:** `Receive Customer Message`, `Send AI Support Answer`, `Confirm Ticket to Customer`, `Confirm Customer Follow-up`, `Confirm Manual Review`, `Send Order Status Answer`, `Send Text Only Notice`, `Send General Answer`
- **Supabase:** `Find Existing Customer`, `Check Customer Exists`, `Save Customer Message`, `Create Support Ticket`, `Find Active Customer Tickets`, `Link Message to Ticket`, `Update Conversation State`
- **OpenAI:** `OpenAI Classification Model`
- **Operator Telegram bot:** `Notify Support Operator`, `Notify Operator Follow-up`, `Notify Ambiguous Ticket`

### 02-knowledge-base-ingestion

- **Supabase:** `Store Knowledge Documents`
- **OpenAI:** `Generate Knowledge Embeddings`

### 03-knowledge-base-answer

- **Supabase:** `Search Knowledge Base`
- **OpenAI:** `Embeddings OpenAI`, `OpenAI Support Model`

### 04-operator-ticket-management

- **Operator Telegram bot:** `Receive Operator Command`, `Send Operator Instructions`, `Send Ticket Unavailable Notice`, `Confirm Operator Reply`, `Send Active Tickets`, `Send Ticket Details`, `Send Invalid Status Notice`, `Confirm Ticket Status`, `Send Ticket History`
- **Supabase:** `Find Support Ticket`, `Update Support Ticket`, `Get Active Tickets`, `Update Ticket Status`, `Save Operator Reply`, `Get Ticket History`
- **Customer Telegram bot:** `Send Operator Reply to Customer`

### 05-order-status-integration

- **Supabase:** `Find Specific Order`, `Find Customer Orders`

### 06-error-handling-monitoring

- **Supabase:** `Save Error Log`
- **Operator Telegram bot:** `Send Error Alert`

## Validation and limitations

All six JSON files were parsed and the node graph references were checked. This archive was not imported into a live n8n instance. The original demo policies and business logic were retained; database contents, credentials and screenshots are not included. The repository is not a production security certification. The SQL schema must be obtained separately; avoid exporting customer records.

Known engineering limitations to review before production use: customer intake does not restrict chat type to private; duplicate prevention does not automatically recover an event that fails after the message row is saved; operator reply delivery and database updates are separate operations.
