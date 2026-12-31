# What Is Meridian

*A schedule, an assistant and a clock for the Mac, in one place.*

---

## The idea

Most people run their days out of five apps: a calendar, a to-do list, a reminders app, a timer and, lately, a chatbot in a browser tab. Meridian is one app that does all of it, for anyone. A day planned one session at a time, a week that repeats, or both: every session can be one-off or repeating, and you can add either by just telling its AI, Sol.

Sol is the assistant built into Meridian. It can see your whole schedule, your tasks and your reminders, answer questions about them ("what's next?", "am I free Thursday afternoon?"), and change them when you ask, in your own words, typed or out loud. Everything it changes waits for your OK first. It can run on a model in the cloud or entirely on your own Mac.

Meridian is a Mac app for Apple Silicon on macOS 27. It runs from the menu bar and a main window, and it can be your desktop wallpaper and your screen saver.

---

## Home

The first page is a clock, and almost nothing else. The clock sits in the middle of the window, large and thin, in the face you choose (Futura by default). Under it is what you are doing now and what comes next, with a countdown to it. If a focus session is running, its line sits there too.

Around the clock:

- **Second clocks.** Add other cities and their times sit beside the main clock, with how far ahead or behind they are. In a narrow window they move underneath it.
- **Weather.** The current conditions and the day's high and low, in the bottom corner, with the date. Click it to switch between Celsius and Fahrenheit.
- **Inbox.** A button with your unread mail count, from Gmail or the Mac's Mail app.
- **Countdowns.** Cards you can drop anywhere on the page: "Summer break, 15 days." They keep clear of the clock.
- **Holidays and occasions.** On a holiday a small pill names it, and some occasions bring their own touch to the page: snow, a star, fireworks. Only when the animation is specific to the day; nothing generic.

The page can sit on a photograph instead of a plain colour. New installs start on a sunset.

---

## The schedule

The Schedule page has three views of the same days, switched from the rail on the side of the window.

**Calendar** is a month grid. Each day shows its sessions by colour and time, and a day that is exactly a rotation day collapses to a single strip that names its letter.

**Weekly** is the week as a timeline: seven columns, hours down the side, every session a block you can see the length of. You build the week by hand here:

- Click an empty slot to make a one-hour session there, or drag to draw one of any length, across several days at once if you like.
- Drag a session to move it; drag its top or bottom edge to change its length.
- Press Esc in the middle of a drag to let go of it without changing anything.
- Sessions never land on top of each other: Meridian refuses the overlap and says why.

**Daily** is one day as a list, with what is on now marked.

Editing a session that repeats asks which ones you mean: this one, this week's, or every one.

### Templates

A week, or a single day, can be saved as a template ("Exam week", "Saturday") and laid over any future week or day. Plan Your Week takes a pattern and writes it across whichever weeks you pick, as real sessions you can then edit one by one, rather than as an invisible repeating rule.

### Rotations

Some schedules do not follow the days of the week: a school on A to G days, shifts that run four on and three off, a cycle of training days. Meridian runs a rotation like that directly. You set the days of the cycle and what each holds, the weekdays it runs on, and the days off, and it writes the right one onto every day. Days can be skipped, and a rotation can be pushed or pulled a day when something closes. The week view names each day's letter, and stops naming it once a day has been rewritten as something else.

### Colours

Thirty-two colours, chosen to tell sessions apart at a glance, not the system's defaults.

---

## Tasks and look ats

Work comes in two kinds in Meridian.

A **task** is something with a due date and real work behind it: a report, an essay, a client proposal, revising for a test. Meridian asks how long it will take (or estimates it from what kind of task it is), then finds free time before the due date and proposes sessions for it, spread over the days you choose. The plan is shown on a timeline for you to confirm or change. If you fall behind, it plans the rest again.

A **look at** is the small stuff that belongs to something already on the schedule: "bring the slides" under Monday's team meeting, "annotate pages 30 to 50" under History. It hangs off that session, with no time of its own.

The Tasks page shows both, most urgent first, and a timeline of the planned work.

---

## Reminders

Reminders ring at a time, once or on repeat: every day, chosen weekdays, every second or third week. Each one keeps the time zone it was made in, so "call mom at 8" still means 8 at home when you travel.

**Medicine** is its own kind of reminder: a course with doses per day, times, and an end date, with a check for whether a dose was taken. Medicine always rings.

The Reminders page shows today, tomorrow and later as columns over a timeline of the day.

---

## Focus

The Focus page is a Pomodoro timer. Name what you are working on, set the work and break lengths and how many rounds, and start. Presets keep the combinations you use. Beside the timer is a notes pane for the session, with formatting and a timestamp button, kept with the session when it ends. The timer survives quitting the app or restarting the Mac.

---

## Notifications and alarms

Every kind of notification (schedule, reminders, tasks, sleep, focus) can be a **banner** or an **alarm**, chosen per category, with how long a banner stays.

**Banners** are Meridian's own, not the system's, so Focus modes cannot hide them. They size themselves to what they say and can carry buttons: snooze, done, listen.

**Alarms** are a window that stays on top of everything, on every desktop, until you answer it, and loop a real ringtone. You can use one of the system's ringtones or bring your own sound. Alarms stop by themselves after fifteen minutes.

How loud they are is set per kind and per output:

- **Headphones and Mac speakers** each have their own level, from 5% to 800%. The Mac's volume is raised toward it first, up to full, and the sound is amplified for whatever is left. A line under each says exactly what it will fire at right now.
- **Interrupt** pauses whatever is playing before the alarm rings, and starts it again when you answer, only if it was the alarm that paused it.
- **Never lowered, always put back.** Meridian never turns the volume down, and puts back whatever it raised when the sound ends.

