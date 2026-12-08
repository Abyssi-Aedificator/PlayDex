# PlayDex

![PlayDex icon](icon-192.png)

PlayDex is an installable game-session tracker that runs in your browser. Track active playtime, plan your week, and follow personal milestones and playthroughs. Your library stays in local browser storage, with optional Dropbox sync and JSON backups.

## Getting started

Open `index.html` directly for basic local use, or serve the app over localhost for service-worker, installation, and Dropbox features. From the PlayDex folder, run:

```sh
python -m http.server 8080 --bind 127.0.0.1 --directory ..
```

Visit **http://localhost:8080/PlayDex/**. Keeping the `/PlayDex/` path matches the app's PWA identity and GitHub Pages deployment. There is no build step, package installation, or backend server.

Browser storage belongs to the browser profile and origin you use. Export a backup before switching browsers, moving the app, or clearing site data.

## Games and sessions

- Add games with optional artwork, tags, and a platform. Pin, search, filter, archive, or restore them from Games. Set Playing, Backlog, or Archived in Edit Game and use the Status filter to narrow the library. Backlog games are hidden from Today’s game lists and weekly rotation until moved to Playing. Their past sessions remain in history. Platform statistics use the game's assigned platform.
- Start sessions from Today. Start a Game automatically uses the default open playthrough, or the alphabetically first open run when no default is available. Games with no open runs still record lifetime sessions. Existing session corrections retain unassigned history.
- Start a session with an optional time target, pause and resume it, then stop to review active time, paused time, daily totals, HLTB progress, and pending milestones.
- Add or correct sessions manually. Unchanged timing preserves the recorded duration; changed timing accounts for saved pauses. Overlap warnings help identify conflicting sessions.
- Use Sessions to filter history, edit or delete entries, and export matching rows. A session's **Synced** flag is a manual status, separate from Dropbox synchronization.
- Settings includes **Check session history** for overlaps, sessions under five active minutes, unusually long sessions, and missing game references. Review, edit, reassign, or delete flagged sessions; nothing is changed automatically.

The Games tab includes a **Playthroughs** filter for games with runs, without runs, with open runs, or with finished runs. It combines with other filters and supports removable filter chips and Clear filters. Games without runs also show a **No playthrough** badge. Platform badges appear only as **No platform** when a platform is missing.

In Games, select **Missing information** in the **Filters** panel to immediately show entries missing a platform, cover, genre, HLTB estimate, or playthrough. HLTB marked unavailable or not needed counts as filled in.

Use **Edit Game** to add or clear an optional genre, such as Tactical RPG. The **Genre** filter in Games and Play order uses saved genres and offers **No genre**.

Use **Settings → Data → Batch update genres** to assign one genre to several games. Search by title, limit the list to games with no genre or to **Active games only** (Playing and Backlog), or select all shown games before applying.

### HLTB and playthroughs

Use **Partial estimates** in the game’s HLTB editor when the available estimates are incomplete. Games with just one estimate also appear under **Partial estimates** in Games filters.

Store **Main Story** and **Main + Extra** reference hours in a game's HLTB section. This card has no progress calculation. Games can also be marked as not requiring HLTB or having no available estimate. HLTB progress belongs only to playthroughs: each run combines its assigned recorded time with its own previously played hours. Statistics and tracked-playtime milestones exclude previously played hours. New playthroughs can copy the game's reference estimates; existing runs remain independent.

Create named playthroughs from the game's dashboard. Each run has independent HLTB and milestone progress, while lifetime totals continue to include all sessions. Assign older sessions to a run, compare runs, or finish and reopen them using the always-visible playthrough action buttons. Unassigned sessions remain part of lifetime history.

Use **Run actions → Set as default** to preselect an open run for new sessions. **Clear default** removes the preference; finishing or removing the run clears it automatically. Editing an existing session preserves its assignment.

## Play order

