# Task Goblin
 
A tiny, no-frills web app for hoarding small tasks and goblin-sniping them whenever you find a spare pocket of time — the 10 minutes between a meeting ending and your brain giving up for the day.
 
No backend, no build step, no accounts. Just a pocket-sized web app that lives in `localStorage` and a goblin's instinct for grabbing something shiny and small.

*No actual goblins were consulted in the making of this app. Any resemblance to your own task-hoarding tendencies is purely coincidental.*
 
## Why this exists
 
Some tasks are too small to remember but too annoying to keep forgetting — reply to that email, update one line in a doc, cancel that subscription. The Task Goblin hoards them into time-sized pockets (5 min / 10 min / 20 min / 30 min / 1 hr) so that when you've got a window, you can grab a task that actually fits instead of staring at a todo list and closing the laptop.

This also exists because of https://orteil.dashnet.org/taskmaster/. As someone who (fortunately of unfortunately - you be the judge) learned JS by reading through the [Cookie Clicker ](https://orteil.dashnet.org/cookieclicker/) source code, Orteils' productivity tool "TaskMaster" was a direct inspiration, although it didn't quite fit my particular brain architecture - hence the Task Goblin.
 
## Features
 
- **Pocket-sized todo list** — every task gets filed under how long it'll take, not just *what* it is.
- **Pick-a-pocket view** — browse tasks by time bucket; cards show just a title, nothing more, so nothing feels heavier than it is.
- **Focus mode** — start a task and get a countdown timer for exactly the time you allotted it. Pause, stop, or mark it done.
- **Minimize & keep timing** — duck out of focus mode to browse other pockets while the timer keeps ticking in a small floating chip.
- **Customizable pocket sizes** — not everyone's "quick task" unit is the same; edit the bin durations in Settings.
- **Local-only storage** — everything lives in your browser's `localStorage`. Nothing is sent anywhere.
- **Backup & restore** — export your tasks to a JSON file, import them back later or on another device.

## Architecture
 
HTML, CSS, and vanilla JS, no frameworks, no dependencies, no build process.
 
## Running it locally
 
Just open `index.html` in a browser. That's it. No `npm install`, no server required.
 
## Backing up your tasks
 
⚠️ Your tasks only live in this browser's local storage — clearing site data, switching browsers, or moving to a new machine means starting over unless you back up. Use **Settings → Export backup** to download a JSON snapshot, and **Settings → Import backup** to restore it (here or anywhere else you've deployed the app).
 
## AI Disclaimer
 
To clear my conscience and position myself in the epidemic of AI-generated slop software, I feel the need to acknowledge that this project was in great part generated using Claude Sonnet 4.6 in medium effort (apart from minor architectural tweaks and the added `fun.js`). Here is the prompt :

```
I am tasking you to generate the web app described below.
It should be entirely static in order to deploy it to my github page (github.io) (so no fancy backend possible)

The context of the app is the following :

When I have some extra time at the end of a busy work day (say 10 minutes), I like to perform a small task that has been waiting to be completed for a while and that fits within that 10 min window. The problem is, I often forget these small tasks and end up leaving without getting them done until they accumulate.
The main functionality of the app is the following :

Let the user create tasks (like a todo list), and attribute each task to a "time needed" bin, so that the user can later pick the task fitting their alloted time (for example 5 min / 10 min / 20 min / 30 min / 1 h) and complete it.
The secondary functionalities are the following :

Let the user store their tasks locally (as local storage / cookies)
Let the user backup and re-load their tasks
Let the user highlight the task they are currently completing and monitor the time remaining on it with a countdown timer
Let the user see the list of tasks alloted to each bin (for example 5 min / 10 min / 20 min / 30 min / 1 h) so they can choose one to complete, but do not show much information about it (I think just a title card is sufficient)
The interface should not feel cluttered : this is a productivity tool to motivate me to do small tasks, so they should feel small when I see them
```