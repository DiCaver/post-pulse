# daily.dev marketplace submission draft

Approved and live at https://daily.dev/marketplace/EQrUqH9Ll. Any edit to the live plugin goes back to review, but the current version stays live until the edit is approved.

Paste these fields into the form at daily.dev/marketplace/submit. The "About" field must not contain links or images, or the form refuses the submission.

## Name

Post Pulse

## Short description

For people who post on daily.dev. See how your recent posts did, what commenters agree on, push back on and ask, and which comments still wait for your reply, each with a link. Read-only: you do the replying.

## About

### Know how your posts landed

You shared a few posts this month. Some took off, some didn't, and the comments are spread across all of them. Ask your agent for your post pulse and you get one short report:

```
📊 Post Pulse: last 30 days
Impressions <n> (<trend> vs previous 30 days) · Upvotes <n> · Comments <n>

Scoreboard
1. <post> · <impressions> impressions · ▲<upvotes> · 💬<comments> · <upvotes per 1k>

What people said
<post> (<n> comments: <n> signal, <n> reactions)
  Agree: ...
  Pushback: ...
  Questions: ...

Reply to these
  • @someone asked: "..."

Next post
<one lesson from your own numbers>
```

### What you get

- **A fair scoreboard.** Next to impressions, upvotes and comments, it shows upvotes per 1,000 impressions, so you can tell the posts people liked from the ones the feed simply showed a lot.
- **Signal, not noise.** GIFs, emoji and "Bookmarked" are counted as reactions and left out. The digest covers only real opinions: who agrees, who pushes back, and what people asked.
- **A reply list.** Questions and pushback on your posts that you haven't answered yet, each linked to the comment, so nothing slips by. Thoughtful comments you could still answer get a shorter list of their own.
- **Works with shares.** Shared posts have no title in the API, so it labels them by date and squad and tells you what the comments are about.
- **One lesson for next time,** taken only from the numbers it fetched. If there's too little data, it says so instead of guessing.

### Read-only and light on the free tier

It never posts, replies, upvotes or edits. A normal run uses at most 8 API requests and never more than 10, so it fits easily inside the free monthly allowance. It reads only your own data: your profile, your post analytics and the public comments on your posts.

### Setup

Connect the daily.dev MCP server, or create a personal access token in daily.dev settings and set it as DAILY_DEV_TOKEN. Free accounts can create one.

## SKILL.md

Paste the contents of `skills/post-pulse/SKILL.md`.

## Link

Leave empty. There is no separate homepage or docs site, and the SKILL.md is pasted above.

## Repository

https://github.com/DiCaver/post-pulse
