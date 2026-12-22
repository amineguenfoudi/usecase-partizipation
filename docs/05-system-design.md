# 5 · System design — how does it hang together?

[← Prototype](04-prototype.md) · [Overview](../README.md) · Next: [Visual identity →](brand.md)

The second half of the project turned the concept into UML models. All diagrams here are written in [Mermaid](https://mermaid.js.org), so they render on GitHub and can be changed in a text editor. In the course the models were cross-checked for consistency: messages in the sequence diagrams and actions in the state and activity diagrams should correspond to operations in the class diagram.

Contents: [Use cases](#use-cases) · [Domain model](#domain-model) · [Sequences](#sequences) · [States](#states) · [Activity: joining an event](#activity-joining-an-event) · [Changes to the first draft](#changes-to-the-first-draft)

## Use cases

### Using the platform

```mermaid
flowchart LR
    planner(["City event planner"])
    user(["User"])
    planner -. "is a" .-> user

    subgraph Platform
        manage(["Manage events"])
        create(["Create event"])
        cancel(["Delete event"])
        publish(["Announce event"])
        join(["Join an event"])
        comment(["Write a comment"])
        report(["Report a comment"])
        rate(["Rate an event"])
    end

    planner --- manage
    manage -. "include" .-> create
    manage -. "include" .-> cancel
    manage -. "include" .-> publish
    user --- join
    user --- comment
    user --- report
    user --- rate
    rate -. "extend: only if not rated yet" .-> comment
```

### Moderating the platform

```mermaid
flowchart LR
    mod(["Moderator"])
    ai(["AI moderator"])

    subgraph Moderation
        rules(["Set AI rules"])
        stats(["View statistics"])
        review(["Review reported comments"])
        block(["Block user"])
        check(["Check new comments"])
        flag(["Report comment to moderator"])
    end

    mod --- rules
    rules -. "include" .-> stats
    mod --- review
    block -. "extend: guidelines violated" .-> review
    ai --- check
    flag -. "extend: violation suspected" .-> check
    flag --> review
```

## Domain model

Eleven classes. `User` is the centre; a `CityEventPlanner` is a user with the right to publish events. Events own their comments, forums own their posts, chats own their messages. The `AiModerator` watches events and forums and hands doubtful content to a human `Moderator`.

```mermaid
classDiagram
    direction LR

    class User {
        -userId: int
        -name: String
        -email: String
        -phone: String
        -friends: User[]
        -savedEvents: Event[]
        -joinedEvents: Event[]
        -savedForums: Forum[]
        -createdForums: Forum[]
        -chats: Chat[]
        -blocked: boolean
        -credentials: String
        +register(credentials: String) boolean
        +login() boolean
        +updateName(name: String) boolean
        +updateEmail(email: String) boolean
        +updatePhone(phone: String) boolean
        +addFriend(user: User) boolean
        +removeFriend(user: User) boolean
        +saveEvent(event: Event) boolean
        +removeEvent(event: Event) boolean
        +rateEvent(event: Event, stars: int) boolean
        +joinEvent(event: Event) boolean
        +leaveEvent(event: Event) boolean
        +saveForum(forum: Forum) boolean
        +removeForum(forum: Forum) boolean
        +createForum(forum: Forum) boolean
        +deleteForum(forum: Forum) boolean
        +reportForum(forum: Forum) boolean
        +writeComment(text: String, event: Event) boolean
        +writePost(text: String, forum: Forum) boolean
        +writeMessage(text: String, chat: Chat) boolean
    }

    class UserProfile {
        -profileId: int
        -userId: int
        -preferences: Preference[]
        +getPreferences() Preference[]
        +updatePreferences(preferences: Preference[]) boolean
        +cancelPreferenceUpdate() boolean
    }

    class CityEventPlanner {
        -createdEvents: Event[]
        +createEvent(event: Event) boolean
        +announceEvent(event: Event) boolean
        +deleteEvent(event: Event) boolean
    }

    class Event {
        -eventId: int
        -title: String
        -description: String
        -creator: User
        -tags: String[]
        -date: DateTime
        -maxParticipants: int
        -participants: User[]
        -ratings: int[]
        -comments: Comment[]
        -blacklist: User[]
        -cancelled: boolean
        +changeDetails(title: String, description: String) boolean
        +getDetails() String
        +addTag(tag: String) boolean
        +setMaxParticipants(count: int) void
        +setDate(date: DateTime) void
        +isDateReached() boolean
        +isFull() boolean
        +addComment(comment: Comment) boolean
        +removeComment(comment: Comment) boolean
        +reportComment(comment: Comment) boolean
        +sendConfirmationMail(text: String) boolean
    }

    class Comment {
        -commentId: int
        -event: Event
        -author: User
        -timestamp: DateTime
        -text: String
        -edited: boolean
        -reported: boolean
        +edit(text: String) boolean
    }

    class Forum {
        -forumId: int
        -title: String
        -tags: String[]
        -creator: User
        -admins: User[]
        -members: User[]
        -posts: Post[]
        -blacklist: User[]
        +updateTitle(title: String) boolean
        +addTag(tag: String) boolean
        +addAdmin(user: User) boolean
        +removeAdmin(user: User) boolean
        +addMember(user: User) boolean
        +removeMember(user: User) boolean
        +addPost(post: Post) boolean
        +removePost(post: Post) boolean
        +reportPost(post: Post) boolean
    }

    class Post {
        -postId: int
        -forum: Forum
        -author: User
        -timestamp: DateTime
        -text: String
        -edited: boolean
        -reported: boolean
        +edit(text: String) boolean
    }

    class Chat {
        -chatId: int
        -participants: User[]
        -messages: Message[]
        +addMessage(text: String, sender: User) boolean
        +deleteMessage(message: Message) boolean
        +reportMessage(message: Message) boolean
    }

    class Message {
        -messageId: int
        -chat: Chat
        -author: User
        -timestamp: DateTime
        -text: String
        -edited: boolean
        -reported: boolean
        +edit(text: String) boolean
    }

    class Moderator {
        -moderatorId: int
        -reportedComments: Comment[]
        -reportedPosts: Post[]
        -reportedUsers: User[]
        +reviewComment(comment: Comment) boolean
        +deleteComment(comment: Comment) boolean
        +reviewPost(post: Post) boolean
        +deletePost(post: Post) boolean
        +reviewForum(forum: Forum) boolean
        +deleteForum(forum: Forum) boolean
        +reviewUser(user: User) boolean
        +blockUser(user: User) boolean
        +deleteUser(user: User) boolean
        +setAiRules(rules: String[]) boolean
        +viewStatistics() String[]
    }

    class AiModerator {
        -aiModeratorId: int
        -rules: String[]
        +checkComment(comment: Comment) boolean
        +checkPost(post: Post) boolean
        +reportComment(comment: Comment) boolean
        +reportPost(post: Post) boolean
    }

    CityEventPlanner --|> User
    User "1" -- "1" UserProfile : has
    CityEventPlanner "0..1" -- "0..n" Event : publishes
    User "0..n" -- "0..n" Event : joins
    User "0..n" -- "0..n" Forum : member of
    User "1..n" -- "0..n" Chat : takes part in
    Event "1" *-- "0..n" Comment
    Forum "1" *-- "0..n" Post
    Chat "1" *-- "0..n" Message
    AiModerator "1" -- "0..n" Event : watches
    AiModerator "1" -- "0..n" Forum : watches
    AiModerator "0..n" --> "0..1" Moderator : escalates to
    Moderator "0..1" -- "0..n" Comment : reviews
    Moderator "0..1" -- "0..n" Post : reviews
    Moderator "0..1" -- "0..n" User : reviews
```

## Sequences

### A user interacts with an event

```mermaid
sequenceDiagram
    actor U as User
    participant E as Event
    participant C as Comment
    participant AI as AiModerator

    U->>E: saveEvent(event)
    E-->>U: true
    U->>E: joinEvent(event)
    E-->>U: true
    U->>E: writeComment(text, event)
    E->>C: addComment(comment)
    AI->>C: checkComment(comment)
    C-->>AI: true
    C-->>E: true
    E-->>U: true
    U->>E: rateEvent(event, stars)
    E-->>U: true
```

### Content is reported

Four kinds of reports reach the moderator. Depending on the review, the content is removed and its author is blocked or, in the worst case, deleted.

```mermaid
sequenceDiagram
    actor R as Reporting user
    participant M as Moderator
    participant A as Author
    participant C as Comment
    participant F as Forum
    participant P as Post

    R->>M: reportMessage(message)
    M->>A: reviewUser(author)
    A-->>M: violation confirmed
    M->>A: deleteUser(author)
    Note over A: account removed

    R->>M: reportComment(comment)
    M->>C: reviewComment(comment)
    C-->>M: violation confirmed
    M->>C: deleteComment(comment)
    Note over C: comment removed
    M->>A: reviewUser(author)
    A-->>M: violation confirmed
    M->>A: blockUser(author)

    R->>M: reportForum(forum)
    M->>F: reviewForum(forum)
    F-->>M: violation confirmed
    M->>F: deleteForum(forum)
    Note over F: forum removed

    R->>M: reportPost(post)
    M->>P: reviewPost(post)
    P-->>M: violation confirmed
    M->>P: deletePost(post)
    Note over P: post removed
    M->>A: reviewUser(author)
    A-->>M: violation confirmed
    M->>A: blockUser(author)
```

## States

### Life cycle of an event

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Open
    Open --> Full : participants = max
    Full --> Open : participants < max
    Open --> TakingPlace : date reached
    Full --> TakingPlace : date reached
    Open --> Cancelled : cancelled = true
    Full --> Cancelled : cancelled = true
    TakingPlace --> [*]
    Cancelled --> [*]

    Planning : Planning
    Planning : entry / setMaxParticipants
    Planning : entry / setDate
    Planning : entry / changeDetails
    Planning : entry / addTag
    Open : Open for registration
    Open : do / isFull
    Open : do / isDateReached
    Full : Fully booked
    Full : do / isFull
    Full : do / isDateReached
    TakingPlace : Taking place
```

### The application from a user's point of view

```mermaid
stateDiagram-v2
    [*] --> StartPage
    StartPage --> Registering
    Registering --> Login
    StartPage --> Login
    Login --> StartPage : access denied
    Login --> Browsing : access granted
    Browsing --> EventDetails
    EventDetails --> Browsing
    EventDetails --> Joining
    Joining --> EventDetails : leave event
    Joining --> Browsing : joined
    Browsing --> WritingComment
    WritingComment --> Browsing : check passed / publish
    WritingComment --> UnderReview : check failed / send to moderator
    Browsing --> UnderReview : comment reported
    UnderReview --> Browsing : no violation / publish
    UnderReview --> Blocked : violation / block user
    Browsing --> LoggedOut
    LoggedOut --> [*]
    Blocked --> [*]

    StartPage : Start page loaded
    Login : Login
    Login : exit / check credentials
    Browsing : Showing events and forums
    Browsing : entry / load preferences from profile
    Browsing : do / update preferences
    EventDetails : Viewing event details
    EventDetails : entry / update preferences
    Joining : Joining an event
    Joining : entry / isFull
    WritingComment : Writing a comment
    WritingComment : exit / AI check
    UnderReview : Moderator review
    LoggedOut : Logged out
```

## Activity: joining an event

```mermaid
flowchart TD
    start(( )) --> login["Log in"]
    login --> blockedCheck{"Account blocked?"}
    blockedCheck -- yes --> login
    blockedCheck -- no --> choose["Choose an event"]
    choose --> placeCheck{"Places left?"}
    placeCheck -- no --> choose
    placeCheck -- yes --> fork[/"in parallel"/]
    fork --> prefs["Update preferences"]
    fork --> details["View event details"]
    details --> register["Register"]
    prefs --> joinBar[/"both done"/]
    register --> joinBar
    joinBar --> mail["Send confirmation mail"]
    mail --> later{"Cancels later?"}
    later -- yes --> choose
    later -- no --> done((("joined")))

    details --> write["Write a comment"]
    write --> aiCheck{"AI check"}
    aiCheck -- "no problem" --> published["Comment is published"]
    published --> details
    aiCheck -- "possible violation" --> human{"Moderator review"}
    human -- "no violation" --> published
    human -- "violation" --> blocked["Account blocked<br/>pending preference update is discarded"]
    blocked --> stop((("blocked")))
```

## Changes to the first draft

The models above are a cleaned-up edition of the team's course diagrams. Structure and flows follow the originals; these points were corrected:

| # | First draft | This edition | Why |
|---|---|---|---|
| 1 | The human moderator *inherited* from the AI moderator. | The AI moderator *escalates to* a human moderator (association). | A person is not a kind of classifier. The two roles share no state. |
| 2 | Ratings were stored as a list of booleans. | Ratings are whole numbers from 1 to 5. | The concept and the prototype both promise five-star ratings. |
| 3 | Events could set a maximum number of participants but had no attribute to keep it. | `maxParticipants` is an attribute of `Event`. | `isFull()` needs something to compare against. |
| 4 | In the application state diagram, a failed automatic check led directly to a blocked account. | A failed check sends the comment to a moderator; only the moderator's decision blocks an account. | See the moderation rules in [Ideate](03-ideate.md#ai-assisted-moderation). |
| 5 | The AI moderator kept no rules, although moderators could set them. | `AiModerator` has a `rules` attribute. | `setAiRules()` needs a place to store them. |
| 6 | German identifiers with a few typos. | Consistent English identifiers. | Readability for a wider audience. |
