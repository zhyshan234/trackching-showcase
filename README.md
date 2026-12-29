# Trackching
 
**An offline personal finance tracker for Android, for people who want to see where their money goes without handing it to an online service.**
 
![Trackching home and categories screens](./assets/cover.png)
 
## At a glance
 
| | |
| --- | --- |
| **Platform** | Android 7.0 and newer |
| **My role** | Client, UI/UX designer and intern, in a project run like a small team |
| **Stack** | Kotlin Multiplatform, Compose Multiplatform, SQLDelight |
| **Releases** | Nine, up to version 1.3.2 |
| **Tests** | More than 900 automated tests, run on every pull request |
 
## The problem
 
I wanted a full picture of my money and how it moves. After a trip, a holiday or a month of workdays, I want to know what I spent it on.
 
Trackching puts cash flow first: what came in, what went out, and what it was for. It also covers the parts of everyday money that a plain expense list leaves out:
 
- **Money between people.** What you owe, what others owe you, and what you're only holding for someone.
- **Spending with a reason.** A trip or a holiday week is an event with its own total, across every category.
- **Privacy.** There is no account to create, no ads, and no server that stores your data.
 
It is also how I chose to learn the software development workflow for Android apps: by building something real.
 
## Screens
 
| Home | Events | Categories | IOUs |
| :---: | :---: | :---: | :---: |
| <img src="./assets/home.png" width="150" alt="Home screen with total balance, Heads up, running events and month totals"> | <img src="./assets/events.png" width="150" alt="Events screen with a workday, monthly bills, Christmas week and a Baguio trip, each with its own total"> | <img src="./assets/categories.png" width="150" alt="Categories screen with each category's share of spending"> | <img src="./assets/ious.png" width="150" alt="IOUs screen with money owed and the people who owe it"> |
| Balance, running events, and a Heads up box with what needs attention | What each trip, holiday, workday or monthly bill cost | Each category's share of spending, grouped by how easy it is to change | Who owes what, how much is paid, and what's overdue |
 
<sub>Illustrations of the app with sample names and amounts.</sub>
 
## What you can do with it
 
**Log everyday money**
- Add expenses, income and transfers on a keypad that can add and subtract.
- Set up repeating transactions, which wait for your OK on their due date.
- Search, filter, and undo a delete.
 
**See what a trip, a holiday or a workday cost**
- Give a trip, party or project its own dates. New expenses on those dates are tagged to it automatically, and you can change the event or pick none.
- Open an event to see its total and its spending by category.
- Repeat an event for things like monthly bills, with a new total each time, or reuse one for occasional plans like a date day.
- Set what today is, such as a workday, to tag the day's spending.
 
**Keep track of what's owed**
- Record what you owe, what you're owed and what you're holding, with payments and due dates.
- Follow card charges, installments, loans and the interest still ahead.
 
**Understand your spending**
- See a Heads up box for overdue payments, low accounts and unusual spending, worked out on the phone.
- Review any month, your savings rate, spending trends and net worth over time.
 
**Keep it private and usable**
- Lock the app, hide every amount with one tap, and back up to a file you control.
- Use it with TalkBack, which reads amounts out in words.
 
## How it works
 
```mermaid
flowchart TB
    subgraph shared["Shared module (Kotlin Multiplatform)"]
        UI["Screens<br/>Compose Multiplatform"]
        Logic["Money rules<br/>plain, tested Kotlin"]
        Ledger["Ledger<br/>one place for reads and writes"]
        DB[("SQLite<br/>through SQLDelight")]
        UI -->|"user actions"| Ledger
        Ledger -->|"live data"| UI
        UI --> Logic
        Ledger --> Logic
        Ledger <--> DB
    end
    subgraph android["Android side"]
        Work["WorkManager<br/>reminders, weekly backup"]
        Lock["Biometric<br/>app lock"]
        Files["File picker<br/>backup, restore, CSV"]
    end
    UI --> Lock
    UI --> Files
    Work --> Ledger
```
 
| Part | Choice | What it does here |
| --- | --- | --- |
| Language | Kotlin Multiplatform | Keeps screens and money rules in a shared module, ready for more platforms |
| Interface | Compose Multiplatform | Draws every screen, in dark and light themes |
| Database | SQLDelight on SQLite | Stores everything on the phone, with SQL checked at build time |
| Background work | WorkManager | Runs the daily reminder check and the weekly backup |
| Security | AndroidX Biometric | Unlocks with a fingerprint, face or screen lock |
| CI/CD | GitHub Actions | Builds and tests every pull request, and publishes signed releases from a tag |
 
## How it was built
 
The project ran like a small team's, with planned stories, acceptance criteria, pull requests and CI. I took the roles of client, UI/UX designer and intern.
 
| Phase | Focus | Stories |
| --- | --- | ---: |
| 0 | Project skeleton, CI and a first saved value | 4 |
| 1 | Transactions, accounts, categories, events and Home | 20 |
| 2 | Charts, reports, settings, backup and restore | 9 |
| 3 | Repeats, IOUs, credit and reminders | 21 |
| 4 | Visual redesign, transfer fees and daily interest | 22 |
| 5 | App lock, accessibility, speed, signing and v1.0 | 5 |
| 6 | Search, insights, in-app updates and a smaller app | 14 |
| 7 | Layout fixes, and a month in review for each tab | 13 |
| 8 | Android polish, deeper reports and automatic backup (39 done so far) | 41 |
 
## Known limits
 
- **Android only for now.** The shared module leaves room for other platforms, but none is built yet.
- **No sync between devices.** Moving to a new phone takes a phone-to-phone transfer or a backup file.
- **No bank connection.** Transactions are entered by hand, and amounts are in Philippine pesos only.
- **Interest is an estimate.** Daily interest can differ from the bank's own rounding by a few centavos.
- **Screens are checked by hand.** The automated tests cover the money rules and the database, not the interface.
 
© 2026 Zhyrel Shan Bangnan. All rights reserved.
 
