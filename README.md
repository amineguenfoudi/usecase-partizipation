<h1 align="center">Usecase Partizipation</h1>

<p align="center">Eine Web-Plattform für Herne, auf der Eltern und Jugendliche Veranstaltungen finden und sich in Gruppen zusammentun. Der Entwurf, vom Nutzerprofil bis zum UML-Diagramm.</p>

<p align="center">
  <a href="#1-nutzer-verstehen">Nutzer verstehen</a> ·
  <a href="#2-probleme-und-ideen">Probleme und Ideen</a> ·
  <a href="#3-ideen-auswählen">Ideen auswählen</a> ·
  <a href="#4-prototyp">Prototyp</a> ·
  <a href="#5-systementwurf">Systementwurf</a>
</p>

## Worum es geht

Karola ist Krankenschwester im Schichtdienst und möchte wissen, welche Veranstaltungen es für ihren fünfjährigen Sohn gibt. Evelin ist 16 und wünscht sich mehr Freunde. Frederick ist IT-Administrator und muss dafür sorgen, dass auf der Plattform nichts steht, was Kinder nicht sehen sollen.

Für diese drei haben wir eine Plattform entworfen. Hier steht der Entwurf in der Reihenfolge, in der er entstanden ist. Programmcode gibt es nicht.

## Was die Plattform können soll

- Einwohner organisieren sich selbst in Gruppen mit ähnlichen Interessen.
- Zu jeder Veranstaltung gibt es Threads, dazu Chats und Foren.
- Veranstaltungen lassen sich mit bis zu 5 Sternen bewerten. Die Stadt sieht, was ankommt.
- Jeder Nutzer hat ein Profil, nach dem die Plattform Veranstaltungen vorschlägt.
- Ein Sprachmodell prüft jeden Beitrag, bevor er erscheint. Zweifelsfälle gehen an einen Moderator.

## 1. Nutzer verstehen

Drei Personas stehen für die Menschen, die die Plattform nutzen oder betreiben.

### Personas

![Persona Karola, Elternteil](assets/board/persona-karola.svg)

![Persona Evelin, Jugendliche](assets/board/persona-evelin.svg)

![Persona Frederick, IT-Mitarbeiter](assets/board/persona-frederick.svg)

### Empathy Maps

Was jede Persona sieht, hört, sagt und tut, und was sie dabei denkt und fühlt.

![Empathy Map Karola](assets/board/empathy-karola.svg)

![Empathy Map Evelin](assets/board/empathy-evelin.svg)

![Empathy Map Frederick](assets/board/empathy-frederick.svg)

## 2. Probleme und Ideen

Aus jeder Persona haben wir Fragen abgeleitet, die die Plattform beantworten muss. Bei Karola und Frederick mit der How-Might-We-Methode, bei Evelin mit der Point-of-View-Methode. Unter jeder Frage stehen die Ideen aus dem Brainstorming.

### How Might We

![How Might We für Karola](assets/board/hmw-karola.svg)

![How Might We für Frederick](assets/board/hmw-frederick.svg)

### Point of View

![Point of View für Evelin](assets/board/pov-evelin.svg)

### Brief an Oma

Die Idee in Worten, die auch die eigene Großmutter versteht.

![Brief an Oma](assets/board/letter-to-grandma.svg)

## 3. Ideen auswählen

Alle Ideen kamen in eine Now-How-Wow-Matrix. *Now* ist bekannt und leicht umzusetzen, *How* ist originell und schwer umzusetzen, *Wow* ist originell und umsetzbar. Das Konzept besteht aus den Wow-Ideen.

![Now-How-Wow-Matrix](assets/board/now-how-wow-matrix.svg)

### Erste Papierskizze

Die Startseite auf Papier, gezeichnet am 6. November 2024. Links stehen die Veranstaltungen, rechts Foren und private Chats.

![Papierskizze der Startseite](assets/board/lofi-sketch.jpg)

### KI-Moderation

