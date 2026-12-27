# Marula Thread Co: AI customer support agent in n8n

A chat agent that answers shop questions, checks stock and orders, and hands harder cases to a person. Marula Thread Co is a made-up clothing shop, and I built this as a portfolio project based on a job posting for a clothing business.

![Support chat workflow](assets/workflow-canvas.png)

## What I built

Clothing shops get asked about sizing, returns, stock and orders again and again. Each answer lives in a different place, so someone has to stop and look it up.

A customer types a question into an n8n chat. The agent picks the right source (shop documents, the product sheet or the order records), replies, and logs the conversation. If the customer wants a refund, reports damage or asks for a person, it saves a ticket and emails staff.

## How it works

1. **Load documents** is run by hand. `List PDFs` and `Download PDF` read the policy files from Google Drive, then `Save to Pinecone` splits and stores them.
2. `Chat message` receives the customer's question and passes it to `Support agent`, which keeps the last 10 exchanges in `Conversation memory`.
3. `search_documents` answers questions about shipping, returns, sizing, care and payments.
4. `check_products` reads live price and stock from the Products tab.
5. `lookup_order` calls a second workflow. It returns order details only if the email matches the order, and works out whether the item can still be returned.
6. `handoff_to_human` calls a third workflow. It creates a ticket number, saves the ticket, emails staff, and skips the save if the same ticket already exists that day.
7. `Log fields` and `Log conversation` record the question, the reply and the tools used.

```mermaid
flowchart TD
    A[Chat message] --> B[Support agent]
    B <--> C[search_documents: Pinecone]
    B <--> D[check_products: Google Sheets]
    B <--> E[lookup_order]
    B <--> F[handoff_to_human]
    E --> E1{Email matches order?}
    E1 -- No --> E2[not_verified]
    E1 -- Yes --> E3[Order status and return check]
    F --> F1{Ticket already raised?}
    F1 -- No --> F2[Save ticket and email staff]
    F1 -- Yes --> F3[Return ticket number]
    F2 --> F3
    B --> G[Log conversation]
```

## Key benefits

- Customers can get answers without waiting for office hours, once the chat is published.
- Policy answers come from the shop's own documents.
- The email check for order details is written in code, so the AI does not decide who passes it.
- Staff receive cases that need a person, with a short summary already written.
- Every conversation is logged in a sheet the owner can read.

## Tech stack

| Part | Tool |
| --- | --- |
| Automation | n8n Cloud |
| Chat model | OpenAI gpt-4.1 |
| Embeddings | OpenAI, 1536 dimensions |
| Document search | Pinecone |
| Products, orders, tickets, logs | Google Sheets |
| Documents | PDFs in Google Drive |
| Alerts | Gmail |

## Setup

1. Create a Pinecone index called `marula-support` (dense, 1536 dimensions, cosine).
2. Create a Google Sheet from the CSVs in `sample-data/sheets`.
3. Upload the PDFs in `sample-data/documents` to a Drive folder.
4. Import the four files in `workflows`, workflows 3 and 4 first.
5. Add your credentials and replace the placeholders.
6. Run workflow 1 once, then test workflow 2 in the chat.

Full steps are in [docs/setup.md](docs/setup.md) and [docs/credentials.md](docs/credentials.md).

## Example

![Return policy question answered in the chat](assets/chat-return-policy.png)

![Order lookup answered in the chat](assets/chat-order-lookup.png)

> **Customer:** Do you have the Zomba Wrap Dress in M and L?
>
> **Agent:** The Zomba Wrap Dress in size M is available for $48 USD. Size L is currently out of stock.

## Customizing it

- Tone and rules: the system message in `Support agent`.
- Knowledge: replace the PDFs and run workflow 1 again.
- Return window: the 14 days in `Verify email and check return` (workflow 3) and in your policy document.
- Staff and error emails: `Email staff` (workflow 4) and `Email me the error` (workflow 2).

## Limitations

- The shop, its documents, products and orders are all invented.
- It runs in the n8n chat. I have not placed it on a shop website.
- I tested return policy, stock, order lookup and handoff questions in the chat. I tested the wrong-email check by running the order lookup workflow directly.
- Matching an order number to an email is a light check, not a login.
- How a question is worded can affect what the document search finds. One early attempt at the return window question came back with no answer.
- Duplicate tickets are matched on email, reason and date, so a differently worded reason creates a new ticket.
- The log stores what customers type, including email addresses, so access to the sheet should be limited.

## Conclusion

This project shows how an AI agent can be given narrow tools, with the sensitive step kept in fixed code. Next I would add the chat to a shop page and collect a set of test questions to run after each change.

## Author

Paidamoyo, <a href="https://www.linkedin.com/in/https://www.linkedin.com/in/paidamoyo-mandizvidza/">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" alt="LinkedIn" width="32" height="32">
</a>
