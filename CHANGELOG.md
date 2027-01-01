# Meridian — Changelog

Version history. For an overview of what the app is, see [whatismeridian.md](whatismeridian.md).

## v1.2.0

- Initial window now opens at the full visible screen size instead of a fixed small default.
- Countdowns are now deleted by tapping the card to reveal a small "Delete" pill above it, replacing the old drag-to-trash icon.
- Pomodoro page redesigned with a cleaner, more modern Apple-style look.
- Replaced the left sidebar with a floating row of dots that morph along a subtle arc into labelled Liquid Glass pills on hover, with the hovered pill smoothly enlarging.

---

## v1.3.0

- Redesigned all four in-app date pickers with a custom modern Apple-style mini calendar: smoothly rounded corners, today shown in blue text, selected day in a filled accent-color circle, animated month transitions. The compact variant pops the same calendar open in a popover.
- Tightened the Weekly/Calendar mode toggle in the Calendar view sidebar so it matches the size and vertical position of its counterpart in the Weekly view.
- Pomodoro page split into two halves — existing timer and setup UI live on the left, with a new rich text Notes panel on the right.
- Notes panel features a font family picker pulling from every font installed on the user's Mac, a font size picker, bold / italic / underline toggles that glow blue when active, a four-way alignment segmented control, a Stamp button that inserts a timestamped marker, and a notes-written counter.
- Notes can be exported as a Microsoft Word `.doc` file.
- At every Pomodoro break, a notification asks how the user is feeling about the current task; tapping it opens a check-in modal with a 1–5 mood scale and a free text field. Check-ins are optional, non-blocking, and auto-dismiss when the break ends.
- At the end of all cycles, a session-complete summary sheet appears asking what the user accomplished, with a live preview of a "trophy card" showing task name, total duration, cycles, notes count, mood timeline from all break check-ins, and the accomplishment quote.
- The trophy card can be exported as a JPG via `ImageRenderer` (Save to disk or Share via the system share sheet).
- Added a `ProcessInfo.beginActivity` wrapper with `.userInitiated` and `.latencyCritical` options around the Pomodoro session so macOS doesn't App-Nap the timer when the app sits in another desktop, is hidden, or backgrounded — keeps the countdown and notifications precise.

---


## v1.4.0

- **Email detail view layout fixed** — the header strip ("< Back | Email") now appears as a compact 50px strip at the very top of the sheet rather than floating in the middle. Fixed by using a `Color.frame` base with `.overlay(alignment: .topLeading)` and hardcoded heights, bypassing a SwiftUI VStack centering bug on macOS 26.
- **Email detail redesigned** — AI Reply Draft section moved to the top of the email view so it's immediately accessible. Generation is now manual-only (click Generate); the body loads without auto-consuming AI tokens.
- **AI Reply Draft prompt field** — a text field below the "AI Reply Draft" header lets you type optional instructions before generating ("keep it short", "be firm but polite"). Instructions are appended to the AI prompt at generation time.
- **AI Reply Draft multi-provider support** — the email reply generator now respects whichever AI provider is configured in Settings (Gemini, OpenAI, Claude, DeepSeek, Grok, Mistral, Groq, Doubao) instead of always hitting Gemini. Generation errors are now surfaced in red text instead of failing silently.
- **AI chat can send email replies** — the AI chat now supports a `send_email` action. Ask the AI to reply to any email in your inbox and it will draft the reply in natural language, then show a blue confirmation card with a body preview and a "Send Reply" button. Clicking it calls GmailManager to actually send the reply. The inbox context now includes thread IDs so the AI can correctly thread replies.
- **Desktop widgets** — three macOS Tahoe widgets ship in the new `MeridianWidgetsExtension.appex` and appear in the system widget gallery:
  - *Pomodoro* (small) — live countdown ring with WORK/BREAK label, task name, and cycle progress; uses `Text(timerInterval:)` for a smooth per-second countdown without forcing per-second timeline reloads.
  - *Current Session* (medium) — the active schedule block ("NOW") with time range and "ends in" countdown, plus a "NEXT UP" preview of the next block.
  - *Homework & Reminders* (large) — pending reminders and assignments sorted by date, with overdue items called out in red with an "OVERDUE" badge.
- **App Group snapshot pipeline** — the main app writes a `widget_snapshot.json` to the shared `the shared group` container every second; the widget extension reads it via `WidgetSnapshotStore` and reloads its timeline at meaningful boundaries (pomodoro segment end, block end, next block start) instead of on a fixed interval.
- **Widget build pipeline fixed** — `build.sh` now compiles the widget extension with `-Xlinker -e -Xlinker _NSExtensionMain` so the appex boots through Foundation's `NSExtensionMain` entry point. Without this, the system registered the widget but every chronod spawn crashed with `ExtensionFoundation` "Unrecognized extension type", so the widgets never showed up in the gallery despite the build technically succeeding.
- **Accordion title bar** — the standard macOS title bar is replaced with a custom pop-out strip. In windowed mode the title bar is hidden entirely; hovering within 24pt of the top edge causes the window to grow upward by 28pt, revealing a Liquid Glass (`NSVisualEffectView`, `.titlebar` material) strip with the real traffic-light buttons. Moving the cursor away collapses it. Content never shifts — the SwiftUI host is pinned to a fixed baseline inside a `TitleBarContainer` so only the top edge of the window moves. In full-screen mode, standard macOS auto-hiding chrome is restored (traffic lights appear on cursor-to-ceiling as normal).

## v1.6.0

- **Local model support via Ollama** — Ollama is now a first-class AI provider alongside Gemini, OpenAI, Claude, and the rest. Select it in the AI provider sheet, type the name of any model you have pulled locally (`llama3.2`, `mistral`, `gemma3`, `qwen3:4b`, etc.), and all AI chat features — including the full action system — run entirely on-device with no API key and no data leaving the machine. Falls back to `llama3.2` if the model field is left blank.
- **Reasoning model compatibility** — `<think>…</think>` blocks produced by reasoning models (Qwen3, DeepSeek-R1, and others) are now stripped from responses before they reach the action parser or the chat UI, preventing parse failures and keeping the conversation view clean.
- **Widget debugger entitlement** — added `com.apple.security.get-task-allow` to the widget extension entitlements so Xcode can attach its debugger to the widget process during development. Stripped automatically in Release/Archive builds.

## v1.7.0

- **Notification sounds fixed** — notifications now reliably play their chosen sound. Three problems were fixed: (1) the sound picker was a system `Picker` that rendered invisibly against the app's custom-themed background, so it couldn't be selected — replaced with a themed `Menu` dropdown; (2) picks weren't being reproduced audibly; (3) the real cause — on some machines the system *alert-sound* channel (used by `NSSound`, Core Audio's `AudioServicesPlaySystemSound`, **and** the sound macOS attaches to a delivered `UNNotification`) truncates built-in `/System/Library/Sounds` files to a click, while the same files play full and clear through `afplay`. So Meridian now delivers notifications silently and plays the sound itself by spawning `afplay`, for the Settings preview, for delivered notifications, and for the looping alarm alike. Requires the unsandboxed build (`ENABLE_APP_SANDBOX = NO`) so `afplay` can read the system sounds.
- **Test Notification button** — added alongside "Test Alarm" in Settings → Notifications to preview a real banner + sound end-to-end.
- **No more overlapping block notifications** — for back-to-back blocks (no break), the current block's end time equals the next block's start time. The "Ending in 5 mins" suppression check used a strict `> end` comparison, so it never triggered in that exact case and you'd get an "Ending in 5 mins" banner immediately covered by the next block's "Coming up in 5 mins" banner. Changed to `>= end` so a block starting exactly when the current one ends counts as "next starts soon" — now only the "Coming up in 5 mins" notification fires.
- **Redesigned alarm window** — alarm-style notifications no longer use the bare system `NSAlert` panel. They now show a themed card (light/dark + accent color) with a pulsing/ringing alarm icon, the title/message, and a full-width "Dismiss Alarm" button. Reminder alarms also get a "Delete Reminder" button, and the deadline-task "submit" alarm gets a "Complete" button.
- **Per-category notification controls** — each notification category (Pomodoro, Sleep, Schedule, Reminders, …) now has an on/off switch in Settings in addition to its Notification/Alarm style. Pomodoro **pause/resume** notifications are now always a standard banner (never the alarm modal), regardless of the Pomodoro category's style.
- **Tasks page** — assignments moved out of Reminders into a dedicated **Tasks** page (new sidebar item between Schedule and Pomodoro) with a checklist. Creating a task forks two ways: **① Plan a session** opens the schedule-block planner (Select Weeks supported); the resulting block appears in the Weekly/Calendar schedule, visually distinguished with a **"Do it"** button that jumps to Pomodoro with the task name filled and the cycle count suggested from the time left in the session (`round((sessionEnd − now) / (work + break))`, with a "make work/break shorter" warning when even the closest count overruns). Finishing a full pomodoro run — or deleting the session block — auto-completes the task. **② Duration + deadline** fires two alarm-only pops: at `deadline − (duration + 10 min)` ("start now") and at `deadline − 10 min` ("submit", with a Complete button). Completing a task checks it off and removes it after ~1s.

## v1.8.3

- **AI Assistant redesigned** — the chat now feels like a native, premium panel. The floating window is a borderless squircle (26pt continuous corners, hairline border, its own shadow) instead of a utility window; there's a close button in the header; the header buttons (saved chats, dock/undock, API key, clear, close) are uniform circular chips. The prompt bar is a fully rounded capsule with the send button embedded inside it, and it grows up to 5 lines — **Shift+Enter inserts a newline, Enter sends**. The empty state got a gradient sparkles medallion, a friendlier headline, and tappable capsule suggestion chips that fill the input.
- **Saved chats sidebar** — a `sidebar.left` toggle in the header opens a chat-history sidebar with a New Chat button, one row per conversation (titled from the first message), tap-to-switch, and hover-to-delete. Conversations persist to `~/Library/Application Support/Meridian/ai_chats.json`, so chats survive app restarts (previously the chat wiped itself 60 seconds after closing). Opening the sidebar grows the floating window *outward* (leftward, animated) rather than squeezing the chat; the docked panel widens from 380 to 560.
- **Streaming responses** — replies now render token-by-token as the model generates them, via real SSE streaming in a new `AIStreamClient` that speaks all three wire formats: Gemini (`streamGenerateContent?alt=sse`), Anthropic (`content_block_delta`), and OpenAI-compatible deltas (OpenAI, DeepSeek, Grok, Mistral, Groq, Doubao, Ollama). If a provider ignores the stream flag, the client falls back to parsing the whole body as a normal response.
- **Stop button** — while the AI is generating, the send button becomes a stop button that cancels the network request. Partial text is kept in the chat and in conversation history, but actions are never executed from a half-finished response. Switching or clearing chats mid-generation abandons the stream entirely so a late reply can't land in the wrong conversation.
- **Chat lag + double-send fixed** — markdown is now parsed once per message and cached (it used to re-parse every message on every keystroke); chat bubbles are `Equatable` so unchanged rows skip re-rendering; the input field keeps its text in its own view so typing no longer re-renders the message list. Double-sends are gone: the input uses `.onSubmit` (the old `onCommit` also fired on focus loss), clears the field *before* dispatching, and a 0.3s guard drops any duplicate submit.
- **Floating chat re-themes live** — the standalone AI window used to snapshot the theme when opened, staying light after switching to Onyx until closed and reopened. Its root view now recomputes the theme from observed app state, so display-mode and accent changes apply instantly.
- **Window can be shortened from the bottom edge again** — the accordion title bar's fixed-height baseline constraint out-prioritized AppKit's user-drag resize priority (510, `NSLayoutPriorityDragThatCanResizeWindow`), which silently blocked all vertical edge-drags while width resizing worked fine. The constraint now sits at priority 499, so drags win and the strip-reveal layout is unchanged.
- **Title-bar hover zone extended** — the pop-out traffic-light strip's hot zone now reaches 40pt *above* the window top, so overshooting the edge while reaching for the resize arrows no longer collapses the strip and yanks the edge away from the cursor.
- **Menu bar "Add Assignment" → "Add Task"** — the status-item menu entry now jumps to the Tasks page and opens the task-creation sheet (the same one as the + button, now driven by a shared `showTaskCreateSheet` app state so the menu can trigger it).
- **`make_release.sh` architecture picker** — after the version prompt, the release script asks which Macs to build for: 1) Apple Silicon, 2) Intel, 3) Universal (default). It passes `ARCHS`/`ONLY_ACTIVE_ARCH=NO` to xcodebuild, names the DMG accordingly (`Meridian_v1.8.3_Universal.dmg`), and prints the actual CPU support via `lipo -archs` at the end.

---
## v1.9.0

- **App-wide hover feedback** — every custom button in the app (~195 of them) now reacts to the mouse through a shared `HoverLightenStyle`: in Bright mode hovering darkens the button 10%, in Onyx it brightens 6%, and clicking changes nothing. The style reads the live theme, so flipping display modes flips the hover direction instantly. Buttons whose fills are too faint for the standard shift (the pomodoro − / + steppers, Inbox, Countdown, Save current, the calendar day copy/delete pair, the email Back button) run a 2.2× strength multiplier; the AI toggle and the notes Export button deepen their accent tint on hover instead. Tappable cards that aren't buttons (schedule block rows, the notes pickers) get the same treatment via a `HoverRowEffect` modifier, and the Weekly/Calendar view toggles show a soft gray area on the un-selected segment when hovered.
- **Countdown cards are Liquid Glass pills** — the Home page countdowns swapped their flat card for a native macOS 26 `glassEffect` capsule that refracts the wallpaper, brightens and grows 4% on hover, and pins its color scheme to the app theme (dark system + Bright theme used to render an opaque gray blob). The whole pill is now clickable/draggable — hits used to register only on the text, which also made the tap-to-delete button appear unreliable.
- **Real HTML email rendering** — opening an email from the Inbox now renders the actual `text/html` body in an embedded WebKit view: the sender's fonts, colors, layout, images (scaled to fit), and working links, which open in your default browser. The email window grew to 780×820 with a shorter header, scrolling works across the email (wheel events pass through to the page scroll), plain-text-only emails fall back to the old text view, and the AI reply draft still reads the plain-text version.
- **Calendar quality-of-life** — copy a day once, paste it onto as many days as you like (the clipboard used to clear after one paste); pasting now *replaces* anything that overlaps the incoming blocks (one-time blocks are deleted, weekly blocks are skip-marked for just that date) instead of stacking duplicates. The month grid finally fills the window's full height (a hidden 100pt filler strip is gone), day cells render as many block chips as their height allows instead of a hardcoded 4 before "+N more", and the sidebar's + button floats in the bottom corner instead of hovering 90pt up.
- **Pomodoro notes: AI in the assistant, not a purple button** — the purple AI button and its prompt bar are gone from Session Notes. Instead the main AI assistant gained an `add_pomodoro_note` action: ask it to jot something down and a timestamped note lands in the notes panel, whether or not the Pomodoro page is open (notes state is now a shared singleton, and closed-panel writes go straight into the stored RTF).
- **Pomodoro notes toolbar rebuilt** — one row: font, size, B/I/U, alignment, Stamp, Export. The font-family picker is now a real button that pops a native menu — the old SwiftUI menu washed out the icon and frame colors, collapsed its own label, and only part of the chip was clickable. The size stepper got a divider between its up/down arrows, the alignment buttons got individual chip frames, the picker shows "System" consistently (it used to silently flip to the raw internal font name on first touch), and Stamp no longer wraps to two lines.
- **Plan Your Week: Templates removed** — the sidebar is just Sun–Sat now; the Templates toggle, save-as-template, and template list are gone.

## v1.10.0

- **Widgets stopped going blank** — the "blank" widgets were never blank: macOS was falling back to `placeholder(in:)`, which returned invented sample data hardcoded to the stock blue accent, and then rendered it with placeholder redaction — so it came out as gray skeleton bars in the wrong color. The placeholder now returns your real last-known snapshot and all three widgets render `.unredacted()`, which makes the fallback indistinguishable from a normal render; the countdown even keeps ticking through it. A snapshot the widget can't decode now falls back to the last accent the app wrote (mirrored into the shared App Group defaults) instead of reverting to blue.
- **Widget timelines stop expiring** — chronod's log showed the real cause behind the fallback: timelines were running `timelineExhausted` while reload requests came back `Throttling additional refresh request`, leaving nothing valid to draw. Timelines now default to a `.never` policy and only ask for a reload at a moment the content genuinely changes — a paused pomodoro holds a single entry forever, a running one ends on an entry sitting exactly on the segment end (so a denied reload shows a finished timer, not an empty box), the session widget carries three hours of minute entries, and the list widget wakes only at the next due date. Roughly an order of magnitude fewer reload requests.
- **Widget performance** — one shared provider used to emit up to 1000 per-second entries for *every* widget, which is what made the Pomodoro widget lag and all three flash blank when a session started. Each widget now has its own cadence (the ring steps ~100 times per segment, the session widget lands on minute boundaries, the list redraws on change) and each entry carries only the data that widget actually draws. Reloads are split per widget kind, so a pomodoro tick no longer rebuilds all three, and the fingerprints that gate them now include block times and item text — edits that used to be missed entirely.
- **Pomodoro ring drains instead of filling** — the widget ring now starts full and empties counterclockwise as the segment runs down, matching the ring in the app. It was inverted.
- **Widgets appear in the gallery after an update** — the launch-time registration check only asked "is the extension registered?", and it always was; the stale part was chronod's cached widget list. It now also refreshes that cache once per installed build, keyed on the extension's build timestamp so rebuilding the same version number still counts. Once per install, never on an ordinary launch.
- **Pause / resume show an in-app toast** — macOS was suppressing the notification banner while still letting the sound through, so pausing made a noise with nothing on screen. Meridian now draws its own notification strip: a floating panel in the top-right that fades in, dismisses itself after 3.5s, and — unlike the alarm window — never runs a modal session.
- **No alarm when a session starts** — pressing Start no longer fires an alert; you're looking straight at the timer. Every later alarm is unchanged, including the one that pulls you back to work when a break ends.
- **Presets start the session** — clicking a pomodoro preset now starts it immediately instead of only filling in the fields, using the preset's name as the task if you haven't typed one. Delete moved out of the chip's button, so removing a preset can't start a timer.
- **Timers survive modal alarms** — every alarm window runs a modal session, and the app's timers were scheduled in the default run-loop mode, which doesn't fire during one. The pomodoro countdown, the widget snapshot, and the menu bar clock all froze for as long as an alarm sat on screen, silently drifting the session late. All three now run in `.common` mode.
- **Menu bar hover** — the ⏰ hover panel now uses a hit area spanning the full height of the menu bar. The status button is a couple of points shorter than the bar, so a pointer slammed to the top edge of the screen landed above it and never registered.
- **New Countdown text is visible in Onyx** — the title and description fields had their text color hardcoded to near-black, invisible against the dark field.

## v1.10.1

- **OAuth proxy no longer leaks a personal subdomain** — the Google auth proxy (a Cloudflare Worker that holds the client secret so it never ships in the app) lived on a `workers.dev` subdomain named after the developer. That name was hardcoded in the binary and sent on every Google sign-in. The Cloudflare account subdomain was renamed to a neutral one; the app now points at `scheduleapp-auth.meridian-app.workers.dev`. Nothing personal ships in the shipped binary's network calls anymore.
- **Auth proxy is gated with a shared token** — the worker URL is public (it ships inside the app), so the `/exchange` and `/refresh` endpoints were callable by anyone who read the binary and could be used to burn the app's Google quota. Every call now carries an `X-App-Token` header that the Worker checks against its `APP_SHARED_SECRET` with a constant-time compare; anything without it gets a 401 before any Google request. This blocks automated abuse of the endpoint — the client secret itself was never reachable from the app to begin with.

## v1.10.2

- **Email reply drafts respect your Ollama model** — general chat, pomodoro notes, and email replies all read the same AI provider and key, but the "AI Reply Draft" builder had its own copy of the request logic that mishandled Ollama: it ignored the model you picked (always requested the `llama3.2` default), passed the model name as a bogus `Authorization` header, and could falsely fail with "No API key configured" even though Ollama needs none. It now mirrors the chat exactly — uses your selected model and skips auth for local providers — so all three AI features behave identically across every provider, cloud or local.

## v1.10.4

- **The app no longer carries a personal email** — every build is code-signed, and a signing certificate embeds its owner's email address and Apple Team ID into the app, where anyone can read them with `codesign -dvvv`. Meridian is now signed under a developer account created solely for the project, so the signature carries that account's identity instead of a personal one. Nothing in the shipped app points back to the developer personally.
- **Widgets share data again** — an earlier build tried to strip the identity by signing *ad-hoc* (no certificate at all). That does remove the identity, but macOS only grants an App Group container to an app signed by a real team, so the widgets silently rendered empty: the app kept writing its snapshot and the sandboxed widget was never permitted to read it. Signing under the new account restores a real team, so the shared container works and the widgets show live data again. The App Group moved with the new team, and it only ever held a regenerated snapshot, so there is nothing to migrate.

## v1.10.5

- **The app's internal identifiers no longer carry a personal name** — the bundle identifier, the widget's identifier, the shared App Group and the three widget IDs all began with a personal first name, which anyone could read straight out of the app. They're now named after the app instead. Nothing about this is visible while using Meridian; it just means the app no longer announces who wrote it.
- **Your settings survive the rename** — macOS files an app's preferences under its bundle identifier, so renaming it would normally make every saved setting read back empty: AI provider keys gone, Gmail disconnected, homework list and pomodoro state wiped. Meridian now copies all of it across automatically the first time the new build launches. Your schedule, reminders, tasks, calendar blocks and AI chats were never at risk — those live in files that aren't tied to the identifier.
- **Widgets need re-adding once** — the widget IDs changed as part of the rename, so any widget already on your desktop or in Notification Center goes blank and has to be removed and added again. One-time, and only for this update.

## v1.10.6

- **The last trace of the old name is gone** — v1.10.5 renamed the app's internal identifiers but still had to keep one reference to the old name, because the routine that carried your settings across needed it to know where to look. That routine has done its job and has been removed, so nothing anywhere in the app refers to the old identifier now.
- **Upgrading from v1.10.4 or earlier?** Four things need setting up once more: your AI provider key, the Gmail connection, the homework list and the pomodoro timer's saved settings. Those were filed under the app's previous identifier and don't follow it to the new one. Everything else is untouched — your schedule, reminders, tasks, calendar blocks and AI chat history were never tied to the identifier and carry over exactly as they were.

## v1.10.7

- **Signed under the developer's own account** — Meridian is now code-signed by the account the project is published from, rather than the separate one set up earlier. Nothing changes in how the app behaves; it only affects whose certificate the app carries. macOS will still ask for the one-time approval on first launch.
- **Widgets need re-adding once more** — the shared container the app and its widgets use is tied to the signing account, so changing accounts moves it. Any widget on your desktop or in Notification Center will go blank until you remove and re-add it. Nothing else is affected: your schedule, reminders, tasks, homework, AI keys, Gmail connection and chat history all stay exactly as they are.

## v1.11.0

- **Notifications are drawn by Meridian now, not by macOS** — schedule, sleep and pomodoro alerts used to be handed to the system, which then decided on its own whether to actually show them. Focus modes, the per-app alert style and "is the app in front right now" all silently suppressed the banner while the sound still played, so you'd hear a notification and see nothing. Meridian draws its own panel instead, so a notification that fires is a notification you see. Alarms are unchanged.
- **A notification you can actually read** — the panel fades in with a large title in your accent colour, then smoothly unrolls downward to reveal the description, sized to the text so a long note gets the room it needs without leaving a half-empty box for a short one. Body text is pure white on Onyx and pure black on the light theme. Every banner now stays for a full 5 seconds.
- **Sessions tell you when they end** — a "Session ended" notification joins the existing "Coming up in 5 mins", "Starting now!" and "Ending in 5 mins".
- **No more double notifications at a handover** — when one session ends as another begins, the two used to talk over each other. Now the incoming session always wins: if the next one starts within five minutes of the current one finishing, the "Session ended" notice is dropped, and a back-to-back handover drops the "Ending in 5 mins" too. You get one clear message per moment instead of two competing ones.
- **Every upcoming session gets its warning** — only the single nearest session was ever checked, so when two started within five minutes of each other the second one's "Coming up in 5 mins" was skipped entirely. All upcoming sessions are now checked independently.
- **Short sessions stop contradicting themselves** — a session of five minutes or less would announce it was ending five minutes before it had started. Those now send only their start notification.
- **A session's notes arrive with it** — the note used to be a second notification sent in the same instant as the start, which meant it replaced the start banner before you could read it. Both now share one notification.
- **Pomodoro tells you it started** — pressing Start now confirms it. Start, Pause and Resume are always banners and never the looping alarm, since you are looking straight at the app when they fire.

## v1.11.1

- **Overlapping sessions can't be created any more** — only one of the ways to add a block actually checked for a clash, and the check it used only caught blocks with the *same name and the same start time*. Two differently named sessions sitting on top of each other went straight in, and then fired their notifications over one another. Every route now checks: both editors, both "new block" sheets, calendar imports and the AI. Blocks that merely touch — one ending exactly as the next begins — are still allowed.
- **Imports say what they skipped** — bringing in a calendar that clashes with your schedule now reports "Added 12 block(s) — 3 skipped (overlapping)" instead of silently stacking them.
- **Asking the AI to move a session to a date can't lose it** — it deleted the original before checking whether the new slot was free, so a rejected move destroyed the block it was moving. It checks first now.
- **The Cmd+V hint stays out of the way** — it used to sit on top of the Copy and Delete buttons and stay there indefinitely. It now sits in the empty space of the selection strip and fades after five seconds. Your copied blocks stay on the clipboard either way.
- **Clearer buttons** — the day-level actions now read "Copy Day" and "Delete Day", and the selection ones count what you picked: "Delete 3 sessions", "Copy 3 sessions".

## v1.12.0

- **Picking a timezone now actually moves your day** — selecting one only changed the clock text; the schedule kept running on the computer's own timezone. Pick Toronto at 4am and Meridian would insist you were mid-session because it was still reading the afternoon somewhere else. Now the clock, the light/dark switch, which day you're on and which session is running all follow the timezone you chose. Your sessions themselves never move: a block set for 18:00 is 6pm wherever you are, so travelling doesn't renumber your routine.
- **Task deadlines are shown in your timezone** — a deadline is a fixed moment in the real world, so unlike a session it does convert. A task due 10:00 in Shanghai reads as 22:00 the previous day if you switch to Toronto: the same instant, written the way your clock writes it. The alarms fire at that same real moment as always. This isn't optional, because a due date isn't a matter of preference.
- **Reminders let you choose** — new "Adapt to timezone" switch when creating one. Off, the default, keeps today's behaviour: it fires at that exact moment no matter where you are. On, it keeps the clock time you typed, so 9:00 stays 9:00 after a move. Existing reminders are untouched and keep working exactly as before.
- **The timezone list is usable** — rows only responded to clicks that landed on the text itself, and the hover highlight never appeared because there was nothing beneath it to shade. The whole row is now the target and lights up as you point at it. The search box's placeholder was near-white against a white sheet; it's grey now, in both themes.
- **Meridian is noticeably lighter on the battery** — it was rewriting your reminders to disk every second whether or not anything had changed, roughly 86,000 pointless writes a day, and re-scanning every calendar entry you own several times a second to work out what was on today. It now writes only when something really changes and looks days up directly. Same behaviour, same notification timing, much less work while it sits idle.

## v1.13.0

- **Connect Google with your own account** — Settings now asks for a Google OAuth client (a Client ID and Client Secret you create once in Google Cloud) before showing the Calendar and Gmail sections. Meridian talks straight to Google with it, nothing passes through anyone else's server, and there's no shared limit on how many people can use it. "Where do I get these?" in that panel walks through the five steps; it takes about ten minutes, once.
- **Meridian's shared connection is still there** — if you'd rather not set anything up, one button connects you the old way. It's capped at 100 people and can fill up, which is now stated plainly instead of leaving you guessing, and you can move to your own client whenever you like.
- **A refused sign-in finally says so** — when Google turned a sign-in down, the Connect button sat on "Connecting..." forever with no explanation, because the app only ever listened for success. It now reports what happened and points you at the fix.
- **Switching accounts signs you out first** — a Google sign-in belongs to the account that issued it, so carrying one across a switch left Meridian showing "Connected" while quietly failing in the background. Changing between your own client and Meridian's now signs you out and tells you to reconnect.
- **Tidier Google settings** — the "Connected as" line no longer appears twice, and Cancel is a proper button that matches Verify & Connect.
- **Light theme has solid buttons** — the sidebar pills used the same glass material in both themes, which on a near-white background just looked grey and murky. In light mode they're now clean white pills; Onyx keeps the glass, where it belongs.

