# Credentials

| Credential | Used by | Access needed | Where to create it |
| --- | --- | --- | --- |
| OpenAI (or n8n Gateway credits) | Chat model, Embeddings, Query embeddings | API key | platform.openai.com |
| Pinecone | Save to Pinecone, search_documents | API key | app.pinecone.io |
| Google Drive OAuth2 | List PDFs, Download PDF | Read the document folder | n8n credentials page |
| Google Sheets OAuth2 | All sheet nodes | Read and write the sheet | n8n credentials page |
| Gmail OAuth2 | Email staff, Email me the error | Send mail | n8n credentials page |

Keep keys in n8n's credential store. Do not add them to these files.
