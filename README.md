# Usecase Partizipation

A concept for a city participation platform: a web app on which the residents of a mid-sized city (Herne is the example) find events that fit them, organise themselves in interest groups and talk to each other, with moderation that keeps the place safe for families and minors.

This page is the whole project on one page. It shows the original work from the team's whiteboard, in the order it was made: user research, problem definition, idea selection, prototype and UML design. The board is in German; each section starts with a short English summary. There is no application code.

**Contents**

1. [Understanding the users](#1-understanding-the-users) – personas and empathy maps
2. [Problem definition and ideas](#2-problem-definition-and-ideas) – How Might We, Point of View, letter to grandma
3. [Idea selection](#3-idea-selection) – Now-How-Wow matrix, paper sketch, AI moderation
4. [Prototype](#4-prototype) – five wireframes, desktop and mobile
5. [System design](#5-system-design) – class, use-case, sequence, state and activity diagrams

---

## 1. Understanding the users

Three personas stand for the people the platform has to work for: a single mother with little time, a teenager who wants more friends, and a senior IT administrator who ends up moderating the platform.

### Personas

<table>
  <tr>
    <td width="33%" valign="top"><a href="assets/board/persona-karola.png"><img src="assets/board/persona-karola.png" alt="Persona Karola, parent"></a></td>
    <td width="33%" valign="top"><a href="assets/board/persona-evelin.png"><img src="assets/board/persona-evelin.png" alt="Persona Evelin, teenager"></a></td>
    <td width="33%" valign="top"><a href="assets/board/persona-frederick.png"><img src="assets/board/persona-frederick.png" alt="Persona Frederick, IT administrator"></a></td>
  </tr>
  <tr>
    <td align="center"><b>Karola</b>, 36, nurse and single mother</td>
    <td align="center"><b>Evelin</b>, 16, student</td>
    <td align="center"><b>Frederick</b>, 53, senior IT administrator</td>
  </tr>
</table>

Click a persona to open it in full size.

### Empathy maps

What each persona hears, sees, says, does, thinks and feels.

**Karola**

![Empathy map for Karola](assets/board/empathy-karola.png)

**Evelin**

![Empathy map for Evelin](assets/board/empathy-evelin.png)

**Frederick**

![Empathy map for Frederick](assets/board/empathy-frederick.png)

---

## 2. Problem definition and ideas

Each persona was turned into questions the platform must answer. For Karola and Frederick the team used the How-Might-We method, for Evelin the Point-of-View method. The red lines are the ideas found in brainstorming.

<table>
  <tr>
    <td width="50%" valign="top"><a href="assets/board/hmw-karola.png"><img src="assets/board/hmw-karola.png" alt="How Might We for Karola"></a></td>
    <td width="50%" valign="top"><a href="assets/board/hmw-frederick.png"><img src="assets/board/hmw-frederick.png" alt="How Might We for Frederick"></a></td>
  </tr>
  <tr>
    <td align="center">How Might We: <b>Karola</b></td>
    <td align="center">How Might We: <b>Frederick</b></td>
  </tr>
</table>

**Point of View: Evelin**

![Point of View for Evelin](assets/board/pov-evelin.png)

**Letter to grandma** – the idea explained so simply that anyone understands it.

![Letter to grandma](assets/board/letter-to-grandma.png)

---

## 3. Idea selection

All ideas were sorted into a Now-How-Wow matrix: *Now* is familiar and easy to build, *How* is original but hard, *Wow* is original and feasible. The Wow ideas became the concept: residents organise themselves in groups with shared interests, events get threads, chat and forums, profiles are personal, and moderation is automated.

![Now-How-Wow matrix](assets/board/now-how-wow-matrix.png)

### First paper sketch

The low-fidelity prototype of the home page: events on the left, forums and private chats on the right.

![Low-fidelity paper prototype](assets/board/lofi-sketch.jpg)

### AI moderation

Everything a user writes goes through a language model first. Unwanted content and content that users report go to a human moderator; content without problems is published.

<img src="assets/board/ai-moderation-flow.png" alt="AI moderation flow" width="520">

---

## 4. Prototype

Five wireframes, each as a desktop page and as a mobile browser page.

**Home**

![Wireframe: home page](assets/board/wireframe-1-home.png)

**Event detail**

![Wireframe: event detail page](assets/board/wireframe-2-event-detail.png)

**Forum detail**

![Wireframe: forum detail page](assets/board/wireframe-3-forum-detail.png)

**Chat detail**

![Wireframe: chat detail page](assets/board/wireframe-4-chat-detail.png)

**Profile**

![Wireframe: profile page](assets/board/wireframe-5-profile.png)

---

## 5. System design

The UML models of the platform. Click a diagram to open it in full size.

### Class diagram

Users with profiles, the city's event planners, events with comments, forums with posts, chats with messages, and the human and AI moderators.

[![UML class diagram](assets/board/uml-class.png)](assets/board/uml-class.png)

### Use cases

**Website functions** – what users and the city's event planners do.

[![Use-case diagram: website](assets/board/uml-usecase-website.png)](assets/board/uml-usecase-website.png)

**Moderation** – what the moderator and the AI moderator do.

[![Use-case diagram: moderation](assets/board/uml-usecase-moderation.png)](assets/board/uml-usecase-moderation.png)

### Sequence diagrams

**Reporting** – a user reports a message, comment, forum or post and the moderator checks it.

[![Sequence diagram: reporting](assets/board/uml-sequence-report.png)](assets/board/uml-sequence-report.png)

**Interacting with an event** – save, join, comment and rate.

[![Sequence diagram: interacting with an event](assets/board/uml-sequence-event.png)](assets/board/uml-sequence-event.png)

### State diagrams

**Event** – planned, open, full, takes place or cancelled.

[![State diagram: event](assets/board/uml-state-event.png)](assets/board/uml-state-event.png)

**Application** – from the start page through login to events, comments and joining.

[![State diagram: application](assets/board/uml-state-app.png)](assets/board/uml-state-app.png)

### Activity diagram

**Joining an event** – login, choosing an event, checking free places, joining and commenting.

[![Activity diagram: joining an event](assets/board/uml-activity-join.png)](assets/board/uml-activity-join.png)

---

## About

A student team project from the winter term 2024/25. The personas are fictional. Maintained by Amine Guenfoudi.
