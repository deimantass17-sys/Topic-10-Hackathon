# Between the Lines

**A team chat that reads between the lines for international colleagues.**

Topic 10 hackathon project. Live app: <https://claude.ai/artifact/MMEtPxu8Yo1ZTJWNXpVKkV>

---

## The problem

"Slide 4 is wrong. Otherwise it's ok."

To a German team lead that is a neutral, even friendly review. To a Spanish or Japanese colleague early in their career it can read as harsh, or even personal. The reverse happens too: "It may be a little difficult for our team" from a Japanese partner often means *no*, but a direct reader hears *maybe*.

Young employees in international teams lose time and confidence to misreadings like these. Between the Lines puts a cultural coach inside the chat itself.

## What it does

- **Highlighter notes on incoming messages.** Phrases that are likely to be read differently across cultures get a highlighter mark, colour-coded by type: direct (yellow), indirect (cyan), praise and warmth (lime), tone and formality (pink), Claude's notes (violet). Tap one to see what the sender most likely means, how it may land for you, tips for responding, and ready-to-use replies.
- **A coach card under every message.** Each message from a colleague gets a short card with its likely meaning, how it may land, how hierarchy works in the sender's culture, and a style-gap meter for directness of criticism.
- **Draft check before you send.** As you type, the draft is checked against the recipient's style ("may sound harsh to Yuki…"). With Claude available, **Adapt my draft** rewrites it for that person and relationship.
- **Style match panel.** Compares you and a colleague on seven dimensions: directness of criticism, reading between the lines, strength of praise, relationship vs task, emotional expressiveness, formality, and flexibility with time.
- **Relationships matter.** Mark each person as colleague, manager, employee, subordinate, intern or client. Notes, tips and reply ideas change with the relationship, and criticising a manager or client gets an extra warning.
- **Live review with Claude.** When enabled, each message you receive is reviewed by Claude as it arrives. Claude writes a summary, names the cultural gap, quotes up to three phrases with notes, and suggests two replies. The sender's Claude also reviews outgoing messages from the recipient's side, so colleagues without Claude access still get a review.
- **Groups.** Group chats where each message is coached from its sender's culture and their relationship to you, plus warnings about criticising people in front of the group.
- **Real team chat.** Sign-in, invite-only access, online status, typing indicators, unread counts and per-person read state.
- **Demo mode.** Five sample colleagues (American, German, Japanese, Spanish, Lithuanian) and a group, with scripted replies. Nothing leaves the browser.

## Cultures covered

| Code | Culture | Directness of criticism | Reading between the lines | Praise | Relationship first |
|---|---|---|---|---|---|
| DE | German | 9 | 1 | 3 | 2 |
| JP | Japanese | 1 | 9 | 3 | 7 |
| ES | Spanish | 6 | 6 | 7 | 8 |
| US | American | 4 | 2 | 9 | 6 |
| LT | Lithuanian | 7 | 5 | 2 | 3 |

Scores run 0–10. Profiles can also list secondary cultures (for example "Lithuanian, did my master's in Madrid"). These count for 30% of the blend, and a personal slider overrides directness of criticism. Scores follow broad tendencies from cross-cultural research such as Erin Meyer's *The Culture Map*. The Lithuanian profile is an estimate. People vary a lot within every culture, so the app presents its notes as questions to keep in mind, not verdicts.

## How it works

The whole app is one self-contained file, [`app/index.html`](app/index.html), with HTML, CSS and vanilla JavaScript and no build step. It runs as a Claude artifact and uses the artifact runtime's capabilities through `window.claude.use(...)`:

| Capability | Used for |
|---|---|
| `user` | Sign-in identity, display names, owner and editor checks |
| `db` | Profiles, direct messages, groups, group messages, read state |
| `room` | Instant "new message" pings, online presence, typing indicators |
| `sample` | Claude calls for live message review and draft adaptation |

The full declaration, including the database access rules, is in [`docs/capabilities.json`](docs/capabilities.json).

**Rule-based layer (always on).** 36 regex patterns detect phrases such as blunt corrections, softened requests, hidden no's, big or quiet praise, courtesy formulas and loose timing. Each pattern belongs to a cultural dimension. A phrase is flagged only when the sender and reader are at least 3 points apart on that dimension, and it is marked "likely to be misread" at 5 or more. A second classifier sorts each message as an apology, criticism, praise, request or plain message, and picks the coach card text by style gap and relationship.

**Claude layer (when available).** Claude gets both profiles, the relationship and the last 8 messages, and returns structured JSON. The app validates the result (each quote has to appear in the message) and caches it per message. Reviews are queued and paused for a minute if rate-limited.

### Data model

```
profiles/{userId}              name, nationality, also-shaped-by, note, criticism preference
msgs/{senderId}/m/{recipientId}  the sender's last 300 messages to that person (+ Claude reviews)
groups/{groupId}               name, owner, members, last message
gchat/{groupId}/m/{messageId}  group messages
data/users/{userId}/state      read markers and relationship labels
```

Each person writes only their own outbox. A conversation is the merge of my outbox to you and your outbox to me.

## Running it

- **Full app:** open the [live artifact](https://claude.ai/artifact/MMEtPxu8Yo1ZTJWNXpVKkV) and sign in with Claude. Only people the owner invites (as Editor, or Contributor within the same Claude organisation) can chat.
- **Demo, anywhere:** open `app/index.html#demo` in a browser, either locally or through GitHub Pages. Demo mode needs no backend. The rule-based coaching, style panel, relationships and groups all work there. Claude review and real chat need the artifact runtime.

## Repository layout

```
app/index.html          the complete app (single file)
docs/capabilities.json  artifact capability and database-rule declaration
BUILD_LOG.md            how the app was built, feature by feature
README.md               this file
```

## Privacy note

Messages are stored with the artifact, and the owner plus everyone invited could read them. The app reminds users to keep confidential details out of the chat.
