# 4 · Prototype — what does it look like?

[← Ideate](03-ideate.md) · [Overview](../README.md) · Next: [System design →](05-system-design.md)

The prototype went through two rounds: a paper sketch to agree on the layout, then wireframes for five screens, each for desktop and for a mobile browser. The platform is a **web app on purpose** — the research showed that installing yet another app is a barrier for parents like Karola.

The wireframes below are redrawn in the project's [visual identity](brand.md).

## Round 1 — paper sketch

The first sketch fixed the structure of the home page, and it survived into the final wireframes:

| Area | Content |
|---|---|
| Header | City logo and breadcrumb, search, settings, quick links |
| Left column | Calendar with the events of the next two weeks, followed by the newest events and announcements as cards |
| Right column, top | Forums, each with a counter for new posts |
| Right column, bottom | Private chats |

## Round 2 — wireframes

### 1 · Home

Calendar strip, suggested events, forums with unread counters and recent chats. On mobile, events and forums become two tabs and chats move behind a floating button.

![Home wireframe](../assets/wireframes/01-home.svg)

### 2 · Event detail

Title, date and place, description, an optional image, star rating, the button to join, and the comment thread. Every comment can be reported.

![Event detail wireframe](../assets/wireframes/02-event-detail.svg)

### 3 · Forum detail

A forum is a running conversation. Your own posts sit on the right, everyone else's on the left.

![Forum detail wireframe](../assets/wireframes/03-forum-detail.svg)

### 4 · Chat

Private one-to-one and group conversations, with a report link in the header.

![Chat wireframe](../assets/wireframes/04-chat.svg)

### 5 · Profile

Contact details, interests (they drive the event suggestions), and shortcuts to the user's posts, messages, friends and settings. Two actions get their own buttons: inviting friends and group chats.

![Profile wireframe](../assets/wireframes/05-profile.svg)

## What changed along the way

From the sketch to the first wireframes:

- The breadcrumb and "quick links" taken over from the city website were dropped in favour of a plain navigation bar.

In this redrawn edition:

- The navigation bar names its three destinations: Events, Forums, Chats.
- The two-week calendar from the paper sketch is back on the home page; the first wireframes had lost it.
- Star ratings are shown on the event cards, so the home page already tells you what others liked.
- Interests are visible and editable on the profile, because they decide what the home page shows.
