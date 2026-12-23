# Usecase Partizipation

Ein Konzept für eine städtische Beteiligungsplattform: eine Web-App, auf der die Einwohner einer mittelgroßen Stadt (Beispiel: Herne) passende Veranstaltungen finden, sich in Interessengruppen organisieren und miteinander austauschen – mit einer Moderation, die die Plattform für Familien und Jugendliche sicher hält.

Diese Seite ist das ganze Projekt auf einer Seite, in der Reihenfolge, in der es entstanden ist: Nutzerverstehen, Problemdefinition, Ideenauswahl, Prototyp und UML-Entwurf. Es gibt keinen Anwendungscode.

**Inhalt**

1. [Nutzerverstehen](#1-nutzerverstehen) – Personas und Empathy Maps
2. [Problemdefinition und Ideenfindung](#2-problemdefinition-und-ideenfindung) – How Might We, Point of View, Brief an Oma
3. [Ideenauswahl](#3-ideenauswahl) – Now-How-Wow-Matrix, Papierskizze, KI-Moderation
4. [Prototyp](#4-prototyp) – fünf Wireframes, Desktop und Mobil
5. [Systementwurf](#5-systementwurf) – Klassen-, Use-Case-, Sequenz-, Zustands- und Aktivitätsdiagramme

---

## 1. Nutzerverstehen

Drei Personas stehen für die Menschen, für die die Plattform funktionieren muss: eine alleinerziehende Mutter mit wenig Zeit, eine Jugendliche, die sich mehr Freunde wünscht, und ein erfahrener IT-Administrator, der die Plattform moderiert.

### Personas

**Karola**, 36, Krankenschwester und alleinerziehende Mutter

![Persona Karola, Elternteil](assets/board/persona-karola.svg)

**Evelin**, 16, Schülerin

![Persona Evelin, Jugendliche](assets/board/persona-evelin.svg)

**Frederick**, 53, Senior IT-Administrator

![Persona Frederick, IT-Mitarbeiter](assets/board/persona-frederick.svg)

### Empathy Maps

Was jede Persona hört, sieht, sagt, tut, denkt und fühlt.

![Empathy Map Karola](assets/board/empathy-karola.svg)

![Empathy Map Evelin](assets/board/empathy-evelin.svg)

![Empathy Map Frederick](assets/board/empathy-frederick.svg)

---

## 2. Problemdefinition und Ideenfindung

Aus jeder Persona wurden Fragen abgeleitet, die die Plattform beantworten muss. Für Karola und Frederick mit der How-Might-We-Methode, für Evelin mit der Point-of-View-Methode. Unter jeder Frage stehen die Ideen aus dem Brainstorming.

### How Might We

![How Might We für Karola](assets/board/hmw-karola.svg)

![How Might We für Frederick](assets/board/hmw-frederick.svg)

### Point of View

![Point of View für Evelin](assets/board/pov-evelin.svg)

### Brief an Oma

Die Idee so einfach erklärt, dass sie jeder versteht.

![Brief an Oma](assets/board/letter-to-grandma.svg)

---

## 3. Ideenauswahl

Alle Ideen wurden in eine Now-How-Wow-Matrix einsortiert: *Now* ist bekannt und leicht umsetzbar, *How* ist originell, aber schwer umsetzbar, *Wow* ist originell und umsetzbar. Aus den Wow-Ideen wurde das Konzept: Die Einwohner organisieren sich in Gruppen mit ähnlichen Interessen, zu Veranstaltungen gibt es Threads, Chat und Foren, die Profile sind personalisiert und die Moderation ist automatisiert.

![Now-How-Wow-Matrix](assets/board/now-how-wow-matrix.svg)

### Erste Papierskizze

Der Low-Fidelity-Prototyp der Startseite: links die Veranstaltungen, rechts Foren und private Chats.

![Low-Fidelity-Prototyp auf Papier](assets/board/lofi-sketch.jpg)

### KI-Moderation

Alles, was ein Nutzer schreibt, läuft zuerst durch ein Sprachmodell. Unerwünschte Inhalte und Inhalte, die Nutzer melden, gehen an einen menschlichen Moderator; unproblematische Inhalte werden veröffentlicht.

<img src="assets/board/ai-moderation-flow.png" alt="Ablauf der KI-Moderation" width="520">

---

## 4. Prototyp

Fünf Wireframes, jeweils als Desktop-Seite und als mobile Browser-Seite.

**Hauptseite**

![Wireframe: Hauptseite](assets/board/wireframe-1-home.png)

**Event-Detailseite**

![Wireframe: Event-Detailseite](assets/board/wireframe-2-event-detail.png)

**Forum-Detailseite**

![Wireframe: Forum-Detailseite](assets/board/wireframe-3-forum-detail.png)

**Chat-Detailseite**

![Wireframe: Chat-Detailseite](assets/board/wireframe-4-chat-detail.png)

**Profilseite**

![Wireframe: Profilseite](assets/board/wireframe-5-profile.png)

---

## 5. Systementwurf

Die UML-Modelle der Plattform. Ein Klick auf ein Diagramm öffnet es in voller Größe.

### Klassendiagramm

Benutzer mit Profilen, die Veranstaltungsplaner der Stadt, Veranstaltungen mit Kommentaren, Foren mit Beiträgen, Chats mit Nachrichten sowie der menschliche Moderator und der KI-Moderator.

[![UML-Klassendiagramm](assets/board/uml-class.png)](assets/board/uml-class.png)

### Use-Case-Diagramme

**Funktionalität Website** – was Benutzer und die Veranstaltungsplaner der Stadt tun.

[![Use-Case-Diagramm: Website](assets/board/uml-usecase-website.png)](assets/board/uml-usecase-website.png)

**Funktionalität Moderation** – was der Moderator und der KI-Moderator tun.

[![Use-Case-Diagramm: Moderation](assets/board/uml-usecase-moderation.png)](assets/board/uml-usecase-moderation.png)

### Sequenzdiagramme

**Melden** – ein Benutzer meldet eine Nachricht, einen Kommentar, ein Forum oder einen Beitrag, und der Moderator prüft die Meldung.

[![Sequenzdiagramm: Melden](assets/board/uml-sequence-report.png)](assets/board/uml-sequence-report.png)

**Mit einer Veranstaltung interagieren** – speichern, Teilnahme anmelden, kommentieren und bewerten.

[![Sequenzdiagramm: Mit einer Veranstaltung interagieren](assets/board/uml-sequence-event.png)](assets/board/uml-sequence-event.png)

### Zustandsdiagramme

**Veranstaltung** – geplant, offen, voll, findet statt oder abgesagt.

[![Zustandsdiagramm: Veranstaltung](assets/board/uml-state-event.png)](assets/board/uml-state-event.png)

**Anwendung** – von der Startseite über den Login zu Veranstaltungen, Kommentaren und Teilnahme.

[![Zustandsdiagramm: Anwendung](assets/board/uml-state-app.png)](assets/board/uml-state-app.png)

### Aktivitätsdiagramm

**Teilnahme anmelden** – Login, Veranstaltung auswählen, freie Plätze prüfen, Teilnahme anmelden und kommentieren.

[![Aktivitätsdiagramm: Teilnahme anmelden](assets/board/uml-activity-join.png)](assets/board/uml-activity-join.png)

---

## Über das Projekt

Ein studentisches Teamprojekt aus dem Wintersemester 2024/25. Die Personas sind fiktiv. Gepflegt von Amine Guenfoudi.
