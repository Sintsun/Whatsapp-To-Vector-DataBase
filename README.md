# WhatsApp to vector database

Turns exported WhatsApp customer service chats into a searchable FAQ. A Python script splits each `.txt` export into question and answer sessions and posts them to n8n. The n8n workflow asks an AI model to rewrite the useful ones as general FAQ entries and stores them in PostgreSQL with pgvector.

You can also run the script on its own to get clean JSON, with no n8n or AWS account.

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Sample input and output](#sample-input-and-output)
- [Command-line options](#command-line-options)
- [Supported export formats](#supported-export-formats)
- [How messages are split](#how-messages-are-split)
- [Webhook payload](#webhook-payload)
- [The n8n workflow](#the-n8n-workflow)
- [Privacy](#privacy)
- [Limitations and troubleshooting](#limitations-and-troubleshooting)

## How it works

```mermaid
flowchart TD
  txt["WhatsApp .txt exports"]
  subgraph local["parse_whatsapp_folder.py"]
    parse["Parse lines, drop system messages"]
    pair["Label Agent and Customer,<br/>pair questions with answers"]
  end
  json["cleaned_conversations.json"]
  subgraph n8n["n8n workflow"]
    hook["Webhook, Edit Fields1<br/>one session per request"]
    llm["Basic LLM Chain, If1<br/>is this reusable knowledge?"]
    text["Edit Fields2<br/>build Question / Answer text"]
    store["Postgres PGVector Store"]
  end
  stop["Stop"]
  bedrock["Amazon Bedrock<br/>Nova 2 Lite and Titan embeddings"]
  db[("PostgreSQL<br/>with pgvector")]

  txt --> parse --> pair
  pair --> json
  pair -->|"if a webhook URL is set"| hook
  hook --> llm
  llm -->|"no"| stop
  llm -->|"yes"| text --> store --> db
  llm -.->|"prompt"| bedrock
  store -.->|"embed text"| bedrock
```

### Why a vector database

Each FAQ entry is stored together with a vector, a list of numbers that describes its meaning. Texts with a similar meaning get vectors that lie close together, so a question can find the right entry even when it uses different words.

![An invented chat becomes a general question and answer, which becomes a point near similar topics. A later question lands next to the matching entry](assets/vector-search-concept.svg)

*Simplified to two dimensions; real vectors have many more. This project fills the database. Searching it is up to your own application.*

## Requirements

For the script:

- Python 3.10 or later
- `requests`, only if you post to a webhook

For the workflow:

- n8n with the LangChain (AI) nodes
- AWS credentials that can invoke the Bedrock models listed [below](#the-n8n-workflow)
- A PostgreSQL database with the pgvector extension. The author used Amazon Aurora PostgreSQL Serverless v2

## Quick start

```powershell
conda create -y -n n8n-project python=3.12 pip
conda activate n8n-project
pip install requests
```

Put the exported `.txt` files in a folder such as `exports`, then run the script with the agent names exactly as they appear in the chat:

```powershell
python parse_whatsapp_folder.py -i ".\exports" -o ".\cleaned_conversations.json" `
  --agent-names "Support Desk,Second Agent"
```

To send the sessions to n8n as well, add the webhook URL:

```powershell
python parse_whatsapp_folder.py -i ".\exports" --agent-names "Support Desk" `
  --webhook-url "https://<your-n8n-host>/webhook/<path>"
```

You can set the URL once as an environment variable instead:

```powershell
$env:N8N_WEBHOOK_URL = "https://<your-n8n-host>/webhook/<path>"
```

The JSON file is written on every run, whether or not a webhook is used.

## Sample input and output

This chat is invented. Saved as `exports/demo-chat.txt`:

```text
02/03/2025, 09:58 - Messages and calls are end-to-end encrypted.
02/03/2025, 10:02 - Demo User: Hi, how often should I change the filter?
02/03/2025, 10:02 - Demo User: It is the small countertop model
02/03/2025, 10:05 - Support Desk: Every 6 months for the countertop model.
Change it sooner if the water flow slows down.
02/03/2025, 10:09 - Demo User: Thanks. Can I return an unopened filter?
02/03/2025, 10:12 - Support Desk: Yes, within 14 days with the receipt.
```

```bash
python parse_whatsapp_folder.py -i exports -o out.json --agent-names "Support Desk"
```

```text
Scanning folder: <full path>/exports
Found 1 file(s), produced 2 session(s)
Wrote JSON: <full path>/out.json
Webhook: skipped (no --webhook-url and N8N_WEBHOOK_URL not set)
```

`out.json`:

```json
{
  "demo-chat.txt": [
    [
      {
        "sender": "Customer",
        "message": "Hi, how often should I change the filter?\nIt is the small countertop model"
      },
      {
        "sender": "Agent",
        "message": "Every 6 months for the countertop model.\nChange it sooner if the water flow slows down."
      }
    ],
    [
      {
        "sender": "Customer",
        "message": "Thanks. Can I return an unopened filter?"
      },
      {
        "sender": "Agent",
        "message": "Yes, within 14 days with the receipt."
      }
    ]
  ]
}
```

The encryption notice is gone, the two customer messages are joined, the agent's second line stays with its message, and the names are replaced by roles.

## Command-line options

| Option | Default | Meaning |
| --- | --- | --- |
| `-i`, `--input` | `.` | Folder with `.txt` files |
| `-o`, `--output` | `cleaned_conversations.json` | Output JSON path |
| `--split-mode` | `turn` | `turn` makes question and answer pairs; `time` splits on silence |
| `--agent-names` | empty | Comma-separated agent display names, matched exactly. Needed for `turn` |
| `--max-gap-hours` | `24` | `turn` mode: start a new turn after a gap longer than this |
| `--hours-gap` | `2` | `time` mode: start a new session after a gap longer than this |
| `--preserve-customer-ids` | off | Keep `Customer1`, `Customer2` and so on in group chats |
| `--group-strategy` | `recent-customer` | How agent replies are assigned in group chats. This is the only choice |
| `--no-recursive` | off | Skip subfolders |
| `--webhook-url` | `N8N_WEBHOOK_URL`, or none | n8n webhook to post sessions to |
| `--webhook-timeout` | `60` | Seconds to wait for each request |
| `--webhook-stop-on-error` | off | Stop at the first failed request instead of continuing |

## Supported export formats

| Source | Line format |
| --- | --- |
| Android and desktop | `DD/MM/YYYY, HH:MM - Name: message` |
| iOS and some locales | `[DD/MM/YYYY, HH:MM:SS] Name: message` |
| iOS without the comma | `[DD/MM/YYYY HH:MM:SS] Name: message`, including narrow and non-breaking spaces |

Two-digit years, optional seconds and a 12-hour clock with uppercase `AM` or `PM` also work. Invisible direction marks and byte order marks are removed. A line that does not start with a timestamp is added to the message above it.

## How messages are split

**Turn mode** (default) suits support chats:

1. Senders listed in `--agent-names` become `Agent`. Everyone else becomes `Customer`, or `Customer1`, `Customer2` and so on when there are several.
2. Consecutive messages from the same role are joined into one turn.
3. Customer turns are collected until an agent replies. The pair is closed when that customer writes again.
4. In a group chat, a reply goes to the customer who wrote most recently.
5. Agent messages before the first question, and questions with no reply, are left out.

If none of the agent names appear in a file, the whole file is kept as one session **with the original sender names or numbers**.

**Time mode** keeps the original names and starts a new session after a quiet period. It is useful for exploring an export:

```powershell
python parse_whatsapp_folder.py -i ".\exports" -o ".\out.json" --split-mode time --hours-gap 24
```

## Webhook payload

The script sends one `POST` request per session:

```json
{
  "session": [
    {"sender": "Customer", "message": "..."},
    {"sender": "Agent", "message": "..."}
  ],
  "source_file": "relative/path/to/chat.txt",
  "session_index": 0
}
```

At the end it prints a count such as `Webhook: posted=12 failed=0`. Failed sessions are listed on stderr and are not retried.

## The n8n workflow

[WhatsApp to Vector Database.json](WhatsApp%20to%20Vector%20Database.json) is a template export without credentials or a real webhook path.

![n8n canvas: Webhook, Edit Fields1, Basic LLM Chain, If1, Edit Fields2 and Postgres PGVector Store, with the Bedrock models and data loader below](assets/n8n-workflow-zoom.png)

| Node | What it does |
| --- | --- |
| Webhook | Receives the `POST`. The path is the placeholder `YOUR_WEBHOOK_PATH` |
| Edit Fields1 | Joins the session into one `sender: message` text and keeps the file name and session number |
| Basic LLM Chain | Decides whether the chat is reusable and writes the FAQ entries |
| AWS Bedrock Chat Model, Model1 | `us.amazon.nova-2-lite-v1:0`. The second one repairs malformed JSON |
| Structured Output Parser | Enforces `status`, `reason`, `summary` and `faq_items` |
| If1 | Continues only for valid chats |
| Edit Fields2 | Turns `faq_items` into `Question: ... Answer: ...` text |
| Default Data Loader | Creates the document and adds the metadata `source_file`, `session_index`, `summary` and `status` |
| Embeddings AWS Bedrock | `amazon.titan-embed-g1-text-02` |
| Postgres PGVector Store | Inserts the vector. No table is set, so n8n uses its default, `n8n_vectors` |

### What counts as reusable

| Valid | Invalid |
| --- | --- |
| A specific business issue | Greetings or small talk |
| A service process | Scheduling only |
| Pricing or quotation details | Acknowledgements with no information |
| A policy, rule or eligibility condition | Unfinished discussions |
| A complaint with a useful resolution | Details that only apply to one person or case |
| A common question with a clear answer | |

For a valid chat the model writes one to five question and answer pairs that make sense without the original conversation, and is told to remove names, phone numbers, IDs and order numbers.

### Set it up

1. In n8n, create a workflow, choose **Import from File** and select the JSON file.
2. Set your own path in **Webhook**.
3. Attach AWS credentials to the two chat models and the embeddings node, and a Postgres credential to **Postgres PGVector Store**.
4. Make the corrections in the next table.
5. Post one test session, check the stored row, then activate the workflow.

### Corrections the export needs

These come from reading the JSON and n8n's source code. As exported, the workflow can finish without errors and still store empty text.

| Node | In the export | Change it to |
| --- | --- | --- |
| Edit Fields1 | The names ` content` and ` source_file` start with a space, but the prompt reads `$json.content` | Remove the leading spaces |
| Edit Fields1, Edit Fields2, Default Data Loader | Expressions are saved with two equals signs (`=={{ ... }}`), which puts a literal `=` in front of the text | Delete the extra `=` in each field |
| If1 | Compares `status` with `VALID`, case-sensitive, while the parser's example uses `valid` | Compare with `valid`, or turn on **Ignore Case** |
| Edit Fields2 | Reads `$json.faq_items` and `$json.summary`, but the chain's result is inside `output` | `$json.output.faq_items` and `$json.output.summary` |
| Edit Fields2 | `source_file` is saved as `reason`, and both it and `session_index` are no longer in the item after the AI step | Add `source_file` as `{{ $('Edit Fields1').item.json.source_file }}`, and `session_index` the same way |

## Privacy

- Chat exports hold names, phone numbers and addresses. Do not commit them. `.gitignore` already excludes `exports/`, `input/`, all `.txt` files and the output JSON.
- The script replaces sender names with roles, but it does not change what is written **inside** a message.
- Time mode, and turn mode with no matching agent, keep the original sender names.
- Removing personal details from the text depends on the AI prompt. Check samples before you rely on it.

## Limitations and troubleshooting

| Symptom or limit | Reason |
| --- | --- |
| Output shows real names | `--agent-names` does not match the export exactly, or you are using time mode |
| `produced 0 session(s)` | The date format is not supported, or no customer question received a reply |
| Month-first dates are wrong or missing | Dates are read as day first. `12/25/2025` is skipped and `03/04/2025` becomes 3 April |
| Timestamps appear inside messages | Lowercase `am` / `pm` is not recognised, so the line is joined to the previous message |
| Group chat pairs look out of order | Pairs are written when they close, and pairs still open at the end are written customer by customer |
| `Install requests first` | A webhook URL is set but `requests` is not installed |

## Repository files

```text
.
├── parse_whatsapp_folder.py            parser and webhook sender
├── WhatsApp to Vector Database.json    n8n workflow template
├── assets/n8n-workflow-zoom.png        canvas screenshot
└── README.md
```

## License

MIT
