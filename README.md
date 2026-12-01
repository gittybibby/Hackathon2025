# LinkUp 🧋

**Helping international students find their people, without the awkward small talk.**

🏆 **3rd Place, [MACATHON 2025](https://macathon-2025.devpost.com/)**

[![Java](https://img.shields.io/badge/Java-11%2B-orange?logo=openjdk)](https://openjdk.org/)
[![Devpost](https://img.shields.io/badge/Devpost-LinkUp-003E54?logo=devpost)](https://devpost.com/software/linkup-n7xmq6)
[![Demo video](https://img.shields.io/badge/Demo-YouTube-red?logo=youtube)](https://www.youtube.com/watch?v=idsCD1DEFxY)

[![LinkUp demo video](https://img.youtube.com/vi/idsCD1DEFxY/hqdefault.jpg)](https://www.youtube.com/watch?v=idsCD1DEFxY)

---

## Table of contents

- [The problem](#the-problem)
- [Our solution](#our-solution)
- [What's in this repo](#whats-in-this-repo)
- [How the matching works](#how-the-matching-works)
- [Project structure](#project-structure)
- [Running it locally](#running-it-locally)
- [Challenges we ran into](#challenges-we-ran-into)
- [What's next](#whats-next)
- [Team](#team)

---

## The problem

Our team met at MACATHON. We came from different backgrounds, and we had all felt lost when we started uni. Moving to Melbourne was exciting but also isolating. Orientation felt awkward, events were overwhelming, and real friendships took time to form.

We knew we weren't the only ones, so we built the tool we wished we'd had.

## Our solution

LinkUp is a **hybrid app and Bluetooth card system** that helps international students make meaningful connections in a casual, low-pressure way.

1. **Sign up** as a **mentor** (a student who's settled in) or a **mentee** (a student who's just arrived).
2. **Tell us about yourself**: your interests, background and hobbies.
3. **Get matched** with people who share your vibe, whether that's music, a language or bubble tea.
4. **Tap your card**: when nearby users activate their Bluetooth cards, you get a friendly nudge such as
   > 🧋 *"Yahye is down to grab coffee!"*

   No awkward icebreakers needed.

## What's in this repo

This repository holds the **Java prototype of LinkUp's core logic**, which we built and demoed during the hackathon. It runs as an interactive console app. The Bluetooth card was prototyped separately as a SolidWorks hardware model.

| Feature | Description |
|---|---|
| 📝 **Onboarding questionnaire** | Collects name, age, location, interests, background and role |
| 🔐 **Monash-only sign-up** | Registration is restricted to `@student.monash` emails |
| 🤝 **Matching algorithm** | Scores mentor–mentee compatibility and forms groups automatically |
| 👥 **Group management** | Each mentor leads a group of up to 5 mentees |
| 📊 **Role-based dashboards** | Mentees see their mentor and groupmates. Mentors see their groups and mentees |
| 💬 **Group messaging** | Mentors can message their groups, and unread counts are tracked per user |
| ⭐ **Mentor feedback & rewards** | Mentees rate their mentor from 1 to 5, and mentors earn reward points |

## How the matching works

`MatchingAlgorithm` gives every mentor–mentee pair a compatibility score:

| Signal | Points |
|---|---|
| Each shared interest | **+2** |
| Same background (country of origin or language) | **+3** |
| Same location | **+2** |

Then, for each mentor, unassigned mentees are ranked by score and the **top 5** join that mentor's group. Background gets the highest weight on purpose: someone who shares your home country or language is often the quickest way to feel at home.

```
===== ALL GROUPS =====

Group: LinkUp Group
Mentor: Mentor 1
Mentees:
- Mentee 1
- Mentee 3
- Mentee 4
- Mentee 6
- Mentee 7
```

## Project structure

```
src/
├── Main.java                    # Entry point and main menu
├── models/                      # Core data types
│   ├── User.java                #   Base user (profile, interests, background)
│   ├── Mentor.java              #   Leads groups and earns reward points
│   ├── Mentee.java              #   Joins a group and can rate their mentor
│   └── Group.java               #   Mentor + up to 5 mentees, with a message log
├── services/
│   └── MatchingAlgorithm.java   # Compatibility scoring and group formation
├── managers/                    # In-memory data and business logic
│   ├── UserManager.java         #   Registration, login, lookup
│   ├── GroupManager.java        #   Creating and querying groups
│   ├── ChatManager.java         #   Group messages and unread counts
│   └── DatabaseManager.java     #   In-memory store and sample data loader
├── dashboards/
│   ├── UserDashboard.java       # Mentee view
│   └── MentorDashboard.java     # Mentor view
└── questionnaire/
    └── UserQuestionnaire.java   # Interactive onboarding questions
Docs/
└── LinkUp Devpost.pdf           # Our hackathon submission write-up
```

```mermaid
classDiagram
    User <|-- Mentor
    User <|-- Mentee
    Group "1" o-- "1" Mentor : led by
    Group "1" o-- "0..5" Mentee : members
    MatchingAlgorithm --> UserManager
    MatchingAlgorithm --> GroupManager
    ChatManager --> GroupManager
    class User {
        +name, email, age
        +location, interests, background
    }
    class Mentor {
        +rewardPoints
        +receiveFeedback(points)
    }
    class Mentee {
        +mentorId
        +giveFeedback(mentor, points)
    }
    class MatchingAlgorithm {
        +calculateMatchScore(mentee, mentor) int
        +formGroups() List~Group~
    }
```

## Running it locally

**Requirements:** JDK 11 or newer.

```bash
git clone https://github.com/gittybibby/Hackathon2025.git
cd Hackathon2025

# Compile
javac -d out $(find src -name "*.java")

# Run
java -cp out Main
```

You can also open the folder in **IntelliJ IDEA** and run `Main`.

**Try this:**
1. Choose **4** to run the matching algorithm on the built-in sample data (3 mentors and 15 mentees).
2. Choose **1** to take the questionnaire and register as a mentor or mentee.
3. Choose **3** to log in with a sample account (for example `mentee1@student.monash`, any PIN) and view a dashboard.

> **Note:** This is a hackathon prototype. Data lives in memory and resets each run, and PINs aren't checked yet.

## Challenges we ran into

- **Real-time chat in Java.** We debated whether to use Socket.IO and how we'd integrate it into Java in the short time we had. In the end we built an in-memory group chat with unread tracking and left the real-time transport for later.
- **Splitting the work.** We had to agree quickly on how the questionnaire, matching, dashboards and chat would connect, then merge everyone's code into one working app.
- **Hardware iteration.** The Bluetooth card went through many SolidWorks revisions before we were happy with it.
- **The demo.** Filming and editing the demo video felt like running a Hollywood production in a few hours.

## What's next

- 💬 **A fully working, real-time chat** (WebSockets or Socket.IO) with persistent storage
- 🪪 **NFC on student ID cards**, so students don't need an extra card
- 🗄️ **A real database** to replace the in-memory store
- 🇦🇺 **Beyond Monash**: opening LinkUp to universities across Australia so students can find their community wherever they study

> Our mission is simple: **no student should feel alone in a new city.** With LinkUp, you'd be finding your home away from home.

## Team

| Name | Links |
|---|---|
| Yahye Qani | [GitHub](https://github.com/gittybibby) · [Devpost](https://devpost.com/gittybibby) |
| Btari Nadya Natasha | [Devpost](https://devpost.com/bnat0005) |
| Pragathi Ravi | [Devpost](https://devpost.com/prav0011) |

Built at **MACATHON 2025**, Monash University, Melbourne.
