# PlayDex

![PlayDex icon](icon-192.png)

PlayDex is an installable browser app for tracking game sessions, planning what to play, and following playthroughs and personal milestones. Your library is stored in your browser, with optional Dropbox sync and JSON backups.

[Open PlayDex](https://abyssi-aedificator.github.io/PlayDex/) · [Release history](changelog.txt)

For debugging, append `?debug=1` to the app URL to skip the simulated startup loading delay.

## Getting started

Choose **+ Add game** in **Games**, optionally set its platform, status, genre and cover, keep its status on **Playing**, then choose its cover under **Start a Game** on **Today**. Your last played game sits at the top under **Continue**. Pause and resume the timer as needed. When you stop, the session review shows the recorded time and any relevant playthrough progress or pending milestones.

Tap the **Set stop time** row on the live session card to set a countdown to the next occurrence of a local clock time. Tap the row again to change the time or **Clear** to remove the reminder. The countdown continues during pauses. When the time arrives, PlayDex reminds you to stop the session manually.

Install PlayDex from the browser’s install action when available, or with **Install app** in the header or under **Settings → Data → About PlayDex**. The header button is hidden on phones. On Android and desktop Chrome or Edge, hold or right-click the installed icon for **Start session**, **Log past session**, and **Search**. On iOS, use Safari’s **Share → Add to Home Screen**. The installed app supports offline use after its app files are cached. When **Update available** appears, **What’s new** previews the pending release notes and **Update now** applies the update. Use **Settings → Data → About PlayDex → Check for update** to check manually.

Browser storage is specific to the browser profile and site address. Today shows a reminder with a **Save backup** button when this browser has had no backup file or Dropbox sync for 30 days. Change the interval or turn it off under **Settings → Data → Backup**. Save a backup before moving to another browser or clearing site data. **Settings → Data → Backups & exports** also shows how much storage PlayDex uses. **Protect this library** asks the browser not to clear it when the device runs low on space; the browser can decline.

**Export dates to calendar**, in the same place, saves upcoming version dates, Upcoming releases and milestone targets as an `.ics` file with a reminder at 9:00 the day before. The file does not update by itself, so export it again when dates change.

## Tabs

Gacha, Versions, Upcoming, Play order, Notes, Stats and Top appear in the tab bar once they have something to show. Use **Settings → Appearance → Hidden tabs** to open an empty Gacha, Versions, Upcoming, Play order or Notes tab and add its first entry. On phones with more than six tabs in use, the bar shows four tabs and **More**, which opens the others. Use **More → Change tabs** to choose your four; the choice stays on that device. Gacha needs a Playing game marked **Gacha**. Stats and Top appear after the first completed session.

## Library and sessions

- **Games** groups titles into **Playing**, **Backlog**, and **Archived**. Playing games can appear in Today and weekly rotation. Backlog and archived games retain their recorded history.
- The grid button beside **Sort by** in Games switches between the list and a grid of covers. Choose a cover to open its dashboard, or **•••** for the other actions. The choice is kept on the device.
- **Sort by** in Games orders each status group by name, last played, most played, shortest to finish, or recently added. Pinned games stay first. The choice is kept on the device. Games added before this option existed have no recorded date and appear last under **Recently added**.
- **Dropped** is for games you quit. Choose **More → Mark as dropped** in Games, or **Dropped** as the status in the game's details, and add a reason if you like. Dropped games behave like archived ones: they stay out of plans and backlog totals and keep their history. Play order labels them **Dropped** and treats the next game as ready. To relabel older archived games, use **Batch update game status**.
- **Rate this game** in a game’s details saves a score from 1 to 10 and an optional review of up to 1,000 characters. You are also asked after finishing a playthrough or dropping a game. Scores show in Games, where you can sort by **Highest score** or filter by **Your score**. The yearly recap lists the best games you first rated that year. Session enjoyment stays separate.
- **Subscription** in **Edit Game** records the service a game comes from and its **Last day available**. Enter the dates yourself; PlayDex does not look them up. Today lists games leaving within 14 days, **What should I play?** ranks them higher during their last 30 days, and the calendar export includes the last day. Filter Games by **Subscription** to see them all.
- **Edit Game** manages covers, platform, tags, genre, and subgenre. Platform choices include PC, PlayStation, Xbox, Nintendo, and Android. Mobile is an independent game profile flag. Both genre fields suggest saved values as you type and accept new ones. Filter by either field in Games and Play order.
- **Games → Filters → Missing information** finds Playing and Backlog games missing any of these details: platform, cover, genre, subgenre, or HLTB estimate. An HLTB status of unavailable counts as filled in. Each game row shows how many details are missing; choose the label to list them. Filters are ordered from status and game attributes through HLTB, playtime and progression to pin, cover and tags. Set **Time available** and choose **Main Story** or **Main + Extra** to see open playthroughs that fit your budget, with their remaining time.
- **Settings → Data → Backups & exports** exports game details as CSV for editing in Excel. Import the edited CSV with a preview. Keep Game ID for existing games and leave it blank for new games. Columns include name, genre, subgenre, platform, tags, cover URL, status, pin, Coop, F2P, Mobile, HLTB status and estimates, default playthrough ID, Gacha, Backloggd URL, price, currency, score, review, subscription, and last day available. Embedded covers, milestones, playthrough records and session history are retained in PlayDex. Earlier name and genre files remain importable.
- **Settings → Data → Batch update genres** assigns or clears genre and subgenre independently for selected games. Search by title, show only games with missing genre or subgenre, or limit the picker to Playing and Backlog games.
- **Sessions** supports manual entries, corrections, filtering, and CSV export. On larger screens, the session list is part of Today. **Today**, **7 days** and **All** set the dates quickly; the other filters open from **Filters**. **Clear filters** resets both date fields to today. The session-level **Synced** flag is a manual record marker.
- **Session notes** hold up to 500 characters. Write one in the session review after stopping, or when adding or editing a session. The latest note appears under the game in **Start a Game**, in **Continue** and **Resume playthrough**, and on the live session card. Notes show in the session list and search, and are included in the session CSV, backups and Dropbox sync.
- **Settings → Session tracking → Remind me to take a break after** asks after 1, 2 or 3 hours of active play. **Take a break** pauses the timer, and a pause of five minutes or more restarts the count. It is off by default. Phones may delay it while PlayDex is in the background; with browser notifications allowed, PlayDex can also notify you there.
- **Settings → Data → Check session history** flags overlapping sessions, sessions under five active minutes, unusually long sessions, active durations ending in `:00` seconds, and missing game references. Each correction or deletion is initiated by the user. Ignore reviewed sessions to hide them from the check, or use **View ignored sessions** to review and restore them. The ignored status is saved with the session and included in Dropbox sync and backups.

## Playthroughs and HLTB

Use **Backloggd** beside the game title in its dashboard or the Session saved popup to open its page in a new tab. Set a Backloggd URL override in Edit Game if the generated link points to the wrong page. Clear the field to restore the generated link. Create a playthrough from a game’s dashboard. You can set an open playthrough as the default, assign existing sessions, compare playthroughs, and finish or reopen a playthrough. **Start a Game** uses the default open playthrough or the alphabetically first open one, with compact remaining HLTB estimates beside the game title when available. Games without an open playthrough record lifetime sessions. Lifetime totals include all recorded sessions for that game.

Game-level HLTB stores **Main Story** and **Main + Extra** reference estimates. Its status can indicate partial estimates, unavailable estimates, or that HLTB is unnecessary. A game with only one estimate appears under **Partial estimates**. New playthroughs can copy the reference estimates. Each playthrough calculates HLTB progress from its own estimates, assigned sessions, and optional previously played hours. The live session card shows both available HLTB progress bars, including active time as you play. Previously played hours are excluded from session statistics and tracked-playtime milestones.

## Planning

Open **Edit** from the game profile to update its details. Change a game’s status or mark it **Coop**, **F2P**, and **Mobile** independently from its profile. Use the corresponding filters in Games or Play order to find marked games. Use **Settings → Data → Data maintenance → Batch update game status** to move selected games to Playing, Backlog, or Archived together. Search by name or filter by current status before selecting games.

Game profiles include a **Journal**, newest first: when the game was added, first and longest sessions, session notes, playthroughs, completed milestones, finished or skipped versions, your review and when you dropped it. It is built from saved records, so there is nothing to fill in. **Resume playthrough** on Today starts a session on the most recently played open run among Playing games. When that is the same game as **Continue**, the Continue card resumes the run instead.

Use the **Notes** tab to write and save a general note. It is included in backups and Dropbox sync.

**Stats → Library → Backlog analytics** shows known remaining or reference estimates, games never played, longest since last play, and changes recorded on this device. **Play order → Series forecast** lists each series of two or more connected games by its first game and estimates its finish date at the weekly budget. Every unfinished game in a listed series needs both Main Story and Main + Extra estimates. Games without an open playthrough use their full saved HLTB reference estimates, when available.

Use the **Search** button in the header, or **Ctrl+K**, to search games, playthroughs, milestones, versions, Upcoming entries, the general note, and sessions together. Sessions can also be found by date. Choose a result to open it.

While a session runs, **Full-screen timer** on Today shows a large clock with Pause and Stop, and keeps the screen on where the browser allows it.

**What should I play?** on Today and in Games suggests three Playing games and the reasons for each. **Best fit** weighs unfinished versions ending within a week, milestones due within two weeks, time left on weekly targets, playthroughs close to finishing, and how well your recent sessions fit the time you choose. **Least played** and **Random** use a simpler order. **Show others** moves to the next three. Snoozed games are left out.

If a session runs about three times longer than your usual ones (between 4 and 10 hours), PlayDex asks whether you are still playing when you open it. Choose **I stopped earlier** to enter the real stop time. Turn this off under **Settings → Session tracking → Live session**.

Add an optional **Price** and three-letter **Currency** code in **Edit Game** or the Add game form. The game’s details show its cost per hour after one hour of play, and **Stats → Library → Spending** shows totals, the money in your backlog, and your best value games. Currencies are listed separately, without conversion, and Gacha passes are not included.

### Weekly rotation

In **Today → This week’s rotation**, choose **Plan week**. Add Playing games, assign each a target of **1–168 whole hours**, and optionally choose a planned day. When open playthroughs exist, the planner keeps a valid saved selection or picks the default open playthrough, then the alphabetically first open one. Review the budget and choose **Save plan**.

For a dated milestone with a remaining-time estimate, **Needed by target** rounds the required weekly pace up to whole hours. For example, 24 hours remaining with 28 days to go requires 6h/week. **Use this target** replaces that game’s draft allocation and updates the remaining budget.

The weekly capacity is seven times the daily goal, which can use the previous calendar week or the last 30 completed days under **Settings → Playtime goal → Calculation period**. Both averages include rest days and round to the nearest whole hour. The 30-day baseline uses the 30 days through Saturday and locks on this device every Sunday at 00:00 local time. Game targets and optional weekday targets each have their own allocation against that capacity. A zero-hour weekday is a rest day. The remaining game budget is displayed in whole hours rounded down, while validation uses exact values.

Unfinished dated milestones on the game or an open playthrough give the game high priority automatically. Today shows planned-day entries on their scheduled day. Eligible recorded sessions still count toward weekly targets regardless of the planned day. A game that reaches its target leaves Today’s rotation list and returns to **Start a Game** with **Weekly target reached**. The planner keeps the reached entry visible. Where playthrough HLTB estimates are available, the rotation can project a completion date from the allocated weekly hours.

The rotation resets according to **Week starts on**. **Load last week** copies available games, targets, planned days, and playthrough choices into the draft while keeping the current weekday hours. Use **More actions → Suggest allocations** to preview equal, closest-to-completion, deadline-prioritized, or focused targets. Use **More actions** for presets, previous-week review, and a four-week report comparing saved targets with recorded playtime. **Review unfinished targets** lists remaining time for every unfinished game in the draft, including Any day entries. It can propose new days for games scheduled before today.

### Play order and Upcoming

- **Play order** maps game sequences, branches, and joins. Add library games or Upcoming entries, select a library game’s title to open its profile, then drag a game by its handle onto another game or use **Edit → Play after** to connect them. Playing appears as **Playing now**, Backlog and Upcoming appear as **Planned**, Archived appears as **Completed**, and Dropped keeps its own label.
- **Find & filter** searches titles and filters by status, timeline position, readiness, milestones, weekly rotation, platform, genre, HLTB status, tags, and release date. Games and Play order also offer separate maximum-hours sliders for Main Story and Main + Extra under HLTB. **Matches with timeline** includes predecessors and successors. **Matches only** shows direct matches. Jump between matches or save a named view on the current device. While filtering, bulk removal applies only to directly matched completed cards. Removing a map card leaves the game in the library.
- **Upcoming** tracks a title, release date, and optional cover URL. Games are grouped chronologically by release month, with a release count for each month. Search and filter the list by release timing. **Add to Games** moves the title and cover into the library and preserves its Play order connections.
- On release day, eligible Upcoming entries appear in a popup with **Add to Games** and **Delete**. In **Settings → Session tracking → Upcoming releases**, set an optional reminder window of 7 or 30 days for reminders on Today.

## Gacha daily activities and monthly passes

The Gacha tab and its reminders include only games marked Gacha with **Playing** status. Moving a game to Backlog or Archived pauses enabled daily tracking and preserves its history. Tracking resumes when the game returns to Playing. Days spent paused do not count as missed.

Choose **Enable daily tracking** on a Gacha game card to start one check-in per game day. PlayDex can copy a monthly pass’s reset schedule during setup. Each game can also have its own reset time and time zone. Mark activities complete, undo a check-in, correct history, or set a reminder. Disabling tracking preserves history. Only full tracked game days can count as missed.

Use the **Gacha** filter in Games or Play order to find games with or without the Gacha flag.

Open a game’s details and turn on **Gacha** to show it in the Gacha tab. Record the purchase date and an optional expiry date, then enter the game’s daily reset time and time zone. Use **Mark as claimed** after collecting the reward in the game. The next reset opens a new claim window and keeps earlier claims in history. Pass details and claims are included in backups and Dropbox sync.

Add an optional price and currency to each pass. The report counts closed reward windows without a recorded claim as missed. Renewing preserves the previous purchase under **Other purchases**.

In **Edit pass**, choose how early to be reminded about an unclaimed reward. Allow browser notifications to receive system alerts while PlayDex is open. A visible PlayDex tab can also show the reminder in the app.

The Gacha overview charts claimed, missed, and remaining rewards by game and groups recorded spending by currency. Use **Show passes** to find unclaimed rewards, passes in their last seven reward days, or expired passes.

**Claim history** charts the last 30 days of recorded rewards from current and past passes, grouped by each game’s reward date. Expand **View daily counts** to read the values.

Use **Renew** to schedule another purchase for the same pass type. Renewals begin after the last scheduled pass. Give an open-ended pass an expiry date before renewing it. Use **Correct claim** for past reward dates. Search and status filters also narrow the reports. Claim history supports 7, 30 and 90 days.

## Game versions

The **Versions** tab tracks version updates for live games. Choose **+ Track a game**, or turn on **Versions** in a game's details. Any game works; F2P and Gacha games are listed first. Archived games are hidden and keep their versions.

Add each version with its number, title, release date, quest name, and optional HLTB hours and notes. Versions saved earlier without a title or quest name still work and ask for them the next time you edit them. PlayDex does not download version information. A version runs until the next primary version starts.

Set **Type** to **Primary** for the main version you play through, or **Event** for optional content. Existing versions are Primary until you change them with **Edit**. Events run alongside primary versions and can have their own last day; without one, an event runs until the next primary version starts. Events never count as versions to finish and are left out of the hours left, progress bar, catch-up goal and **Set where I am**. They still appear in reminders, the calendar export and the session review.

Use **Done** beside a version when you finish it, or open the version and choose **Skip** to pass on it. Both can be undone from the message that appears, or later with **Reopen**. Unfinished past versions still count as work left. Content lists from earlier releases are no longer shown: versions finished by ticking everything off stay finished, and the hours entered for unfinished content become the version's HLTB hours. **Set where I am** marks every earlier unfinished version done. Each game shows how many versions are left to finish, the HLTB hours they add up to, and a progress bar that leaves out skipped versions. With two or more games, the top of the tab shows the combined total. Recorded sessions do not change those hours. **Stop tracking** hides the game and keeps its versions. Both are in the game's **More** menu (•••).

**Change** or **Set goal** sets when to finish the versions that are already out: before the next version, by the current version's last day, by your own date, or no goal. The pace divides the hours left by the time left, today included. Versions without HLTB hours are not counted. A warning appears when the pace does not fit your weekly capacity. **Plan … in Weekly rotation** opens the planner with the pace rounded up to whole hours; choose **Save plan** to keep it. The game must be **Playing**.

When adding a version, use the suggested release date, based on how long the previous version lasted. Check the suggested date against the game's announcement. **Finished and skipped** shows when each version was finished and whether that was on time or how many days late.

Today lists versions about to start or end, except while a timer is running. After a session on a tracked game, tick any version you finished in the session review. Set the number of days or turn either one off in **Settings → Session tracking → Game versions**.

To add many versions at once, use **Export versions as CSV** and **Import versions from CSV** in **Settings → Data → Backups & exports**. The file has one row per version, with separate **Game name**, **Version number**, **Title**, **Release date**, **Quest name** and **HLTB hours** columns. New versions need all of them except HLTB hours. Write dates as `YYYY-MM-DD`. Games must already be in your library, and importing starts tracking them. A **Game ID** column appears only when two games share a name.

You can add **Type** (Primary or Event), **Notes**, **Status** (Open, Done or Skipped) and **Status date** columns yourself. These four columns are not exported.

Rows match existing versions by game and version number. Blank cells never remove anything. A preview lists every change first, and if any row has a problem nothing is imported.

Versions are included in backups and Dropbox sync.

## Personal milestones


Create **Manual**, **Checklist**, **Counter**, or **Tracked playtime** milestones for a game or playthrough. Set optional target dates, add prerequisites, or pin a milestone for quick access during play and in rotation. Progress can be entered while prerequisites are incomplete. Completion waits for those prerequisites, and corrections can reopen objectives.

Tracked-playtime milestones use recorded active time, either total time or time since creation. Dated objectives can use custom hours or playthrough HLTB for completion estimates. Save and apply templates to reuse milestone sets with fresh progress.

**General milestones** at the bottom of Games can hold dated objectives before you assign them to a game. Use **More → Move to playthrough** on a game milestone to move it and any connected prerequisites or dependents to an open playthrough of the same game.

**Milestone targets** on Today shows unfinished dated objectives from Playing and Backlog games and general milestones with time left or overdue status and hides while a timer is running. Control this card and the optional post-session milestone prompts under **Settings → Session tracking → Personal milestones**.

## Stats and Profile

**Genre analytics** compares all-time playtime shares, the leading genre for each of the last 12 months, backlog shares, and the percentage of played or finished games with a finished playthrough. Genres use current library metadata.

**Stats** is split into **Overview** (recent playtime and your recap), **Habits** (calendar, trends and session patterns), **Library** (backlog, milestones, platforms, genres and spending) and **Compare**. It shows recorded playtime trends, session lengths, platform totals, comparisons, and monthly or yearly recaps with completed playthroughs, milestones, and badges. Calendar-week views follow **Week starts on**. **Top** ranks games for this week, the last seven days, this month, or all time. **Badges** and **Profile** show achievements, quests, records, and playstyle. **Profile → Time-of-Day Heatmap** and **Weekday Habits** count active playtime in the hour it happened, including after midnight, and name your busiest day and hours. Game Progress badges track finished playthroughs and how many different games you’ve finished a run in.

**Profile** shows a cumulative playtime graph grouped by month and 20 milestones for playtime, completed sessions, badges, and streaks.

Use **Profile → Yearly goals** to set how many games to finish, how many hours to play, or both for a year. A game counts once when one of its playthroughs is finished that year. The card shows whether you are ahead of or behind an even pace. Goals are included in backups and Dropbox sync.

In **Profile → Completion Timeline**, finished playthroughs appear as markers on a date graph and as a newest-first list. Entries use the game title. The list also shows game artwork and the finish date. Select a marker or title to open the associated playthrough. Finished playthroughs from archived games are included.

**Stats → Overview → Your gaming recap → Create image** draws the chosen month or year as a picture with playtime, sessions, finished playthroughs and most-played games. Save it, or share it where the browser supports sharing. It is made on your device and nothing is uploaded. **Yearly** recaps also show hours by month, highlights, finished games, and totals for the year before.

## Settings, backups, and Dropbox

- **Appearance** offers Classic, Material 3, and Liquid Glass, along with System, Light, and Dark themes and four groups of accent palettes.
- **Data** provides JSON backup import, recovery copy exports, CSV session exports, maintenance tools, and the latest or full changelog under **About PlayDex**. JSON import replaces the local library after confirmation.
- **Dropbox** is optional. Choose **Get a Dropbox App key** in Settings to create an App folder app in the [Dropbox App Console](https://www.dropbox.com/developers/apps), register the exact PlayDex URL as a redirect URI, then enter the app key under **Settings → Dropbox**. Use HTTPS or localhost.
- Use **Review changes** to compare local and remote data, and **Preview download** to review a replacement before applying it. Conflict review asks which version to keep for conflicting records. Unchanged uploads skip rewriting the remote backup. Dropbox settings also provide version history and local recovery. Appearance and saved Play order filter views stay on the device.
- Older DLC-enabled backups convert to game-level sessions. Recorded active time, pauses, session IDs, sync flags, and playthrough assignments are retained. The local upgrade keeps a pre-conversion recovery copy when applicable.

## Local development

The app has no build step, dependency installation, or backend server. Open `index.html` directly for basic local use. To exercise installation, offline caching, or Dropbox, run this from a checkout folder named `PlayDex`:

```sh
python -m http.server 8080 --bind 127.0.0.1 --directory ..
```

Open [http://localhost:8080/PlayDex/](http://localhost:8080/PlayDex/). The manifest and service worker use the `/PlayDex/` path.

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Application markup, CSS, JavaScript, and local data model |
| [sw.js](sw.js) | Offline caching and update handling |
| [manifest.webmanifest](manifest.webmanifest) | PWA identity and install metadata |
| [changelog.txt](changelog.txt) | Release history |
| [AGENTS.md](AGENTS.md) | Project conventions and validation instructions |

## License

[GNU General Public License, version 3](LICENSE).