The **Play order** tab after Upcoming shows a map of the games you plan to play. Use **Add games** to select from your library, including archived games, and Upcoming. Search by name or filter by Playing, Backlog, Archived, or Upcoming. Selections stay checked across filters. Choose an optional earlier game from the alphabetical Play after list to connect the selections. Edit a node's **Play after** connections to build a sequence, parallel branches, or a join between branches. Drag a game by its handle onto another to add that game as a predecessor. Use **Edit** to change or remove connections. Starting games and siblings appear alphabetically. Later steps follow the positions of their linked games, with joins placed near the middle of their predecessors. Alphabetical title sorting throughout PlayDex ignores a leading “The”. Use **−** and **+** to zoom the map from 50% to 150%. Select the percentage to reset to 100%. On desktop, the map uses the available page width. The map adds vertical space between games when their follow-up branches need more room. Neighboring cards with the same predecessors are centered as a group. Arrows point toward later games; circular connections are rejected.

Play order follows the Games library. Playing games show **Playing now**, Backlog games show **Planned**, and Archived games show **Completed**. Upcoming and unavailable games show **Planned**. Running and paused sessions are highlighted automatically and can be added directly to the map.

Open **Find & filter** beside the zoom controls to search titles or filter by status, timeline position, milestones, weekly rotation, platform, tags, or upcoming release date. **Ready to play** finds backlog games whose earlier games are all completed, including backlog games with no earlier game. Choose several values within a filter to match any of them. Selections in different filters must all match.

**Matches with timeline** shows each match with its predecessors and successors. Direct matches have a **Match** badge. Use **Previous match** and **Next match** to move between them at the current zoom, or choose **Matches only** for a shorter map. Step numbers always refer to the full map. While filtering, bulk removal applies only to completed games marked **Match**.

Save a named view to reuse its filters and display choice on this device. Returning to Play order opens the full map. Open **Find & filter** to apply, rename, or delete a saved view.

Upcoming nodes show their release date and cover when available. Add to Games keeps the node and its connections. Use **Remove completed** to clear completed cards and their connections from the map. Removing cards keeps the games in your library. Archived and deleted library games remain visible in saved maps, with unavailable entries labelled. Play order is separate from weekly rotation budgets and is preserved in JSON backups, Dropbox sync, and recovery history.

## Upcoming games

On release day, PlayDex shows a popup for games still in Upcoming. Use **Add to Games** or **Delete** to handle each entry, or **Done** to dismiss the popup. Each entry is announced once per app launch while it is still in Upcoming. The popup waits until the active session or dialog closes.

Settings → Session tracking → Upcoming releases offers **Off** (default), **Within 7 days**, or **Within 30 days** for Today reminders. Choose **Minimum priority**: Low and above (all, default), Medium and above, or High only. Reminders include release day and hide during active sessions. The preference syncs and is included in backups.


The **Upcoming** tab, after Games, stores a game name, priority and required release date. Paste an optional cover image URL in Add/Edit and save to show it beside the game. Clear the field to remove the cover. Add to Games carries the cover into your library. Set **High**, **Medium**, or **Low** priority in Add/Edit; existing entries default to Medium. Priority labels appear beside names in red (High), amber (Medium) and blue (Low), with light/dark colours. Filter by priority alongside search and release timing; Clear filters resets all three. Entries remain ordered by release date, then name. A **Release summary** column shows this month, next month, high-priority and ready-to-add counts across all saved entries. The summary shows counts only; Add to Games remains available in the main list. Existing library names are excluded from the ready-to-add count. The summary stacks beneath the list on smaller screens. Add, edit or delete entries and see days until release, Releases today, or days since release. Entries sort by release date and use local calendar days. Search names and filter by Upcoming, Released, Within 7 days or Within 30 days; today is included in both Upcoming and Released. Clear filters resets the view. Release dates remain required. **Add to Games** transfers the name into the tracked library and removes the Upcoming entry after saving. Existing game names, including archived games, are protected from duplicates. This list is separate from the tracked library and is included in JSON backups and Dropbox sync.

## Weekly rotation

Rotation games are excluded from **Start a Game** until their weekly target is reached, then return to that section with a right-side **Weekly target reached** badge. Progress follows the rotation's selected playthrough; games with unfinished or unset targets remain excluded.


Open **Plan week** from **This week's rotation** on Today:

1. Use the alphabetical **Add games** picker to select games individually or select all available games. A **Milestone** badge identifies games with milestones on the game or any playthrough.
2. Give each selected game a target of **1 to 168 whole hours** within the weekly budget. New and re-added entries start at 0 and cannot be saved until a positive target is set.
3. Optionally choose a planned day or select a playthrough. High priority is automatic when the game or any open playthrough has an unfinished milestone with a target date (including overdue or blocked objectives).
4. Review the budget and choose **Save plan**. Cancel, Escape, and backdrop dismissal ask before discarding changed drafts.