## v1.14.0

- **Pick the font for your clock** — a new Clock Font setting offers Mono, System, Rounded and Serif, each previewed in its own typeface so you can see the choice before making it. It covers the big clock on the Home page and the countdown underneath. Digits stay fixed-width whichever you pick, because a clock whose numbers change width jitters every second.
- **The countdown is readable now** — the "until lunch" line under the clock was small enough to squint at. It's larger and no longer hair-thin, and still scales with your Font Size setting.
- **Solid buttons in the light theme** — the sidebar pills are fully opaque in light mode, so the schedule behind them no longer shows through the selected tab. Onyx keeps its glass, which is where it looks right.
- **Tabs no longer flicker** — switching pages made the pill you clicked flash grey for a moment before settling. It changes colour smoothly now.

## v1.15.0

- **Read mail that isn't Gmail** — a new Other Email setting reads your unread mail straight out of the Mail app on this Mac: iCloud, Outlook, Yahoo, school accounts, anything already set up there. No passwords, no API keys, no Google project — macOS asks once for permission and that's the whole handshake. Messages render with full images and styling, same as Gmail, because Meridian now parses the raw message itself rather than settling for plain text.
- **Meridian never opens Mail for you** — if Mail isn't running, the inbox simply stays empty and says so. Quit Mail mid-connection and Meridian lets go within a second. An earlier build kept hauling Mail back open every time you force-quit it; that's gone.
- **Several Gmail addresses at once** — Gmail was one account by design, one token, one inbox. It now holds as many as you like, each with its own Sign Out, and replies go out from the address the message arrived at rather than whichever account happened to be first.
- **One inbox, tabbed by address** — the mail window lists every connected mailbox as a tab you can drag into whatever order you like, Chrome-style. The order sticks between launches.
- **Sign-ins can be cancelled** — Gmail, Google Calendar and Mail all show a Cancel button while connecting, and none of them can hang forever any more: Google sometimes shows a dead-end error page and never returns, which used to leave the button spinning indefinitely.
- **Settings is seven pages, not one long scroll** — Appearance, Time, Notifications, Google, Calendar, Mail and General. Opening Settings turns the side navigator into those categories with an exit at the top, so there's never a second column fighting for the same edge.
- **Bring your own Google client** — the shared Google connection is gone. It could only ever admit addresses added by hand in a console, so it was never something a new user could actually use. Setting up your own takes about ten minutes and has no such limit.
- **Choose the app's typeface** — a new App Font setting restyles the entire interface: buttons, lists, the navigator, Settings itself. Four more clock faces too, with letter-spacing tuned per typeface, because only a monospaced face spaces its own digits comfortably.
- **Font Size finally means everything** — the slider previously moved a handful of labels. It now scales every piece of text in the app.
- **The calendar shows all of a day's blocks** — "+7 more" is gone; hover a day and scroll through its blocks in place. Grid lines are visible instead of nearly invisible, and today's outline no longer gets clipped by the window edge.
- **Apple Calendar import asks for permission** — it never actually requested access, so it reported a denial for a prompt you were never shown, and there was nothing to enable in System Settings either. It asks properly now, and links straight to the right pane if you've already refused.
- **Widgets know about Tasks** — the large widget listed "Assignments", which no longer exist. It shows your tasks, and the schedule widget now lists each connected mailbox with its unread count.
- **Your data folder is called Meridian** — it had been sitting in Application Support as "ScheduleApp" since before the app was renamed. Everything moves across on first launch.

## v1.15.1

- **The schedule's times follow your Clock Font** — they were locked to Mono no matter what you picked in Settings, so choosing Didot or Futura changed the clock and left the list below it looking like a different app. They match now, with the same per-typeface letter-spacing the clock gets, since a proportional face packs digits too tightly at that size.
- **Smaller NOW and Edit** — both sat oversized on every row and pulled the eye away from the activity name, which is the part you're actually reading.

## v1.16.0

- **A Timeline view** — a third way to see your schedule, between Weekly and Calendar on the side navigator. A month calendar and a day-by-day agenda on the left, and a week grid on the right where every block is drawn at its real time and length, with a line marking the current moment. It opens near the current hour rather than at midnight.
- **Build a block by dragging** — press anywhere on the timeline grid and drag: down sets how long, sideways sets how many days. Times land on 5-minute steps, so 9:15 and 9:20 are as easy to hit as 9:00. A single click drafts an hour at that slot instead.
- **Move, stretch and right-click blocks** — drag a block to another time or another day, drag its top or bottom edge to change its length, or right-click for Edit, Start Pomodoro, colour and Delete. Moving one day of a repeating block only moves that day; the rest of the weeks stay as they were.
- **Zoom the timeline** — stretch the hours taller and the gridlines get finer with them, from hourly down to every 15 minutes, for days that are packed rather than blocked out in big pieces.
- **Weather** — the current conditions and temperature sit next to the date, and each day on the timeline shows its high, low and forecast. Click the temperature to switch between °C and °F. Meridian asks for location once and sends only a coordinate rounded to about a kilometre; decline and it simply doesn't appear.
- **Reminders and task deadlines appear on your schedule** — all three views now show them alongside blocks, as outlined pills so they never look like something that occupies time.
- **Drag a task onto the timeline** to give it an hour. The block stays linked to the task, so finishing a pomodoro on it still ticks the task off.
- **Snooze a reminder** — reminder alarms now offer Snooze 5m and Snooze 10m, and keep coming back until you press End. Alarms also repeat their sound every 1.5 seconds instead of playing once; before this the sound was meant to loop and silently didn't.
- **Choose the alarm sound** — a second sound picker in Notifications, separate from the notification sound. Both pickers and the per-category buttons now sit beside their labels instead of against the far edge of the window.
- **Timezone-aware reminders, properly** — reminders set to adapt now convert when you change region: the same moment, shown on the new local clock. Meridian keeps a record of each one's creation time and timezone, and rewrites it whenever you pick a new region.
- **Notifications say what is happening** — the title is the message now ("Gym is starting soon!"), and the description underneath is the block's own notes, instead of a generic label above a sentence.
- **Two-finger swipe** moves the timeline a week at a time, and the calendar's scrollbars are gone for good rather than only when macOS felt like hiding them.

## v1.16.1

- **The weather icons are legible now** — they were drawn in the symbols' own colours, and the cloud layer in those is white, so on a light background you saw bare rain streaks with no cloud behind them. Each condition now has its own colour, from amber for clear to deep blue for rain, and the icons are considerably larger next to the date and on the timeline's day headers.

## v1.17.0

- **Scrolling is smooth everywhere** — every scrolling list in Meridian is now driven directly by macOS instead of through SwiftUI, which was quietly redoing layout work on every single frame you scrolled. The timeline was the worst of it: dense, tall, and stuttering however much was trimmed out of what it drew. Nothing about the content changed; the machinery underneath did.
- **The AI chat scrolls properly** — long replies were being squeezed into one screen's worth of space and clipped, so most of an answer was unreachable and the view sprang back at both ends. It also stops yanking you back to the bottom while a reply streams in, so you can read something further up without fighting it.
- **The AI writes in real formatting** — headings, bold and italic, bullet and numbered lists, quotes, tables, code blocks, and mathematics. `$E = mc^2$` renders as E = mc², fractions and roots and Greek letters included. Before, all of it arrived as one flat run of text with the markup still in it.
- **A two-finger swipe changes week** in the timeline, and a three-finger swipe no longer changes it by accident while you switch desktops. It reads the trackpad directly rather than waiting on scroll events, about half of which macOS never delivered — which is why the gesture used to work only sometimes.
- **The clock is on time** — it was showing each second a fraction late depending on when the app happened to launch. The tick is now pinned to the wall-clock second and re-pins itself after the machine sleeps.
- **Meridian uses less power sitting idle** — hovering, redrawing and recalculating were happening far more often than anything on screen actually changed. The schedule now works out each day's blocks once and reuses the answer, and hover effects stand down while you scroll instead of lighting up every row that passes under the pointer.

## v1.18.0

- **Medicine reminders** — a new category in the reminder sheet that takes a whole prescription rather than a single alarm: the medicine, how many times a day, when each dose falls, how much you take, and how long the course runs. Meridian proposes none of those numbers. They are what you were told to take, and the form says so.
- **Dose times can hang off your meals** — "30 minutes before lunch", "an hour after dinner". Before counts back from when the meal starts, after counts on from when it ends, and the meal's own time is read from your schedule. A day with no dinner on it borrows the last dinner you actually had, so the dose doesn't jump to an invented time on a quiet Saturday.
- **All 523 WHO essential medicines**, searchable, taken from the 24th Model List — so a long combination name is one tap rather than something to spell correctly under pressure.
- **A dose alarm has one button: Taken.** No dismissing it into silence. If the course was set up with an observation period, pressing it opens a small always-on-top window that counts down beside your work, listing the side effects you entered, with an emergency contact one click away.
- **Check dose** on the Home page lists every dose of the week ahead and lets you tick them off — one swallowed early, or a run of them before a flight, so they never ring. Ticked doses are gone next time you open it, and a course with nothing left removes itself.
- **An emergency contact** in Settings → General: phone, FaceTime Audio, message or email, with an optional shortcut that reaches them from any app. Meridian hands the call or the draft to macOS, which always asks before anything is sent — it says so on screen, next to a reminder not to use it in place of emergency services.
- **Day templates in Plan Your Week** — save a day you have built ("Exam day", "Gym day") and drop it onto any weekday. The planning window is much bigger, and the calendar shows a templated day as one named strip instead of a wall of blocks. Change the day's blocks and the strip stands down: it is a claim about the contents, so it is checked against them.
- **The AI can start a medicine course too**, and is told to ask for anything it doesn't know rather than guessing a dose.

## v1.19.0

- **Copy a week** — take everything a week actually resolved to and repeat it somewhere else. It copies what the week *shows*, not one of the two stores in isolation: the weekly pattern, the one-off blocks and the days you skipped are all worked out first, so copying a week you were looking at reproduces what you were looking at.
- **Week templates finally do something.** They have been saveable since the planner shipped and nothing ever applied one — the model was stored and then ignored. Save a week you have built, drop it on any other week, replacing or alongside.
- **Rotating letter days**, for schools that run Day A / Day B rather than a fixed weekly timetable. The cycle advances one step per school day rather than per weekday, so it drifts against the calendar on purpose: a four-day cycle means Day A is Monday one week and Tuesday the next. A holiday or a snow day *pushes* the rotation rather than skipping a letter, which is what actually happens.
- **Nothing about the rotation is stored per date.** Which letter falls on which day is arithmetic done from the anchor, the school days and the days off. Storing the answers would repeat the mistake the day-template labels had to be rescued from: cancel one day and every stored answer after it goes quietly wrong, with nothing to notice it.
- **Each letter maps to a day template**, and writing them onto the calendar is a deliberate action rather than something that happens on read — it overwrites real days, so it should be something you asked for.
- **Task alarms respect the Tasks switch in Settings.** They called the alarm directly and ignored the setting entirely, so unlike every other alert in the app they could not be turned off or softened to a banner. The Notifications category is also now labelled Tasks, because tasks are not only homework.
- **The source is now shared with the iPhone and Watch apps.** Models, storage, the schedule engine, the medicine scheduler, the AI request builder and the Gmail client moved to `Shared/` and compile into every platform from one copy — so the three can never drift, and the on-disk JSON is identical between them.

## v1.20.0

- **Meridian's assistant now has a name and a voice.** It's called **Sol** — Meridian is the line the sun crosses at noon, and Sol is what makes that line mean anything. A pill next to the AI button switches between Text and Voice; the same shortcut then opens a wave instead of a chat panel, and both write the same conversation, so switching mid-thread continues it rather than starting over.
- **Everything about voice runs on this Mac.** Speech in goes through Apple's on-device SpeechAnalyzer, speech out through **Kokoro-82M**. Nothing you say and nothing Sol says leaves the machine. Kokoro's 312 MB of weights are not bundled — Meridian asks first and downloads them once, and until then it speaks with the system voice, so voice mode works from the first launch and gets better later.
- **Sol starts talking before it has finished thinking.** The answer is split into sentences as it is written, and the first one begins playing while the third is still arriving — with the next sentence rendered during the one you are hearing, so the pause between them is a pause and not synthesis. Waiting for a whole answer first would have made every reply feel as slow as its longest sentence.
- **The wave is the interface.** It rises with your voice as you speak and with Sol's as it answers, driven by the audio actually playing rather than a timer. Tap it to cut Sol off, or to send early instead of waiting out the silence.
- **A turn ends after two seconds of quiet, not one.** A shorter pause is indistinguishable from the pause where you are working out how to finish the sentence, and half-thoughts were getting sent.
- **Sol never listens while it is speaking.** On a Mac the microphone is inches from the speakers, so an open mic during playback transcribes the assistant and asks it about itself.
- **What Sol changed is shown, not read out.** Confirmations appear as a small badge for a few seconds; saying them aloud on top of the sentence that already explained the change said everything twice.
- **Meridian is now Apple Silicon only.** Kokoro runs on MLX, which has no Intel build at all. macOS 26 is Apple's last release for Intel Macs, so this was arriving regardless.

## v1.21.0

- **The window controls are a glass pill at the top of the page.** Hover it and it grows downward into close, minimise and full screen. What it replaces grew the *window itself* by 28pt to reveal a real title bar, which meant every hover was a resize and every resize relaid out the page — and it stopped working outright on the next macOS beta. The pill owns its own geometry and asks AppKit for nothing. In full screen it steps aside, because full screen already has this gesture: pointer to the top edge and macOS slides its own bar down.
- **A grey band no longer sits across the top of a freshly full-screened window.** Meridian was asking for an opaque title bar there; macOS's full-screen title bar is an auto-hiding overlay that both paints itself and pushes the page down while shown, and it shows on entry because that is where the green button is. It cleared itself the first time you switched spaces, which is exactly how long it took to look like a rendering bug.
- **The top bar drags the window**, the way a title bar would if there were one.
- **Match System** joins Always Bright, Always Onyx and Dynamic. Dynamic is Meridian's own clock; this one defers to the Mac, including its sunrise/sunset schedule, and switches the instant you do rather than up to a second later.
- **The Text/Voice pill slides.** The colour used to blink from one half to the other, because each half held its own capsule and the two swapped — a removal and an insertion, not a thing moving. Hovering also lit the whole control rather than the half being pointed at.

### The schedule engine

- **A cancelled day stays cancelled when you rename the block.** Cancellations were paired to their weekly block by matching name and start time, so renaming a block — or nudging it five minutes — orphaned every one it had, and the days you had cleared quietly came back. They now record which block they belong to. Existing ones are paired up once, on first launch.
- **Recurrence is no longer weekly-or-nothing.** Every 2, 3 or 4 weeks, optionally stopping after a set number of times. "Every other Tuesday" had to be entered as a pile of separate blocks before.
- **Replanning a week suspends the blocks it covers instead of dissolving them.** It used to delete each recurring block and re-materialise a *year* of one-off copies around the hole — which worked, at the price of turning one row into a hundred and throwing away the fact that it repeats. After one replan, editing a class meant editing every copy.
- **Undo.** Pasting a day, clearing a day, moving a block and replanning a week each rewrite work you did by hand, in one keystroke; ⌘Z takes them back, and a line tells you what it would undo. Single edits stay off the stack — they are small and visible, and filling it with them is how an undo stack becomes useless.
- **Drag a block from one day to another** in the month grid. The engine could already do it for the timeline; the grid simply never asked.
- **Shift-click selects a span of days**, then paste into all of them or clear all of them at once. Arrow keys walk the grid.
- **Find a block anywhere**, not just on the day showing. Weekly blocks report their next occurrence from the month you are looking at.
- **A rotation day shows its letter instead of its ten sessions.** Anyone running a rotation knows what an A day holds, and in a calendar cell the list is unreadable anyway. It is checked against the day's real contents, not assumed — delete one session and the strip goes and the real list comes back, because a collapse you cannot verify is a collapse that hides edits. The weekly and timeline views still draw every session.
- **Clearing a day writes one record, not one per block.** The old way left a marker for every recurring block on that date, a set that silently went out of date the moment the weekly schedule changed.
- **The month grid stopped rebuilding everything forty-two times a second.** Reminders, deadlines and template matching were worked out per cell, on a view that redraws with the clock.
- **The calendar keeps your place.** It used to jump back to today every time you left the view and returned.

## v1.21.1

- **Full screen has a way out again.** v1.21.0 handed the window controls back to macOS's auto-hiding title bar in full screen, on the assumption that pushing the pointer at the top edge would bring the traffic lights down with the menu bar. For this window it doesn't — the bar arrives empty — so the only exit was ⌃⌘F. The glass pill now works in full screen too, with the green light pointing inward, since there it is the way out rather than the way in.
- **The pill sits well below the top edge**, in both modes. Full screen forced it — up there the window runs to the top of the screen, and moving the pointer up to find the pill is exactly what pulls the menu bar down over it — and the same offset reads better windowed, so the pill also stops jumping when you enter full screen.
- **No minimise light in full screen.** macOS disables minimising there — a full-screen window has no Dock tile to shrink into — so it was a light that looked live and did nothing. The pill closes up around the gap.

## v1.22.0

- **A block that runs past midnight works.** A class from 11:30pm to 12:30am registered until midnight and then vanished — it wasn't running at 11:45 either. Every part of the schedule compares plain minutes within one day, and an end time smaller than the start silently failed all of it. A crossing block is now drawn as an evening half on its own day and a morning half on the next, both still the same block: edit or delete either and you edit or delete the one thing you scheduled.
- **The weekly editor stopped keeping its own opinion of what a day contains.** It held a third copy of the resolution logic, which is how it came to disagree with the calendar and the timeline. All three now ask the same question of the same code.
- **Sleeping through a recurring reminder wakes you once, not seven times.** A daily reminder missed for a week fired seven alarms in seven seconds: each pass fired, stepped forward exactly one day, and found itself still in the past. It now advances past everything behind it and rings once.
- **API keys moved to the Keychain.** They were in a preferences file — plain text, readable by anything running as you, in an app that isn't sandboxed. Keys from older versions move across on first launch and are deleted from the old location, so the readable copy doesn't outlive the upgrade.
- **The weather badge admits its age.** Offline, the last good reading used to sit there looking current. Past ninety minutes it says how old it is.
- **Editing a rotation that's already on the calendar asks what you meant.** Applied weeks keep the days they were given — that is deliberate, since a past week rewriting itself while you plan next term would be worse — but nothing said so, so the edit looked broken. Save now offers "future rotations only" or "also update applied weeks", per edit.
- **Sol can reach for your emergency contact.** The one you already configured in Settings, never one it chooses. It can only ask: the confirmation card names exactly who will be contacted, and your Mac asks again before the call goes through.
- **A mistyped action is a suggestion, not a shrug.** When Sol writes `addBlock` or `create_reminder` it has understood the request and missed the label; Meridian used to answer "Unknown action" and drop the whole thing. It now works out the nearest real action and offers it as something to confirm. Never silently — an app that guesses and then acts is an app doing something other than what it just told you.

## v1.23.0

- **The top bar hides.** Hover the window pill and a glass circle appears beside it that folds the quote/weather/AI strip away, giving the calendar and the timeline its height back. The bar is also the window's drag handle, so a drag zone stays behind in its place — as an overlay that paints nothing, because no single colour was right for every page.
- **The timeline's sidebar hides too**, from a button in its own toolbar. On the grid side of the divider on purpose: collapsing a panel must not take away the button that brings it back.
- **The home clock stopped skipping seconds.** One timer published the second *and* ran every check in the app — reminders, homework, tasks, block notifications, the widget snapshot. A tick that ran long delayed the next fire, and a missed fire is dropped rather than caught up, so the clock jumped 00 → 03 → 05. The clock now has its own timer that does nothing else.
- **Sol reaches emergency help without waiting for the model.** The phrase is matched in the app before the request is sent, so a small model that writes "contacting your emergency contact now" and forgets the action can't leave the call unmade. The in-app confirmation card is gone as well: the Phone, Messages and Mail apps each ask before anything is sent, and a second prompt in front of an emergency is a second prompt in front of an emergency.
- **Contacts Sol can call.** A list in Settings — name, number, method. Sol names an entry and the app looks the number up; there is no number field in the action at all, so one it invented, or was handed by something it read, has nowhere to go.
- **An action Sol writes without its fence still runs.** The scanner that catches unfenced JSON couldn't handle a nested object, which every task action has, so those were parsed as nothing and their JSON printed into the chat as if it were the answer.
- **"Add a block today" stopped meaning "every Wednesday, forever."** The prompt only spelled the rule out for phrasings like "plan my May 1st", so a plain "today" landed in the weekly schedule. The confirmation now says EVERY Wednesday when that is what happened, because the wrong choice used to read exactly like the right one.
- **Manage Weeks shows the weekly pattern.** It listed only dated blocks, so a block repeating every week until the end of time — the thing you would open that screen to find — wasn't there, and the sheet said "No scheduled weeks" while filling every one of them.
- **The floating chat window resizes properly.** A 10pt grab margin on every edge instead of a hairline, and a floor it actually respects: `minSize` governs AppKit's own resize, and this window resizes itself, so the limit was never being applied.
- **Timeline blocks show their notes.** Notes needed a block over an hour long before they were allowed to appear, so a 45-minute block sat with obvious empty space and nothing in it. Block text is larger throughout.
- **Smaller things.** A Send button in the voice window, for when you don't want to wait out the pause. Next Up is a pill in the corner rather than a bar across the foot of the page. Sheet buttons have frames, including a disabled state that keeps its shape. Deleting a block no longer splays its row open. The hairline of page background above the calendar and timeline is gone.

## v1.24.0

**Holidays, and an app that notices them.** Meridian now knows 91 occasions across ten sets: four national calendars, four faith and culture ones, plus everyday occasions and seasons. Fixed dates, rules like "fourth Thursday of November", Easter by computus, and the lunar, Hebrew and Islamic feasts straight out of the calendars macOS already ships. Nothing is downloaded, no key, no network, no failure mode. Which sets to use is suggested from your Mac's region, never from a location prompt, and religious sets are never suggested, only chosen: which country a Mac is in is not evidence about who is using it. Home names the day above the clock when the day is anything.

**And dresses up for a few of them.** Snow through December with a treeline along the foot of Home, the star of Bethlehem through Advent, Santa crossing the sky on Christmas Eve night, fireworks on the nights that genuinely have fireworks, rising lanterns for the Lantern Festival, a full moon for Mid-Autumn, and a hanukkiah for Hanukkah whose candles grow one per night across all eight. Eight occasions have a look; the other eighty-three get the pill and nothing else, which is the correct answer rather than an unfinished one. All of it stops when the window is minimised, on another Space, covered, or simply not on Home.

**An alarm you can actually hear.** Before an alarm sounds, Meridian can raise the volume of whatever you are listening through. It tells headphones from speakers by asking the audio device itself, so the 3.5mm jack is distinguishable from the built-in speakers, and gives them separate floors: 13% for headphones, 70% for speakers, because 70% of a looping tone against the ears of someone asleep is an injury rather than a wake-up. It only ever raises, unmutes a muted device, and puts back exactly what it changed the moment the alarm stops.

**A first run that sets you up.** Ten steps: a welcome, a tour, then timezone, appearance, fonts, notifications, holidays, Gmail, Calendar and contacts. Skip any step, or abandon the whole thing; either way it never returns. The notification permission prompt moved here from launch, where it used to land a fifth of a second into the welcome animation.

**Sessions can keep their real-world time.** A new switch on every session editor, the same idea reminders have had. Off, a block is a habit: 9am is 9am wherever you are, so a morning run survives a flight. On, it is an appointment: a 9am call booked in Chicago shows at 11pm once you are reading the day in Tokyo. Task sessions never get the switch, because time you set aside to work is wall-clock by nature.

**It notices when you move.** The weather already knows roughly where you are, so when that fix has moved far enough to plausibly be a different timezone, Home offers to switch. It never switches on its own: every clock, deadline and alarm in the app is read in the chosen zone, so doing it silently would move your whole day while you slept on the plane that moved you.

**A second clock.** A button beside Countdown puts another timezone on Home, to the right of the main clock, with its abbreviation and offset. The main clock does not move to make room for it.

**April Fools.** One day a year the app misbehaves slightly. It never touches data, never imitates a reminder, never interrupts an alarm, and every prank undoes itself.

**Settings, tidied.** The column is capped and clear of the navigator rail, descriptions live in their own boxes and the ones that repeated the heading are gone, every button has a frame and a hit area that matches it, and the emergency section carries a plain statement of what it is not: not an emergency service, cannot dial 911, cannot work if the Mac is off or locked.

## v1.26.0

**It opens on other people's Macs.** v1.24.0 could not, for two reasons that had nothing to do with the app working. It was built Apple Silicon only, so an Intel Mac refused it outright, and it declared a minimum of macOS 26, so anything older refused it before launching a single line. Both are gone: the build is universal again, arm64 and x86_64 in one binary, and the floor is macOS 15 Sequoia. The limit is not arbitrary. Kokoro, the voice model behind Sol, declares macOS 15 itself, so that is as low as the app can go while voice mode ships with it.

**Voice mode knows which half of the binary it is.** MLX runs on Apple Silicon and has no Intel path, so the Kokoro synthesiser now sits behind an architecture check that is evaluated per slice. The Intel half of the same binary is compiled without it and speaks with the system voice. The Apple Silicon half is untouched.

**Liquid Glass, with a floor under it.** Every piece of glass chrome in the app called an API that exists only on macOS 26, which is what pinned the whole build to it. Those six call sites now go through one wrapper that keeps the real material where the system has it and falls back to a vibrant material with its own rim where it does not.

**The DMG explains itself.** Meridian is signed with an Apple Development certificate, the strongest a free Apple developer account can issue, which means macOS will warn about it on any Mac but this one. The DMG now carries a Read Me First with the two ways to approve it and a plain statement of the requirements, rather than leaving that in a message that gets lost.

**A compiler bug, worked around.** Swift 6.3.3 recurses until the stack runs out when it inlines the deinit of a generic `NSViewRepresentable` coordinator, but only once the deployment target drops below macOS 26, which is why lowering it surfaced three crashes at once. The three coordinators involved are now plain top level classes with concrete stored types. Nothing about their behaviour changed.

## v1.27.0

**A check-in before bed.** The ten-minute warning is now two notifications rather than one. On a day with nothing on it, the same banner as always, and it expires by itself. On a day with something on it, the same card plus a button, and it waits: a question that vanishes after five seconds was never really asked. The check-in walks the day in the order it happened to you. Did you do these sessions, did you listen to these reminders, did you complete these tasks. A day that came from a rotation or a template is expanded, because you did not do "Day A", you did eight separate things. It only ever asks about things that were supposed to have happened already and are not already settled: nothing after the cutoff, nothing skipped, nothing switched off, nothing ticked. Anything left unticked gets an optional last page offering it back at the same time tomorrow, and Close is live on every page, because someone who missed three things at eleven at night is not in the mood to replan them.

**Reminders are a calendar.** The list became a month grid built from the schedule calendar's own parts, so the two behave identically: same month nav, same full height with no outer scroll, same per-day scroll under the cursor. Repeats now show on every day they land on, which the old code could not do, because a reminder's stored date is its NEXT occurrence and moves forward every time it fires, so matching on it hid every day earlier in the month. They are matched by pattern instead, in both directions.

**Reminders you can switch off.** A new window behind a pill beside the add button lists every reminder you have set up, repeats shown once. Each has a switch and a delete, and those are different things on purpose: off keeps the reminder and silences it everywhere, including the snooze queue and the widget, while delete forgets it. Everything you already had decodes as on.

**A time, or a set of days.** Reminders can now be a clock time on chosen weekdays rather than a date: presets for every day, weekdays and weekends, seven chips, and a sentence confirming what you built. The two ways of saying when are exclusive, because a reminder claiming to be on the third and on Tuesdays has no answer for when it rings.

**Tasks are a timeline.** Today and tomorrow side by side, on the schedule's own hour grid. A planned session is time you set aside, so it is a block with height and the only thing carrying a Pomodoro button. A deadline is a moment, so it is a marker on the hour line with the length written beside it rather than drawn, because a block there would claim the work happens in the hour before it is due. Sessions can carry a deadline of their own now, and a deadline the app never mentions is decoration, so the alarms and the calendar markers key on having one rather than on which kind of task it is.

**The assistant can build rotations, and shows you first.** Two new actions create a whole letter rotation or edit an existing one, days and blocks included. Neither writes anything: the rotation editor opens on what was built and its Save Rotation is what commits, so a rotation the model got wrong costs a Cancel. If a rotation of that name already exists it must ask which you meant before emitting anything, and the code refuses a duplicate name outright rather than trusting the prompt.