**With the lid shut.** A small background helper wakes the Mac for alarms and holds it awake while they ring, so a closed laptop still wakes you. Notifications can also arrive after Meridian has been quit.

**Read notification** can say each banner out loud in Sol's voice.

---

## Sol

Sol is the assistant built into Meridian. It opens from the top bar, a keyboard shortcut, the menu bar, or by saying "Hey Sol".

**What it can do.** Sol reads your whole schedule, your tasks, look ats, reminders, rotations and countdowns, and can change any of them: "move dinner to 7", "block out Tuesday afternoon for the proposal", "I finished the report", "plan my essay", "remind me to call mom at 8 tomorrow". You can say it however it comes out; it is the quickest way into the whole app. It can also change settings, set up a rotation from a description, start a focus session, look things up on the web, read pictures and PDFs, and answer with the weather and the news.

**Nothing without your OK.** Every change Sol proposes appears as a card with what it will do, and happens only when you press Confirm. Told it is wrong, Sol checks again against your records rather than agreeing.

**Before the model.** Meridian reads what you type first. Plain questions it can answer itself ("what's next", "how long until lunch", "time in Tokyo") are answered instantly and offline, and plain changes are turned into a card directly. Everything else goes to Sol.

**Your choice of model.** Sol runs on Gemini, Claude, OpenAI, DeepSeek, Grok, Mistral, Groq or Doubao with your own key, or entirely on your own Mac through Ollama, where nothing you say leaves the machine. Keys are kept in the macOS Keychain.

**Overnight suggestions.** While you sleep, Sol looks over the coming day and may suggest a change, a clash fixed or a gap used, each with an Apply button. It suggests nothing when the day is fine.

### Voice mode

Sol can be talked to. Voice mode is in Sol's own window, with Sol's logo in the middle: light rises in it as you speak, dots go round while it thinks, and its rays move with its voice. You talk, Sol answers out loud, sentence by sentence while it is still writing, so it starts almost at once.

- **Hey Sol** opens it hands-free. It learns your voice from a few recordings.
- **Cut in** any time: start talking and Sol pauses. If you meant it, the turn is yours; if it was the room, Sol picks up where it stopped.
- **Echo cancellation** keeps Sol from hearing itself through the speakers.
- **Say goodbye**, or tell it to leave in any words, and the window closes.
- **Hearing** happens on the Mac too. What you say is written as you say it, then read once more at each pause by a stronger model, and mistakes are put right. The same ears write for you when you dictate into the message box.
- **Music** starts when you ask for it: Sol opens the app or the site, makes sure the song is playing, and closes its own window.
- **Voices** are neural voices that run on the Mac: Pocket TTS for English and six European languages, Supertonic for fifteen more, Matcha for Chinese, and Kokoro as a second choice for English and Chinese. Each language's engine and voice are picked in Settings, Sol, Voice, and each engine has its own volume, with a test in every language it reads.

### The morning check-in

Each morning Sol can tell you your day: what is due, the first thing on your schedule and how much there is, work planned for tasks, this morning's reminders, a summary of your email, and the headlines.

- **With the wake-up alarm on**, it is written five minutes before the alarm and spoken the moment you press Stop.
- **Without an alarm**, a banner offers it the first time you unlock the Mac after your wake time, with Listen or Show Text, until your first event or noon.

Either way, it pauses your music first and resumes it after. While it plays, a banner has a pause button and Show Text, which opens the whole check-in in the banner.

---

## Wallpaper, screen saver and menu bar

**Wallpaper.** Meridian can be your desktop: the clock, the next session and the weather, drawn behind your files and windows, over your own photograph, one of Meridian's, or your Mac's wallpaper. The buttons on it still work.

**Screen saver.** The same clock as a screen saver, over the wallpaper of whichever desktop you were on.

**Menu bar.** Meridian's mark sits in the menu bar. Clicking it opens a card with what is on now and next, a way to create a session, and quick access to everything else.

**Widgets** for the desktop and Notification Center show the day.

---

## Looks

- **Themes** for day and night, switched by time or with the system, and themes you make yourself. New installs start on Paper by day and Ember at night.
- **Fonts** for the clock and for the app, and a text size.
- **Liquid Glass** over a photograph, a plain theme colour everywhere else.
- **The window** has its own controls in a pill at the top, a rail of pages on the side that slides out on hover, and a minimum size so nothing runs out of it.

---

## Languages

Meridian is in thirty-one languages. Seven are built in (English, Simplified Chinese, Hindi, Spanish, Arabic, French, Bengali) and twenty-four more download when picked. Sol answers in the app's language, and voice mode listens and speaks it in every language that has a voice.

---

## Privacy and upkeep

- **Your data stays on your Mac.** Schedules, notes and chats are files in your own Library. Nothing is sent anywhere except to the AI provider you choose, and with Ollama not even that.
- **Secrets in the Keychain.** API keys and sign-ins are kept by macOS, not in a settings file.
- **Light on energy.** Meridian is built to sit open all day at the energy cost of an idle app.
- **Updates itself.** New versions download and install from Settings, quietly, with notes on what changed.
- **A suggestion box** in Settings sends ideas straight to the developer, one a day.

---

## Getting it

Meridian is free. The latest version is always at the releases page:
https://github.com/davidwang7723/Meridian/releases/latest

Open the downloaded file, drag Meridian to Applications, and the first time, allow it under System Settings, Privacy & Security, Open Anyway. It needs macOS 26 (Tahoe) or later and an Apple Silicon Mac.
