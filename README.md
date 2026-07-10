# My Space

My Space is a desktop social media application built in Java with JavaFX. Users can register and log in, create posts with public/private visibility, follow other people, message each other through DMs and group chats, and organize into communities. It was built as an OOP-focused university project, so the code is intentionally structured around classic design patterns (Singleton, Factory, Prototype, Strategy) rather than a real backend/database.

All data (users, posts, chats, communities) is persisted locally through Java object serialization into a `data/` folder that's created automatically on first run — there's no external database or server involved.

## Features

**Users**
- Registration and login
- Follow / unfollow, block / unblock (restricted users)
- "People you may know" suggestions based on mutual connections
- "Users you both follow" / "users who follow you both" lookups
- Username search with prefix matching (custom Trie)

**Posts**
- Create posts with public or private visibility (Strategy pattern controls who can view/repost)
- Like / unlike posts, repost public posts
- Comment on posts, reply to comments, react to comments/posts (Like, Love, HaHa, Sad, Angry)
- Tag other users in a post
- A "For You Page" feed with sorting by relevance (likes + reposts) or by date

**Chat**
- One-on-one direct messages
- Group chats with admins and members (add/remove members, promote/demote admins)
- Chat history persisted per conversation

**Communities**
- Create communities with visible/not-visible visibility
- Join/leave, view members, post inside a community
- Search communities by name prefix (Trie)

**Persistence**
- All entities implement `Serializable` and are saved/loaded from `data/*.dat` files via a small custom file I/O layer, so state survives across app restarts

## Tech Stack

- **Java 8** (JDK 1.8)
- **JavaFX** for the GUI (bundled with JDK 8)
- **Maven** for building
- Core Java collections (`HashMap`, `HashSet`, `ArrayList`) as the in-memory data store
- Java serialization (`ObjectInputStream` / `ObjectOutputStream`) for persistence
- A hand-written **Trie** for prefix search (users and communities)
- Design patterns: **Singleton** (repositories/services), **Factory** (`PostFactory`, `RegularUserFactory`), **Prototype** (deep-copying users when editing a profile), **Strategy** (public/private post visibility)

## Project Structure

```
com.mySpace
├── chat/            # Chat, Dm, GroupChat, Message, ChatController
├── communities/      # Community, CommunitiesRepository, CommunityServices, search
├── post/
│   ├── models/       # Post, Comment, Reactions
│   ├── repository/   # PostRepository (singleton, file-backed)
│   └── services/     # PostService, PostFactory, privacy strategies
└── user/
    ├── models/       # User, UserData, Gender
    ├── repository/   # UserRepository (singleton, file-backed)
    └── services/     # UserService, factories, search (Trie)

com.utils
├── filesIO/          # Generic read/write helpers for serialized data
└── gui/              # All JavaFX screens (WelcomeMenu, MainMenu, ChatGui, Fyp, ...)
```
## Running It

**Requirements:** JDK 8 (JavaFX ships with it, no separate install needed).

```bash
mvn clean install
mvn javafx:run
```

Or, from IntelliJ: open the project, let Maven resolve, then run `Main.java` (entry point launches `com.utils.gui.WelcomeMenu`).

On first run the app creates a `data/` folder next to the jar to store serialized users, posts, chats, and communities.

## Team & My Role

This was a group project built during my sophomore year at university, with a team of five students. My part was designing and building the **chat system** — the `Chat` base class, `Dm` and `GroupChat` implementations, and `ChatController` (chat creation/lookup, sending messages, and saving/loading chat data to disk).

## What I Learned

- Applying design patterns (Singleton, Factory, Prototype, Strategy) in a real codebase instead of just theory — and seeing where they actually simplify things vs. add ceremony
- Structuring a multi-package Java project so services, repositories, and models don't bleed into each other
- Working with Java serialization for lightweight persistence without a database
- Coordinating shared model classes (`User`, `Post`) across five people working on different features in parallel, and dealing with the merge conflicts and interface mismatches that come with that
- Building a JavaFX UI on top of a plain OOP domain layer
