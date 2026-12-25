# news-bot
Reads news feeds, writes short posts, asks for approval in Telegram, publishes to Instagram.

- `pages/*.json`: one file per Instagram page (name, topic, feeds, colour, posts per run)
- `.github/workflows/make.yml`: makes the posts. The times are in the Cloudflare Worker news-bot-timer
- `.github/workflows/check.yml`: picks up your approve/reject taps every 15 minutes
- `state/`: what has been posted already. Don't edit it

Keys live in Settings > Secrets and variables > Actions. Never put a key in a file here: this repo is public.
To add a page or change a key, open the setup file again.