**The clock stops moving.** Anything under it used to be in the same centred stack, and a centred stack that grows downward moves its own top edge up, so the clock drifted by 47 points whenever a countdown appeared. Measured, not guessed. It hangs off the clock's bottom edge now and the clock holds exactly where it always sat.

**Smaller things.** The window controls pill no longer disappears into its own background: bare glass samples the page behind it and came out the same value, so it takes a wash pushed the opposite way in each theme, matched by measurement rather than by eye. Full screen is suggested once after setup and on every launch until you say yes or tick the box. Saying yes ends it for good. The "Notifications Disabled" alert is gone: it claimed alarms would not work, which was never true, because Meridian draws its own. Typing a colon in an hour box moves to the minutes. The rotation block editor has the AM/PM control the rest of the app has. Task sessions default to adapting to timezone, because work owed against a deadline travels with you.

**A crash, fixed.** Closing the reminders window took the whole app down. `NSWindow` releases itself on close by default, and ARC released it as well: two releases, one object, dying inside the close animation with a stack that named nothing of ours. Both new windows now hold their own reference.

## v1.28.0

**Warning time is yours to set.** A new section at the top of Settings, Notifications: how long before a session starts, and how long before it ends. Five minutes was hardcoded in five places and is fine for putting the kettle on, useless for anything you have to travel to. It applies whatever the delivery style is, so a category set to alarm rings at the moment the banner would have appeared.

**And the engine that stops them piling up was rebuilt around it.** The old rule dropped a session's ending warning when the next one started at exactly that second, which was only ever correct because both leads were the same fixed five minutes and could collide in precisely one way. Set them apart and a start warning can land on an unrelated session's ending warning anywhere in the day. So it now works out every second at which anything already speaks, and the start always wins, because that is the thing you have to go and do. Fire keys carry the lead, so changing the setting at midday cannot leave a warning marked as already sent for a moment that has not arrived.

**Right-click is Meridian's own card now.** The system menu brought its own vibrancy, corner radius and idea of dark mode into an app where every other surface is themed. All three schedule views share one card, control-click included, and the colour submenu is gone because it is a field in the edit sheet and two ways to change one thing is one too many.

**Look ats.** Right-click any session and write down what it actually consists of: annotate pg 30-50, ch 4 problems. They live on a new first page in Tasks, grouped under the session they belong to with an arrow pointing at them, because the grouping is the information. Each has a Do in Pomodoro that fills the timer with the session and the note together. The session's name and colour are copied onto the note when you write it, so it survives the block being renamed, recoloured or deleted.

**Pomodoro says when it will finish.** The auto-fit is gone. It answered "how many cycles fit" by typing a number into your box, which meant the app was deciding how long you would work. Underneath the boxes is now the plain consequence of what you entered: when this run ends, counted from now rather than from the start of the session, the session or deadline it is measured against, and how far past it you would run. Joining a session late is where that shows: at ten to four, one twenty-five minute cycle finishes twenty minutes after the session is over, and now it says so.

**Sessions stop landing on top of each other.** A task's sessions were written straight to the calendar with no overlap check at all, and the weekly path had one that returned in silence, creating a task with no block behind it and no explanation. Both check first and refuse by name. New sessions are checked against each other as well as against the calendar, which a stored-blocks check cannot do, because none of them is stored yet.

**Hovering only moves things that were hiding something.** A hovered block used to grow whether or not there was anything to reveal. Now it asks: are the notes cut off at this height, or is this a task session too short for a Pomodoro button. If neither, it does not move, and a block with room shows the button in place.

**Deadlines that share a minute share a row.** Three assignments due at 23:59 were three identical dashed rectangles drawn on top of one another. They are one row now, names separated by commas, with a count while they are cut off. Hovering shows all of them, and anything already done is crossed out rather than vanishing.

**The check-in's answers are kept.** Ticking used to live in local state and be thrown away on close, so a task you had just confirmed you finished was still on the calendar in the morning. Answers are now written back when you leave, however you leave: a task is completed, a look at is marked done, a one-off reminder is cleared. Repeating reminders are left alone, because one has already rolled itself forward by the time you see the question and completing it again would silently skip tomorrow. A session has nothing to write: a block is a plan for a span of time, and time passing is the only thing that finishes it.

**The bedtime check-in counts look ats.** They sit under the same question as the tasks, and they follow the same scope rule as everything else: a look at was due today if its session ran today before the cutoff. Nothing to replan on the leftovers page, because the session comes round on its own and a copy on tomorrow would be a second note for a class already in the calendar.

**Medicine doses anchor to the meals you actually have.** The meal picker used to be four bare words. It now lists breakfast, lunch and dinner with the real session it found and its times, resolved by the same function the alarm fires from, so what is offered and what happens are one answer rather than two. Snack is gone: it is not what a prescription is written against. A meal with nothing behind it is drawn dimmed and cannot be picked, because offering "with breakfast" when there is no breakfast anywhere is offering an anchor that does not exist, and a clock time is the honest alternative.

**And a reminder counts as a meal too.** A reminder called "Dinner with family" is you saying when dinner is, so it is used when no session matches, ranked below every session and above the built-in guess. One limit is stated rather than papered over: a reminder is a moment, not a span, so there is no end to count on from. Those meals offer With and Before only, After is disabled and says why, and switching to one drops an offset that would otherwise be measured from an end nobody set.

**It notices a second copy of itself.** macOS keeps one registration per bundle id, so when two copies of Meridian exist the one that happens to be noticed last owns the widget, the login item and the notification settings. That is how a widget renders from a build in a folder you forgot about while the app you open writes its snapshot somewhere else, with nothing about the symptom pointing at the cause. On launch it now shows one other copy at a time, oldest first, with its version and path and offers to move it to the Trash, never to delete it. It asks the other copy to quit first and waits for it: moving a running app leaves the bundle in the Trash while its process carries on out of the files underneath, still holding the very registration this is meant to free. Build output is ignored, and so is everything while the running copy is itself a build, because developing is not a fault state. A copy you want to keep can be silenced for good.

**Smaller things.** Rotations must be given an end date; open-ended ones drew letters into every month you scrolled to, forever. The day templates a rotation starts from can be hidden or deleted one by one, a list that otherwise grows without limit. Both timelines scroll past the last hour, so a deadline at 23:59 is reachable instead of clipped. The zoom control has room for its own label. Every session sheet is roomier. The weekly list has clearance under the last block so the add button stops covering its Edit.

## v1.29.0

**Ticking a look at makes it leave.** A look at is a note about what a session consists of today, not a record worth keeping once it is done, so it now fades over a second and is gone rather than sitting there crossed out until you find the trash button. The bedtime check-in ticks these too and goes through the same call, so a note you confirmed at midnight is not still on the page in the morning. Quit inside that second and the note is left marked done; the page clears those when it opens, because otherwise they come back faded to nothing, still holding a row and still taking clicks.

**The fade had to be built the way the app already built one.** Writing the done flag and letting the row's opacity follow it publishes a change to every note on the page in the same pass as the opacity change, and SwiftUI drops an implicit animation that arrives alongside a rebuilt list: the row blinked out instead. Reminders have had a row that fades correctly all along, and it works because the tap touches nothing but its own local flag and the store is not told until the second is up. Look ats are that shape now.

**Look ats can be written from the add button.** They were only ever creatable by right-clicking a session, which meant the one thing on the page you could not add was the thing the page is for. The Tasks add button now forks three ways, and the look at branch asks for two things: the line itself, and what it is part of. No deadline, no duration, no notes, because a look at has no time and giving it one would make every screen that handles tasks ask what a task with a parent block means.

**The session is picked off a timeline, not a list.** The same class runs five times a week, so a list was five identical rows telling themselves apart by a time you had to read. It is the schedule's own hour grid, borrowed rather than redrawn so the two cannot drift apart in appearance, and one click on a block is the answer. Weeks page backwards and forwards, so a note can be written against a class that already happened. Nothing on that grid edits anything.

**And it starts with nothing selected.** "On its own" is a decision, so it cannot also be what the sheet shows before the decision is made. Two cards, neither on, and Create refuses until one of them is.

## v1.30.0

**How long a banner stays is yours to set, per category.** Five seconds was hardcoded, which is fine for "Pomodoro resumed" and far too short for something you have to read and act on. Each category carries its own dwell now, from two seconds to a minute, plus "Until closed" for the ones that should wait. It is dimmed for a category set to alarm, because an alarm already waits for an answer and a dwell time means nothing there.

**And a banner shows you the time running out.** A three point strip on its top edge fills left to right and reaches the end exactly as the banner goes. One linear animation started in the same breath as the dismissal and running the same length, so the bar and the disappearance cannot drift apart the way two clocks would. A banner set to wait gets no bar: a progress bar that never fills is a promise it is not making.

**Test Notification asks how long.** It offers the same lengths the categories do, and fires one at whatever you pick, so you can watch three seconds and twenty seconds before deciding. It ignores the category settings entirely, because you are judging a length rather than delivering a notification.

**Alarms sound like alarms.** They used to loop the same alert effects the banners use, which is why one never woke anybody: Glass is a three hundred millisecond ping meant to be heard once by somebody already looking at the screen. macOS ships the whole iOS tone library, so the alarm now plays a real ringtone, the classic Alarm by default, with twenty seven others behind it. The loop measures the file rather than assuming: these run from four seconds to half a minute, and the old fixed interval cut every long one off mid phrase. Picking a second tone in Settings stops the first, so running down the list is a sequence rather than a chord.

**Volume is now two settings, not one.** A banner is worth hearing and an alarm is worth waking for, and one number could not be both. Each has its own block, each block has headphones and speakers, and each route has Don't raise, Raise, and Test play. Raise opens a drag bar rather than committing you to a number somebody else chose. The alarm keys inherit the old single setting, so a machine that had this on keeps it on at the level it was using.

**Test play refuses when it would be lying.** The preview goes wherever the system is sending sound, so the headphones row cannot demonstrate anything while everything is playing out loud. It says so in a pill instead of playing: connected is not the same as selected. It raises, plays, and puts the volume back when the file ends rather than after a guessed delay, and never lowers a volume that is already higher.

**Banners obey the volume setting too.** Only alarms did before, which made the setting a half truth: the alarm you would have heard and the banner you would have slept through were the same reminder delivered two ways. Every banner in the app goes through one call now, the Settings test included.

**No more emoji in notifications.** Every title and body is plain text. Each banner still carries its SF Symbol in the accent circle, which is what an icon is for.

**Look ats can be written from the add button.** They were only creatable by right clicking a session, so the one thing the Look ats page could not add was the thing the page is for. The Tasks add button forks three ways now, and the look at branch asks for the line and what it is part of, and nothing else. The session is picked off a timeline rather than a list, because the same class runs five times a week and telling those apart by a time in a list is work. Weeks page backwards and forwards. Neither answer is preselected: "on its own" is a decision, so it cannot also be what the sheet shows before you have made it.

**The clock's two lines answer for themselves.** Hovering the session name under the clock, or the countdown below it, shows the same card the calendar uses: times and notes. The name is the least of what a session carries, and "bring the printed draft" had nowhere to appear.

**Smaller things.** The rail's pills are bigger at rest and under the cursor, outlined, and denser in Onyx. Their height came from whichever glyph was inside them, which is why the Settings rail sat taller than every other one. The holiday preview offers one occasion per set you actually have on, and its chips are sized to their own names instead of breaking across three lines. The two paragraphs of explanation in Notifications are gone.

## v1.30.2

**A block opens when it is actually hiding something.** The rule that decided this was an estimate: it divided the note's character count by "about six points a character". That is blind to which characters they are and to the typeface in use, so a note the app was already drawing with an ellipsis came back as comfortably fitting, and the block refused to open on the one thing you hovered it for. The string is now laid out at the exact width the chip gives it, in the font it renders with, and compared against the height its allowed lines occupy, which is what being cut off means. The name is checked the same way, and a line the chip does not draw at all, a name under 30pt or notes under 48, counts as hidden too. A block with room still does not move. The deadline rows in the Tasks timeline were deciding by the same estimate and now measure as well.

**And an opened block covers the one underneath.** The height was reserved but a frame only sizes the box: the card stayed hugged to its text and sat at the top of it, so the real block showed as a strip along the bottom edge. The minimum is on the card itself now, ahead of its background.

**A hovered block opens to the left when there is no room on the right.** It was always laid out from the block's own leading edge, so a block in the last column had its expanded copy drawn past the edge of the grid and clipped, which reads as a block that refuses to open at all. Its right edge is now kept inside the grid, and never pushed further left than the hour gutter.

**Reminder and deadline pills stop swallowing hover.** The grid resolves hover by hit-testing the pointer itself, so a pill drawn over a block made that block unhoverable underneath it. They are labels, and they ignore the mouse now.

**The drag-to-create sheet takes notes.** Dragging out a block on the timeline asked for a name and a colour and nothing else, so the one thing worth writing down had to wait for a second trip through the edit sheet. Optional, and it goes to every block a multi-day drag creates, the same way the name and colour already do.

**Sheets align left instead of centring.** Every scrollable sheet body in the app was centring its contents, which is invisible while every row is full width and ruinous the moment one is not: in the block sheets the widest row is start and end side by side, so at a larger text scale that row outgrew the sheet and pushed the labels off both edges. ACTIVITY read as "g. Study, Gym, Sleep". Seventeen of them are left-aligned now, and given the full width to be left-aligned in. The two confirmation pages that are meant to be centred still are.

**And start sits above end in the narrow sheets.** Two time rows with their AM/PM toggles cannot fit a 470pt sheet at any larger text scale. Stacked, each fits with room to spare and the sheet keeps its width rather than growing to hide the problem.

## v1.31.0

**Applying a week template shows you the whole week.** "Apply to the week of" with a single circled date left you to work out which seven days that was, and to guess whether the week ran from Sunday or from the day you clicked, while every one of those days was about to be replaced. All seven are ringed now, in the accent, with the date you picked keeping its filled circle so the week is visible without losing which date the picker holds. It rings the same Sunday-first week the writer uses, so what is circled is exactly what gets written.

## v1.32.0

**The side rail selects on the press, not the release.** A button fires on mouse up, and up is the half of a click that can miss: the pill grows under the cursor as it is pressed, the pointer drifts a few points, and the release lands outside the control that was pressed, which macOS treats as a cancelled click. That was the click that did nothing and the second one that worked. On top of that the click target was the pill's unscaled layout box while the pill was drawn at up to 1.4 times that, so everything it gained on hover was outside anything clickable. Each pill now records its true size and lays a capsule target over itself at exactly the size it is drawn, growing and shrinking with it, as an overlay so it can spill over its neighbours without pushing them.

**Alarms can be a sound you bring yourself.** Add sound opens Finder filtered to audio, and the file is copied into Meridian's own folder rather than remembered by path. A path into Downloads is a promise the app cannot keep: the file gets renamed, tidied away or unplugged, and the alarm that was supposed to wake you plays nothing. Two files of the same name both survive. Your own sounds are listed above the built-in ringtones, since a sound you went and found is the one you meant.

**And it can be made louder than it was recorded.** An Amplify bar under the alarm sound, up to eight times, applied to the alarm's own audio rather than to the machine. It multiplies on top of the auto-raise: a Mac at 15% with the route set to raise to 30% plays the file at the chosen gain on top of that 30%, which the row now says out loud. The Mac's live volume sits beside it, updating as you change it. That reading used to be driven by a timer built in the view's initialiser, which every redraw of the page restarted from zero, so it rarely fired at all.

**Every play button is a stop button.** These sounds run up to half a minute, and a button that starts one without being able to stop it leaves sitting through it as the only way out. One `afplay` slot behind all of them, so starting any preview stops the last and exactly one button ever shows bars. A ringing alarm is not on that slot: it owns its own process, and nothing in Settings should be able to cut a real alarm short.

**Look ats take notes and, if they need one, a deadline.** Both are optional in both places they are written, right-clicking a session in any of the three schedule views and the Tasks add button. The deadline switch is off by default, because most look ats are "do this during that session" and arriving with a date filled in would invent one you never set. Given a deadline, it warns ten minutes before and again when it is due, through the Tasks category like everything else, each once, with a Done button. Written after its own ten-minute mark, it gets only the warning that is still true.

**Notes boxes stop eating the page's scroll.** A `TextEditor` is a text view inside its own scroll view, and that inner one claims every scroll event over it whether or not it has anywhere to go. Since a notes field usually sits in the middle of a form, the page stopped scrolling exactly where the pointer naturally rests. All eleven of them, create and edit alike, now hand the event up when their own content already fits, and scroll themselves only when it genuinely does not.

**Fifteen more typefaces.** Five for the clock, chosen to be told apart across a room rather than to differ subtly: Poster, Script, Squared, Condensed, Chalk, each with its own letter-spacing, and Script with none at all because its letters are drawn to touch. Ten for the app: Georgia, Bodoni, Palatino, Hoefler, Cochin, Gill Sans, Futura, Verdana, Mono, Typewriter. Baskerville, Charter, Helvetica and PT Sans were tried first and dropped for sitting too close to faces already on the list. The tiles preview at regular weight rather than medium, which is what was flattening them into looking the same.

**Weekly view names the dates.** Each weekday tab carries its date underneath, from the same function the blocks under it use, so a tab and its contents always agree about which Tuesday they mean.

## v1.33.0

**A rotation owns its days.** Each letter pointed at a shared day template and read its blocks through that pointer, so deleting the template took the rotation's day with it: the letters kept appearing on the calendar with nothing behind them and no way to remove them. The day now lives on the letter. The day template is a copy made for convenience, named for where it came from, "School Rotation A" rather than "Day A", and deleting the copy changes nothing. Rotations saved before this have their days lifted out of the templates they pointed at, once, on the way in.

**And the letter badges are gone from the calendar.** A rotation says what a day is through the strip across its contents. A bare "A" in a circle beside the date was a second claim about the same day, computed from the pattern rather than from the day, so it outlived everything it described. A letter with nothing under it no longer draws at all.

**Sol can write look ats.** It could see tasks, reminders, blocks and rotations, but not the one thing that hangs off a session. Now it can add one, with an optional session matched by name across the next two weeks, optional notes, and an optional deadline, and edit one by id: text, notes, deadline, or done. A session name it cannot find is not a failure, the note is kept unattached and the reply says why, rather than throwing the sentence away.

**And a name clash no longer bins the rotation it just built.** Creating a rotation whose name was taken refused outright and dropped everything, which on a seven-letter rotation is a page of work and a minute of waiting thrown away over a name. It stages the rotation anyway under a free name, opens the editor on it, and says what it found. Nothing reaches disk until Save Rotation either way, so renaming, cancelling, or going to edit the original all cost nothing.

**The provider page lives inside the chat window.** It was a sheet over a borderless panel, which AppKit draws outside the window's own rounding, so opening it squared off the chat's corners. Pressing the key now swaps the window's body for the page, with a framed Back button and the key itself turning into a back arrow. The window masks its own corners as well, the way the voice window already did.

**Notes boxes stop eating the page's scroll.** A text editor is a text view inside its own scroll view, and that inner one claims every scroll event over it whether or not it has anywhere to go. Since a notes field usually sits in the middle of a form, the page stopped scrolling exactly where the pointer rests. All eleven now hand the event up when their own content already fits.

**Your Days.** A birthday, set once and greeted every year, and any other day that comes round: an anniversary, a first day, the day someone lands. Month and day, no year, because that is what these are. They appear wherever holidays appear and yours come first, since a day that is both your birthday and Pi Day is your birthday.

**Smaller things.** A banner's title wraps to two lines instead of truncating, and a notification with no notes opens as a card rather than a one-line strip. The timeline's weather sits beside the date with its temperatures under it, which takes a third off the header. Weekday tabs carry their dates. Leaving the schedule puts all three of its pages back on today. Day-template lists start folded. Fifteen sheets that were sized below the app's floor grew. The chat's send button is centred in its pill.

## v1.34.0

**A local model can be asked a question again.** Sol on Ollama took twenty seconds to answer "hi", and the reason was not the model: every message carried the whole instruction set and a term of blocks, sixteen thousand tokens of prefill before it wrote a word. Measured against the same model on the same machine, the same greeting: 22.0s before, 2.8s after. Hosted models are untouched, they read that context for free.

**It asks for what it needs instead of being handed everything.** A new lookup action fetches one day, a week, the weekly pattern, reminders, medicine, tasks, look ats, rotations, one letter's day, countdowns, your days or settings, and the answer goes back into the same turn for the model to answer from. The state it is given up front is now a summary on purpose: one round trip when detail is needed, ten thousand tokens saved on every message where it is not.

**And it is told, at the top, that it cannot see your data.** It could previously answer "you have no sessions today" without looking, or invent a plausible reminder with a plausible id. Six hard rules now lead the prompt: it cannot see reminders, tasks or blocks; a question about them is answered with a lookup and nothing else; never claim there are none unless a lookup in that conversation said so; never write "let me check" without the block that does it; never invent an example; and every fact about the schedule must come from a lookup.

**It was imitating itself.** Lookup output was written into the conversation history as if the assistant had said it, magnifying glass and ids included, so the next question produced more text in that shape with invented rows. Lookup output no longer enters the history, the panel shows only that it checked, and anything displayed is scrubbed of ids: the model still gets them so it can edit and delete, it simply cannot print them.

**Sol can now change what it can see.** Editing a reminder keeps its id and its place in a repeat rather than deleting and rebuilding it. Tasks can be edited, completed or deleted, look ats deleted, and a moved deadline re-arms both of its warnings. `edit_calendar_block` is accepted as the name for editing a dated block, which is what the model reaches for and is not wrong. Reminders can finally be created as repeats: daily, weekly, monthly, or on chosen weekdays.

**Every one of those was tested rather than assumed.** Fifteen phrasings driven through the real prompt against a local 7B, checking both the action chosen and whether its JSON carried the fields the app requires. Two failed and are fixed: the missing edit name above, and "add a session", which the app uses for two different things and the prompt only explained one of.

**The voice window sends on silence.** Two seconds without new transcription ends the turn, watching the words rather than the microphone, so a pause mid-sentence does not cut you off and background noise does not count as speech. Its window is taller, with room for five lines of transcript that scroll rather than truncate, and a confirmation now appears there: a spoken request to delete something used to wait on a card only the chat window could show.

**Smaller things.** The provider page lives inside the chat window instead of a sheet that squared off its corners. Notes fields stop swallowing the page's scroll. Days that are yours: a birthday greeted every year, and any anniversary you add. Rotations own their days, so deleting a day template no longer empties one, and letters no longer appear on days with nothing on them.

## v1.35.0

**Sol on a local model was answering with no idea what day it is.** Asked for a reminder tomorrow at half four, it wrote one for 19 October 2023 — its training year — and asked again, moved it to the 20th. The date was in its context the whole time, and the compact prompt built for local models threw it away: that condenser keeps instruction lines by shape, fences and headings and bullets, and live state has none of those shapes. Every local message went out with the heading `CURRENT APP STATE:` and nothing under it. No date, no timezone, no anchors, no contacts, no blocks, no reminders. The state is now spliced in after condensing and never passes through it, so a 7B gets the same facts a hosted model does, still row-limited so the prefill stays cheap. Most of the hallucination that survived v1.34.0 was this.

**A reminder dated in the past is refused rather than filed.** It would never fire, so it is always a mistake rather than an instruction, and it now says so with the date it was given instead of leaving a reminder that silently does nothing.

**And "Could not connect to the server" says which server.** On the local provider that sentence only ever means one thing, so it now reads: can't reach Ollama, start it and send this again.

**The wave stops being a rectangle of light.** Its glow is a blur under the stroke, and the canvas it is drawn in clips to its own bounds, so the halo was cut flat on all four sides — a frame around the light exactly where the wave got loud enough to reach it. The wave is drawn inside a margin now, same size as before, with the glow fading into open space.

**The voice window is as tall as what is in it.** It was fixed at 340 points, which either clipped what it had to show or left a hole where nothing was. It measures its content and grows from the bottom edge upward, since it sits low on the screen on purpose and growing downward would push the caption off the display. The transcript grows the window rather than scrolling inside a box, measured with the real font at the real width.

**Everything the typed window can show, the spoken one shows too.** Receipts were one line with "+2 more" after them, which named a change without saying what it was; all of them appear now, wrapped rather than truncated. Confirmation cards are the same view the chat panel draws, email previews included, one card per change with its own two buttons, and Confirm all when there is more than one. It used to show the first and confirm all of them on a single press.

**Autosend listens to the microphone, not the transcriber.** Two seconds of silence ends the turn, measured against the room's own noise floor rather than a fixed number, so it works the same at a quiet desk and in a loud dorm. A thinking "uhhh" makes no words but it does make sound, and sound holds the turn open, which is the whole reason it is measured this way. Four seconds without a new word also ends it, but only once there is a gap to end it in — that one exists for a room where something is making noise continuously and the first clock would never run down.

**A mute button, and a way to take it back.** One circle beside Send, its icon saying which state you are in. Muting closes the microphone without ending the turn: what you already said stays on screen and stays queued, and both clocks stop, so a pause lasts as long as you leave it. Cancel appears from the first transcribed word, open or paused, and empties the analyser as well as the screen — clearing only the text would leave every word still inside it, and the next partial would put them all back.

## v1.36.0

**Today's check-in has a way in that cannot be missed.** It was only ever offered by the banner ten minutes before bed, and a banner can be closed with its little x, buried under the bedtime one that follows it, or simply not be there when you look up. A big pill sits above the clock on the home page from that same moment until midnight, on the days there is something to answer for, and opens the same window. It goes when the check-in is finished from either place, or when the banner's own button is pressed, since going there from the banner is answering it. The day it was answered is written down, so quitting the app between the prompt and midnight does not bring it back.

**And it says something at the end.** Tick every last one and it tells you so, in one of seven sentences picked by the date rather than at random, so it does not reshuffle while you are reading it and is not the same line every night. Whatever the answers were, the last page ends with the only thing left to do: go prepare for sleep.

## v1.37.0

**Alarms can be silenced per output, and can pause what you were listening to.** Each row under Alarm Volume has its own speaker button: alarms in headphones can be silent while the ones through the speakers still ring, and silent means the window still opens and still waits to be answered rather than not arriving. Beside it, an Interrupt button that pauses whatever is already playing on that output while the alarm rings and starts it again the moment you press Snooze or End. It only ever presses the key when the output really is playing something, since play/pause is a toggle and pressing it into silence would start something at two in the morning rather than stop it, and it only ever resumes what it itself paused. Which output counts is decided when the alarm fires, from where sound is actually going, not from what happens to be plugged in.

**Reminders and tasks always ring.** The choice between a banner and an alarm is gone for those two, along with their rows in Settings. A reminder that slides off the screen after eight seconds is one you can miss while looking somewhere else, and missing it is the only way either of them can fail. Enforced where the style is read rather than in the settings page, so nothing else has to remember.

**A banner and an alarm now offer the same answers.** Switching a category to Banner used to drop Snooze and End entirely, because only the alarm window was ever given them; the banner carries them now, in the same shapes. The pre-sleep check-in works the other way round and had the same hole: it only ever arrived as a banner, so setting Sleep Reminders to Alarm lost the way in to the check-in. A banner carrying buttons waits to be answered rather than running its dwell, since a Snooze that disappears after five seconds was never really offered.

**Midnight moves the schedule onto the new day.** All three pages read the selected day, so at 00:00 the weekday tab, the calendar square and the timeline column all sat on a day that had ended, beside a "today" marker that had already moved on. Checked against the civil day rather than a timer, so waking from sleep or changing timezone lands in the same place.

**And paging the calendar no longer moves the selection.** The month arrows were writing the selected day itself, to the first of the month they landed on, so going forward a month and back again left you on the 1st instead of the day you started from. Browsing a month and choosing a day are two different things and now have two different pieces of state; choosing a day from anywhere ends the browsing.

**Smaller things.** The two-finger swipe that changed weeks in the timeline is gone, since it kept changing the week when the intent was to scroll the grid. Clock font previews read 12:00.

## v1.38.0

**A repeating reminder no longer deletes itself the first time it rings.** The alarm's button was built the same way for every reminder: press it and the reminder was deleted, repeat or not. A repeat rolls itself forward to its next occurrence before it rings, so by the time the alarm was on screen there was nothing left to advance and the press took the whole series instead. It now finishes a one-off and only acknowledges a repeat, and the button says Done rather than End on one, because End reads as ending the repeat. The same line existed in the notification and Lock Screen action router and is fixed there too. Marking one done had a quieter version of the same fault: it deleted whenever the next occurrence came back empty, which a chosen-days repeat with no days left on it can do, so a series could be destroyed to report a broken pattern.

