# post-pulse

For people who post on [daily.dev](https://daily.dev): how your recent posts did, what the comments say, and what still waits for your reply.

**[Post Pulse on the daily.dev marketplace](https://daily.dev/marketplace/EQrUqH9Ll)**

Run `/post-pulse` and your agent gives you:

- **Scoreboard:** your posts from the last 30 or 90 days, with impressions, upvotes, comments, and upvotes per 1,000 impressions. That last number shows which posts people liked, not just which ones the feed showed most.
- **What people said:** for the posts with comments, what commenters agree on, push back on and ask. Reactions like GIFs, emoji and "Bookmarked" are counted but not digested.
- **Reply to these:** questions and pushback you haven't answered yet, each with a link to the comment. A shorter **Worth a reply** list adds other thoughtful comments you haven't answered.
- **Next post:** one lesson from your own numbers, or a note that there's too little data yet.

It's read-only. It never posts, replies, upvotes or edits anything.

## Install

In Claude Code:

```
/plugin marketplace add DiCaver/post-pulse
/plugin install post-pulse@post-pulse
```

The skill is a single file, [`skills/post-pulse/SKILL.md`](skills/post-pulse/SKILL.md), so it also works in other agents that read `SKILL.md` files, such as Codex and Cursor.

## Connect daily.dev

Use either one:

- **The daily.dev MCP server** at `https://api.daily.dev/mcp`, or
- **A personal access token:** create one at daily.dev under **Settings > API** (free accounts can), then make it available as `DAILY_DEV_TOKEN`. In Claude Code you can put it in `~/.claude/settings.json`:

```json
{ "env": { "DAILY_DEV_TOKEN": "dda_..." } }
```

## API use

Free daily.dev accounts get about 200 API requests a month. A normal run uses 8 at most: your profile, your totals, your post list, and up to 5 comment threads. The skill never goes over 10 in one run.

## Privacy

Everything the skill reads is your own data: your profile, your post analytics, and the public comments on your posts. The token is only ever sent to `api.daily.dev`.

## License

MIT
