# Build log: Between the Lines

> **About this log.** The app was built as a Claude artifact over a series of iterations. The original chat history of those iterations is not stored in this repository. This log rebuilds the order of work from the shipped code in `app/index.html`: each stage below is a layer that later features depend on. Exact timestamps for the stages are not recorded. The only dated entry is the export to this repository.

---

## Release record

| Field | Value |
|---|---|
| Exported to GitHub | 2026-12-08 |
| Source artifact | <https://claude.ai/artifact/MMEtPxu8Yo1ZTJWNXpVKkV> |
| Artifact version | `1796724658-5599` |
| Runtime contract | `0.2.107` |
| File | `app/index.html`, 968 lines, 123,576 bytes |
| SHA-256 | `bf5f7f6c4755e388269f41cb7031acfa9819f674b407446e617f87aa28f0ffe3` |

To check that the repository copy matches the published artifact:

```sh
sha256sum app/index.html
```

---

## Stage 1: Concept and visual language

- **Idea:** a colleague's message marked up with a highlighter pen, with margin notes from a cultural coach.
- **Audience:** young employees in international teams.
- **Design brief** (recorded in a comment at the top of the CSS):
  - Voice: an everyday work tool, calm and friendly, like a shipped messenger.
  - Colour: white background, near-black sidebar, four highlighter colours (yellow, cyan, lime, pink) and one marker-blue accent. Violet was added later for Claude's notes.
  - Type: Figtree throughout, with weight contrast for hierarchy.
  - Layout: three columns on a laptop (people | chat | coach panel). At 720px the panel slides over the chat. On a phone, people become a horizontal strip and the panel becomes a bottom sheet.
- CSS-drawn flags for DE, LT, ES, JP and US, so no image assets are needed.
- Light and dark themes through `light-dark()`. Animations are disabled under `prefers-reduced-motion`.

## Stage 2: Culture model

- Five culture profiles (`C`), each scored 0–10 on seven dimensions (`DIMS`): directness of criticism, reading between the lines, strength of praise, relationship before task, emotional expressiveness, formality, and flexibility with time.
- `dimsOf()` blends the main nationality (70%) with any "also shaped by" cultures (30%). A personal "when you get criticism, what are you used to?" slider overrides the directness score.
- Disclaimer added: the scores are tendencies drawn from cross-cultural research such as *The Culture Map*, and the Lithuanian profile is an estimate.

## Stage 3: Phrase detector and highlighter

- 36 regex patterns (`P`) across four families: direct, indirect, praise and warmth, tone and formality.
- Each pattern points to a dimension and a direction (`hi`/`lo`). `analyze()` flags a phrase only when the sender–reader gap on that dimension is at least 3. A gap of 5 or more gets a stronger underline and the "likely to be misread" label.
- Overlapping matches are resolved by keeping the earliest and longest one.
- Copy tables, all templated with `{S}` sender culture, `{R}` reader culture and `{N}` name:
  - `LAND`: how a phrase may land for you
  - `TIPS`: how to respond, plus two reply ideas
  - `SEND`: warnings on your own draft

## Stage 4: Coach panel and style meters

- Side panel with three views: an overview (seven gap meters plus every note in the chat), a single phrase note, and Claude's read.
- Meter: two dots on a track with the gap shaded, labelled "Close", "Some gap" or "Big gap".
- Reply ideas are buttons that drop the text straight into the composer.
- Highlighter key and the research disclaimer at the bottom.

## Stage 5: Accounts, profiles and onboarding

- `user` capability: sign-in identity and display names. The name is filled in from the Claude account the first time.
- Profile modal: name, nationality, cultural identity ("also shaped by"), a free-text note and the criticism slider.
- First visit forces onboarding. Later visits open the profile through "Edit profile".
- Gate screen for signed-out people, people who were not invited, and people with read-only access. It includes a "Copy access request" button and explains Editor vs Contributor access.

## Stage 6: Real-time direct messages

- `db` capability. Each person writes only their own outbox, `msgs/{me}/m/{them}`, which keeps the last 300 messages. A conversation merges both outboxes.
- Optimistic sending with a pending state, a "Not sent / Try again" retry, and a promise chain so that writes are never interleaved.
- Profiles listener, a listener on each incoming conversation (up to 58), and polling every 3 seconds as a fallback. A notice appears if data stays stale for more than 10 seconds.
- `room` capability: an instant `ping` to the recipient on send, a `hello` when a profile changes, online dots from presence, and typing indicators that expire after 7 seconds.
- Unread badges, a count in the tab title, and read markers saved in `data/users/{me}/state`.