Weekly rotation requires a specific run when open playthroughs exist. Valid saved selections remain; otherwise it chooses the default open run or the alphabetically first open run. The picker has no Any playthrough option. Changes from older combined selections stay in the planner draft until Save plan. Games without open runs remain usable without a run assignment. Other-run milestone projections retain their existing combined calculations. Presets and Load last week use the same selection rules.

The weekly capacity comes from the daily goal times seven, or the automatic average from the previous calendar week times seven. **Game targets** and optional **Weekday targets** are independent allocations against that capacity; they are never added together. Zero-hour weekdays are rest days. Remaining game time is displayed as complete hours, rounded down; less than one hour shows 0h and 0% remaining. Budget validation still uses exact values.

Today lists high-priority games first, alphabetically within each priority level. A game assigned to a specific day appears only on that day, although all sessions in the week count toward its target. Games disappear from Today's rotation once their targets are reached; the editor keeps them visible with **Target reached**. Rotation games are excluded from **Start a Game**.

Plans reset to empty at the start of the calendar week selected in **Week starts on**. **Load last week** copies available games, targets, days, and run choices into the draft while retaining current weekday hours. **More actions** includes presets, previous-week comparisons, and unfinished-target reviews. Archived or unavailable games are skipped when reusing a plan.

Rotation HLTB estimates use playthroughs only. Any playthrough sums remaining estimates across open runs; games without runs have no HLTB completion projection. Where run estimates are available, entries show remaining time and completion projections at the allocated weekly hours. HLTB milestones in the selected playthrough show the target date, before/on/after-target status and HLTB source without repeating the completion projection. Other-run and combined milestone projections retain their detailed calculations. Projections assume an even weekly pace and never complete objectives automatically.

## Personal milestones

Milestones support four progress types:

| Type | How progress is recorded |
|------|--------------------------|
| Manual | Mark the objective done |
| Checklist | Complete named steps |
| Counter | Update a whole-number count toward a target |
| Tracked playtime | Accumulate recorded hours, either total time or time since creation |

Use prerequisites, optional target dates, and manual ordering. Pin a game milestone to show it during play and in rotation. Progress can be updated while prerequisites are incomplete, but completion waits for them. Corrections can reopen objectives and their dependents. Milestones use a single ordered list without groups.

Choose **Estimate completion using** to base a dated objective on Main Story HLTB, Main + Extra HLTB, or custom hours remaining. HLTB-based game milestones must be moved to a playthrough to calculate completion; custom-hours and tracked-time estimates remain available at game level. Explicit HLTB choices do not fall back to another track when unavailable. Older objectives retain their existing fallback behavior until edited; tracked-playtime milestones use their own remaining target.

Save milestone sets as templates, preview and apply independent copies, or delete unused templates. Applied templates start with fresh progress and remapped prerequisite links.

To move an existing game objective into a run, open its **More → Move to playthrough** action and choose an open playthrough of the same game. The confirmation lists any prerequisites and dependent milestones that must move together. Entered progress, IDs, creation dates, and target dates are retained; sessions do not move. Tracked-playtime goals recalculate using the destination run and may reopen. An existing playthrough pin takes precedence over a moved pin.

**General milestones**, at the bottom of Games, hold unassigned objectives with optional target dates. **Assign** moves one to an active game without losing its identity or dates. Unassigned objectives do not count toward completion badges.

Today's **Milestone targets** lists unfinished dated objectives in target-date order with time left or overdue status. Matching names share one row with a **Multiple** label after the name, followed by the expand arrow; hover it for the linked game/run names, or expand the row to open each target. The summary uses the earliest date when targets differ. It is hidden during a running session and excludes archived games and finished playthroughs. Settings → Session tracking → Personal milestones controls its visibility and the optional completion prompts in **Session saved**. Profile's **Completion timeline** plots individual finish dates above the list of finished playthroughs. Select a marker or game title to open its playthrough, including for archived games.

## Stats, Top, and Profile

