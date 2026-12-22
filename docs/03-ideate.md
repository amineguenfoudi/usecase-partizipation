# 3 · Ideate — which ideas do we build?

[← Define](02-define.md) · [Overview](../README.md) · Next: [Prototype →](04-prototype.md)

All ideas from the brainstorm went onto a **Now – How – Wow** matrix. It sorts ideas by two questions: how original is it, and how hard is it to build?

- **Now** — familiar and easy. Do it, but it will not excite anyone.
- **How** — original but hard. Keep it as a direction for later.
- **Wow** — original *and* feasible. This is where the product is.

```mermaid
quadrantChart
    title Now - How - Wow
    x-axis Familiar idea --> Original idea
    y-axis Easy to build --> Hard to build
    quadrant-1 HOW
    quadrant-2 Not pursued
    quadrant-3 NOW
    quadrant-4 WOW
    City info page: [0.12, 0.30]
    Login: [0.10, 0.18]
    E-mail digest: [0.14, 0.08]
    Relevance filter: [0.58, 0.82]
    AI: [0.64, 0.62]
    Smart suggestions: [0.80, 0.66]
    City-only social network: [0.90, 0.88]
    Interest groups: [0.66, 0.38]
    Auto moderation: [0.90, 0.44]
    Messenger bot: [0.82, 0.30]
    5-star ratings: [0.54, 0.20]
    Feedback: [0.46, 0.08]
    Feedback analytics: [0.62, 0.06]
    Chat and forums: [0.78, 0.18]
    Event threads: [0.94, 0.20]
    Personal profiles: [0.90, 0.04]
```

| Now | Wow | How |
|---|---|---|
| A simple information page *from* the city *for* residents | **A web platform where residents organise themselves in groups with shared interests** | Filter events and information by relevance |
| Login page | **Automated platform moderation** | AI in general |
| E-mail digests | **Personalised user profiles** | Smart recommendations |
| | Messenger bot for people without the app open | A social network only for this city |
| | Rate events with up to five stars | |
| | Feedback function | |
| | Evaluate feedback automatically and hand it to city staff | |
| | Chat and forums | |
| | Threads to talk about an event | |

## The concept we selected

The three ideas marked in bold became the core of the platform; the remaining "wow" ideas are the features around it.

| Pillar | What it means | Who it is for |
|---|---|---|
| **Events that find you** | Organisers tag events; profiles carry interests; the home page shows matches first, with a two-week calendar. | Karola, Evelin |
| **Groups, threads and chats** | Every event has comments, every interest can have a forum, and people can talk privately. | Evelin, Karola |
| **Moderation with an AI first pass** | A language model checks every post. Clear cases go straight through, doubtful ones go to a human moderator. Users can report content too. | Frederick |
| **Feedback loop to the city** | Star ratings and feedback are aggregated so planners see what works. | City staff |

### AI-assisted moderation

Frederick cannot read everything. The moderation concept puts a text-classification model (the team had a BERT-style model in mind) between the author and the public page:

```mermaid
flowchart TD
    U["User writes a comment or post"] --> AI{"AI moderator<br/>checks the text"}
    AI -- "no problem found" --> W["Published on the platform"]
    AI -- "possibly against the rules" --> M["Human moderator reviews"]
    R["Any user reports content"] --> M
    M -- "fine" --> W
    M -- "rejected" --> N["Author is notified"]
    M -- "serious or repeated" --> B["Account is blocked"]
```

Rules for this flow:

1. The AI never blocks a person. It only decides between "publish" and "ask a human". *(Tightened in this edition — the first draft let an automatic check lead straight to a block.)*
2. Every rejection produces a notification, so authors know what happened.
3. Moderators set the rules the AI works with and can see statistics about its decisions.