## Stage 7: Draft check

- As you type, your draft is run through `analyze()` from your style to the recipient's style. Each flagged phrase gets a `SEND` warning such as "may sound harsh to Lukas…", or the app confirms "Nothing here is likely to be misread".

## Stage 8: Claude review

- `sample` capability, used only when available. The page adds an `ai` class so the AI controls appear.
- **Review with Claude:** a structured prompt with both cultural profiles, the relationship and the last 8 messages. Claude returns JSON with `summary`, `gap`, up to 3 `notes` (each with quote, label, meaning, landing and tip) and 2 `replies`.
- `cleanRev()` validates the result. Any note whose quote is not an exact substring of the message is dropped, and every field is length-capped.
- Claude's notes appear as violet highlights next to the rule-based ones, without overlapping them.
- Results are cached in `localStorage` (up to 200 messages).
- **Live review:** a queue that reviews new incoming messages automatically, gives priority to the open conversation, and pauses for 60 seconds when rate-limited. It can be switched on and off and remembers the setting.
- **Sender-side review:** after sending, the sender's Claude reviews the message *from the recipient's point of view* and stores the result with the message. Recipients whose own account can't run Claude still see a review. Only the 40 most recent reviews are kept per outbox.
- **Adapt my draft:** Claude rewrites the draft for the recipient and relationship and explains in one line what changed.
- Graceful fallback: if the capability is missing or revoked, the AI controls disappear and the rule-based layer keeps working.

## Stage 9: Coach card on every message

- A message classifier (`CUE`) sorts each message as an apology, criticism, praise, request or plain message.
- `TONE` picks text by gap direction (`hi`/`lo`/`eq`), and `ROLEX` adds text for the relationship. Every incoming message gets a card with its likely meaning, how it may land, a hierarchy note, the directness meter, tips and two replies.
- The card is marked "Higher stakes" for criticism or requests coming from a manager or client.

## Stage 10: Relationships and hierarchy

- A relationship selector for each person: colleague, manager, employee, subordinate, intern or client. It is saved to the user's state.
- `HIER` rates hierarchy by culture (JP and ES high, DE and LT middle, US low). `RELTIP` gives a hierarchy tip for each relationship and culture level.
- `RELSEND` adds relationship advice to the draft check. Direct criticism aimed at a manager or client, or at a report or intern, gets an extra warning.

## Stage 11: Groups

- `groups/{id}` holds the name, owner, members and last message. `gchat/{id}/m/*` holds the messages, and the latest 300 are loaded.
- Create, rename, change members, leave and delete. Only the creator or the page owner can edit or delete a group.
- Each group message is coached from its sender's culture and relationship. The draft check merges warnings across all members ("may sound harsh to Lukas and Yuki"), and warns about public criticism of a manager or client, or of someone who reports to you.
- A group styles panel shows each member's top two gaps and their relationship tip.

## Stage 12: Demo and onboarding for teams

- **Owner demo account:** "Lucía Fernández", a Spanish marketing lead whose seven messages show off every feature to the whole team. It can be reset or removed.
- **Visitor demo mode** (`#demo` or "Just looking? Try the demo"): five sample colleagues and a "Product launch" group, with scripted replies and typing animation. It runs fully in the browser with no backend.
- **Invite panel:** step-by-step Share-menu instructions and a ready-to-copy invitation message.

## Stage 13: Hardening and polish

- Every value read from the database is sanitised (`cleanProf`, `cleanMsgs`, `cleanGroup`, `cleanGM`) and all output is HTML-escaped.
- Revoked access and read-only access are detected on write (`invalid_argument`), and the UI switches to read-only.
- Renders are batched in `requestAnimationFrame`, and the chat sticks to the bottom only when you are already near it.
- Keyboard access: highlight marks are focusable buttons, Escape closes panels, and Enter sends.
- A privacy note in the sidebar: messages are visible to the owner and everyone invited.

## Stage 14: Export to GitHub (2026-12-08)

- Published artifact version `1796724658-5599` copied byte-for-byte to `app/index.html`. The checksum is in the release record above.
- Capability declaration saved to `docs/capabilities.json`.
- README and this build log added.
