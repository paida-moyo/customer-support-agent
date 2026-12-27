# Setup

1. Open n8n (Cloud, or your own install).
2. In Pinecone, create a dense index named `marula-support` with 1536 dimensions and cosine similarity.
3. Create a Google Sheet with tabs named `Products`, `Orders`, `Handoffs` and `Log`, and import the matching CSV into each.
4. In `Orders`, change the delivered dates to recent ones so the return check has something to approve.
5. Upload the PDFs from `sample-data/documents` to one Google Drive folder.
6. For each file in `workflows`, create a new workflow and choose Import from File. Import 3 and 4 first, because workflow 2 needs their IDs.
7. Create the credentials in `credentials.md` and select them on each node.
8. Replace these placeholders:

| Placeholder | Workflow and node |
| --- | --- |
| `YOUR_DRIVE_FOLDER_ID` | 1: List PDFs, folder |
| `YOUR_GOOGLE_SHEET_ID` | 2: check_products, Log conversation. 3: Get order, Get product. 4: Find ticket, Save ticket |
| `YOUR_ORDER_LOOKUP_WORKFLOW_ID` | 2: lookup_order |
| `YOUR_HANDOFF_WORKFLOW_ID` | 2: handoff_to_human |
| `YOUR_STAFF_EMAIL` | 4: Email staff |
| `YOUR_ERROR_ALERT_EMAIL` | 2: Email me the error |

9. Run workflow 1 once.
10. Publish workflows 3 and 4, then test workflow 2 with `sample-data/input-example.json`. Compare the meaning of the reply with `output-example.json`, not the exact words.
11. Publish workflow 2.

## Troubleshooting

- **Pinecone returns 404:** the index field needs the index name, not an ID.
- **Gateway credits do not support this operation:** turn off Use Responses API on the chat model, or add your own OpenAI key.
- **Document search finds nothing:** run workflow 1 again and check the namespace is `marula` in both workflows.
- **Sheet errors:** check the tab names match exactly.
- **Google sign-in errors:** reconnect the credential.
- **No error email:** it is meant for published runs, not manual test runs.
