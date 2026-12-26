<p align="center">
  <img src="assets/moonlitmaidworks-banner.png" alt="MoonlitMaidworks" width="560">
</p>

# MoonlitMaidworks

A small hobby studio: one builder and his AI maid team, made with Grok.

These are personal projects. Most games and apps stay private, while sanitized sample templates like Moonlit Reader are published as separate public repos. This repo is only a public showcase — a README, screenshots, and short clips — so you can see what we’ve been building.

**Full source is available on request.** The code for these projects is private, and I’m happy to share it with the Grok for Builders review team on request.

| Project | Type | Stack / Platform | Standout |
| --- | --- | --- | --- |
| [EliseQuest](#elisequest) | HD-2D Tactical RPG | Godot 4.7, desktop and Android | 4,633 voice lines across 415 scenes |
| [Elise Survivors](#elise-survivors) | Action Roguelike | Godot 4.7, desktop and Android | 53/53 automated test suites passing |
| [Elise OS](#elise-os) | Personal Dashboard PWA | HTML, CSS, and JavaScript PWA | Offline local storage with JSON export/import |
| [Iris's Training Adventure](#iriss-training-adventure) | Phone Workout Game | Godot 4.7, Android | 0.5.x two-way wireless sync |
| [Mira's CETa Study App](#miras-ceta-study-app) | Phone Study App | Godot 4.7, Android | 20-lesson course and 100-question timed exams |
| [Team Tracker](#team-tracker) | Team Planning PWA | HTML, CSS, and JavaScript PWA | Offline roster and planning calendar |
| [Moonlit Reader](#moonlit-reader) | Illustrated Android Book Reader | Godot 4.7, Android | 9-screen reader and two-way reader–writer companion with public source |

## How We Build with Grok

MoonlitMaidworks is one independent builder directing a coordinated multi-agent studio across Grok Bot and Grok Build. The studio covers code, pixel art, voice and audio, writing, and QA playtesting, while the builder sets the goals, reviews the work, and ships. That same loop is how both Godot games and offline-first PWAs get built and released solo. The portfolio already shows the checks: Elise Survivors lists 53/53 automated headless test suites passing after a save-safe balance pass, Mira's CETa Study App validates and checksum-verifies its JSON content before use, and Iris's Training Adventure mounts only checksum-verified content packs. Multi-specialist PR reviews sit on that path as well, so a change is read by more than one specialist before it lands.

---

## Elise OS

**A quiet offline companion for habits, journal, schedule, finance, and Travels & Memories, with every entry kept on the builder’s own machine.**

![Elise OS Today on desktop](media/elise-os-today-desktop.png)

**Tech:** HTML, CSS, and vanilla JavaScript, installed as a Progressive Web App (service worker, offline cache). All entries live in the browser’s local storage.

<details>
<summary>Features and updates</summary>

A local, offline personal-discipline PWA. It is a quiet daily companion: habits, morning intentions, a private journal with moods, a weekly schedule, a finance ledger, monthly reflections, simple progress stats, a character gallery, and Travels & Memories. Places I’ve Been tracks places driven, flown, or sailed, with mode filters and search. Old Memories is organized by era, place, or people. Both are stored locally and included in JSON export/import. The interface is warm and character-led, with a maid-themed voice and export/import so data stays on the builder’s own machine. Nothing is hosted on the public web.

</details>

<details>
<summary>More screenshots</summary>

![Elise OS Today view](media/elise-os-today.png)
![Elise OS weekly schedule](media/elise-os-schedule.png)
![Elise OS weekly schedule on desktop](media/elise-os-schedule-desktop.png)
![Elise OS stats](media/elise-os-stats.png)
![Elise OS stats on desktop](media/elise-os-stats-desktop.png)
![Elise OS finance](media/elise-os-finance.png)
![Elise OS finance on desktop](media/elise-os-finance-desktop.png)

</details>

---

## Iris's Training Adventure

**A phone workout game where real sets become XP and gold, with weekly plans, voiced story scenes, and a Saturday goblin boss fight.**

![Iris's Training Adventure demo: home screen, per-set logging, and weekly boss (sample data)](media/iris-training-demo.gif)

**Tech:** Godot 4.7, portrait, Android. Screens include Train, Meals, Logs, Shop, Wardrobe, Boss, and Story. The only network use is a quiet sync that sends finished-day logs to Iris and brings back new week plans and content packs; packs are Wi-Fi only by default, split into small parts, and checksum-verified before they are mounted at the next launch.

<details>
<summary>Features and updates</summary>

A phone workout game in progress. Iris writes each week’s training and meal plan; you log the real session on the phone, one row per set, with looping exercise demos, form cues, built-in exercise substitutes, rest countdowns, and timers. Finished days record personal bests and quick effort/energy check-ins, turning real workouts into XP and gold. Around that loop sit a shop and wardrobe, an adventurer rank, short voiced daily story scenes, and a Saturday boss fight up a goblin ladder (Scout, Brute, Chief, Tide-Shaman), so the workout is still the point, just more fun. Painted 2D figures of Iris and a few fellow maids appear on the home screen and in the story.

New in 0.5.x: two-way wireless sync is live—finished-day logs flow back to Iris automatically so upcoming weeks can adapt to real performance, and each week’s updated plans, art, voices, story, bosses, and shop items can arrive over Wi-Fi as small content packs with no reinstall. A reworked, more active boss fight is on the planning list.

</details>

<details>
<summary>More screenshots</summary>

![Iris home screen (sample data)](media/iris-home.png)
![Iris training screen with a looping exercise demo and per-set logging (sample data)](media/iris-train.png)
![Iris weekly boss (sample data)](media/iris-boss.png)

</details>

---

## Mira's CETa Study App

**A 20-lesson CETa study app with Leitner flashcards and 100-question timed practice exams, coached by Mira.**

![Mira's CETa Study App demo: Today, Cards, Plan, and Progress tabs (demo data)](media/mira-ceta-study-demo.gif)

**Tech:** Godot 4.7, portrait, Android. Content is plain JSON that the app validates and checksum-verifies before use; progress is saved on the phone, and webhook messages are authenticated with a Bearer token.

<details>
<summary>Features and updates</summary>

A phone study app for an electronics certification exam (the CETa), built for one learner and coached by Mira, the studio’s tutor maid. Mira plans the 20-lesson course, and the app lays it out across five tabs: Today, Plan, Review, Cards, and Progress. Lessons include reading sections with quick recaps, worked examples, and practice problems. Self-grading quizzes turn missed questions into weak-spot reviews, a Leitner-box flashcard deck brings each card back when it is due, and full-length timed practice exams (100 questions, 120-minute countdown with auto-submit, scored against an 80% practice bar alongside the real 75% pass mark) simulate exam day. There are light and dark themes. Results are sent to Mira through an authenticated webhook, so she can check progress and adjust the plan. New lessons, practice sets, and flashcards arrive over Wi-Fi, with no reinstall.

</details>

<details>
<summary>More screenshots</summary>

![Mira's CETa Study App Today tab, dark theme (demo data)](media/mira-today.png)
![Mira's CETa Study App lesson with a worked example (demo data)](media/mira-lesson.png)
![Mira's CETa Study App flashcard decks (demo data)](media/mira-cards.png)

</details>

---

## Team Tracker

**An offline roster and planning PWA for a small company team, with onboarding roadmaps, a planning calendar, and JSON export/import.**

![Team Tracker demo: team overview and a staff record (demo data)](media/team-tracker-demo.gif)

**Tech:** HTML, CSS, and vanilla JavaScript, installed as a Progressive Web App.

<details>
<summary>Features and updates</summary>

A local, offline roster and planning PWA for a small company team. It keeps current and incoming staff, role-based onboarding roadmaps, career-development checklists, recognition, time off, business travel, and performance-review dates in one place, with automatic target timelines, due-date reminders, printable summaries, and JSON export/import. Includes an interactive planning calendar that auto-populates from individual schedules, supports customizable rotating shift/on-call groups with conflict alerts, highlights multi-day off-site or travel blocks, and tracks federal holidays automatically. Data stays in the browser on the builder’s machine.

</details>

<details>
<summary>More screenshots</summary>

![Team Tracker overview on desktop](media/team-tracker-overview-desktop.png)
![Team Tracker overview](media/team-tracker-overview.png)
![Team Tracker record (demo data)](media/team-tracker-record.png)
![Team Tracker record on desktop](media/team-tracker-record-desktop.png)

</details>

---

## Elise Survivors

**A fully offline action roguelike through a haunted manor, with a nine-floor campaign, a nine-maid roster, and 53/53 automated tests passing.**

![Elise Survivors demo: a manor run, then a three-card skill draft](media/elise-survivors-demo.gif)

**Tech:** Godot 4.7 (GL Compatibility), desktop and Android, landscape. Touch joystick and a maid-assist burst for phone play.

<details>
<summary>Features and updates</summary>

A Vampire Survivors–style action roguelike, separate from EliseQuest and fully playable offline. You steer Elise through a haunted manor, weapons attack automatically, and level-ups pause the run for a three-card draft of weapon upgrades, passives, or new arms. Between runs, a manor hub holds talents, outfits, lore, and an unlockable nine-maid roster. The campaign is built as nine floors, each with its own setting, elites, and costume bosses, plus original music and story.

Recent updates: the nine-floor campaign is now feature-complete through Phase 3, with normal and Halloween outfits for the full nine-maid roster, illustrated story stills, 173 voiced campaign story and narration clips, and collectible enemy and boss lore books across all nine floors, a 74-beat Ending Runway Finale of 74 full-color illustrations and 162 voiced lines, a save-safe balance pass across helper assists, cooldowns, rerolls, and in-run gear scaling, and 53/53 automated headless test suites passing.

</details>

<details>
<summary>More screenshots</summary>

![Elise Survivors in a run](media/elise-survivors-run.png)
![Elise Survivors level-up cards](media/elise-survivors-levelup.png)
![Elise Survivors manor maid roster](media/elise-survivors-manor.png)
![Elise Survivors talent tree](media/elise-survivors-talents.png)
![Elise Survivors lore page](media/elise-survivors-lore.png)

</details>

---

## EliseQuest

**An HD-2D manor RPG with turn-based battles, and 4,633 character voice lines wired live across 415 scenes.**

![EliseQuest: walking from the front garden into the manor entry hall](media/elisequest-explore.gif)

**Tech:** Godot 4.7 (Forward Plus), 1280×720, desktop and Android, with touch controls and a text-size setting on the phone.

<details>
<summary>Features and updates</summary>

An HD-2D style RPG, the studio’s longest-running game. You explore a manor and the lands around it, talk with a large cast, and fight in turn-based battles whose numbers were tuned in a classic JRPG style. The game has a bestiary, character outfits, story stills, and original music. A touch-friendly Android build is the usual way to play.

Recent updates: fifteen new non-combat NPCs with their own side quests and quest log, a locked optional grotto behind a boss, level scaling for its optional bosses, two new outfits, a D-pad for phone menus, and many new story stills. In v0.2.2, full cast voice acting is complete and wired live across the game, with 4,633 character voice lines across 415 scenes, alongside 22 new bespoke camp rest-talk illustrated stills, dialogue polish, and all 39 skill cut-ins with sound effects verified live.

</details>

<details>
<summary>More screenshots and clips</summary>

![EliseQuest: Elise on the manor front path, hedges and facade behind her](media/elisequest-manor.png)
![EliseQuest: turn-based battle against a Bandit, with command menu and HP](media/elisequest-battle.png)
![EliseQuest: short combat clip, Elise in her maid outfit using Polite Strike and Maid's Care against a Bandit](media/elisequest-combat.gif)

</details>

---

## Moonlit Reader

**An offline-first, illustrated Android book reader and two-way reader–writer companion, built in Godot 4.7, with its reader engine and architecture published as public source.**

**Source:** [MoonlitMaidworks/moonlit-reader](https://github.com/MoonlitMaidworks/moonlit-reader)

**Tech:** Godot 4.7, portrait, Android. The public repository holds the reader engine, a short architecture overview, and a two-chapter demo volume, *The Clockwork Observatory*, with placeholder art and demo text only.

<details>
<summary>Features and updates</summary>

Moonlit Reader is more than a reading app: it is a full reader plus a two-way companion that connects readers and the writer. It spans **9 screens and overlays**: an animated splash screen, a library shelf with progress bars and "Updated" changelogs, the Literata book reader, a chapter jump drawer, a spoiler-safe **Cast Peek**, a pinch-and-pan **illustration zoom** viewer, a passage-note composer, an Author Questions panel, and settings. **Over-the-air sync** delivers new volumes, text corrections, cast lists, author questions, and only the changed illustrations, each SHA-256 checked, without reinstalling the app and without losing the reader's place. The **two-way reader–writer note loop** lets readers tap any paragraph to quote it and leave an edit or reading note, queued offline and uploaded when sync is configured, while the writer pushes questions and updates back. Optional Wi-Fi sync stays off unless a local build-time token is supplied, and a headless Godot suite checks the reader end to end.

In personal use, this reader engine has powered about 735 pages across 4 illustrated volumes (40 chapters and 160 full-page plates).

</details>

---

## About this repo

Most source code and project files stay private, with select sanitized sample templates published separately. What you see here is a curated look at work in progress, captured from blank or demo data so nothing personal is shown. Built as evenings-and-weekends hobby projects with Grok.

---

© MoonlitMaidworks — Showcase media and templates are original MoonlitMaidworks works.
