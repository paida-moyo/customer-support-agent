# Architecture

## Workflow 1: Load documents
![Load documents](../assets/load-documents.png)

`Run when documents change` starts it. `List PDFs` finds the PDF files in the folder and `Download PDF` fetches them. `PDF loader` and `Split into chunks` cut the text into 800 character pieces with 100 overlapping. `Embeddings` turns them into vectors and `Save to Pinecone` clears the `marula` namespace before saving, so old copies do not pile up.

## Workflow 2: Support chat
`Chat message` streams replies. `Support agent` uses `Chat model`, `Conversation memory` and four tools, with at most 6 steps per question. `search_documents` uses `Query embeddings` and returns 4 matches. `Log fields` shapes the record and `Log conversation` appends it. `When the chat fails` and `Email me the error` send an alert.

## Workflow 3: Order lookup
![Order lookup](../assets/order-lookup.png)

`Order request` takes an order number and email. `Get order` and `Get product` read the sheet. `Verify email and check return` returns only `not_verified` when the email does not match. A return is allowed for delivered items within 14 days that are not final sale.

## Workflow 4: Human handoff
![Human handoff](../assets/human-handoff.png)

`Handoff request` takes an email, reason and summary. `Make ticket ID` builds an ID from the date, email and reason. `Find ticket` and `Already raised?` check for it. New tickets go through `Ticket fields`, `Save ticket` and `Email staff`. `Return ticket number` sends the ID back to the agent.

## Diagram
The flow diagram is in the [README](../README.md#how-it-works).
