## Automated Quotes via Gmail (n8n)

A simple n8n workflow that fetches the Quote of the Day from ZenQuotes and emails it to recipients via Gmail.

### What this is
- An importable n8n workflow (`n8n-Automated-Quotes-Gmail.json`)
- Uses an HTTP request to `https://zenquotes.io/api/today`
- Formats and sends emails through a Gmail node
- Includes an AI agent (OpenRouter model) to format message text cleanly
- Exported without credentials or personal identifiers; inactive by default
 
### How to use
1. Import the workflow
   - In n8n: Workflows → Import from File → choose `Automated-Quotes-Gmails.json`.

2. Add your credentials in n8n (not in this repo)
   - Gmail OAuth2: create or select a Gmail credential and attach it to the `Send a message in Gmail` node.
   - OpenRouter (optional, for the AI agent): create an OpenRouter API credential and attach it to the `OpenRouter Chat Model` node, or switch to your preferred model provider.

3. Set recipients and schedule
   - Recipients: edit the Gmail node `sendTo` field (comma-separated) or use an environment variable like `{{$env.QOTD_TO}}`.
   - Schedule: open `Schedule Trigger` and choose your preferred run time.

4. Test and activate
   - Run the workflow once to verify the email output, then toggle it to Active in n8n.

### Notes
- Email format: `[Quote Text] - [Author]`
- Quotes source: `https://zenquotes.io/api/today`
