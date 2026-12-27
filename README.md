# news-bot
Reads news feeds, writes short posts, asks for approval in Telegram, publishes to Instagram.

- `pages/*.json`: one file per Instagram page (name, topic, feeds, colour, posts per run)
- `.github/workflows/make.yml`: makes the posts. The times are in the Cloudflare Worker news-bot-timer
- `.github/workflows/check.yml`: picks up your approve/reject taps every 15 minutes
- `state/`: what has been posted already. Don't edit it

Keys live in Settings > Secrets and variables > Actions. Never put a key in a file here: this repo is public.
To add a page or change a key, open the setup file again.

## What every post must pass
1. The story is from the last 36 hours, on topic, not covered yet and not the same event as another post. The event itself must be new too: a spy shot or sighting of a car that is already out is skipped
2. At least 500 characters of the article could be read
3. Every number and year in the post is in the article (code, not AI)
4. Every claim has a sentence in the article (AI finds it, code checks it is there)
5. Lengths, closing question, no emoji, links or English units, no repeated sentence (code)
6. Grammar, spelling and flow: a spell checker plus a separate AI check. A Czech word in a Slovak post always fails (code, not AI)
7. A picture that fits the story, looked at by AI. First a real photo from Wikimedia Commons with a free licence (the author is named on the picture and under the post). If none fits, a drawing: no white edges, and no car when the story is about one car model, because the AI can't draw a real one. If no drawing fits either, the post is thrown away
8. Your tap in Telegram, within 3 days

Mistakes get corrected twice at most. A post that still fails, or that nobody could check, is thrown away and replaced.