**Reminders can repeat every second or third week.** Every repeat carries an interval now, chosen days included, so Saturdays every other week is one reminder rather than a thing you keep in your head. The weeks are counted from the start of the week at both ends, which is the whole rule: Sunday and Saturday of one weekend have to agree about which fortnight they are in, and counting from the days themselves puts them six days apart and in different phases. The next-occurrence walk and the calendar's own pattern match read the same rule, so what rings and what is drawn cannot disagree. Sol can set it as well.

**Pushing a rotation.** A school closes for three days and the rotation does not skip three letters, it stops and picks up where it left off. Letter rotation push in the calendar's sidebar draws a run of days on the grid, by dragging or a click at a time, and slides the letter on the first of them, and every letter after it, forward to the next day the rotation actually runs. The days you draw count as school days, not calendar days: a run across a weekend in a Monday to Friday cycle pushes by four, and the letter lands on Monday rather than on the next square. The run is built up rather than asked about the moment you let go, clicking a day already in it takes that day and everything after it back off, and a drag that reaches the edge of the month is offered a way into the next one without letting go. Undo covers it, rotations included.

**A rotation can start on any letter.** Applying a template asks which letter the first day is, rather than assuming A and leaving you to count backwards to a start date that would make A land right. Coming back from a break in the middle of a cycle is the ordinary case. The choice is remembered, so pushing a later edit of the template into a term that began on a B day does not quietly reset it to A.

## v1.39.0

**A click on the page behind a panel closes it.** Every window the app puts on top of a page is a sheet, and macOS answers a click on the window behind one with a beep, which says "you cannot do that" when what was meant was "I am done with this". One monitor now turns that click into Escape and sends it to the sheet. Escape is the path SwiftUI already understands, so the panel closes through its own machinery and the state that opened it is reset; ending the sheet from AppKit instead would take it off the screen with SwiftUI still believing it was there, and it could never be opened again. Nothing is saved on the way out: a panel with a Cancel button runs that, and one without simply closes. Real windows are untouched, and by construction rather than by a list of exceptions.

**The reminders list is one of those panels now.** It had its own title bar on the grounds that it was a reference list to keep open beside the calendar. In practice it was one more window to find and close, and it was the only panel that did not answer to a click behind it. It has a Done button where the close button was.

**Every button in every panel has a frame, and the frame is the button.** Cancel and Save on the block editors were bare words with a hitbox the size of the letters, so a press that landed on the button you could see did nothing. Those, and the same pair on eight other panels, are the app's own framed button now. Another eighty-eight buttons were drawn with a frame but had never been told the frame was theirs to answer for, and each one now carries the exact shape it is drawn as. The three system alerts are left as they are, since macOS draws those and will not take a frame from us.

**Second clocks, plural.** Up to ten of them, each with the date above the time, since thirteen hours ahead is usually a different day and a clock reading 23:37 does not say which. The zone button grows a plus when the pointer is on it, and the list ticks and unticks with the window staying open until Done, chosen places first. The main clock now sits in a slot as wide as the widest time its face can draw, measured rather than guessed, so nine o'clock and ten o'clock stop moving everything beside them; the clocks themselves hang off a slot of no height, so ten of them cannot push the line under the clock down the page.

**The weather and the date moved to the corner of the home page.** They were in the bar above every page in the app, which is the wrong home for two things you glance at rather than act on, and they were crowding the quote.

## v1.40.0

**Voice mode quietens the room.** Whatever is playing is paused for the length of the conversation and started again when the window closes. Both halves needed it: music over the microphone is transcribed along with the question, and an answer spoken underneath a song is not an answer anyone can hear. Two things now ask for the device to be quiet and they overlap, so the pause is held rather than flagged: an alarm ringing mid conversation no longer restarts the music when it is answered.

**Kokoro is handed words, never digits.** The prompt asks for them and a hosted model obliges, but a local one does not and the answer is spoken before anyone could object to it. So the last thing between the model and the speaker rewrites what it is given: half past eight rather than 08:30, twenty twenty six rather than 2026, ninth rather than 9th, percent rather than the sign. Times are read before plain numbers, so a colon cannot split an hour from its minutes, and anything longer than four digits is dropped rather than guessed at, because a wrong word said confidently is worse than a missing one. The spoken rules themselves are stricter too: no digits, no emoji, and only the four marks a sentence actually needs.

**And it finishes its sentence after looking something up.** Asking what was on today showed the lookup happening and then went quiet. A lookup is answered by a second request the app makes on the model's behalf, and that request was sent without the handler that splits sentences off to the speaker; the words that actually answered the question were never spoken. The turn also ended in the gap between the two requests, before the answer existed.

**Sol knows what you are in and what is next.** It always had the clock, and nothing telling it what the clock meant against the day, so it compared eight pairs of times in its head and got it wrong. The app states both outright now, worked out by the same code the home page uses, and the day's rows are marked: on now, next, already finished.

## v1.40.1

**Voice mode sends what you said again.** The silence detector compared loudness against the room using a fixed margin, on the square-root curve the wave is drawn from. That curve exists to make a quiet voice move the wave, and it lifts a silent room to about 0.08 while speech sits near 0.6, so a room varying by more than the margin kept the gate open on nothing at all. The clock never ran down and a finished sentence sat on screen, unsent, for as long as you left it. Speech is several times the energy of a room rather than a fixed amount more, so the test is a ratio now, taken on the microphone's own units, with an absolute floor under it so a silent room cannot promote its own hiss to speech by being quiet enough. Six seconds after the last new word the turn closes regardless: every other rule needs the microphone to agree the room went quiet, and one a fan can hold open forever is one that can lose a sentence.

**And a sentence that never finalises is no longer thrown away.** The analyser keeps only results it has marked final, and a short sentence can be spoken, shown on screen, and finalise as nothing. The turn was then dropped in silence. What was last on screen is sent in that case, since it is the same text that was being read.

## v1.41.0

**The app reads what you typed before the model does.** Most of what anyone says to Sol is one instruction about one thing, and sending "move English to 4pm" to a language model means waiting on a network round trip for an answer the app already had. A parser now sits in front of the chat and tries the sentence itself: what kind of thing you mean, which one of them, and what to do to it. It reads sessions, look ats, tasks, reminders, countdowns, medicine and the app's own switches, which is the same list the model can touch, so nothing is reachable one way and not the other. When it is sure, it says what it is about to do and waits: `Edit "History 1 (10 am to 11 am)" to "History 1 (10 am to 12 am)"?` with Yes under it, and Use AI instead beside that for the times it has understood the wrong thing. When it is not sure, the sentence goes to the model with no card and no question, because a confirmation box that appears half the time is worse than one that never does.

**Dates come from the code, not from the model.** "Remind me Thursday" is arithmetic on a calendar and a language model is the wrong tool for arithmetic: it will confidently name a Thursday that is not the next one. Weekday names, "tomorrow", "in two hours", "every other Tuesday" and the rest are resolved against the real calendar, in a fixed order, so the answer is the same every time it is asked.

**Telling two similar sessions apart.** A week has five History lessons in it and the names people type are short. Matching is scored rather than fuzzy: a trailing number or letter is part of the name, so History 1 is not History 9; a prefix has to be at least three characters and half the word, so "gym" is not Study Hall G; and when the best two candidates are close, the parser declines rather than guessing, and the sentence goes to the model. Being unsure out loud is cheap. Editing the wrong lesson is not.

**It can be switched off.** Settings, AI mode, one toggle. Off, every sentence goes to the model exactly as before.

## v1.42.0

**Meridian can be the wallpaper.** The home page, the clock, the date and the quote, drawn on the desktop itself rather than in a window. The glass slab that holds the traffic lights does not come with it, since there are no traffic lights on a desktop. The page sits below the layer Finder keeps its icons on, so files on the desktop stay visible and stay clickable.

**The buttons come too, and they are yours to place.** Inbox, navigator, dose check, clocks and countdown live in one box you can drag anywhere, on top of everything, on every desktop. Clicking the pill opens it, hovering away closes it. Each button can be turned off on its own, and the whole box can be turned off, from a card in the menu bar built for the purpose rather than the plain menu that was there. They are separate always-on-top panels rather than one sheet over the screen, which is what made an earlier attempt swallow every click on the Mac. They also stand down while Meridian itself is in front, so you never see two of each.

**Themes, and themes you make yourself.** An accent used to be the whole of it. A theme is now four choices: the accent, the text, the app's frame and the background, saved under a name of your own. Eighteen accents ship, ten built-in themes ship, and the pair you already had for day and night is now any two themes you like rather than onyx and bright.

**A photograph or a film behind it.** Chosen in Settings, cropped in a frame that is the exact shape of your screen, because a crop judged in a square well is wrong the moment it is stretched across a display. The same picture shows behind the app's own home window, so the window and the wallpaper agree. Or use the Mac's own wallpaper and Meridian will not touch it at all. The clock on top of it comes two ways: a framed slab, or faded, where the picture darkens and blurs into the numbers.

**It costs about what an idle app should.** Profiled rather than guessed at: the home page no longer redraws every second for a clock that only some of it contains, the wallpaper page draws nothing while it is hidden, the menu bar card is taken down rather than parked, and the pointer tracking runs at half a hertz until something is actually on screen for the pointer to be over. Idle went from thirty-seven energy impact to low single digits with nothing given up.

## v1.43.0

**A task's sessions are planned in a window built for tasks.** Choosing when to work on an essay used to open the block editor, which asks which days of the week it repeats on and which weeks to write it into. An essay does not repeat. The new window asks the only question a deadline leaves: which of the days you have left. Every day between today and the due date is measured first and says how much room is in it, so a day that is already full looks full instead of being somewhere you find out after picking it. Today starts at the current time and the last day ends at the due time, which is what between now and then actually means, and free time is counted between when you get up and when you sleep. The openings on a day are offered as chips, the length is five presets or typed in hours and minutes, and anything that runs over the deadline or lands on top of something is refused with what is open instead. Several sittings can be stacked before the task is made.

**Every window that asks for a time takes AM and PM.** There was one clock row with an AM/PM toggle, on the block editor, and eight other places that asked for a 24-hour number, three of which had "(24h)" written next to the boxes, which is a control admitting it is the wrong one. There is now one row, used everywhere: task deadlines, look at deadlines, calendar blocks, assignment notify times, reminder times, medicine doses and imported blocks. Typing 14 in the hour box gives two in the afternoon rather than being refused, and typing a time straight through, 9:30, moves the caret to the minutes instead of eating the colon.

**Look ats can be edited.** They could be written and ticked off and nothing else, which was fine while a look at was one line typed on a right-click. Once they grew notes, a deadline and a session to hang off, getting any of it wrong meant deleting the note and writing it again. The same four questions the entry card asks, filled in with what is there. Moving a deadline clears the two warnings it has already sent, so the new time is actually warned about.

**The lock screen shows the wallpaper.** Nothing an app draws survives the lock screen: what is shown there is the desktop picture and only that, so a Mac with a photograph set as Meridian's wallpaper locked to a flat white field. The picture is now written as well as drawn, cropped for each screen exactly the way the page crops it, and a film becomes the frame it opens on. What never goes in it is the clock, the countdowns or the buttons. Those are live, and a photograph of a clock is a clock reading the wrong time from the moment it is taken, tinting every menu on the Mac. The lock screen has a clock of its own.

## v1.44.0

**The wallpaper comes back after you close the app window.** The page stands down whenever Meridian's own window is up, and standing down let go of the picture entirely: the loader was told to stop, which released the photograph and the film but kept the path it had been given. The next request to load that same path was then answered by doing nothing, because the path had not changed, and the page came back with nothing behind it until the app was restarted. Stopping now forgets the path as well, and standing down pauses the film rather than tearing the player down, which is what the pause was there for in the first place.

**The lines under the clock are no longer soft.** The clock frame is pushed right by half the width of the second clocks so that the clock itself, rather than the frame, lands in the middle of the screen, and everything in the frame that is not the clock is pushed back by the same amount. That amount is measured, so it was a fraction of a point, and anything drawn on a fraction of a pixel is resampled: the occasion pill and the two lines under the clock came out faintly out of focus while the digits beside them stayed sharp, because the digits are the one thing in the frame not offset by it. It is rounded to a whole point now, at both ends, so the two offsets still cancel exactly.

**Faded no longer fogs over when you switch desktops.** It put a material under the darkening, to blur the picture as well as dim it. A material paints no colour of its own; it samples what is behind it. With the Mac's own wallpaper chosen there is nothing behind it to sample, so it fell back to its own near-white fill, and switching desktops invalidates that sample for the length of the animation, which read as a white fog that cleared when the swipe settled. Screen capture cannot resolve the sample either, so the fog could not even be photographed. The fade is a plain gradient now: it composites the same mid-swipe as at rest, it screenshots, and it is a little deeper to make up the dimming the material had been contributing. The text carries its own shadow, so thin type stays readable over a bright photograph as well as a dark one.

**And the clock sits where it looks centred.** Two spacers put it in the true middle, but the next-up card lives below the lower one and takes about seventy points with it, lifting everything above by half of that.

### Underneath

**A save that fails now says so.** Every store wrote itself with `try?` around the encode and `try?` around the write, two swallowed errors each, so a full disk, a file the sandbox would not let us touch, and a value that would not encode all looked exactly like a success. You would find out the next morning. There is one `write` and one `read` now, they report what failed and why, and the last failure is kept so it can be surfaced. Reading is separated the same way: a file that is absent on first run is silence, a file that exists and will not decode is said out loud, because that is either a migration that was never written or a file that got truncated.

**Settings stop hitting the disk a hundred times a minute.** `saveSettings` is called from a hundred-odd places and each call encoded a struct of seventy-odd fields and wrote it, so dragging the font-size slider wrote the file once a frame. The write is coalesced into a quarter second now. Everything that has to be immediate still is: moving timezone rewrites blocks, and the theme, the audio policy and the personal-day list all change as you flip the switch. Quitting flushes whatever is still waiting, so nothing is lost on the way out.

**Date formatters are built once instead of fifty times.** `DateFormatter` is one of the most expensive objects in Foundation to make, and there were fifty being built inline, several inside loops, two inside computed properties that rebuilt them on every read from inside a view body. They come from one cache now, keyed by format, zone and locale, and never reconfigured after they go in, which is what makes them safe to use from the mail and AI code as well as from views.

**And the pomodoro countdown no longer redraws the whole app.** It was a published property on the central store, decremented once a second, so every view observing that store was invalidated sixty times a minute to redraw schedules that had not changed. Four places actually show the number. They observe it directly now, the same arrangement the home clock's seconds already used. The other twelve pomodoro values stay where they were: they change when you press a button, not on a timer.

**One fewer guess about timing.** Choosing "Plan a session" closed one sheet and opened another by waiting a third of a second and hoping. A slow frame and the second sheet is asked for while the first is still leaving, which SwiftUI answers by presenting nothing. It now fires when the sheet is actually gone.

## v1.44.1

**The block card opens on the wallpaper too.** Hovering the activity name or the countdown under the clock has always opened a card naming the block behind it, with its hours, its teacher and its room. Out on the desktop it did nothing, and the comment in the code said why: the page takes no mouse events at all, on purpose, so that clicks reach the desktop and your files stay clickable. Nothing that ignores the mouse can be told the pointer is over it. So the two lines report where they are instead, and the pointer that is already being followed for the floating buttons is compared against them. No new timer and no new monitor, so it costs nothing when nobody is hovering.

**And the lines are easier to hit.** A line of text is a thin target, and out there it is being aimed at across a desktop rather than inside a window, so the area that answers is grown sixty points either side and five above and below. Five rather than more because the two lines sit twelve points apart, and a band that reached further would grow into its neighbour and start answering for the wrong one.

## v1.45.0

**The clock fits a thirteen inch screen.** The main clock sits between the second clocks and an invisible twin of them on the far side, and that twin is what keeps the digits in the middle of the page rather than pushed left by whatever hangs off the right. It also means the row asks for a hundred and ninety points either side before the clock is drawn at all, which on a thirteen inch display is wider than the window, and the clock was the thing that gave way. The second clocks now move underneath when the width runs out, where there is as much room as they need. Wrapping rather than shrinking, because the clock is the one thing on that page that should never be smaller than it has to be. With no second clocks at all the two reserved columns are gone entirely, which is three hundred and eighty points the clock gets back on any screen.

**Check Dose lists the whole course.** It showed a week, on the reasoning that a list should not turn into a calendar. Beside a reminders calendar that draws every day of the course, a sheet stopping after seven of them reads as doses going missing. It now asks each course how long it actually runs, through the same function the calendar uses to decide what to paint, so the two cannot disagree about the length of a course. The sheet already scrolled.

**The text over a photograph is heavier.** The lines under the clock, the second clocks and the pomodoro line were all drawn at around two thirds opacity, which is fine over Meridian's own colour and thin over a bright photograph. They sit nearer nine tenths now.

**The menu bar card does not list reminders.** It is for what is true right now and what is about to be: the block you are in, the one after it, a countdown landing today. A reminder is neither. Its whole job is to speak up at the moment it matters, and naming the next one turns a thing you had safely forgotten into a thing you are watching.

## v1.46.0

**Your wallpaper is kept, not pointed at.** Meridian used to remember where the picture you chose was, which is a promise nobody made: a photograph in Downloads gets tidied away and the wallpaper went blank with no way back. Whatever you choose is now copied into Meridian's own folder and the copy is what gets used, so moving, renaming or deleting the original does nothing. A picture chosen before this version is taken in the first time Meridian launches, while the file is still where you left it.

**Every picture you have used is a click away.** Under the clock styles in Appearance there is a row of everything chosen before. Click one and it is the wallpaper again, framed the way you last left it, because the crop is remembered per picture rather than once for all of them. Hover and an X removes it. Choosing the same photograph twice is recognised as one picture rather than kept twice, and the row is newest first by when you chose each one, not by when it was taken.

**The top bar is Liquid Glass over a photograph.** The picture now sits behind the whole window instead of inside the home page, so opening the bar moves the buttons and nothing else. On the home page the bar is a clear glass pill floating on the photograph; on every other page it is a clear glass strip across the top. Clear rather than frosted is the whole look: frosted glass diffuses what is behind it into a soft wash, and clear glass lenses it, so the sky stays the sky. The buttons on it are solid enough to read against any of it.

**The home page reads over a photograph.** The chips along the top had a pale film over them, which was frosted glass taking the bright theme's light appearance; they are dark glass now, with their text lifted towards white. The dots down the side turn white when there is a dark picture behind them. The second clocks get a soft dark ground of their own, since they sit at the end of the clock's slab where its wash has already faded out.

**The buttons out on the desktop work again.** Inbox, Countdown and the timezone button opened Meridian and then did nothing. Pressing one asks for a sheet and then opens the window, and a closed window builds the home page after the request is already waiting, so the page never saw it. It now reads whatever is waiting the moment it appears. The navigator always worked because it asks for a page, not a sheet.

**Smaller things.** The menu bar setting shows Meridian's actual menu bar mark instead of an alarm clock, and collapsing to it is the default. The window controls sit a little lower. Out on the desktop the clock and everything with it sit lower too, since a bare screen has no bar above it and the middle of the window reads high there.

## v1.47.0

**The faded clock adapts to what is behind it.** The faded clock stands on a soft darkening of the picture and a shadow under every letter, and how much of either a picture needs depends entirely on the picture. Over a busy photograph, a treeline against a sunset, the darkening disappears into the texture it is hiding and looks right. Over a flat field such as the Macintosh wallpaper it has nothing to disappear into, and it sat in the middle of the screen as a brown smudge. The part of the picture behind the clock is now measured, how busy it is and how bright, and the ground follows it: a busy photograph gets all of it, and a flat or smooth one gets no darkening and a glow under the lines instead, so the accent and red lines still read. For the Mac's own wallpaper the choice is read from macOS's wallpaper store, because the public call goes on naming an old picture after the wallpaper has changed. A wallpaper there is no way to look at gets an answer in between.

**The block card on the wallpaper is not shadowed.** It hung inside the clock's shadowed ground, and every line of its text came out smeared with the same dark halo as the clock. It hangs outside it now.

**AI has its own page in Settings.** Contacts Sol Can Call, the AI Chat Shortcut, Natural language and Voice moved out of General, where they had grown to half the page, onto a page of their own between Notifications and Google. The voice box says "Select your AI voice", and natural language says in two short sentences what it does.

**Hover cards stay on screen.** The card that opens over a session in Calendar measured its own height and read it back through a preference, and that measurement never reached it. It went on believing it was zero points tall, never moved up, and a session near the bottom of the window hung its card off the edge. It is placed by a layout now, which is handed the card's size in the same pass that places it.

**Saving an edited rotation asks the right question.** The answers are Change all future applied days, Change all applied days and Save only, and clicking the background leaves without saving. Both change answers really rewrite the days now. Updating the applied weeks used to change the rotation and never the days, so a session added to Day D landed in the rotation and on none of the D days, and every D day broke apart into a plain list. A day is rewritten only while it still holds its letter's day, so a day changed by hand is left alone; anything added on top of a letter day stays; and a session the edit did not touch keeps its identity, and its reminders and notes with it. Days left behind by the old answer are caught too: a difference that shows up on nearly every day of one letter was a change to that letter, not a dozen edits by hand, and it is carried over. The whole rewrite is one step of undo.

**Notification history.** A banner is gone in seconds and an alarm the moment it is answered, and nothing kept a record of either. The menu bar card has a Notification history row, and it opens a card at the top right of the screen, where notifications appear, with the last thirty things Meridian showed you: session warnings, starts and ends, reminders, tasks, sleep, the pomodoro and medicine doses, and whether each came as a banner or an alarm. Each is recorded as it is shown, after the category switches have had their say, and the list is kept across launches.

**Timeline blocks never grow past their slot.** A block drew whatever its row thresholds allowed whether it had the room or not, and the thresholds were set for the default text size, so at a larger one a block with notes grew down over the block after it. Blocks are exactly their own height now. The title always comes first, and the notes are drawn whole and cut off at the edge, with hovering there to show the rest. The time row says when a session ends as well as when it starts.

**Today stands out in the timeline.** Its column carries a wash from the top of the day to the bottom, its header is shaded more strongly than a selected day's, and on a letter day it names the letter.

**Smaller things.** Adding a session from a day selected in Calendar starts with that day's week already ticked. The navigator out on the desktop opens Schedule on Calendar, the same as the navigator in the app.

## v1.47.1

**A reminder spaced weeks apart stays that way after a restart.** Every 2 weeks, every 3 days and every other month arrived in v1.38.0, and not one of them was ever written to disk. A reminder is saved through a hand-written list of its fields, the spacing was left off that list, and Swift says nothing about a field left out: it just skips it. So a reminder kept its spacing for as long as Meridian stayed open, then came back from the next launch as a plain weekly, daily or monthly repeat and rang on the weeks in between as well. The spacing is on the list now and read back at launch, and every other type saved through a list like it was checked for the same gap; nothing else that should be kept was missing. A spacing set before this version was never saved anywhere, so a reminder that lost one needs it set once more, and from then on it holds.

## v1.48.0

**The window buttons are macOS's own.** The pill at the top of the page drew three coloured circles, which is a snapshot of how one release of macOS drew window buttons and ages the moment the system's change. It holds the real ones now, borrowed out of the title bar this window never shows, so they look like whatever the Mac is running and they bring their own behaviour with them: hovering any of the three shows all three symbols, and hovering the green one opens the menu with Fill, Move & Resize and every tiling arrangement, which no drawn circle could ever offer. They are a little larger than the system's fourteen points and a little further apart, since they sit in a pill of their own rather than in a corner. The pill is shorter, it no longer has to be hovered to open, and the top bar toggle beside it is a pill too.

**Full screen gives the buttons back to macOS.** Up there the system has its own place for them, at the top edge, brought down by pushing the pointer into it, and a second set in the middle of the page would be Meridian answering a question the system has already answered. Only the top bar toggle stays. This never worked before for one reason: the app asked for a transparent title bar in every mode, and a transparent title bar in full screen is one AppKit parks off screen and never brings back. It is a real bar up there now, and the decision is made before the transition rather than after it, which is why it used to work once per launch and never again.

**The menu bar card opens on a click, and does everything.** Hovering the icon opened a card to read and clicking it opened a system menu to act on, which is two answers to one question. The card is the only answer now: a click opens it and it stays until you click elsewhere. Everything the menu had is in it, between the schedule and the notification history: Add Schedule Block, Add Reminder, Add Task and Add Pomodoro Timer, which becomes Pause or Resume and End while a pomodoro is running. Quit is under the notification history. Hovering no longer opens anything, which also retires the two monitors that were watching every movement of the pointer to notice when it reached the menu bar.

**The weather is a panel, and it can live on the wallpaper.** In the corner of the home page it was a glyph and a number sharing a box with the date, which answers "is it cold" and nothing else. Weather and date are two boxes now, of one width, and the weather box answers the questions that follow: what it feels like, the day's high and low, the chance of rain, the wind and the humidity. Pressing it still switches °C and °F, and the wind switches with it. The menu bar card has a Weather switch under WALLPAPER: turned on, the same box appears out on the desktop in a window of its own, because the wallpaper page itself takes no clicks at all so your files stay clickable under it. Drag it where you like; it stays there.

**Create, Templates and Actions.** The calendar sidebar opened with a row of small buttons above the month, and the month is what the page is about. It opens with Create now, which asks the only question those buttons were all circling: how much are you planning. A session opens the window it always did, a week opens Plan Your Week, and a day is new. Building a day works the way everything else in Meridian works: build it, then say where it goes, with a switch to keep it as a template while you are building it rather than as a second errand afterwards. Templates is a card of its own holding day templates, week templates and letter rotations, and day templates finally have a window instead of living only in a rail inside Plan Your Week. Everything that acts on weeks already on the calendar, Copy week, the rotation push and Manage Weeks, is folded into Actions.

**The calendar sidebar remembers how wide you made it.** It also has an edge you can find: the strip you drag is more than twice as wide, and the cursor changes the moment you cross it rather than a beat later. The drag itself was broken in a way that was easy to miss, adding the whole gesture to the current width on every frame, so a slow pull walked the sidebar to its limit and shook while it went.

**The check-in keeps asking about what is still undone.** It only ever asked about things due today, so the one thing that genuinely needed asking again was the one thing never asked again: a deadline missed on Monday was gone from the question by Tuesday night. Tasks that were due on an earlier day and are still open now come first, oldest at the top, going back two weeks and no further, because something a month old is a decision rather than a question.

**The AI can answer a question about the rotation.** Asked for free periods on a Saturday it looked up Saturday, found an empty day and reported that there was no schedule at all; told to check an A to G day it looked up today again. Four things changed. The app says in one line where today sits in the rotation and when the next letter day is. A rotation question is looked up before the model is asked, so the whole rotation arrives with the question. Free periods are worked out by the app rather than by the model, since subtracting eight pairs of times is exactly what a small model gets wrong. And a day with nothing on it now says which day the next sessions are on, instead of implying there are none.

**Nothing writes a machine's complaint into the chat any more.** Asking Sol to check the inbox printed a warning listing the lookups it accepts, because the model had asked for one that does not exist. The inbox is a real lookup now, near-miss names land on the right one, and a name that is still unknown goes back to the model rather than to you. The same rule applies to the engine that reads your words before the AI does: when it cannot carry something out it hands the turn to the model, silently, instead of printing "Nothing happened."

**Smaller things.** Every day in the timeline carries its letter, not only today's, since a week is read across. The saved chats list in the AI window opens and closes with no animation at all. The chat's text field has the caret in it the moment the chat opens. The Plan Your Week header's Cancel and Back are framed like the buttons at the other end of it, and the templates list has room between it and the Add template button. Menu cards carry names and no explanations, and every row presses anywhere on itself. Pomodoro's heading is one line, left, with no subtitle under it, and the window pill moves out of its way.

## v1.48.1

**The window pill knows where each page keeps its own header.** Reminders and the calendar centre a month and year across the top, and the pill was sitting on it; the timeline's day names and pomodoro's heading were in the same position. Each page now says where the pill goes: past the month title on the right for reminders and the calendar, against the divider on pomodoro, and up into the header row on the pages whose own header is the first thing on the page. The calendar measures that from the middle of the grid rather than the middle of the window, since its sidebar takes the left of the page, and it follows the sidebar when you drag it wider. The side of the window belongs to the page and holds whether or not the top bar is down; the height belongs to the bar, so the pill only rides up when the bar is away and stays clear of the quote when it is not.

## v1.49.0

**Meridian is a screen saver too.** When the Mac goes idle, the page it has been showing on the desktop carries on: the second clocks beside the time, the day's pill, what is on now and how long until the next thing, the pomodoro, the countdown cards and the weather box where you left them, with the seconds and the minutes moving. macOS draws its own large clock over every screen saver, so the page leaves the time to it and sets everything else around that clock rather than drawing a second one. Meridian puts the screen saver where macOS lists them each time it opens, and brings it up to date whenever it changes.