Jeder Kommentar und jeder Beitrag läuft zuerst durch ein Sprachmodell (BERT). Unerwünschte Inhalte gehen an einen Moderator, ebenso alles, was Nutzer melden. Lehnt der Moderator einen Inhalt ab, wird der Verfasser benachrichtigt. Alles andere erscheint auf der Website.

<img src="assets/board/ai-moderation-flow.png" alt="Ablauf der KI-Moderation" width="520">

## 4. Prototyp

Fünf Seiten als Wireframe, jede für den Desktop und für den mobilen Browser.

**Hauptseite**

![Wireframe der Hauptseite](assets/board/wireframe-1-home.png)

**Event-Detailseite**

![Wireframe der Event-Detailseite](assets/board/wireframe-2-event-detail.png)

**Forum-Detailseite**

![Wireframe der Forum-Detailseite](assets/board/wireframe-3-forum-detail.png)

**Chat-Detailseite**

![Wireframe der Chat-Detailseite](assets/board/wireframe-4-chat-detail.png)

**Profilseite**

![Wireframe der Profilseite](assets/board/wireframe-5-profile.png)

## 5. Systementwurf

Die UML-Diagramme der Plattform. Ein Klick öffnet ein Diagramm in voller Größe.

### Klassendiagramm

Elf Klassen: Benutzer und Nutzerprofil, der Veranstaltungsplaner der Stadt, Veranstaltung und Kommentar, Forum und Beitrag, Chat und Nachricht, Moderator und KI-Moderator.

[![UML-Klassendiagramm](assets/board/uml-class.png)](assets/board/uml-class.png)

### Use-Case-Diagramme

**Website.** Benutzer melden sich zu Veranstaltungen an, schreiben und melden Kommentare und geben Bewertungen ab. Der Veranstaltungsplaner der Stadt erstellt und löscht Veranstaltungen.

[![Use-Case-Diagramm Website](assets/board/uml-usecase-website.png)](assets/board/uml-usecase-website.png)

**Moderation.** Der Moderator legt die Regeln für die KI fest, prüft gemeldete Kommentare und sperrt Nutzer. Der KI-Moderator prüft Kommentare und meldet Verdachtsfälle.

[![Use-Case-Diagramm Moderation](assets/board/uml-usecase-moderation.png)](assets/board/uml-usecase-moderation.png)

### Sequenzdiagramme

**Melden.** Ein Benutzer meldet eine Nachricht, einen Kommentar, ein Forum oder einen Beitrag. Der Moderator prüft die Meldung, löscht den Inhalt und sperrt oder löscht den Verfasser.

[![Sequenzdiagramm Melden](assets/board/uml-sequence-report.png)](assets/board/uml-sequence-report.png)

**Mit einer Veranstaltung interagieren.** Ein Benutzer speichert eine Veranstaltung, meldet sich an, kommentiert und bewertet sie.

[![Sequenzdiagramm Veranstaltung](assets/board/uml-sequence-event.png)](assets/board/uml-sequence-event.png)

### Zustandsdiagramme

**Veranstaltung.** Geplant, offen oder voll, danach findet sie statt oder wird abgesagt.

[![Zustandsdiagramm Veranstaltung](assets/board/uml-state-event.png)](assets/board/uml-state-event.png)

**Anwendung.** Von der Startseite über den Login zu Veranstaltungen, Kommentaren und zur Anmeldung.

[![Zustandsdiagramm Anwendung](assets/board/uml-state-app.png)](assets/board/uml-state-app.png)

### Aktivitätsdiagramm

**Teilnahme anmelden.** Login, Veranstaltung auswählen, freie Plätze prüfen, anmelden, kommentieren.

[![Aktivitätsdiagramm Teilnahme anmelden](assets/board/uml-activity-join.png)](assets/board/uml-activity-join.png)

## Über das Projekt

Studentisches Teamprojekt aus dem Wintersemester 2024/25. Die Personas sind erfunden. Gepflegt von Amine Guenfoudi.
