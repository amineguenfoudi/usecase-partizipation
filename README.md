<p align="center">
  <img src="assets/logo.svg" width="380" alt="Partizipation logo" />
</p>

<h1 align="center">Usecase Partizipation</h1>

<p align="center"><strong>Your city, together.</strong><br/>
A concept for a city participation platform — from user research to UML.</p>

---

"Usecase Partizipation" is a product concept for a web platform on which the residents of a mid-sized city find events that fit them, organise themselves in interest groups, and talk to each other — with moderation that keeps the place safe for families and minors.

This repository is the documentation of that concept. It contains **no application code**: it covers the design-thinking process, the prototype, and the software design.

## The concept in 30 seconds

| | |
|---|---|
| **Problem** | Parents with little time and teenagers with few contacts do not hear about what happens in their city, and a plain information page does not connect them with anyone. |
| **Idea** | Events that find the user through interest profiles, with comments, forums and chats around them. |
| **Safety** | An AI model checks every post first; doubtful content goes to a human moderator. Only people block people. |
| **For the city** | Star ratings and feedback show planners what residents actually like. |
| **Form** | A responsive web app — no install needed. |

## Read it in order

| # | Phase | What is in it |
|---|---|---|
| 1 | [Discover](docs/01-discover.md) | Three personas with empathy maps: a single parent, a teenager, the city's IT administrator |
| 2 | [Define](docs/02-define.md) | How-Might-We questions, point-of-view statements, the idea in one paragraph |
| 3 | [Ideate](docs/03-ideate.md) | Now–How–Wow matrix, the selected concept, AI-assisted moderation |
| 4 | [Prototype](docs/04-prototype.md) | From paper sketch to wireframes for five screens, desktop and mobile |
| 5 | [System design](docs/05-system-design.md) | Use cases, domain model, sequence, state and activity diagrams |
| – | [Visual identity](docs/brand.md) | Logo, colours, type, voice |

## A first look

**Home screen** — calendar, suggested events, forums and chats ([all screens](docs/04-prototype.md)):

![Home wireframe](assets/wireframes/01-home.svg)

**Moderation flow** ([details](docs/03-ideate.md#ai-assisted-moderation)):

```mermaid
flowchart LR
    U["User posts"] --> AI{"AI check"}
    AI -- ok --> W["Published"]
    AI -- doubtful --> M["Moderator"]
    R["User report"] --> M
    M -- fine --> W
    M -- rejected --> N["Author notified"]
```

**Core of the domain model** ([full model](docs/05-system-design.md#domain-model)):

```mermaid
classDiagram
    direction LR
    CityEventPlanner --|> User
    User "1" -- "1" UserProfile
    CityEventPlanner "0..1" -- "0..n" Event : publishes
    User "0..n" -- "0..n" Event : joins
    User "0..n" -- "0..n" Forum : member of
    User "1..n" -- "0..n" Chat
    Event "1" *-- "0..n" Comment
    Forum "1" *-- "0..n" Post
    Chat "1" *-- "0..n" Message
    AiModerator "1" -- "0..n" Event : watches
    AiModerator "1" -- "0..n" Forum : watches
    AiModerator --> Moderator : escalates to
```

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── 01-discover.md        personas and empathy maps
│   ├── 02-define.md          problem framing
│   ├── 03-ideate.md          idea selection and concept
│   ├── 04-prototype.md       wireframes
│   ├── 05-system-design.md   UML models
│   └── brand.md              visual identity
└── assets/
    ├── logo.svg
    ├── personas/             persona avatars
    └── wireframes/           five screens, desktop + mobile
```

All diagrams are [Mermaid](https://mermaid.js.org) code blocks inside the Markdown files. GitHub renders them directly; to change one, edit the text.

## Open questions

- **Getting the first users.** The research left "how do we win Karola as a user?" unanswered. Schools, daycare centres and sports clubs are the obvious channels.
- **Identity checks.** Verifying identities at sign-up protects minors but raises the entry barrier and privacy questions.
- **Reaching people without an app.** E-mail digests are simple; a messenger bot reaches more people but depends on a third party.
- **Model quality.** The AI check needs German-language training data and a measured false-positive rate before it decides anything on its own.
- **Funding.** City budget or sponsoring. Selling user data was ruled out.

## About

The concept was developed in the winter term 2024/25 by a student team in a software-engineering course, using the city of Herne as the example. The personas are fictional.

This repository is a reworked edition: translated into English, given its own visual identity, with all diagrams redrawn as text and several modelling errors corrected (see the [change list](docs/05-system-design.md#changes-to-the-first-draft)). Course material and the original working board are not part of it.

Maintained by Amine Guenfoudi.