**It stands on whatever the desktop stands on.** On Meridian's colour or one of its wallpapers, the screen saver shows the same colour, photograph or film. With your own Mac wallpaper behind it, it shows that: a photograph from its file, an aerial as the aerial itself, playing the film macOS downloaded for it in the light or dark version that matches the Mac, and a wallpaper macOS draws live from the still macOS keeps of it for the login window. The Macintosh wallpaper moves the way it does on the desktop. The Happy Mac blinks, the watch's hand goes round, the floppy flashes its question mark, the dog-cow shifts on its feet and the caret blinks, all drawn from the wallpaper's own frames on your Mac and measured against the still, so each tile lands where macOS put it. The Sequoia, Sonoma and Tahoe graphic wallpapers stay still: macOS draws them from scenes no other app can read.

**Choosing the screen saver.** Picking Meridian's colour or Meridian wallpapers makes Meridian the screen saver as well, so the Mac shows the same page when it goes idle. A new switch under the wallpaper buttons, Meridian as your screen saver, decides it outright. On, Meridian is the screen saver. Off, the screen saver becomes your own Mac wallpaper, the way System Settings shows a wallpaper as the screen saver, and Meridian leaves it alone.

**Both, and My Mac's wallpaper.** The button that used to be called My Mac's wallpaper is Both now, since that is what it is: your wallpaper with Meridian's clock and cards on it. My Mac's wallpaper is new and means exactly that, your wallpaper and nothing of Meridian's. Meridian's colour and Meridian wallpapers write a picture of their own onto the desktop, because the lock screen and the blur behind menus only ever read the desktop picture, and that used to replace your wallpaper for good. Meridian now remembers the wallpaper you had, from macOS's own record of it rather than from the one call that can only name picture files, so it knows a live wallpaper like Macintosh or an aerial too. Choosing Both or My Mac's wallpaper puts it back on every Space and display, and the settings name which one it is. Meridian wallpapers opens a card with Choose photo, Choose video and every background you used before.

**Text that reads on a light wallpaper.** The faded clock's shadows were tuned against dark photographs, and on a pale, plain wallpaper they sat around the letters as grey smudges. Over a light field with little in it, the clock and its lines are now set in dark ink with nothing under them.

**Sol knows the weather.** Asked what the weather was, it said it could not check and suggested a weather app, while the home page showed the weather beside the clock. The AI now reads what the app reads: the weather now and for each of the next seven days, the time on each of your second clocks, and today's holiday with the next few. And when it looks something up, it writes the answer out. It had been told the rows were already on screen, when the chat only ever showed a note saying it had checked.

**The engine that reads your words answers questions.** It used to handle changes only and pass every question to the AI, which on this Mac means a local model and a wait. The weather, the time here or in another city, the date, what is on now and next, what a day holds, when you are free and whether you are free at a given time, how long until something, holidays, your reminders and countdowns, and the pomodoro are now answered instantly and offline, from the same data the app's own pages show. Anything else still goes to the AI.

**And it understands more changes.** A reminder for a time that has already passed today is offered for the same time tomorrow, and the card says so, where it used to give up and hand the sentence to the AI. "Remind me tomorrow morning to bring my laptop" is a reminder, where "bring" was read as a request to edit one. "Reminder at 9pm call mom" needs no verb. And times can come from the schedule: after lunch, before Spanish I, when History 9 ends.

**Smaller things.** The clock on the desktop sits at the same height as the clock on the home page. Every holiday pill is Liquid Glass. Dragging the weather box on the desktop moves it and nothing else, where it used to switch °C and °F on the way. The floating AI window moves by its top bar again. The chat's text field is a pill at any text size.

## v1.49.1

**The window buttons stay in their pill.** Close, minimise and zoom could end up back in the window's top left corner, over the page, with an empty pill where they belonged. When the page changes, the pill holding them is replaced by a new one, and the old one asked macOS to reset the title bar's buttons even after the new one had already taken them; the reset rebuilt them in the corner. The old pill now leaves the title bar alone unless it actually hands buttons back, and each pill checks once a second that the buttons are still in it, taking them back from the corner if anything has put them there.

## v1.50.0

**The lines under the desktop clock sit right under it again.** With two or more second clocks, the column beside the clock stood taller than the clock itself, and the lines under it, what is on now and how long until the next thing, were placed under the whole column, well below the digits. The first second clock now sits level with the main one and the rest run on down beside the lines, the way the screen saver lays them out, so the lines keep their place under the clock however many cities you keep.

## v1.50.1

**Long names stay clear of the second clocks.** The second clocks beside the time run on down beside the lines under it, and a long session name reached in under them. It showed first on the screen saver, where macOS's clock is narrower than Meridian's. The second clocks now step out to the right, just past the widest line they stand beside, and glide back when the name is shorter. The lines stay centred under the clock. The desktop does the same.

## v1.51.0

**Letter rotation push/pull.** Pushing the rotation and its new opposite are one action now, and neither is drawn by dragging across days. Hover the calendar and the days that can be picked brighten a little; click one and a small card offers a green circle and a red one. Green picks the day whose letter moves, and after that only red can be picked: the day it moves to. A red day later than the green one is a push, and the rotation days between become days off. An earlier one is a pull, which brings the rest of the rotation back to start on the red day, replacing every rotation day in between outright and running any day off between them again. Both name the two dates before anything changes, and one undo takes either back.

## v1.52.0

**Notifications after quitting.** Meridian draws its own notifications and rings them from its own clock, so they used to stop the moment it quit. A new switch in Settings, under Notifications, Notify after quitting, keeps them going. As Meridian quits it hands the week ahead to its one background process, and at each moment something is due that process opens Meridian again for the notification and nothing else: the alarm window or the banner, with its sound and its buttons, End, Snooze, Taken, Done, and no window, no Dock icon, no desktop page. Once it has been answered Meridian quits again and hands over what is left. A snooze lasts across that quit, so a snoozed alarm comes back at its time. Opening Meridian yourself while it is up this way turns it into the ordinary app. If the background process has not been allowed in System Settings, the week goes to macOS as banners instead, with their sound.

**Notifications with the lid shut.** Under it, Notify when Mac is closed wakes a Mac asleep with its lid closed for each notification. A Mac woken that way goes back to sleep within seconds, which cut an alarm off after three, so it is also kept awake for as long as the notification takes to be heard, never more than three minutes. Waking a Mac and keeping it awake can only be done by the system's own administrator, so that part is the background process as well. It is one process for every copy of Meridian on the Mac, it only ever asks for the moments something is due, and switching Notify after quitting off removes it, running copy and all.

**Read notification.** Another new switch reads each notification's title out loud in Sol's voice, with its sound, an alarm's ringtone included, and with the lid shut too. The title only: the notes under it run long and read badly out of context.

**Long lines wrap under the clock.** On the desktop, the home page, the lock screen and the screen saver, a line under the clock too long for the room beside the second clocks now carries on onto a second line, centred, instead of running in under them. It replaces the second clocks stepping out of the way from v1.50.1.

**Music is only paused when music is playing.** Interrupt pauses whatever is playing while an alarm rings, and voice mode does the same while it listens. It used to press the keyboard's play/pause key whenever the speakers were in use at all, which they are for all sorts of silent reasons, Meridian's own voice among them, and since that key is a toggle it started a paused song instead. It now presses it only when a music app or a browser is really sending sound out, looks again a moment later and puts things back if the key reached the wrong app, and afterwards starts again only what it paused, never over something that began playing in the meantime.

**April Fools is quiet.** The lecture it played at a raised volume is gone. The tilting and the rest of the day's tricks stay.

## v1.53.0

**A new icon, and it follows the app.** The app icon is now the menu bar's mark: a clock at twelve and two inside a ring of hour rays. While Meridian runs, its Dock icon matches how the app looks. On Onyx it is a black tile with the clock in white and the accent in one corner. On Bright it is a white tile with the clock in black, the short hand in the accent and a faint wash of it in the corner. On a theme, the tile is the theme's backdrop and the clock its theme colour. While Meridian is not running, Finder and the Dock show the Onyx one in Meridian's blue. It is drawn at the size, corner and shadow macOS gives its own icons, so it sits in line with them.

**Meridian uses far less energy.** Sitting idle it cost about 2.7 on Activity Monitor's energy impact, and now about 0.9. Two things the app works out every second were written back every second whether or not they had changed, and each write redrew the whole interface and rebuilt the widget's data, which undid the app's own rule of redrawing once a minute. They are only written on a change now. The clock's seconds only redraw while a Meridian window can be seen. The menu bar and the check on the window buttons ride the clock's own tick instead of waking the Mac with timers of their own. The desktop page answers Meridian coming forward, minimising, closing or going full screen the moment it happens rather than checking twice a second, and its hover watch slows down while the pointer rests and speeds up the moment it moves.

**A crash after the Mac slept.** Reading a banner out loud on a Mac just woken with its lid shut could take Meridian down: sleep had stopped the audio engine, and it was told to play anyway. It is now started first, given a moment while the output comes back, built afresh when it will not start, and never told to play when it is not running. A sentence whose sound stops partway counts as finished, so nothing waits on it for good. The chime had the same flaw and has the same fix.

**Accent colours on a holiday.** On a day with a holiday vibe, the holiday's colour hid any accent you picked until midnight: the pick was saved and nothing changed. Picking an accent on a holiday now shows it for the rest of that day, and the holiday keeps its moon, pill and greeting.

## v1.53.1

**The crash after the Mac slept, for good this time.** Reading a notification out loud on a Mac just woken with its lid shut could still take Meridian down in v1.53.0. Straight after such a wake the audio engine can report itself running and still refuse to play, and it refuses by raising an error of a kind Swift cannot catch, which corrupted the part of Meridian that was speaking and crashed it a moment later somewhere unrelated. The voice's player is now started and stopped through a small piece of Objective-C that catches the refusal where it happens, so it never reaches the rest of the app. A refusal counts as the output not being back yet: the title is tried again a moment later, the last time on a fresh engine, and if it still will not play, that title goes unread while the notification's own sound plays as usual. The chime is started the same way.

## v1.54.0

**Wake up alarm.** A new switch under the wake time in Settings, Time, Sleep Schedule. Every day at the wake time an alarm rings in the alarm sound you chose, with Snooze and Stop. It has to ring through a quit Meridian and a shut lid, so switching it on first asks for the two switches that make that possible: a card opens right there with Notify after quitting and Notify when Mac is closed, and once both are on it goes away and the alarm can be switched on.

**Alarms ring with the lid shut.** A wake up reminder set for the morning did not ring. The Mac woke at the second it was set for, but on battery with its lid shut a Mac wakes only halfway, with no screen and no sound, and it was back asleep two seconds later, before Meridian's clock had ticked. Meridian's background process now stays running for as long as there is a moment to come, asleep in between and costing nothing, and keeps the list on disk so a restart carries on with it. At each moment it brings the Mac the rest of the way up and keeps a shut one awake, and an alarm keeps it awake for as long as it rings, up to ten minutes. Meridian is not put to sleep by macOS while the screen is off, looks for what is due the instant the Mac wakes, and a snooze is woken for as soon as it is set.

**Reminders that would not stop.** Changing the time zone could set reminders ringing every second, faster than they could be answered. A reminder that keeps its clock time rang at that time in the new zone, but stepped to its next time from the old one, which was still ahead, so it was due again at once. It now moves into the new zone as it rings, and a change of zone rings nothing on its own: a repeat goes on to its next time and a one-off keeps its moment.

**The alarm window stays where you can answer it.** It can be dragged by anywhere but its buttons, and it stays on top on every desktop and whichever app is clicked.

**Tidier banners.** A session with no notes no longer gets an empty band under its title, a long title no longer jumps onto a second line when the pointer arrives, and the title has more room above it.

**Read notification reads more, and knows when to stop.** It says the reminder's own words or the session's name, then the notes, over the alarm's sound. Closing a notification stops its reading, the same words are never queued twice, voice mode silences it, and a sentence Kokoro cannot render is said in the system voice rather than skipped.

**The second clocks sit the same on the desktop as in the window,** centred on the clock with the lines right under it.

## v1.55.0

**Keys and sign-ins live in the Keychain.** Every AI provider's key already did. Now the Google client you added, its ID and secret, the other clients you saved, the Google Calendar sign-in and each Gmail address's sign-in do too. They were kept in Meridian's preferences, a plain file any app on the Mac could read. The first launch moves them across and deletes the old copies only once the Keychain has them, so nothing has to be connected again. Each is read from the Keychain once and then held in memory, so it costs nothing to use, and while the Keychain cannot be read, locked say, nothing is saved over what is in it. An older version of Meridian opened after this one still looks in the old place, so it shows Google as disconnected, and this version picks up anything it writes there.

**The Text and Voice switch goes where you click.** Clicking the side already lit flipped it anyway, because the whole pill was one button that switched on any click. Now only the other side switches, and the glow under the pointer shows where a click will go, the rim around each side included. On iPhone a tap anywhere still switches, since the toolbar only takes the pill as one button.

## v1.56.0

**Every permission, asked for on first launch.** Setup has a new Permissions page, straight after the two opening ones, that asks macOS for everything Meridian uses: notifications, location for the weather, Calendar, the microphone and speech recognition for Sol, Mail when Mail is open, and Accessibility for pausing music while an alarm rings. One prompt at a time, each waiting for its answer, and the page fills in as they are answered. Before this they arrived one by one over a week of ordinary use, each in the middle of something else. A refused one gets an Open Settings button that goes straight to its pane, and the row updates the moment you come back.

**100% is the size 135% used to be.** The type was set for a default that read small, and 135% was where it read right, so that is 100% now. Your text stays exactly the size it was: whatever you had is converted once, so 135% reads as 100% and 100% reads as 75%. The slider runs from 50% to 120%, which covers everything the old one did.

**The clock stays on one line.** With the Mono or System clock face the seconds could drop onto a second line. The clock sits in a slot measured to fit the widest time it can show, and both faces were measured in a different font from the one they are drawn in: Mono measured with SF Pro's narrow colons and drawn in SF Mono, System measured with proportional digits and drawn with fixed-width ones. Each is measured in its own face now.

**Setup fits its text.** The setup card was a fixed size, so at a larger text size a long page pushed its title out of the top and its buttons off the bottom, where Skip Tutorial nearly vanished against the dimmed page. The card grows with the text, up to the size of the window, and Skip Tutorial is drawn in full-strength ink.

## v1.56.1

**No empty window-button pill in full screen.** In full screen the traffic lights belong to the bar macOS slides down from the top, so Meridian's pill for them should step aside. It had started staying put, empty, in the middle of the page. When a second copy of the window turned up for a moment, Meridian closed it, but first moved its watch for full screen onto that copy, so the real window's pill never heard it had gone full screen. A copy about to be closed is now left alone, and the pill starts from the window's actual state.

## v1.57.0

**Seven languages.** Settings, General, Languages switches the whole app between English, Mandarin Chinese, Hindi, Spanish, Arabic, French and Bengali. Every label, alert, notification, tutorial page, holiday name, theme name and daily quote changes with it, the widgets and the screen saver too, and Sol is told to answer in the language you chose. Abbreviations such as AI stay as they are. What stays English: what you type to the natural language engine, medicine and city names, and the system's own menus and permission prompts, which follow macOS. The translations are machine-written, so a wrong word is worth reporting.

**Weekly and Daily.** The Schedule pill that said Timeline now says Weekly, and the one that said Weekly now says Daily.

**Alarms are surer with the lid shut.** The wake helper now files each wake a little early, opens the alarm early if the Mac was already awake, and holds the Mac awake for the lead time as well, so a wake that lands a moment late still rings.

**No lock screen animation.** The code that tried to animate the lock screen is gone. macOS does not let a screen saver start on a lock that is already up.

## v1.57.1

**Every button has an outline.** Buttons that were only a soft fill, or bare text, now have a thin border and read as buttons: the language rows, the display mode pills, Set and Update, the chips on Home, the sheet buttons, and plain-text buttons such as Reset to Default, Select All, Import and Cancel. Segmented controls that already sit in an outlined frame keep a single outline.

**Sunny weather no longer reads "wipe" in Chinese.** The weather label and the Clear buttons shared one word, so the Chinese table gave the weather 清除. The label is now its own entry, Clear sky, with 晴天 in Chinese and the matching wording in the other five languages.

**Translation review.** Every table was read through again. Fixes include plural forms that would have read "sesións" in Spanish, a seconds unit in Hindi that meant "from", the reversed push and pull wording on the letter rotation in Spanish and Arabic, showers that read as drizzle in Bengali, and 倒数日 for Countdown, 通用 for General in Chinese.

## v1.57.2

**Updating a rotation from today on leaves the past alone.** A rotation run kept one copy of its letters, so updating only the future days swapped that copy for the whole term. The weeks already behind you still held the old version, stopped matching their letters and broke apart into plain lists. A run now keeps each earlier version with the days it was written onto, and "Change all applied days" rewrites every day to the new one.

**No more overlapping sessions.** The editor used for letter days, day templates, week templates, Create a Day, Plan Your Week and the calendar import let a session be saved over others on the same day. It now refuses, the same as the calendar does. Creating a day onto dates skips sessions that would land on something already there, the night check-in will not copy a session onto a time already taken tomorrow, and the task planner no longer treats a session running past midnight as taking no time.

**An end time before the start means the afternoon.** The end time's AM/PM switch starts on AM, so a session from 11:40 AM typed to end at 12:25 was saved ending just after midnight. It spilled onto the next day as a block at 12:00 AM. An AM end at or before the start now reads as PM when that makes a session under twelve hours long; a real overnight one, 10 PM to 7 AM, still reads as one.

## v1.58.0

**Time boxes take digits and nothing else.** Every hour and minute box in the app, and the boxes a length of time is typed into, lights its outline instead of showing a blinking caret, takes only digits, and pushes each new digit in from the right. Leaving an hour box at 19 makes it 7 PM, and ":" jumps to the minutes. Return saves in the session sheet, Settings times, the task planner, the task sheet and look ats. They are all the session sheet's size now, and grow and shrink with the Font Size slider.

**Clicking away ends typing.** A click on a button or on empty space leaves the text box being typed into. The caret in a text box holds steady rather than fading in and out, which kept the window redrawing for as long as a box had the keyboard. The Pomodoro task box no longer redraws the whole app on every keystroke.

**A long paste into Sol's chat stays quick.** The chat box re-copied and laid out all of its text on every keystroke: with 150 KB in it, the paste took a fifth of a second and every key after it more than a tenth. It is a native text box now, about 9 ms for the same paste and 6 ms a key.

**The screen saver shows the wallpaper of the desktop you were on.** Each desktop can have a wallpaper of its own, and the saver used to guess which one was showing by when each was last used, which picked the wrong one and then had no picture to show. It now asks macOS which desktop is in front and looks again the moment you switch. It shows the same still picture as the desktop instead of playing the wallpaper's video, which faded from one picture to another and flew across the landscape before it settled. Macintosh and the other wallpapers macOS draws live get a picture Meridian takes itself, which needs Screen & System Audio Recording. With nothing to show, the saver paints Meridian's colour rather than black.

**A cleaner screen saver.** It comes up from black in one fade, without the grey frames that showed round the Macintosh wallpaper's moving pieces. The shadows under the clock group are measured where that group stands, so a plain sky no longer gets a dark cloud. The framed style reaches over macOS's date, and the page is laid out again when a display is plugged in or its resolution changes.

**The weather, smaller in the app and under your files on the desktop.** On the home page it is one line in the corner, with the rest in its help tag. On the desktop it sits under Finder's icons; hold Command over it to drag it somewhere else.

**The framed clock holds all of its text.** A long session name under the clock ran past the frame's edge. The frame is now sized round everything in it, with the same margin on every side.

**Commands from anywhere, run in Sol's chat.** The copy button puts every command Meridian understands on the clipboard, with your schedule's ids, for pasting into another AI. JSON commands typed or pasted into the chat run straight away without going to Sol, and the braces button switches the box to JSON or opens a .json file. A file can also be dropped on the chat bar. Deletes and edits still wait for a Yes.

**Sol's instructions are half as long.** Sol gets the rules, lookups and calendar sessions every time, and asks for the instructions for anything else, reminders, rotations, tasks and the rest, when it needs them. A command written without its instructions does not run; the app hands them over and Sol writes it again. Sol's view of the schedule is the short summary for every provider, with the rest looked up when asked.

**Ollama on a Mac with less memory gets the whole of Sol's instructions.** Ollama sizes its memory for a conversation by the Mac's memory, 4,000 tokens on a Mac with 16 GB or less, and cut the start off anything longer without a word. That is where Sol's commands were listed, so Sol said there was no command for a letter rotation. Meridian now asks Ollama for enough room itself.

**First-run setup.** The Permissions page asks for Screen & System Audio Recording, scrolls when the list outgrows the card, and keeps the permission being asked in view. Skip is gone: Continue moves on from any page, done or not, and leaving the Permissions page stops the questions rather than letting them pop up later.

## v1.58.1

**Meridian never offers itself for the Trash.** On launch Meridian looks for other copies of itself, which can end up owning the widget and the notifications, and offers to put them in the Trash. It knew the copy it was running from only when macOS listed the very same path, and the same folder can come back under another name: through the system's data volume, a symlink, or the temporary place macOS runs a freshly downloaded app from. It was then offered as another copy, and because nothing else was running from it, nothing was asked to quit first, so Move to Trash put the copy in use in the Trash. A copy is now matched by the folder itself on disk, nothing is offered while macOS runs Meridian from that temporary place, a copy on a disk image or a path that is gone is left out, and the Trash button checks once more before it moves anything.

## v1.59.0

**A night review of the day ahead.** Once a night, at 3 AM unless you pick another time in Settings, AI, Night review, Sol looks over the coming day and leaves a few suggestions waiting for the morning: a run moved out of the rain, nothing demanding straight after sport, no gym in the hour after lunch. They come as Meridian's own banners, stay until you close them, and the ones that change something have an Apply button. A school day is mostly set by other people, so its classes are never touched and it gets one suggestion at most; a day you planned yourself gets up to three. The wake helper wakes the Mac for it and keeps it awake for a few minutes with the screen off, opening Meridian if it is quit. If the Mac slept through anyway, the review runs the next time it wakes. Review now runs it on the spot.

**Sol remembers.** Sol's instructions are laid out so a local model reads them once: the rules and every command first, the records next, and the time, weather and what is on now at the start of your message. A local model rereads a prompt only from its first change, so after the first message Sol starts answering in a tenth of a second instead of seven. Every command goes every time now, with no asking for instructions first. Each chat keeps one context size, since a new size reloads the model. Looked-up rows leave the conversation once answered, a long chat folds its older part into a summary, and Sol keeps short notes about you between chats, listed in Settings, AI, Sol's memory, where any can be deleted. Sol can read earlier chats too, found by meaning with Ollama's nomic-embed-text when it is installed. The chat panel hands a local model the instructions as it opens, so the first message does not wait for them.

**Sol answers what was asked.** "Hi" gets a greeting back, not the whole day, and a message Sol does not understand gets a question rather than your settings. Homework questions are answered from your look ats and tasks. A reply that says it added or moved something but carried no command to do it is caught, and Sol is asked for the command at once, where before nothing happened and nothing said so. Lines of Sol's own instructions copied into a reply are taken out.

**Thinking on or off.** The brain button in Sol's header turns thinking down wherever the provider allows it, for much faster answers: gpt-oss went from 38 seconds to under half a second on a simple question. It starts off. Models that cannot think, or only think, do not show it.

**Smoother chat while Sol writes.** The transcript scrolls in the same moment the reply grows, so it no longer flashes up and down. Scroll up to read and it stays put; scroll back to the end and it follows again.

**No emoji in Meridian's own words.** Sol's results, buttons, the menu bar, the widget and the break check-in moods use symbols now. What you type keeps whatever emoji you put in it.

**The Sol window.** It moves from a drag near its top edge, where the resize strip used to take the first ten points, and a drag from another app moves it on the first try.

**Today's check-in no longer moves the clock.** The button sits above the clock instead of pushing it down.

## v1.59.1

**Opening today's check-in from either place clears both.** The home page's check-in button and the banner ten minutes before bed both open the same check-in, but only the banner marked it as begun. Going in from the home page left the banner up, still offering a check-in that was already open. Now opening it from either one takes the home button away and closes the banner.

## v1.60.0

**Meridian updates itself.** Every version is published on GitHub, and Meridian now looks there once a day. When there is a newer one, a banner says so and stays until you close it, and an Update button waits above the clock on the home page until you install it or put it away with its x. Update downloads the new version, checks it is signed by Meridian's own team, moves the old copy to the Trash and opens the new one, with no Open Anyway to go through. Meridian, Check for Updates looks right away.

**The wake helper moves over by itself.** After an update the background helper that wakes the Mac for alarms kept running the old version from the Trash. The first launch of a new version now empties its list, lets it go, and hands the list back, which starts it again from the new copy.

## v1.60.1

**Updates in Settings.** Settings, General has an Updates box: the version you have, Check for Updates, and Download and Install when there is a newer one, with its progress.

## v1.60.2

**General comes first.** It sits at the top of Settings, above Appearance, since it holds Updates and the language.

## v1.60.3

**Updates finish on their own.** The first update sat at Installing for good: the old copy was asked to quit from inside a step that its own quitting had to wait for, so it waited forever. The new version is now opened straight away and told it is the update; it asks the old copy to quit, ends it if it is still there a few seconds later, and carries on. The old copy's own quit no longer waits on itself either.

## v1.60.4

**Choosing the two themes by sight.** With two themes switched by Display Mode, each half of the day, Bright hours and Onyx hours, is now a row of small pictures of every theme, the chosen one ringed and named, instead of a pop-up menu of names.

**The menu bar is Meridian's mark.** It is always the icon now; a click opens the card with the session, what is next and the rest. The setting that wrote all of that out across the menu bar is gone.

## v1.60.5

**A video wallpaper costs far less.** Meridian sat at around 6 on Activity Monitor's energy impact with a video background. The film was muted, but its sound was still decoded and played into silence, with audio threads waking the Mac about ten times a second, and the film kept playing in the app's own window even while that window was hidden, so it was often being decoded twice. The wallpaper now plays only the film's picture, pauses whenever it cannot be seen (covered by windows, on another desktop, behind the lock screen or with the display asleep), and loops without seeking back. Measured with the desktop showing: 1.45, down from 2 just after launch and 6 after a while; under 1 with the desktop covered.

## v1.60.6

**Sol's voice is a voice again on M5 Macs.** In voice mode Sol played alien noise and a screech instead of speech. Kokoro, the voice, runs on Apple's MLX, and the version Meridian used computes one step of turning speech into sound wrongly on chips with Apple's newer neural accelerators, the M5 among them, once a sentence runs past about twenty words: the first words were fine and the rest turned to noise. Meridian now uses MLX 0.30.6, where Apple fixed it, and long sentences come out clean from start to finish.

**Voice mode no longer holds gigabytes of memory.** MLX keeps every graphics buffer it has used for reuse, with no limit, and long sentences use big ones: after a few answers Meridian held 8.6 GB. The reuse pool is now capped and emptied after each sentence, and the voice itself is let go after five minutes of silence and loaded again, in about a second, the next time Sol speaks. After five long answers Meridian now holds about 440 MB.

**The voice window moves.** It is dragged by any part of the card that is not a control, from behind another app's window on the first try. It only claimed to be movable by its background, and SwiftUI draws all of it.

## v1.60.7

**Times can be typed again in every create sheet.** Clicking a time box in New Block, a reminder, a task or any other sheet lit it for a moment and then took no digits. Each sheet stops typing when its page is clicked, and a click on a box counted as one: the box took the keyboard as the button went down and the page took it away again as it came up. A box now keeps its own click.

## v1.61.0

**Sol changes nothing without your OK.** Looking things up still happens on its own, but every add, edit, delete, timer and setting Sol writes now waits on a card. Typing or saying "yes" or "no" answers it. Sol is told what you chose, so its next answer knows.

**Sol answers what you asked, at the size you asked it.** "Okay" and "thanks" get a few words back instead of a repeat of the last answer. "My first class" is one class, not the whole day. Sol now sees today's and tomorrow's schedules directly instead of guessing from the weekly pattern, "let me know if…" endings are gone, and a guess written alongside a lookup is replaced by the real answer. Spoken times read naturally: 15:00 is "three PM".