Stats includes recent daily playtime, a twelve-month playtime chart, session-length ranges, a twelve-week trend, monthly gaming consistency, platform totals, milestone progress, playthrough comparisons, game comparisons, and month/year recaps. Charts use recorded active duration and exclude running sessions. Calendar activity is grouped by each session's local start date; calendar-week views follow **Week starts on**.

Top supports **This week**, **7 days**, **Month**, and **All time**, with rankings, trends, most consistent games, and distribution insights. Profile brings together personal records, favorite-game information, completion history, badges, quests, and earned levels.

Check session history also flags recorded active durations ending in **:00 seconds**. Running sessions are excluded, and flags never change or delete sessions automatically.

## Dropbox, backups, and recovery

The header **Sync** button stays visible. When disconnected, it opens Dropbox settings to connect; when connected, it keeps the existing quick-sync behavior.

JSON export/import and CSV session export are available in Settings. Importing replaces the local library after confirmation. Keep regular exports even when using sync.

To connect Dropbox, create an app with **App folder** access in the [Dropbox App Console](https://www.dropbox.com/developers/apps), register the app's exact URL as a redirect URI, then enter the app key in Settings → Dropbox. Use HTTPS or localhost. Requests go directly from the browser to Dropbox.

**Review changes** compares local and remote game, session, and shared-setting records. **Preview download** and version-history previews show replacements before applying them. Competing edits require explicit choices. Opening Settings alone does not fetch remote data, and unchanged uploads do not rewrite the backup or its history.

The five previous remote versions are retained. Restores first save a local recovery copy and, when connected, create a new remote revision. Automatic transfers pause during an active review or restore. Theme, interface, and accent stay on the device; a session's manual Synced flag does not control these transfers.

### Older DLC-enabled backups

DLC support has been removed. Older libraries and backups convert to ordinary game sessions while preserving recorded active durations, pauses, session IDs and counts, sync flags, and playthrough assignments. DLC details and DLC-only rotation entries are discarded. Game statistics and tracked milestones subsequently count all recorded time for the game; HLTB progress remains scoped to playthroughs.

An existing local library receives a pre-conversion recovery copy before its first upgrade. Find **Export pre-conversion copy** under Settings → Dropbox → Local recovery. Failed conversions preserve the original records and block editing until the problem is resolved.

## Appearance, navigation, and installation

Theme Colour includes Classic, Duotone, Three colours and Animated gradients, with 15 choices in each group (60 total). New palettes add three-colour progress accents and ambient tones; animated choices gently shift gradients while text colours stay stable. Motion pauses when the page is hidden and stops with system reduced motion. Material and Liquid Glass retain their interface-specific filled controls.

Settings groups Appearance, Session tracking, Dropbox and Data behind compact category navigation. Tracking and Data use two columns on wide screens and stack on mobile. Every preference, backup/recovery action and release-note control remains available in the redesigned cards.

Choose Classic, Material 3, or Liquid Glass, with light/dark themes and accent colours. Liquid Glass includes device-local transparency and contrast options. Motion follows the system's reduced-motion preference.

The bottom tabs switch pages. On desktop, the left section rail jumps between features within the current page; smaller screens use **Sections**. Hover or focus a section icon for its label.

Settings → Data → About PlayDex opens either the latest release notes or the full changelog in a scrollable themed dialog. Release history is cached with the app for offline access.

Serve over HTTPS or localhost to install the PWA and use offline caching. Use the header's **Install app** or the browser's install action. On iOS, use Safari → Share → Add to Home Screen. When a new worker is ready, **Update available** lets you apply it. The update popup also offers **What's new**, which reads the pending release's notes without installing it; **Update now** remains a separate action.

## Repository layout

| File | Purpose |
|------|---------|
| `index.html` | Application markup, styles, logic, and local data model |
| `sw.js` | Scoped offline cache and update handling |
| `manifest.webmanifest` | PWA identity at `/PlayDex/` |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `assets/material/` | Bundled Material font assets |
| `changelog.txt` | Release history |
| `plan_dontwant.txt` | Rejected ideas |
| `AGENTS.md` | Contributor instructions and implementation constraints |

There is no project build, lint, or test command. See [AGENTS.md](AGENTS.md) for validation and contribution conventions, and [changelog.txt](changelog.txt) for release changes.

## License

This project is for personal/portfolio use. No warranty is provided.