**The natural language engine understands far more.** It answers first and last class, when school ends, where and who your next class is, how long something is, time left in this class, "do I have bio today", "is there school tomorrow", letter days, homework and what's due, free time in the morning, afternoon or evening, your next free period, and what's after lunch. It now handles "wake me up at 7", "set an alarm", "skip coding today", "block 3 to 4 for reading", a 50 minute focus session, "pause the timer" and "make the text bigger". Fixed: "when is lunch tomorrow" answered with today's, "15 minutes longer" made things shorter, "push back 30 minutes" cut the end instead of moving it, "7-9pm" started at 7 AM, and "for an hour" ended up in the name.

**Send suggestions.** Settings › General and Help › Send Suggestion… send an idea straight to Meridian's GitHub page, and Sol can send one when asked. Nothing about who sent it goes with it.

**The task timeline has a third column.** Today and tomorrow stay as a timeline, and Later lists every dated task after them, by day.

**Setup has an AI page,** and Settings › General can run setup again.

**Pomodoro:** Export has an upward arrow, and the task and timing boxes have outlines.

## v1.62.0

**Swipe between days, weeks and months.** Two fingers sideways on the trackpad move Daily, Weekly, Calendar and Reminders to the next or previous page, and Tasks between Look ats and Timeline. The page follows the fingers and nothing is decided until they lift. The page beside it is the real page, slid in like a desktop, and a release lands at the speed it was thrown. A scroll and a swipe are told apart from the fingers themselves: the grid never scrolls during a swipe, and a swipe never starts while a scroll is still gliding. The arrow buttons slide the same way.

**Alarms stay quiet while the Mac sleeps.** With "Notify when Mac is closed" off, a sleeping Mac no longer rings when macOS wakes it for a few seconds of its own upkeep. What came due is shown as a banner when the Mac is woken.

**Less energy.** Letter days, text measurements and fonts are worked out once instead of on every redraw. The wallpaper no longer reads the Mac's wallpaper settings every second. Hovering a block redraws one block, not the week. Interaction costs about a third less.

**Pictures only.** Video wallpapers are gone. A video that was set falls back to the colour.

**Home.** Hovering the current or next session over a picture opens its card in the window too. On the wallpaper, the next session's whole line opens its card, not just its bottom edge. The clock stays put as lines appear under it.

**Schedule.** The weekly sidebar slides in and out whole and smoothly. Each day in it has its own frame, and the mini calendar has even margins. Daily rows lose their small Edit buttons: select a block and Edit is in the bar, or double click it. Deleting a calendar block asks with just Cancel and Delete. The window buttons sit in the same place in all three schedule views, and in the header row in Tasks.

## v1.63.0

**The clock stays in one place.** The main clock sits at the exact middle of the window on Home and of the screen on the wallpaper, the same place in both. Nothing around it moves it: the lines under it, the day's pill, second clocks, the check-in and update buttons, or the top bar coming and going.

**Updates.** Check for Updates no longer shows a banner when it finds one. The Updates box in Settings, General shows the new version and what it brings, with Download and Install under it. Check for Updates in the Meridian menu opens that box. The daily check still shows the banner once per version.

**Sol can update Meridian.** Ask Sol to update and it checks straight away, with no card. A newer version downloads, installs and restarts Meridian with no banner. Otherwise Sol says you are up to date.

**Rotation push and pull.** The first click on a day picks it green and the next picks red, with no card in between. Click green again to take it back. After a push or pull, blocks on those days that are not part of the letter stay where they are.

**Weekly.** A hovered block keeps its colour and its text has no shadow. Notes on blocks are darker and easier to read.

## v1.64.0

**Hey Sol.** Say "Hey Sol" to open voice mode, or "Hey Sol, what's my next class" to ask straight away. Set it up once in Settings, AI, Voice by saying it four times; it learns your voice. What sounds like it is checked again in words before anything opens, so "he sold" and "hey Siri" do not wake it. It listens on the Mac's own microphone for next to no energy.

**Talk over Sol.** Start talking while Sol is speaking and it pauses at once, shows your words, and stops for good once they are clear. A cough or a noise and it carries on. Sol's own voice is cancelled out of the microphone, through the speakers or in headphones.

**A new English voice.** English is spoken by Pocket TTS, other languages by Kokoro. Pick the voice in Settings, AI, Voice.

**Morning check-in.** Stop the wake-up alarm and Sol reads you your assignments still going, your first class and how many there are today, your latest important emails, this morning's reminders and the news. It is written five minutes before the alarm, so it starts straight away.

**Sol, smarter.** Choose the model for each provider from its own list; the old defaults had been retired. Commands use each provider's own tools, so they come through more reliably. Sol can search the web, read pictures and PDFs you attach or paste, and summarise your latest important emails, read or not. Copy, edit and regenerate sit under the last message. A busy or refused request is tried again by itself. Sol's memory notes are gone.

**Local models, fast.** With Ollama, Sol keeps its reading of the instructions instead of starting over: a message takes about a second on a 7B model instead of four to twenty. The model is let go when the screen sleeps.

**Tasks.** Tasks are ranked by effort, split into sessions over the days before the deadline, and each session gets its own reminder. A short chat with Sol plans them: the deadline, how long it takes and when you are free. Settings, General, Tasks sets which tasks get planned and how early to remind you.

**Reminders.** The Reminders page shows today and tomorrow as a timeline, with everything later in a list.

**Repeating blocks and session templates.** Blocks added on several days, a day template put on several days, or a week template over several weeks are one repeat: edit or delete all of them at once, from the block or its right-click card. Session templates keep a session you add often; pick one and give only its start.

**Settings.** Each page lays its boxes out in columns across the window.

**Energy.** About a point of energy sitting as the wallpaper with Hey Sol listening, down from several. The clock's shadows are drawn around the digits that change rather than the whole clock, the microphone is read in larger pieces, and Meridian no longer wakes for every movement of the mouse in other apps.

## v1.65.0

**Whole days at once.** Ask Sol to plan a day and it lays the whole day down in one go, on any date. It can also put a day template on several days, a week template over several weeks, and keep, use and delete session templates. Done on several days, each block is one repeat, edited or deleted together.

**Any date.** Sol looks up what is on any day before talking about it: "a week from Friday", "in two weeks", "Oct 30", "the 25th". It no longer guesses about days far away.

**Copy prompt.** The prompt copied from the AI window for another AI now has the whole-day, template and repeat commands too.

**Goodbye.** Say bye and Sol says bye back and closes itself.

**Hey Sol with the AI window open.** The open text chat turns into voice in the same place instead of opening a second window. Already in voice, "Hey Sol" starts a new conversation.

**Morning check-in.** Your emails are summed up in a few sentences, what needs you first and the rest grouped, instead of read one by one. The news is read out by Meridian itself, four headlines with where each is from, from Google News, BBC News or NPR, whichever answers. If the Mac's network is not back yet when it wakes before the alarm, the mail and the news are tried again, and once more when you stop the alarm. With no internet at all, it says so instead of skipping.

**Clock.** With no extra time zones, the main clock sits exactly in the middle again; it had been a little to the left.

## v1.66.0

**More languages.** Meridian now speaks 31 languages. The seven it came with stay inside the app. Settings, Languages has a "More languages" list: pick Japanese, German, Korean, Portuguese, Dutch, Swedish, Danish, Norwegian, Italian, Hebrew, Russian, Turkish, Polish, Czech, Hungarian, Greek, Indonesian, Thai, Vietnamese, Malay, Filipino, Ukrainian, Swahili or Urdu, press Download, and it is fetched from GitHub and joins the list. Hebrew and Urdu read right to left.

**Sol's voice, in your language.** Pocket TTS speaks English, French, Spanish, German, Italian, Portuguese and Dutch. Supertonic 3 speaks Arabic, Czech, Danish, Greek, Hindi, Hungarian, Indonesian, Japanese, Korean, Polish, Russian, Swedish, Turkish, Ukrainian and Vietnamese. Chinese has its own voice. The voice for the language you are in downloads by itself, with its progress in the voice window, and again when you change language. Bengali, Norwegian, Hebrew, Thai, Malay, Filipino, Swahili and Urdu have no voice yet, so voice mode and Hey Sol are not offered in them.

**Listening, in your language.** Voice mode hears French, Spanish, German, Italian, Portuguese, Hindi, Japanese, Korean and Chinese with the Mac's own speech recognition. For the other languages Whisper listens, downloaded by itself. It reads what you said when you stop talking, so Sol cannot be interrupted mid-answer in those languages.

**Gentle on the Mac.** Only one voice or listening model is held in memory at a time, and only one runs at a time. Whisper is let go straight after each question and reads nothing when no one spoke.

**Answers in whole words.** "Dinner is in 14 minutes" instead of "in 14m", and "how long until dinner" gets just that. "What's on my schedule right now" answers with what is on now. Ask for your tasks and you get the open ones even when none is due that day, with the task sessions planned for it.

**Sol knows where you are.** It uses the town your Mac is in, not the city of the time zone.

**Fixes.** The date on the desktop wallpaper follows the language. The Pomodoro notes panel is translated. The voice window no longer shows the card of a change you made earlier in the chat. Saying "okay, goodbye, see you later" closes the voice window. The chat shortcut closes a voice window opened by Hey Sol instead of opening a second window. The screen saver recovers if macOS says it is stopping while it is still on screen, and tries again if the page file could not be read. Notifications are no longer asked for at launch or in setup, since Meridian draws its own banners; only "Notify after quitting" asks, because that one needs macOS.

## v1.67.0

**Sol is much faster.** Sol's instructions were rebuilt. The part that is the same for every message is half the size it was and comes first, so Claude, OpenAI, Gemini, Groq and Ollama on your Mac read it once and keep it. What each message is about (reminders, tasks, rotations, email and so on) is worked out on the Mac from your words, with no extra model asked, and only those instructions and records are sent with it. It works in all 31 languages. Ollama stays fully on your Mac.

**Sol does only what you ask.** The instructions sent with a message are reference, not orders, so answering "what should the reminder say" with "call mom at 8 pm" makes the reminder instead of calling. A question gets an answer, not an unasked change.

**Fits small limits.** If a provider says the request is too large (Groq's free tier allows 8,000 tokens), Sol sends a shorter one by itself instead of failing.

**Quick answers know when to step back.** The instant on-device answers now leave longer messages, stories ("I have homework...") and follow-ups like "move that one" to Sol instead of answering them as a question. Times read as hours and minutes ("2 hours 15 minutes", not "135 minutes"), and "what's after study hall" is what comes after it.

**Raise the sound, per item.** Each alarm, reminder, task and the wake up alarm has its own "Raise the sound" switch, shown when it rings as an alarm.

**Meridian's face for Sol.** Sol's sparkles are now Meridian's sun and clock, in the chat window and on the AI button. While Sol thinks and writes, the beams pulse and the hand turns, at the end of the text being written. Sol's answers have no bubble. The AI button matches the height of the text and voice switch.

**Livelier Dock icon.** With a theme on, the Dock icon is lit at one corner and shaded at the other, with the theme colour soaking into it.

**Smaller chat buttons.** The copy, regenerate and edit icons sit inside their circles, and Sol's line up with its text.

## v1.68.0

**Half the tokens.** What Sol is sent with every message is about half the size: the same rules in fewer words, rarely used commands (whole days and templates, feedback, updating Meridian) sent only with messages about them, short ids in place of long ones, and a lighter list of commands. Faster on your Mac, cheaper and within the limits of small free plans. Long chats are summed up once they pass 40 messages, keeping the last few word for word.

**Told it is wrong, Sol checks.** "That's not true", "wrong" or "no, no", in any of the 31 languages, makes Sol look at the records again and either correct itself or show you the record that says it was right, instead of agreeing.

**No more phantom commands.** Sol no longer shows or reads out commands as text, never makes a change from "thanks" or "nothing else" or from being told it was wrong, and never proposes a change to something it has no id for. Its replies no longer show [brackets] around sentences.

**Gets it right more often.** The day you name wins when a model picks the wrong date ("plan Saturday" landing on Monday), "move dinner to 7pm tomorrow" moves tomorrow's dinner, and answers from models that send numbers as words are read correctly.

**Homework.** "I finished my English homework" marks it done instead of deleting it, from Sol or from the quick answers. "Where's my English homework" answers for English only. Homework is listed class first, so it is never read as another class's.

**Cutting Sol off.** Talk over Sol and it stops sooner: it pauses after a moment of your voice and hands you the turn if you keep talking, without waiting to recognise your words. It now works in every language voice mode speaks.

## v1.69.0

**Apple's echo cancellation in voice mode.** On the Mac's speakers, Sol's voice and the microphone now go through Apple's own voice processing, the echo cancellation FaceTime uses, so Sol no longer hears itself and cuts itself off. While Sol talks, Apple's detector listens for you: start talking and Sol pauses at once, keep talking and the turn is yours, go quiet and Sol carries on. "Stop", "wait" and "hold on" always stop it. With headphones nothing changes.

**Your words are kept.** Turns spoken over Sol or after cutting in are no longer thrown away as "not loud enough", times you say ("5 40 pm") are no longer taken out as Sol's own words, and numbers Sol says ("eleven thirty") are recognised as Sol's whether heard as words or digits.

**Never stuck.** Voice mode notices when Sol is "speaking" with nothing playing, or waiting on a model that never answers, and goes back to listening. A microphone hiccup is retried instead of ending voice mode. Confirming a card while you are talking no longer cuts you off.

**News and the web.** "What's on the news" reads the latest headlines, and "check the web" or "search the web for..." runs the search, fetched by Meridian itself so even a small local model answers with real results.

**No more empty answers.** When a local model's reply comes back empty (Ollama dropping a half-written command), Sol asks again in plain text, so "call mom" places the call.

**Calls.** Calling a saved contact runs at once, without a card, and Sol closes once the call starts.

**Fewer wrong cards.** A question ("what's on my schedule tomorrow?") never produces a change. Homework with no due date is a look at, never a task due tonight, and one thing you name is one card. "No, add it as a look at" is an instruction, not a complaint.

**Better at reading tasks and reminders.** "Add a look at task called biology homework" adds "homework" under Biology I. "Called", "named", "that says" and quotes are left out of names, and "pages 10 to 20" or "chapters 3-5" are no longer read as times.

## v1.69.1

**Short and quiet answers are heard.** A soft "yes", "stop" or "thanks" in voice mode was transcribed and then dropped as not loud enough. On the speakers, where Apple's echo cancellation already removes the room and Sol, any word now counts. With headphones, a word or two with some voice under it counts, everyday short answers need only the slightest sound, and the bar for speech is lower.

## v1.69.2

**Alarms stop after 15 minutes.** Every alarm (reminders, tasks, medicine, sessions and the wake up alarm) goes quiet after ringing for 15 minutes. The card stays on screen to answer, the Mac is no longer kept awake for it, and music it paused comes back when you answer it.

## v1.69.3

**Said once.** In voice mode Sol sometimes read a sentence twice: one answer can be two replies (a lookup and the answer after it, or Sol asked again for a change it promised), and the second often began the same way. A sentence already spoken in an answer is no longer spoken again.

## v1.70.0

**Faster local AI.** Sol's first messages no longer make Ollama read the whole prompt again: Meridian remembers what each model can do between launches, so the second message reuses what the first one read (seventeen seconds saved on a 27B model). The model is loaded and primed at launch and whenever the screen wakes, and the morning check-in now asks in the chat's own shape, so it starts at once, its opening sentences already turned into speech before you press Stop.

**Quit works from the menu bar.** Quit Meridian in the menu bar card froze the app and the rest of the menu. It now quits.

**Smoother.** The slide-out side buttons no longer rebuild their glass pills on every hover, and only a thin strip at the edge opens them, so buttons near the edge can be clicked. Switching pages happens at once instead of fading two pages in and out, and Settings opens without waiting on its font samples. Switching Sol between text and voice no longer freezes the window while the microphone starts.

**Less energy.** Voice mode open costs less than half what it did: the wave is drawn at 30 frames a second (15 when the room is quiet) without a blur, and Apple's echo cancellation only does its full work while Sol is speaking.

**Talking over Sol.** It now takes a voice at the Mac, not across the room, to cut Sol off.

**Mark homework off by name.** "Mark off English and Biology" marks both, on one card. "I finished my English homework" marks English's, and "I finished my homework" with several open asks which. When Sol says it marked something done without doing it, it is asked to actually do it.

**Overnight suggestions you can apply.** Every suggestion from the night review now comes with Apply. Suggestions written only as words ("Move Dinner to 6:30 PM") are turned into the change, and a move or an addition that would overlap something is shifted to the nearest free time.

**Suggestion box.** It scrolls with Settings again after you type in it, and takes one suggestion a day per Mac, enforced by Meridian's server so it cannot be got round.

**New installs.** A new Meridian starts in Futura, with Paper by day and Ember by night, and a sunset photograph behind the clock.

## v1.70.1

**The side buttons, as they were and smooth.** The slide-out buttons are back to their original look and motion, and no longer stutter: the whole window was laying itself out again on every frame while they opened, each pill's size was being saved on every frame, and every view was working out the theme's colours and the day's holidays from scratch on every redraw. Now only the buttons move when they move, and the colours and holidays are worked out once.

## v1.70.2

**Sol adds the homework it says it adds.** "Add a history homework called Lessons one and two" made Sol answer "Adding history homework" and add nothing: it had written a task due tonight, a date nobody gave, and Meridian threw that away without a word. Homework for a class with no due date now goes in as a look at under that class, in your words ("read chapter 5", "worksheet 3"). Numbers in a name no longer count as a due date, and Sol starting a sentence with "Adding" or "Setting" with nothing behind it is asked to actually do it.

**Talking over Sol, decided by words.** When your voice pauses Sol, a word of yours read by the recogniser (even a draft one) hands you the turn, and "stop" or "wait" does at once. Voice alone no longer does, so people talking in the room cannot take Sol's turn. If no words come within 2 seconds, Sol finishes what it was saying from where it paused. Cutting in also works again after the energy saving in 1.70.0 had stopped it.

## v1.71.0

**Alarms ring above everything.** The alarm card is now a panel that floats over every window, the menu bar included, whether or not Meridian is the app in front. It used to sit at the normal window level once another app was in front, so a window picked in Mission Control covered it and its buttons were out of reach while it rang. Esc always answers it.

**Interrupt, then ring.** With Interrupt on, the alarm first listens for anything playing and pauses it, then raises the volume and rings, so the music is never turned up with it. On Stop or Snooze the volume goes back first, then the music resumes, and only music the alarm itself paused. Any app's sound counts now, not only a list of music apps.

**Notification and alarm sounds, reorganised.** Settings shows one card for notifications and one for alarms, each with its sound, its own Test button, and Headphones and Mac Speakers. Each output's Raise can now go past 100%, up to 800%: the Mac's volume is raised first, up to full, and the sound is amplified for the rest. Under each raised output a line says what it will fire at right now, counting the Mac's volume and the amplification. A headphone alarm can only be raised with Interrupt on. An alarm amplified before carries over (35% at 8.0x is now 280%).

**Voice mode, smoother.** The wave is drawn at 60 frames a second off the main thread and no longer rebuilds the whole window on every level or every streamed word. Switching between text and voice reuses the windows instead of building new ones each time.

**Hey Sol and goodbye.** Hey Sol is heard more often: matches a little past the learned threshold are read in words before anything opens, and "Hey, so." as the recogniser writes it counts. Saying goodbye, or telling Sol to leave in any words ("you can go", "close the window", "that's enough"), closes voice mode at once, even as the last thing said.

**Other languages, faster and in their own language.** A schedule question in Japanese, Chinese and the rest no longer pulls in the whole weekly timetable, or the last message's records, and today and tomorrow are recognised in 27 languages, so the first answer comes in one round instead of two (13 seconds down to about 4). Sol is reminded to answer in the app's language right before each message and keeps class names as written.

**Fits the window.** Sheets are never bigger than the window and follow it as it is resized, the Focus page and Home keep their layout in a narrow window, and the window can no longer be made smaller than 1356 by 949 (or the screen, on a smaller Mac).

## v1.72.0

**A morning check-in without a wake-up alarm.** With the alarm off, the first time the Mac is unlocked or woken on or after the wake time, a banner offers the check-in: Listen, or Show Text to read it in the banner. It is written at that moment, so what it says about the time and what is next is right, and written again if Listen comes more than half an hour later. It goes away at the first event of the day or at noon, comes once a day, and skips days with nothing on them.

**A banner while it is read out.** Every check-in, after the alarm or not, plays with a banner that has a round pause and play button and Show Text, which opens the whole check-in in the banner, its bottom edge moving down and nothing else. When it has all been said the banner closes, or, if its text is open, Hide Text becomes Done.

**The check-in and the wake-up alarm interrupt.** Both pause whatever is playing before they make a sound and start it again afterwards, only if they paused something. The wake-up alarm always rings at the Alarm card's levels for headphones and the speakers.

**Sol's voice, as loud as you want.** Settings, AI, Voice has a volume for each voice engine (Pocket TTS, Supertonic, MeloTTS, the system voice), from 5% to 800%, used wherever Sol speaks: voice mode, notifications read out, the morning check-in. Test play offers the languages each voice reads in Meridian that are on this Mac.

**Banners fit what is in them.** Each banner measures its own content instead of estimating it, which cut the top off some, and a banner can now be found again to be closed or opened, which is what stopped the check-in banner closing at its end.

**The week view.** Esc while drawing, moving or stretching a session lets go of it. A click to make a session always shows its time on the sheet. A day rewritten so none of its letter's sessions are left no longer says "Day A".

**Long sound names.** An imported alarm sound with a long name is shortened in the middle rather than running the row out of the window.

## v1.72.1

**Banners spaced evenly.** A banner with a two-line title, or with larger text, came out squeezed: little room above the title, between the title and its note, and below. Each banner now measures its content at its full height and grows to it, so every one has the same room above, between and below.

## v1.72.2

**For anyone, not only students.** The morning check-in calls what is on your schedule sessions, not classes, and what is due tasks, not assignments, unless the schedule itself names classes. Sol does the same in its own words, no longer says "no school today" on a day without a rotation, and the overnight review sorts days into ones set by others (classes, shifts, meetings) and ones you planned. Rotations advance per day they run rather than per school day, start out as "Main rotation", and their help no longer talks about terms and schools. The tutorial and Sol's quick answers say tasks and look ats instead of homework. Sol still understands "my first class" and "do I have school tomorrow" and answers in your words.

**A small fix.** A look at with no session behind it was read out in the check-in as "for today".

## v1.72.3

**The morning check-in is read out again after the wake-up alarm.** Since 1.72.0 it was written on time every morning and then never said: it waited for its banner to be on screen before speaking, and after the alarm it was ready to speak before the banner had appeared, so it took the banner as closed and stayed silent. It now stops only when the banner is actually closed.

## v1.72.4

**Alarms no longer start music you had paused.** Since 1.71.0 any app making sound counted as something playing, and the play/pause key Meridian presses goes to whichever player was used last, not to the app making the sound. A video editor or a call app being heard pressed the key, and the music you had paused yourself started over the alarm. Only the apps the key controls (music players and browsers) count again, so the key is pressed only when one of them is playing, and pressed again afterwards only to resume what it paused.

## v1.72.5

**Holidays on the right days.** Every holiday was checked against Nager.Date, Hebcal and the Umm al-Qura calendar for 2026 to 2030. Black Friday is now the day after Thanksgiving rather than the fourth Friday of November, which in 2030 would have been a week early. The first days of spring, summer and autumn and the winter solstice are worked out astronomically for your time zone each year instead of being fixed dates, which were a day out in some years. Good Friday is now in the Canada, UK and Australia sets, where it is a public holiday.

## v1.72.6

**No freeze after waking.** Coming back to Meridian after the Mac slept, the side buttons could freeze long enough for the spinning cursor. Hey Sol started the microphone as the Mac woke, while its audio was still waking too, and that held everything else still. The microphone now opens and closes on its own, away from the window. If Meridian ever freezes for more than a second just after a wake, it now keeps a short report of what it was doing in ~/Library/Logs/Meridian/Hangs, so the cause can be found.

## v1.73.0

**Nothing lost after "Hey Sol".** Voice mode's microphone takes about a second to start, and whatever was said in that second went nowhere, so the start of a question after "Hey Sol" was often missing. Hey Sol's own microphone now keeps everything said from the phrase on and hands it to voice mode the moment its microphone starts, so the whole question arrives, none of it twice. Voice mode opens as soon as the phrase is recognised and hears where the question ends by the words, the way it does for every turn, rather than by loudness, which let a fan or music keep a question going for twelve seconds.

**Hey Sol hears you while the room talks.** Each near match used to be read in full, up to eleven seconds of the room's talk, before Hey Sol listened again, and a real "Hey Sol" said meanwhile was missed. Only the opening is read now, at once, which also costs about a third as much energy. A breath inside a question no longer ends it a word early, and the room's own level is no longer raised by your voice.

**Times and numbers said properly.** Sol writes times, dates, prices and temperatures as they would appear on screen and Meridian says them: "18:00" is "six P M", "22°C" is "twenty two degrees Celsius", "$12.50" is "twelve dollars fifty", "June 12" is "June twelfth", along with ranges, decimals, minus signs and units such as km/h. Asked to spell them itself, Sol wrote "eighteen o'clock". Other languages keep the old rule.

**Goodbyes close voice mode.** "Goodbye, Sol", "Anyways, goodbye", "Bye Sol, thanks for the help" and "Okay goodbye, see you tomorrow" went to Sol as questions and the window stayed open. They now end the conversation.

**Mute while Sol answers.** The microphone button stays while Sol thinks and speaks, so the room can't cut Sol off, for that answer only. The voice window no longer flashes a shortcut hint for the second the microphone takes to start.

## v1.73.1

**Ready for the clocks going back.** The countdown to the next session counted the difference between two clock readings, so on the night the clocks go back it showed an hour too little until 2 AM. It now counts real time. A medicine course set to stop on the day the clocks go back no longer loses its last hour's doses: that day has 25 hours, not 24.

**Windows: weekday reminders at their own time.** A reminder repeating on chosen weekdays stepped forward a fixed 24 hours at a time, so once the clocks changed it rang an hour early. It now keeps its clock time across the change.

## v1.74.0

**Liquid Glass that follows your Mac.** Every piece of glass in Meridian took the theme's light or dark, and glass drawn light lays a white wash over itself whatever the transparency slider in System Settings says. The glass itself now takes your Mac's appearance, so it is as clear or as tinted as you set it there, like the system's own, while what sits on it keeps the theme's colours. The top bar is the system's standard glass rather than the lensing kind it used before.

**Countdown cards on glass.** Over a photograph they are now the same see-through glass instead of a dark pill, with more room inside the capsule so the title and the last line no longer run into its rounded ends. The number is lifted towards white with a soft shadow, so it reads on any picture.

**Bigger, rounder windows.** Every window that opens on top of the page is a size larger, still never larger than the main window, with rounder corners from the moment it appears. The heading bars across their tops are shorter.

---

## v1.75.0

**Sol checks its own changes, and fixes what fails.** Before, a change Sol wrote was only tried when you pressed Yes, and if it failed, Sol never heard about it: a pasted day came back as seven adds, every one refused for overlapping the old blocks, and Sol carried on as if it had worked. Now every change is played out against the day as it really is before its card appears, in the order written, so "delete what is in the way, then add" goes through in one go. Anything that would fail goes straight back to Sol with the day as it is now and the exact command to fix it, up to three times, and you only see cards that will work. A change that still fails after you say Yes goes back to Sol too, told plainly that it failed, and after every set of cards Sol sees the day as it now stands, so it never loses track of what it deleted.

**Sol does what you said, all of it.** "Except study hall and dinner" is held to: a card that would delete them goes back to Sol. "Remove all blocks from today" has to remove all of them, not four of seven. "Add these" can no longer delete blocks that are not in the way. A command written out as text instead of called now runs, and a reply that says it will edit your day without doing it is asked for the change.

**Paste your day in.** A school portal's day pasted into the chat (times, class, teacher, room) is read by Meridian itself, and Sol is given the rows exactly, so it no longer retypes them from memory with the times moved. Every row has to land on the day with its name and times as written, and the teacher and room go into the notes.

**Drop a picture on the chat.** Dragging a screenshot or a picture anywhere over the chat lights up the message box, and dropping it turns the box into a card with the pictures' thumbnails across the top, each with its own remove button.

**A weekly block off one day.** Sol can take a weekly block off a single date without touching the rest of the weeks.

---

## v1.76.0

**Sol uses your computer.** Ask Sol to check something on a website, in an app, or in the terminal and it does it, step by step, until it is done. Web pages open in its own window in your Chrome, where you are already signed in to Gmail, your school's site and Teams. Apps on your screen get clicked and typed into by Sol's own cursor, an arrow with its name on it that glides where it goes, so your pointer stays where you left it. A small window above everything shows what Sol is doing, with Pause (add a note before it carries on) and Stop. Sol's chat and voice windows never get in its way: it clicks right through them.

**Sol plans first, then follows the plan.** Before any job with more than one step, Sol writes a plan, and it sits above the message box while Sol works, each step ticked as it finishes and the current one pulsing. Sol cannot say it is finished while steps are left; it either does them or says why one cannot be done.

**Faster and surer on Claude Code.** With Claude Code as Sol's model, every command is now a real tool Claude Code calls, not text the app has to read back, so commands are never written wrong and a whole job runs in one go: a four-part question in the terminal answers in about ten seconds.

**Coding agents as Sol's model.** Claude Code, Codex and Gemini CLI, signed in with your own account, can run Sol: pick "Coding agents" in Sol's settings. The model list finds Claude Code's newest models by itself and leaves out ones your account cannot use.

**MCP servers.** Connect your school's LMS or any other MCP server in Settings, AI: paste a link, a command or a config block from Claude, Cursor or VS Code, or import the servers you already set up in those apps. Keys stay in your keychain, and a server that fails says why.

**Plans that run on their own.** Settings, AI, Plans: steps for Sol, a time and the days, and Sol runs them for you, even catching up when you open the laptop if it was shut at the time.

**Charts, flashcards and quizzes in the chat.** Ask Sol to show, compare or quiz you and it draws it right in the chat: charts, flashcards, quizzes, tables and small interactive pages.

**Sol asks before it plans.** Planning a test's review, a task, a reminder or medicine, Sol first asks what it needs to know, as a short form in the chat (or out loud in voice mode), then plans. It can also push or pull the letter rotation for a day off.

**Assessments.** Tasks has an Assessments page: add a test with its date and units, and Sol estimates the review time (adjustable) and says whether cramming is fine. Cram plans a morning cram, a night review and a final look on test day; collective review asks you questions every day, asks again what you got wrong, and quizzes you on everything the day before.

**How was the time?** After a session, a Pomodoro run or a review, Meridian asks whether the time was right, too much or not enough, and learns from it, separately for tasks and for reviews, without letting one odd day throw it off.

**Instructions for tasks and tests.** Give a task or a test the link to its assignment, rubric or unit page and Sol reads it and keeps notes, every number, date and weight exact, for planning from.

**A better morning check-in.** The morning check-in is now a card you can read along with, pause, and act on: buttons like "Plan Biology 2.3 with Sol" open Sol with everything it needs already said.

**Night check-in.** Select all on every page, All to tomorrow for what is left, and a page for what to remind you of in the morning, which goes into the morning check-in.

**Pictures go to Sol as pictures.** Dropping or attaching a picture now sends the picture itself to models that can see, local ones included, and dropping onto the message box no longer pastes a file path.

**Quieter banners.** Notification banners make no sound while something is playing.

**Weather straight away.** The forecast shows the moment Meridian opens.

**Smaller fixes.** Settings, AI opens without a pause. Hey Sol asks for the microphone again if macOS forgot it. A pulsing line shows while Sol is writing a command, instead of the command itself. Voice mode no longer breaks Sol's commands.

---

## v1.77.0

**Sol asks you in a window of its own.** When Sol needs your say and you are not in the chat, it opens a window above everything: a title, a line on what it is for, then questions to fill in or a list of things to go over one by one. Each thing comes with Sol's suggested choices (plan it with Sol, do it now, ask Sol something, talk it over in the chat, open a link, or later) and a box to type your own. A window made while the lid was shut is waiting when you come back, and closing it dismisses it.

**Plan things with Sol, one at a time.** Choosing to plan something opens a planning window just for it: the conversation on the left, Sol's proposed changes on the right, each one played out on the day's timeline (a new session growing in, a moved one sliding, a deleted one fading). Done planning hands it back to Sol, the row says "Sol is composing" while it makes the plan final, then it ticks off and the next one opens. Your main chat is left as it was.

**Plans that go over things with you.** A plan in Settings, AI can end by putting what it found in an ask window, and changes it wants to make while you are away wait there as rows instead of getting stuck. Each step can carry commands picked by name from everything Sol can do (#ask-mcp, #open-website, #call-api and more), with the details they need: which MCP server and tool, which page, which command.

**Let Sol help.** A work session of a project or a review session for a test now starts with a banner that stays, with Let Sol help on it. Sol opens with everything it needs: the project's steps and how far along it is, or the test's material and what you got wrong in the daily questions, and helps you carry on from there.

**A voice window that makes room.** When changes wait for your yes, the voice window grows evenly around where you left it: the cards on the left, what you are saying on the right. Point at a card and your words make way for the change played out on that day's timeline.

**Review sessions stay with their test.** Sessions Sol moves, splits or adds for a test or a task stay part of it, keeping the same total time, so they count toward the review and get their own "how was the time" afterwards.

**Steadier.** Sol's clicks land in every app (chat lists and canvases included) and pass through its own windows to what is under them. Sol no longer works on another desktop, only on yours. Plans no longer stall on MCP servers that do not label their reading tools, and editing a plan no longer makes it run twice.

## v1.78.0

**Lighter on the battery.** Hey Sol no longer hands every near miss to the speech recogniser: stretches with no voice in them (a fan, a knock, the room) are let go at once, a phrase it just turned down is not read again for two seconds, and a loud match over your Mac's own speakers is skipped. Reads went from about 69 to about 16 every five minutes with music playing.

**Sol stays quiet once the music starts.** Ask Sol to play a song or a video and, once it is playing, the rest of the answer is shown instead of spoken over it.

**A tidier chat.** When Sol's turn is over, everything it did folds into one small line saying how many actions were done; click it to see them all again. Anything that failed stays out where you can see it.

**Icons, not emoji.** Sol's plan checklist, its steps on the computer and its terminal runs are drawn with the app's own icons.

## v1.79.0

**Cut in on Sol with your voice, not the room's.** Sol learns how loud your voice reaches your Mac from your own turns, and pauses only for a voice that close. Someone talking across the room, a TV or a knock no longer stops it, while a word or two of yours does, counted from the very first syllable. Keep talking and the turn is yours even before your words are read; "mm-hm" or "yeah" on their own let Sol carry on.

**Nothing lost while voice mode starts.** What you say while the window still shows Ready is kept and heard, instead of the start of your question going missing.

**A microphone that stays on.** Saying "Hey Sol" on its own in voice mode no longer leaves the window showing Listening while hearing nothing.

## v1.80.0

**Sol does what it says.** Answering Sol's question ("What should the reminder say?" "Go to watch a play.") now counts as the request it asked about, so the reminder is made instead of being dropped while Sol says "I'll add". A change Sol announces is never thrown away as unasked, and when something is left off a card Sol is told why instead of being told "Done". Times like "7.15 PM", "19:15" and "7pm", repeats like "Daily" and "every day", short weekday names, and dates like "tomorrow" on calendar blocks all work. A block moved by its start keeps its length, "ok make it 5pm" is a correction rather than a yes to every card, and a cut off or broken command is said rather than lost.

**Hey Sol keeps your first words.** What you say while voice mode is starting, or after "Hey Sol" and a pause, is kept and heard instead of going missing.

**Cutting in, fixed.** Sol now learns your typical voice level instead of only ever raising it, so a sentence at a normal voice stops it again. When you cut in, Sol remembers saying only what you heard.

**Bypass means bypass.** With Permissions set to Bypass, Sol's changes are made without a confirm card. Email still waits for its card.

**Banners from Sol, with buttons.** Sol can send a notification with up to two buttons, such as "Reverse changes" for a plan that edited your schedule. The plan step "Tell me in a notification" lets you choose a temporary banner or one that stays until you close it.

**A new banner look.** Smaller buttons, more room around the text, rounder corners, no icon beside the title, and a lighter title with its lines closer together. A title that only just misses one line is set a little smaller to fit.

**Plans that read your school site keep going.** Tools that only read are no longer stopped by a card at 5 AM, and the Blackbaud server is started by Meridian itself.


## v1.81.0

**Hey Sol hears your whole first sentence.** Starting echo cancellation silenced the microphone for about two seconds, right when you were asking your question. Your first turn now stays on the plain microphone, and the window goes to Listening at once.

**Interrupt Sol whenever you want.** The microphone stays open while Sol talks, so a voice at your Mac pauses it. Background talk still doesn't.

**Sends when you're done, waits when you're not.** A finished question or statement goes in about half a second. If you stop on "uhh", "and" or half a sentence, Sol waits five seconds for the rest.

**Sol stops hearing itself as you.** Words that are only Sol's own, read late by the recogniser, are no longer sent as your message, and the same sentence can't go out twice.

**A softer pause, an exact memory.** Sol fades out when it pauses for you instead of clicking, and remembers saying only up to the word you cut in on. A microphone that stops delivering sound opens again by itself.

**Enter and Delete in voice mode.** Enter sends what you've said, Delete clears it.

**Sol can add to your morning check-in.** Ask Sol to bring something up in the morning, or use the new Add to my morning check-in action in a plan.

**A cleaner morning check-in.** No more square brackets in the text, and the card closes when it finishes reading.

**Plans can reach your connected servers again.** Sol's calls to MCP tools keep their server and tool names, read-only lookups run without a card, and the blank "Use on" card is gone. The plan question window can be dragged by its top.

**A new look for windows.** Pop-up windows have a pill top bar and rounder corners, editing windows use a plainer modern font, and text boxes have outlines. The traffic light buttons sit where they should on every page, the AI chat always opens in its own window, and the Home top row is rearranged.

## v1.81.1

**Settings, tidied.** The buttons down the side of Settings have outlines, and each dropdown now opens straight down, smoothly, with its rows staying in place.

## v1.81.2

**A clearer clock on Home.** Over a picture, the clock in the Home window has slightly stronger, soft letter shadows, so it stands out better. The clock on the desktop wallpaper is unchanged.

## v1.82.0

**Sol can reach your Contacts.** Add from Contacts in Settings puts people on Sol's call list without typing them in. With your Mac's permission, Sol can also look up and call anyone in Contacts by name. If two people match, it asks which one.

**Move and fill the window from the top, on every page.** The top of the window is a bigger handle for dragging. Double click it to fill the screen, and again to go back to the size it was. Buttons up there still work as buttons.

**MCP servers you can refresh.** Each server in Settings has a Refresh button. If a connection really has dropped, Meridian reconnects and tries a read-only tool again, and it leaves a working connection alone to save energy.

**Ten more plain fonts.** Helvetica, Arial, Lucida, Tahoma, Trebuchet, PT Sans, Geneva, Galvji, SD Gothic and Hiragino.

**Pop-ups with room to breathe.** Windows whose content ran into the pill at the top now have space under it, and scrolling content goes under the pill instead of over it.

**Smaller fixes.** Your birthday saves as soon as you pick it, Nothing on schedule is easier to read over a picture on Home, and the missing phone icon in Settings is back.

## v1.83.0

**See a change before it happens.** When Sol asks to add, move or delete a session or reminder, its card plays the change on a small timeline. The day scrolls to the new time with the session held in the middle, then the session takes its new length. A deleted one fades away. With Bypass on, the same animation plays once in the chat.

**Voice mode, rearranged.** A card or a change now takes the wave's place, and the window grows evenly around where it stands to fit it. When it is done the wave comes back and the window returns to its size. What Sol is doing shows as one small line under the wave the moment it happens, for five seconds, with a new one replacing the last. The microphone and Send buttons moved to the bottom.

**Sol answers sooner.** A sentence that has clearly ended goes straight away, even in a noisy room, and one ending on words like "me" or "this" no longer waits five seconds.

**Interrupting Sol, fixed.** Sol catches your first words when you cut in, and no longer shows Speaking with no sound after a few answers.

**Reply to part of an answer.** Select Sol's words and press Reply to ask about just that. Selecting looks better too, and can cross paragraphs.

**A tidier chat.** Copy, Regenerate and Edit appear when you hover over a message, and every message can be copied. Actions done folds back when you click any of its actions. New Chat matches the top bar.

**MCP servers that recover by themselves.** A lookup that fails reconnects and tries again before Sol says anything is wrong, so a signed-out school login often fixes itself. Sol also knows which servers you have.

**Smaller fixes.** The review time card fits its contents, and no mouse emoji in voice mode.

## v1.83.1

**Voice mode hears more languages.** Arabic, Czech, Danish, Dutch, Greek, Hungarian, Indonesian, Polish, Russian, Swedish, Turkish, Ukrainian and Vietnamese now show your words as you talk and send by themselves when you stop. Before, nothing appeared and you had to press Send.

**Chinese, heard live.** Your words appear as you say them and Sol answers when you finish. Other languages get the same faster words.

**Hindi in its own script.** What you say in Hindi is written in Devanagari instead of Latin letters.

**Smaller fix.** The Cancel and Send buttons in voice mode keep their whole label in every language.

## v1.83.2

**The session's name sits closer to the clock.** On Home, the name of what you are doing now moved up toward the time, so the two read as one. The countdown under it moves with it.

**A red that reads as a warning.** In the last five minutes before your next session, the countdown on Home is a true red on dark looks and over your photo, instead of a pink that read as a colour rather than a warning.

## v1.84.0

**Sol checks its own work.** When Sol finishes something on your Mac, a second look reads what you asked and what actually happened, and sends Sol back if part of it is not done. You see one answer, the checked one. While it keeps going, one line says what it has found so far and what it is still looking for.

**Sol keeps looking.** If you name something, Sol takes it that it exists. "Pause my music" means something is playing, and "find my essay" means the essay is there, so Sol tries other places and other ways before telling you anything is missing, and leads with what it found.

**Music and video.** Sol can pause, play and skip what is playing anywhere on your Mac: Spotify, Music, a Chrome tab or another app. Pause never starts anything. Asked to resume a song, put it on repeat or open a video, Sol does it, checks it worked and closes without a word.

**Confirm before anything dangerous.** Before Sol deletes a file, touches system files, disks or security settings, or deletes something on your accounts, it waits for your Touch ID or Mac password. Everything else it just does.

**Read aloud.** Each of Sol's answers in the text chat has a Read button that speaks it in Sol's own voice.

**Sol remembers what it found.** Links, pages and results from earlier in a chat stay with Sol, so a later message can go back to them. Pages it opened are kept whole.

**Pausing for voice mode and alarms.** Opening voice mode or an alarm ringing pauses what is playing with the system's own Pause, and starts again only what it actually stopped. It no longer needs Accessibility for this, and Sol knows what was paused when you opened it.

**Smaller fixes.**
- Mute in voice mode stays on until you turn it off, even after Sol finishes speaking.
- A quiet terminal command no longer freezes Meridian, and a crash while Sol worked on your Mac is fixed.
- The "Sol is using the computer" window can be dragged and stays where you leave it, and Sol's cursor shows for every run.
- "Search the web and tell me X" searches for X, and Sol no longer searches the web for your own LMS or homework.
- Deleting a Sol chat also removes it from the chat search index right away.

## v1.84.1

**One Skip button.** When Sol asks you to go over things in a window of its own, each item has a single Skip again. Sol had started adding a Skip of its own next to the window's.

## v1.84.2

**Widgets in your look.** The Current Session, Tasks & Reminders and Pomodoro widgets now use your theme's colours, your clock face for times and the timer, and your text face for everything else. Before, they only took your accent colour. Changing your theme or a face redraws them.

## v1.84.3

**A greeting on your days.** On your birthday and any day you added under Your Days, a banner waits for you the first time you open your Mac that day, and stays until you close it. Sol says it first in your morning check-in too. Public holidays and other occasions keep to the pill over the clock.

## v1.84.4

**Years on your days.** Each of Your Days, and your birthday, can take the year it first happened, picked with Meridian's calendar. The greeting then says which one: Mom and Dad's 30th anniversary, Happy 18th birthday. It is optional; leave the date in this year and there is no number.

**One birthday banner.** On your birthday Meridian showed two banners, the old greeting and the new one. Now it is one, with the line it always had and its Thanks button.

## v1.85.0

**A new look for Settings, with search.** Settings is now a list down the left and open cards in two columns, each with its title inside. A search box over the list finds any setting by name or by what it does ("wallpaper", "birthday", "gmail") and takes you to it, its card ringed. Modules with many rows, like Voice, Notifications and Holidays, take the full width.

**Appearance, on one page.** A live preview of the clock in your face sits beside the display modes and the accent colours. Themes are tiles showing each theme's page, card, accent and text. Every clock face writes the time in itself. App font, font size and the wallpaper open from buttons that name what is chosen.

**Time and Notifications.** Bedtime and waking are large, set in place, over a bar of the day with the night shaded. The time zone shows the city, its region and offset and the time there. Warning time is two tiles that step up and down.

**Tasks: what is next.** An Up next card counts down to your next session, says which step of which task it is and how far through the task it comes, and starts it in one click. Beside it the tasks, most pressing first, each with its due day, its size, a dash per session and the days left in red or amber when it is close. The row's buttons appear when you point at it, or on a right-click. New task is a pill at the bottom right.

**A round alarm.** Alarms and reminders ring in a glowing disc that says Reminder or Alarm, the time in 24 hours and what it is for, with one big button and the snoozes under it. It sits over everything on screen, full screen apps and the menu bar included.

## v1.85.1

**A morning check-in that knows more.** It now says the time as it is read out, names today's holiday, gives the day's weather with a word when it matters (an umbrella, a coat, water), and tells you when to leave for your first thing, from how long getting there takes (Settings, Time, Mornings).

**Tomorrow's alarm, for tomorrow only.** Set a different wake up time for just the next morning: tell Sol ("wake me at 6:15 tomorrow"), change it on the night check-in, or in Settings, Time, Mornings. The morning after, it is your usual time again.

**Sol designs themes and makes Plans.** Ask for a theme in any colours or mood ("a deep forest at night", "a sunny beach") and Sol makes one and puts it on. Meridian checks every theme the way it will be drawn (writing and the accent readable on the cards and the page, cards a quiet step off the page, nothing vivid where it should be calm) and sends a bad one back to Sol with the reasons, so what you get reads well. Sol can also set up a Plan, work it does on its own every day ("every weekday at 7, check my school inbox and list what is due"), and remove one.

**Morning check-in notes from Sol.** Tell Sol "add to tomorrow's check-in: bring my calculator" and it is said the next morning.

**The night check-in waits for you.** Opening it no longer counts as doing it: closed before Done, the Today's check-in button stays on Home until you finish it or press Not tonight.

**Night review removed.** The overnight review of the next day and its suggestions are gone, with its setting.

**Settings clicks go where you click.** Right after Settings opened, the page rail that was fading out on the left still took clicks, so a click on a Settings page could open Home or another page instead. The rail no longer takes clicks in Settings.

**A calmer alarm.** The ring that kept spreading out from the alarm's edge is gone. The glow around it stays.

## v1.86.0

**Sessions inside sessions.** A session can now sit inside another, like a history review inside Study Hall. Making one that overlaps asks first, with what it overlaps, and Add anyway, Save anyway or Move anyway keeps it; Cancel drops it. The inner one is drawn nested in the timeline, the week and the calendar, Home and Up next show the one that started last, and its start alert fires on time. Sol's cards say what a session overlaps too.

**Sessions past midnight.** In the week, drag a session down to the bottom and hold: the day grows into the small hours of the next one, and you keep dragging. Moving and resizing work the same way. A session that ends the next day says so in its editor.

**Sol asks how to plan a task.** Making a task with a due date, Sol (and the typing box) asks whether to spread the work into sessions or do it in one sitting, as late as it fits. That one sitting is what Procrastinate is now: placed in a free spot on your schedule before the deadline instead of a bare start time.

**Tests on the Tasks timeline.** Review sessions and the tests they are for show on the Tasks timeline and in what is coming later.

**Edit a task.** A task's row has an Edit button: its name, due date, how much work it is and notes. Alarms follow the new times without going off as you save.

**Up next, Currently.** The Up next card loses its subtitle, reads Currently while a session is running, and counts Procrastinate sittings.

**Weather on the morning check-in.** The check-in card shows today's weather: the sky, the temperature now, the high and low, and the chance of rain when it is likely. The weather is fetched before Sol writes, so it is in what is said even right after a dark wake.

**No stale check-ins.** A morning check-in left on screen while the Mac was asleep or locked is taken down if the Mac is first opened after noon.

**A softer alarm glow.** The glow around the alarm no longer stops at a square edge.

## v1.86.1

**MCP servers keep their tools.** A server edited in Settings (its name, command, address or token) now reconnects with the new settings. Before, it kept the old connection, and a renamed server showed as connected to Sol with no tools at all. A server that downloads itself the first time it starts (npx, uvx) gets two minutes for that instead of 20 seconds, and two connections are no longer started at once.

**Next up clear of the Dock.** With Meridian as your wallpaper, the Next up bar sits above the Dock, or beside it when the Dock is on the left, including a Dock that hides itself, so it is never covered.

## v1.86.2

**Plans you see before they happen.** In the planning window, a test now shows on the timeline beside the chat before you confirm it: each review session on its own day, and the test itself. Homework shows its work sessions and when it is due.

**Sol's own planning always asks.** With Sol set to make changes without asking, the planning window, an ask window row Sol answers, and a plan that runs on its own still wait for your Confirm. Before, they were made at once: nothing showed beside the chat, and a plan's changes were made with nobody there.

**No test added twice.** Done planning made the test you had already seen on its card a second time. The cards are now made first and Sol is told not to send them again, and the same test on the same day is never added twice.

## v1.87.0

**A checklist, everywhere you look.** Today's checklist sits on the right half of the menu bar card, and a Checklist button on Home opens the same list in a window, so a tick in one is a tick in the other. Type a line, press Return, tick it off. Anything not ticked carries over to the next day. Right-click an item to put it under a class: each class's items sit together in a frame of that class's colour, below the items that belong to no class. Sol reads it, adds to it and ticks things off.

**Look ats became the checklist.** The Look ats page, and the Look at choice when adding something, are gone. Every open look at moved into the checklist under its class.

**Review time counted as it really went.** Each review session for an assessment is counted as you kept it: moved, cut short or stretched by hand, and corrected by your answer to How was the time. A session that happened stays counted after you delete it, Didn't do it counts nothing, and closing the card records nothing. The question after the assessment asks about the reviewing you really did.

**Deleting one session of a task no longer finishes the task.** One still ahead is taken out of the plan, and one that happened stays done.

**Link a session to an assessment.** A new or edited session can be marked as review for an assessment that is coming up, and counts toward it.

**Sessions inside sessions, always.** When two sessions overlap in the week, the shorter one is drawn inside the longer one, even when it starts a minute before it or runs past its end. They are never squeezed side by side.

**Drag up as well as down.** Moving or drawing a session in the week scrolls the view up when you hold it at the top edge, as it already did at the bottom.

**Procrastinate is gone.** Tasks are no longer planned as one sitting at the last moment. A task over the length set in Settings, Tasks gets its work spread into sessions; a smaller one keeps its reminders before it is due. Sol and the typing box no longer ask which.

**Sol edits your themes.** Ask Sol to change a theme you have, built-in ones included, and its card says Edit theme. A new theme that would look almost the same as one you have is not made. Your requests for bold or vivid colours are followed.

**Delete any theme but Bright and Onyx.** The built-in themes can now be edited and deleted like your own.

**Move Next up on the wallpaper.** Hold Command over Next up on your desktop and drag it where you want it. It stays there.

**A plan marketplace.** Settings, AI, Plans has a Marketplace: browse plans other people made and get one, or share your own, one a day. A plan you get arrives switched off and opens for you to read first, and steps that use an MCP server you do not have show in red until you pick your own.

**Smaller fixes.** The Set buttons for Dynamic display mode keep their label in a narrow card. The menu bar card has rounded corners all the way out. Sol's results show icons, never emoji, in every window.

## v1.88.0

**Holidays, dressed for real.** Every built-in holiday got new art, drawn and rendered to look like the real thing: lilies with painted eggs for Easter, the turning Earth behind the clock for Earth Day (from NASA's Blue Marble map), a poppy, chrysanthemums, a hand-tied bouquet, a pomegranate and honey table, Purim masks, a sukkah roof, the groundhog coming up out of its burrow, the three kings on camels, a pot of gold under the rainbow, falling hearts, and a dragon boat race on a river with every crew member rowing. Qixi has a Milky Way, Vega and Altair pulsing, and Zhi Nu and Niu Lang walking across the magpie bridge to meet.

**Thanksgiving.** A harvest in both bottom corners, a cornucopia on one side and pumpkins with a sheaf of wheat on the other, maple and oak leaves tumbling down Home, a warm theme of its own, and Pie Catch, a game you open from the Thanksgiving pill.

**Your wallpaper, lock screen and screen saver dress up too.** When your desktop is Meridian's (its colour, or a picture you chose in Meridian), a holiday you keep takes it over for the day: the desktop page wears the holiday, the lock screen shows a still of it caught at its best moment, and the screen saver plays it moving, Santa and fireworks included. Afterwards your own picture comes back. A Mac wallpaper of your own is never touched; the holiday stays inside Meridian.

**Holiday games.** A holiday can bring a game that fills Meridian's window, with Exit to come back. It opens from the holiday pill, which wiggles until you have tried it, or from a button of its own on Home. New holidays, art and games arrive by themselves, without an update.

**Good morning, and happy holidays.** The morning check-in ends with the day's greeting on a holiday you keep, Merry Christmas or Happy Thanksgiving, and never on a day of remembrance. If the holiday has a game you have not opened, it tells you where to find it. When Gmail cannot be reached right after the Mac wakes, it reads you the inbox Meridian already has instead of saying it could not.

**News your way.** Choose the news you hear in the morning check-in and from Sol: top stories, or any mix of world, your country, business, technology, science, health, sports and entertainment. In first setup and in Settings, AI.

**Sol does things only in a chat.** Sol uses Chrome and your screen only in a chat you are in, never for the morning check-in or anything else in the background. A plan runs at its time or up to half an hour after, never hours later.

**A holiday is one switch.** On a holiday you keep, Settings, Appearance opens with the holiday's name and a switch. On, Meridian wears the holiday's theme and its decorations together, and the theme, accent, Dynamic hours and wallpaper wait behind it. Off, all of it is yours again until next time. A holiday is no longer a tile among the themes.

**Only the holidays you keep.** A holiday from a calendar you have not switched on draws nothing. Religious holidays outside the Christian and Jewish calendars show their name and nothing more. New calendars: Mexico, Hindu and Persian, with Diwali, Holi and Ramadan.

**Your own look, simpler.** Bright and Onyx are one Default theme in an accent of your own, chosen in first setup. The accent colours only the text of the page you are on in the sidebar, never the pill. Ember is retired; anyone using it keeps it as a theme of their own.

**First setup, fixed.** Continue no longer quits on the permissions page. Full screen works when you say Sure. Every model is listed for the coding agents, Back sits where Skip was, Skip moved to the top right, and the last page points to the suggestion box. A new page offers Meridian as your wallpaper: drop in your current wallpaper photo and your Mac and Meridian show the same picture, which you can change any time in Settings, Appearance.

**A clock that reads on any wallpaper.** The clock's shadow is measured again every time the wallpaper changes, a light and dark or time of day Mac wallpaper included, and on a white picture the clock turns black.

**Smoother.** Holiday animations run at 40 frames a second, art is ready before it shows so nothing blinks in, fireworks cost about a third less and never go off over a bright page, and Santa no longer vanishes mid-flight.

**Small things.** The sleep bar runs noon to noon, so a night is one block, with marks at 6 PM, midnight and 6 AM. The Settings sidebar buttons have frames. The holiday pill reads clearly on bright themes. The day's pill names the holiday Home is dressed for when two fall on one day.

**Plans run out of sight.** A plan that needs Sol runs without opening a chat.

**Updates at midnight.** The 12 AM check also brings new holiday art and language packs, and an update keeps Meridian's icon in your Dock. Switching a holiday calendar on or off fetches its art right away.

**Move the wallpaper's pieces.** A short hint shows that Command and drag moves the weather and Next up on your desktop.

**Places in your language.** Time zones show their city in the language Meridian is in, from the Mac's own place names, and search finds them in either language. Alarm tones, the Canada and Australia calendars, the Pomodoro line in the menu bar and a few other words that stayed in English are translated now.

**Signed language packs.** A downloaded language is installed only when it carries Meridian's signature.

## v1.88.1

**Each alarm sounds its own way.** How loud an alarm rings is now set on the alarm itself, wherever you make or edit it: a reminder, a task, a block on your schedule, the Pomodoro, bedtime and the wake up alarm. For headphones and for the Mac's speakers on their own, choose whether it makes a sound, whether it pauses what is playing, and whether it raises the volume and how far, then hear it with Test play or the whole thing with Test Alarm. A new alarm starts from the last one you set up. The alarm tone itself stays one choice in Settings, Notifications.

**Sol asks how it should ring.** Adding something that rings as an alarm, Sol asks how loud it should be on speakers and on headphones, unless you already said, and the card you confirm shows it. Sol can change just the sound of one you already have.

**Lighter on your battery.** Holiday animations cost much less energy: the star of Bethlehem, falling Pi digits, fireworks, the magpie bridge and Qixi's stars are drawn far more cheaply, and the desktop's animations rest while windows cover it completely. They still run at 40 frames a second.

## v1.88.2

**Plans stop asking twice.** A Plan's window no longer asks about something you already went over. Close or skip a test or homework and it comes back once, at the Plan's next run, in case you only put it off; close it again and it is gone for good. Anything you did, a test that is over or already has review sessions planned, and work already added as a task are never asked about. A run no longer opens the same window twice a minute apart. A changed date brings a thing back as news.

**Code you can copy.** Code Sol writes stays in its box once the reply is finished, with a button to copy it.

**A quieter new chat.** A new chat with Sol opens with the Sol mark and a greeting for the time of day, without example prompts.

## v1.88.3

**Make a Thanksgiving card.** On Thanksgiving, the wiggling Thanksgiving pill opens a card maker. Pick Harvest or Candlelight, both animated, open the card, write to someone, sign it and record a voice message of up to a minute. Send card gives you a link to text or AirDrop. It opens on any phone or computer, folds open like a real card, plays your message, and shows Thank You in your language. Cards are kept for 60 days, then deleted. In the Thanksgiving morning check-in, Sol reminds you the card is there.

**Meridian Connect.** Holiday packs can now record a voice message through Meridian, store things and share them by private link, and meet in live rooms, through Meridian's own server. Only Meridian's signed holiday packs can use it.

**Halloween in the holiday list.** October 31 is named, with no decorations and no greeting.

**Small things.** A holiday whose game changes wiggles again for people who opened the old one. Older Meridians keep the previous Thanksgiving pack instead of losing it.

## v1.88.4

**The Thanksgiving pill works.** On Thanksgiving the pill above the clock now wiggles and opens the card maker in every Home layout, including the clock that matches your desktop, where it used to be only a label. A holiday pack that arrives while Meridian is open, at midnight or just after launch, now shows at once instead of after a restart.

## v1.89.0

**More than one calendar.** Keep up to 15 calendars, such as Personal, Work or a team, each with its own name and colour, in the Calendar sidebar. Every session, reminder, task and test belongs to one, a task's or a test's sessions with it. Tick calendars on and off to choose what Calendar, Weekly and the day list show. With several shown, sessions take their calendar's colour and keep their own as a thin strip. Hidden calendars still ring.

**Sol knows your calendars.** With more than one calendar, Sol asks which one something goes in when you did not say. Ask it to move a session, a whole repeat, a weekly session, a letter rotation with every day it wrote, a reminder, a task or a test to another calendar, and it shows a card for it.

**Export your schedule.** Actions, Export in Calendar and Weekly saves a month, a week or a day as a PDF or an SVG. Each is shown as the file it makes, you step through the months, weeks or days, and you choose which calendars go in.

**Sessions drawn like Weekly.** Sessions in the Calendar month, in exports and in the previews of Sol's changes now look like Weekly's: a wash of their colour, a strip down the left and the words in plain ink, with the repeat icon kept.

**Your morning check-in, your order.** In Settings, drag the parts of the morning check-in into the order you want, remove the ones you do not, and add them back from the list. Each part says under its name what it is for. Email and the news have their own places in the order.

**Skip the next one.** A repeating reminder can skip just its next time. Press Skip next again to take it back.

**Sol hears only you.** With Only my voice on, Sol judges every stretch of speech before it is written down: your words are transcribed, anyone else's are not, and someone else talking can no longer interrupt Sol, talk to it or wake it with Hey Sol. Read five short sentences in Settings, Only my voice, Learn my voice, and it knows your voice better from the start; it keeps learning as you talk. When you and someone else talk at once, your words still get through.

**Faster answers by voice.** A question is sent as soon as you finish it, not seconds later. From the second question on, the microphone stays open while Sol thinks, so if you were only pausing, carry on talking: the question is taken back and sent again whole.

**Cut in more reliably.** Interrupting Sol works with a few words, and the turn is no longer thrown away afterwards. Right after someone else spoke over Sol, you can cut in at once. Ask Sol to go on after you interrupted it and it picks up at the start of the sentence it was in.

**A steadier chat.** While Sol is writing, scrolling up stays where you put it and scrolling to the bottom follows the answer again, with no shaking either way. The AI provider shown in the chat and in Settings, AI now always match.

**Holiday Season.** The December season before Christmas Eve is called Holiday Season, and a holiday that falls inside it names the day on the pill. The North Star is redrawn: eight points, the longest pointing down, in a soft glow with no ring around it.

**Small things.** The Timezone button on Home reads Clocks until you add one. Home's top buttons no longer swell when clicked. Reminders that repeat monthly keep their day, a deleted task takes all its sessions with it, and a repeating session alerts every day it comes round.

## v1.90.0

**Sol works on its own.** Tell Sol "quiz me at a random time this afternoon" or "before each Biology session, tell me what I got wrong" and it makes a Plan. A Plan runs once, every day, every so often, at a random moment in a window, or when something happens: a session starting or ending, a reminder ringing, a test coming up, a task due, the morning, bedtime, coming back to the Mac, Meridian opening or a focus session ending. A run carries on the chat it was made in, with all of Sol's commands, and its questions answer back into that chat. Settings, AI, Plans shows each plan's trigger, its next run and what its last runs did, with Run now.

**Sol remembers what you ask it to.** Say "remember" and Sol keeps it, and every new chat knows it without being told again. Sol keeps nothing else by itself, except the way through a site after you showed it where to click. See, change, remove or add notes in Settings, AI, Sol's memory.

**Questions come back at a better time.** Skip something in Sol's ask window and it comes back once, at a time that suits it, such as the evening before, or days before a big exam. Skip it again and it is gone. Tell Sol when to ask instead, like "Wednesday night", and it asks then.

**Plan a test or a task in one window.** The planning window now holds the plan itself: when it is due, the units, the review or work time, a reminder, and each day's sessions, which you drag, lengthen or remove. Sol changes it as you talk, and Done planning makes exactly what it shows. Due and Remind me open Meridian's own calendar and clock. The # button lists commands to pick from. Sol can also ask you again later, such as two days before the test, and a review you missed offers to ask again.

**Boards.** Sol can lay a plan out as a board you edit, in the planning window or the chat: pick the days, times and lengths, and the sessions, reminders and tasks it makes follow them. A medicine board sets its doses from how many times a day you take it.

**Sol waits for you to finish.** Your words, pitch and breath tell Sol a pause from the end of what you are saying: an unfinished sentence, "um" or "let me think" waits, a question is answered at once. Sol gets its answer ready during your pause, so it answers sooner, and learns how long you usually pause. While it waits out a long pause, the wave breathes. Answers are spoken to the end, English writes times as times, and cutting in is faster.

**A quieter morning check-in.** Stopping the wake up alarm no longer reads the check-in out at once. It gets it ready and offers one silent banner; Open shows the text, with Play. It closes at the last word, and by itself at noon if never opened. Type under the list in Settings and Return adds your own part. Ask Sol to play it, read it or change its order.

**Calendars, continued.** Sol makes calendars and renames or recolours them. Any calendar can be deleted, after a confirmation, and its things move to the main one. With two or more shown, every list puts a session on its calendar's colour, Daily included. Every session card has a calendar picker, hidden calendars stay hidden in month squares, and hovering a reminder in Calendar shows all of it.

**Calmer screens.** Daily shows what is on now, with the time left and what is next, beside the day as a timeline. The Calendar sidebar sits on cards, and a finished test or task ticks, then fades. Pomodoro setup, the ask and planning windows and Settings are quieter.

**Lighter on your battery.** Desktop snow costs much less. Office talk no longer opens voice mode as "Hey Sol", and voice mode closes after a minute with nothing said. The clock's shadow is worked out only when something changes.

**Small things.** Floating windows answer and drag from the first click. Sol's result lines no longer start with emoji. A changed card replaces the one still waiting. Ask forms work again. With Bypass on, Sol's changes are made at once. Session help banners go after the banner time.

## v1.91.0

**Sol knows your voice, in any language.** With Only my voice on, Sol now weighs your voice against 140 other voices in over 40 languages, not against a fixed bar. Short words like "yes", and the last words of a sentence, are kept far more often, and other people's words are left out far more often. A voice that was plainly someone else, a roommate or a coworker, is remembered and never taken for yours. Your voice is learnt per language, from five sentences in Settings, Sol, or right in the chat, and in a language it was never learnt in, anyone is heard. Speech is recognised in the app's language.

**Hey Sol answers the first time.** Room noise and other people's talk no longer make Hey Sol ignore you for half a minute, so a quick "Hey Sol" is heard the first time, not only a careful one. It reads far less of a talking room, at about a third of the energy per read, and its microphone tries again by itself if it fails after a wake.

**Only you take a question back.** If you carry on talking while Sol thinks, your question is taken back and sent again whole, as before, but only for your voice: someone else talking no longer takes it back, and a question taken back always gets its answer instead of thinking forever. Other people's voices no longer cut Sol off. A spoken yes or no to Sol's changes is said back at once, and a failed request is said aloud. Closing voice mode just as Hey Sol starts listening no longer quits Meridian.

**Pomodoro, redesigned.** The task reads as the page title, the run is a dial of its work and break pieces with the end time in the middle, and Work, Break and Cycles are three tiles. Break can be None, the last cycle ends the run with no break after it, and Add cycle gives one more round, with its own focus time, while it runs. A run started from a session follows that session's name and notes and shows the notes under the ring.

**Undo anything Sol did.** Every change Sol makes is written down, and "undo that" puts back only what it touched, keeping your own edits since. That covers tests, rotations, day templates, themes and morning notes too, and an undo can be undone. An alarm Sol sets is never taken for your wake up time.

**Choose Sol's AI your way.** Settings, Sol lists API providers, Ollama and coding agents (Claude Code, Codex, Gemini CLI) apart, and any command line AI of your own can be added. opencode is offered as a free AI, downloaded from its makers and checked before it runs.

**Settings only when you ask.** Sol changes a setting only when you asked for it, by a card you press. With Bypass on, at once.

**Lighter on your battery.** Animations that redrew the window 120 times a second now run on Core Animation or one shared clock that stops while the window is covered. A running Pomodoro's page went from about 23 to about 1 energy impact, Sol thinking from 18 to 2, the window hidden at night from 12 to 3. Voiceprints run on the Neural Engine.

**Morning check-in at once.** It is written ahead from 4 AM and opens instantly, and if it could not be written the card says why.

**Small things.** A Plan's steps wrap onto new lines as you type instead of scrolling sideways. Stop in Sol's chat stays stopped until your next message. Choosing the same wallpaper photo again keeps one picture. Sol finds a language however you name it. A signed out Claude Code names the command that signs it in. White text over a wallpaper is full white.

## v1.91.1

**The wake up alarm rings until you stop it.** It no longer goes quiet after 15 minutes: it rings until you press Stop or Snooze. While any alarm rings the screen stays on, so it never rings to a dark screen, and the alarm card shows the time it rang, not the time you looked.

**The wake up alarm keeps its own sound.** Changing the wake up time, yourself or through Sol, no longer changes how loud it rings. Its sound changes only in Settings, or when you ask Sol how loud it should ring, and setting it there no longer changes the sound new alarms start with.

**Hey Sol, harder for others to set off.** When only a fraction of a second of what Hey Sol heard was loud, the voice is judged on all of it, and other people's voices open it far less often.

## v1.91.2

**Sol's buttons do what they say.** "Add to checklist" on one of Sol's ask windows now puts the item on today's list. It used to go on the day the homework was due, so nothing seemed to happen. A later day is used only when you name one, and Sol then says which day. Buttons on ask windows and Sol's notifications that pause music, run a command or a tool, or send a reply now work as they do in the chat. A button that could never work is caught when Sol makes it, so you never see a dead one.

**Small things.** Finishing a plan with nothing planned no longer says "0m of work in 0 sessions".

## v1.91.3

**Morning check-in changes in one click.** When the check-in finds something to change today, like a practice missing from your calendar, its button now makes the change right there. The check-in stays open and the button shows it is done, instead of closing and asking Sol in the chat. Something already on your calendar is never added twice.

**Opening the check-in plays it.** Clicking Open on the morning check-in banner now starts reading it out, with no Play to press.

## v1.91.4

**Planning a test listens to what you ask.** When a test's ask card opens the planning window and you answer "remind me the day before the day before", the ask card now comes back on that day so you can plan then. No review sessions are made and no alarm rings. "Ask card" always means that, and a time you name is used. Before, the review sessions Meridian had suggested were made anyway and the reminder was an alarm. Suggested review sessions are made only when you ask for review.

**Small things.** "The day before the day before" counts as 2 days. A change you tell Sol while planning, like a new day for the test, is made at once instead of asked back. A test already on your calendar opens its plan when its ask card comes back.

## v1.91.5

**Meridian always opens the copy you installed.** An older copy of Meridian on the Mac could open instead of the installed one, from Spotlight or at a wake-up, and run with old voice mode: other people's voices cut Sol off and words went missing. It also saved your settings without the ones it did not know, so Only my voice, your voice languages and your calendars were gone even in the installed copy. Now an older copy hands over to the installed one before it reads anything, only one copy runs at a time, and wake-ups always open the installed copy.

## v1.92.0

**Sol knows your voice.** Only my voice has a new, much stronger voiceprint that runs on your Mac's Neural Engine. In tests on real recordings it missed the owner's voice in 2% of turns where the old one missed 14%, and a friend talking over Sol almost never stops it. It starts once you read the lines in Settings, Sol, Voice again (about 20 seconds), or by itself after a few clear turns.

**Sol waits for your "uh".** Whether you are done is judged by how you sound as well as by the words, so a pause to think no longer sends half a sentence, and a finished one is still answered at once. If you remember something just after you finish, say it: the question is taken back and sent again whole. A friend who speaks up in between is left out.

**Commands stay on screen in voice mode.** While Sol runs a command, voice mode keeps showing it and never goes back to listening before Sol has spoken. Every turn that ran something ends with a word about it.

**Morning check-in fixed.** It could sit on "writing" and never arrive, because its request was dropped before the answer came. Email drafts and long chats had the same fault. The whole check-in, headlines included, is now in Meridian's language.

**Night check-in, your way.** Choose how long you need to get ready for bed, in setup and in Settings, and the box you click on the check-in lights up. A bedtime just after midnight now rings, and one missed while the Mac slept says how much time is left.

**Your data has a safety net.** One damaged entry can no longer empty a whole file. Meridian keeps a copy from each of the last 7 days and restores from the newest good one by itself.

**Alarms after a crash.** If Meridian quit unexpectedly, macOS asked whether to reopen its windows, and nothing rang until someone answered. Meridian now starts straight away.

**Mail and calendars.** Replies stay in their thread, and names and subjects in any language arrive as written. Being offline no longer says to reconnect Gmail. Imported calendars use Meridian's time zone and leave out all-day events, and an import that fails says why.

**Siri as your assistant.** Pick Sol or Siri in Settings, AI. With Siri, Meridian's sessions, tasks, reminders, alarms, Pomodoro and checklist are there for Siri and Shortcuts, in 31 languages.

**Live Activities.** The next session, a Pomodoro, Sol's voice and a ringing alarm show in the Dynamic Island on a Mac that has one, or in the menu bar. Needs macOS 27.3, with one switch in Settings.

**Setup in your language.** The first page shows all 31 languages, each written in itself. Pages no longer push Continue out of the window.

**Touch.** On a Mac with a touchscreen, swipe between days, weeks and months with a finger, tap to reach buttons that only showed on hover, and drag Sol's panel.

**Sol gets it right more often.** Days, times, moves and "everything except" are understood in all 31 languages, on small local models too. Between midnight and 3 AM Sol asks which day "tomorrow" is. Answers that were cut off are finished, messages you send while Sol works are kept, and Sol never says a change was made when it was not. Sol also answers sooner.

**Lighter and smoother.** Pages cost far less to keep open, and a week lands without a stutter.

**Small things.** Closed banners can no longer block clicks, even ones that closed while the screen was off.

---

## v1.92.1

- Meridian no longer waits behind macOS's question about reopening its windows, also on the first launch after an update. The question could keep it from opening by itself for an alarm. If macOS asks all the same, Meridian answers after three seconds and opens.
- Quitting while Sol's voice is being made no longer crashes.

---

## v1.92.2

**Interrupting Sol works far more often.** A soft voice that is clearly yours now stops Sol, your first words after stopping it are kept, and other people talking near your Mac stop it less often.

**Sol waits for you to finish.** A sound right after your last words, or a friend who starts talking as you end, no longer cuts them off or leaves your question waiting. A drawn-out "uh" still holds your turn, and a finished question is still answered at once.

**Only my voice, stricter.** A friend's words after your question, or a shout over your last one, are kept out of your message far more often.

**Sol carries on.** If a cough or a noise stops Sol, it goes on with its answer, or with the command it was working on. Voice mode no longer slips back to listening before Sol has answered.

**Sol finishes what you asked.** When a request has two parts and one was left out, Sol goes back for it. A reminder with no time makes Sol ask for one instead of making one up. "Press Confirm" with no card there no longer happens unseen.

**Turkish and Urdu.** Answering "Saturday" when Sol asks which day you mean, just after midnight, is understood.

---

## v1.93.0

**What's New.** The first time you open Meridian after a big update, it shows what is new, with a moving demo of each thing made from the app itself. It comes once per update, never for a bug fix release, and Settings, Updates opens it again. This one also covers what 1.92.0 to 1.92.2 brought.

**A village for December.** Holiday Season now stands over a modelled street, with its own sunrise and sunset at the hours your page turns light and dark. It snows there now and then through December, and all through Christmas Eve and Christmas Day. The North Star stands over it at night. It is there on Home, the desktop, the lock screen and the screen saver. Christmas Eve is the stable at Bethlehem, for those who keep it.

**Snow that falls like snow.** Many more flakes, all small and white, swept by one wind that comes and goes and each fluttering on its own way down, so none falls straight. Every flake has its own distance. The far snow passes behind the houses and trees, and the near snow lands: on the roofs, the chimneys, the bushes, the lamps and the road, where it lies a moment and melts into the rest. Nothing falls out of the picture. The system plays it, so Meridian itself draws nothing while it falls.

**Santa in 3D.** Eight reindeer gallop him over the rooftops on December 24 and 25, far off in the night: seen from the street below, veiled by the mist between, a lantern at the bow, growing smaller and lower as he flies away, and the snow falling in front of him.

**The screen saver is left alone.** An update no longer ends a screen saver that is showing, which left the screen black. It waits until you are back.

**Your words in voice mode.** Voice mode shows what you are saying now, whole, in every language. It could stay on the message before, or cut the text at the edge of its frame.

**Voice mode says what it is doing.** It shows Thinking while a command runs between two sentences, where it used to say Speaking.

**Personal notifications.** Sessions are named the way you would say them: "English 9" is announced as "English class starts in 10 minutes", and something to do reads "In 10 minutes: Wash the car". A small model on your Mac works out the day's names before the morning check-in, so nothing runs when a notification comes. It only judges the names. The sentences are Meridian's own, and your notes are never touched. It is a 347 MB download, switched on in Settings, Notifications.

**Search for everything.** Command F, or the magnifying glass in the side rail, finds sessions, tasks, assessments, reminders, the checklist, countdowns, chats and settings as you type, in any language, without AI. The arrows and Return open what you find.

**Look back at your week.** A new page in Schedule. Every bar is what you planned, and the solid part is what you checked off: by activity, by day, and in all. What you did not get to can be carried over into free time next week, one at a time or all at once. It takes your word first, then what it can tell from Pomodoro and finished tasks, and asks about the days it knows nothing of instead of guessing.

**Storage.** Settings, AI lists every downloaded voice and model with its size, and removes it. Removing one that is in use asks first.

**Only the voices you need.** Meridian downloads Sol's voice only for the languages you talk to Sol in. Opening voice mode without one shows the download, and starts it when you press the button.

**Voice check.** Settings, AI, Voice walks you through trying voice mode in your own room, one thing at a time.

**VoiceOver.** Buttons that are only a picture now say what they do.

**Siri, only where it works.** Siri can be picked once Siri and Apple Intelligence are switched on, and the AI provider shows only for Sol. Picking one no longer hides the other, and the choice stays in place as you make it.

**Lighter again.** Opening and closing the side rail takes about a twentieth of the work it did, the calendar opens and closes for almost half, and Santa and the clock hands no longer redraw the page.

**A new first setup.** Setup fills the window instead of sitting on it as a card. One side is Home as it is being made: your picture or colour, your clock face and your city, each changing as you choose it. Over it the sun rises a little with every page and stands at noon on the last, which is how far along you are. The other side is one short list a page: what a thing is, and what it is set to. Pressing a value opens the rest of it on a page of its own, and Done goes back. Seventeen pages became eight, with every setting still there. An AI key typed in setup is kept on Done, without a Save of its own. Picking Bright or Onyx on a holiday sets the holiday's look aside, so the choice shows. The tour page is gone.

**Setup survives a quit.** When macOS asks you to quit and reopen Meridian for a permission, setup comes back on the same page with that permission ticked. Sol has a page of its own there, and the last page says who to ask when something gives you trouble.

**Sol can run the whole app.** Sol can now do what only a button could: skip one alarm, copy or clear a day or a week, save and delete templates and Pomodoro presets, rename a countdown, add a clock, mark a dose, show or hide a calendar, open any page, and show or hide the buttons that stay on top of your desktop. Only what a message is about is sent along with it, so this costs hardly any extra tokens. A command that fails goes back to Sol, which puts it right or tells you why it can't be done.

**Say it any way you like.** You don't have to know what something is called. "How do I get rid of this thing on my desktop" is enough, in any of the 31 languages: Sol knows what Meridian has put on your screen, says what it is, and puts the change on a card.

**Holidays never mix with your wallpaper.** A holiday's decorations and the page they stand on are one pack, on or off together in Settings, Appearance. They are never drawn over a picture of your own, and they are gone when the day is over.

**Quitting under a sheet.** Meridian quits when asked to even with a sheet open.

**Pill ends.** Pills no longer show small upright lines at their two ends.

**Sol works your screen faster.** Computer use was rebuilt. Sol reads the screen as text first, does several steps at a time and checks each one, so it is quicker and presses the right thing more often, in Chrome and in other apps.

**Every language, the same Sol.** Plain requests, days, exceptions and yes or no are understood in all 31 languages, and Sol answers in the language you wrote in.

**See what Sol changed.** When Sol adds, moves, copies or removes sessions, the schedule shows it happening. Your own clicks and the settings stay quick, without extra motion.

**What do you do?** Setup asks once: student, teacher, office job, shift work, self-employed, parent at home or something else. It decides the order of the morning check-in, until you arrange it yourself, and helps Sol fill your first week. Change it in Settings, General.

**A short tour.** The first launch after setup tells you about each button of the side rail as the pointer reaches it, then offers Sol a request for your first week, in the words of what you do, for you to change. It comes once, and Sol can open it again when asked.

**A wake time that follows your shifts.** One switch in Settings, Time. The alarm comes earlier before an early shift and later after a night one, and is the usual time on any other day. Bedtime moves with it, and nobody at work is told to go to sleep. It is on by itself only for shift work.

**A check-in for late risers.** On a day that starts in the afternoon, the morning check-in is there for three hours after waking. It used to end at noon.

**Every day you named.** Asked for math on Monday, Wednesday and Friday, Sol could end up adding only Friday. All of them are added now.

**Gmail, reconnected.** When Google signs Meridian out, Settings, Mail says so and has a button to sign in again.

**Local models run cooler.** A model on your own Mac reads about half as much for each message, and is unloaded ten minutes after the screen sleeps.

**Reminders every few weeks.** They ring only on their own weeks.

**Quicker buttons.** Buttons no longer jump when picked, and Settings and the AI provider page open quicker.

## v1.93.1

**Opens at the present hour.** Reminders, the week and the Tasks Timeline always open at the time it is now. When the page came in with an animation, they could open at midnight instead.

**Hours in your language.** The hours beside the schedule and the Tasks Timeline are written the way your language writes them, noon and midnight included. The times in overnight suggestions, task planning and quick answers follow it too.

## v1.94.0

**A new voice mode.** Voice mode is now in Sol's own window, with Sol's logo in the middle and your words under it. Light rises in the logo as you speak, its rays draw in to dots that go round while it thinks, and each ray moves with Sol's voice as it answers. Below are three buttons: attach, microphone and send. A soft wooden sound says when it is listening.

**Talk to Sol without waiting your turn.** Sol listens the whole time you are not muted. Add to a question while it thinks and it answers the whole of it. Cut in while it talks and it stops, and goes on from the same word if it was not you after all. Change your mind before it has acted and only the last thing you said counts.

**Pictures in voice mode.** Attach a picture or a file and it goes with the next thing you say, or press Send to send it by itself. Return sends too.

**Say it, and Sol writes it down.** The message box has a microphone. Your words are written as you say them, and you can change them before you send.

**A bigger message box.** Sol's window is taller where you write, greets you in fifty ways, and puts a picture you paste or drop in at once.

**Corrections in every language.** Tell Sol a different day or time while its card is waiting, and the card changes instead of a second one appearing.

**Your week's plans.** After the first check-in of the week, Sol asks what is coming up and puts it on your calendar with you.

**The week starts where yours does.** The first day of the week follows your Google or Mac calendar, or the one you pick in setup or in Settings.

**Search goes to the thing itself.** Picking a result opens the session, task, reminder or setting you looked for, not only its page.

**Every AI provider, checked again.** Each one was gone through against its own documentation, with its current models. When a provider refuses a request, Sol says why in plain words. OpenAI models use its newest interface.

**A quicker AI provider page.** It opens without freezing, and shows each provider by its logo.

**Commands from smaller models.** A command that a local model writes out in its own way is now carried out.

**Look back in one place.** The page is about the week that was, without the button for planning the next.

**One language throughout.** Questions Meridian asks Sol by itself are answered in the language of the app. The spoken check-in leaves room for the news, says numbers in its own language, and pauses at the ends of Chinese and Japanese sentences.

**Cleaner windows.** Pages fade under the headers and footers of windows instead of meeting a line, solid buttons lost the thin outline around them, and the list in Settings has icons.

**In front when you call it.** Sol's window and the check-in cards come over other apps even when Meridian started in the background.

**Overlap question.** In a narrow calendar column, the card asking about a session that overlaps another puts its buttons under the words.

## v1.95.0

**Sol hears you better.** In voice mode and dictation, what you say is read a second time at each pause by a stronger model on your Mac, and mistakes are put right. It covers 28 languages and downloads by itself, about 500 to 650 MB, while everything goes on working without it. Nothing you say leaves your Mac.

**Dictation in seven more languages.** Norwegian, Malay, Filipino, Thai, Urdu, Hebrew and Swahili.

**Sol starts the music, then steps aside.** Ask for a song and Sol opens the app or the site, starts it, and makes sure it is really playing. Then it closes its own window. It leaves the same way once a call has started or a page is open for you to fill in, and stays when something is unfinished.

**Sol keeps trying.** When one way does not work, Sol goes on with the next before it says it cannot. It believes you when you say something is not open.

**The right person in the right app.** Tell Sol once what someone is called in an app, and it remembers. You can see and remove these names in Settings.

**Much quicker local models.** A model on your Mac now reads only what is new in a chat instead of all of it at every message. Short answers that took fourteen seconds take about three.

**Waiting cards change when you ask.** Say "make it 8" or "take it off", and the card on screen changes or goes, with smaller models too.

**The right day on the card.** A card shows the weekday you named, also when the model wrote another.

**Thinking off means off.** The thinking switch now holds for every Ollama model that can stop thinking.

**Easier on your limits.** Each request to Sol is about a third shorter.

**Connected servers.** Sol knows which servers you connected, and asks the one that fits by itself.

**Quieter in noise.** Words from the room no longer stop Sol while it works, and closing voice mode no longer cuts the sound of what is playing.

## v1.96.0

**Check off your sessions.** Click the circle in front of a session in Daily, Weekly or Calendar. Done early, Meridian asks whether it still reminds you and stays on the wallpaper.

**Sol checks them off too.** Also before a session starts, and it asks the same question once.

**Apple Calendar, both ways.** What you change in Meridian shows in Apple Calendar, and the other way round, for the calendars you turn on. Google Calendar is coming soon.

**A new inbox.** Meridian reads and answers mail itself, for all your accounts together, without the Mail app.

**Daily starts when you wake up.** A red dot moves along with the time. A session's buttons show when you point at it, and several can be copied or deleted together.

**Plans in the morning check-in.** A plan made for the check-in has a row of its own there.

**Steadier windows.** Nothing jumps when it appears, and choosing a file no longer stops Meridian.
