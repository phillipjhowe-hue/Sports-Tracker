# Changelog

All notable changes to the Sports Ticker. Newest first.
Version numbers: **major.minor.patch**. A major bump means a big change in
what the app is, minor means new features, and patch means fixes and small tweaks.

## 2.13.1 — 2026-12-01
### Fixed
- **Favorite teams: the team lists could look empty on Windows.** The
  drop-down lists could open hidden behind the Favorite teams window, because
  the ticker stays on top of other windows. The pickers now use standard
  Windows menus, like the ticker's right-click menu, so the list of teams
  always opens in front. Very long lists wrap into a second column.

## 2.13.0 — 2026-12-01
### Added
- **Sports Wire for every game.** The 1990s-style write-up is no longer just
  for your favorite teams:
  - **Right-click any game** on the ticker (or any F1 chip) and choose
    **📰 Sports Wire write-up**. The same menu has **Game stats**, plus
    **Ticker settings…** for the usual settings menu.
  - Every game's stats window and every F1 race window has a red
    **📰 Sports Wire** button in its header.
- **Injury report in the Sports Wire,** as a full table for both teams:
  player, position, status, injury and expected return date. Players who are
  out or on injured reserve are shown in red. If a team has no injuries, it
  says so, and if no report has been filed yet, it says that instead.
- **Game reports for finished games:** after a game ends, the Sports Wire
  headline and opening line become a recap with the final score (e.g. "Bills
  rout Chiefs, 34-17"), and the header says GAME REPORT.
- Postponed games get a "postponed" headline.

## 2.12.0 — 2026-12-01
### Added
- **1990s edition of the pregame write-up.** Click **📼 1990s edition** at the
  top of any write-up to see it styled like a mid-'90s sports website:
  - a black-and-red masthead with a league navigation bar, and a white page
    with Times New Roman text and blue underlined links;
  - a wire-story headline with a blinking **NEW!** tag (e.g. "Red-hot Bills
    welcome Chiefs"), a byline, and a dateline lede ("BUFFALO (Ticker) --");
  - a **Tale of the Tape** box comparing both teams' records, home/road
    records, last five games and standing;
  - the same sections with '90s headings: Standings Watch, Streak Watch,
    Series Notes, Keys to the Game, Injury Report, The Line, Related Links
    (The Grid and Title Chase for F1);
  - a footer with links to the game stats, the modern edition and closing the
    window, a visitor counter and a "Best viewed with Netscape Navigator" note.
- **Modern edition** (at the top or bottom of the page) switches back. The
  write-up remembers which edition you used last, including when it opens from
  a game-day pop-up.

## 2.11.0 — 2026-12-01
### Added
- **Favorite teams:** right-click → **Favorite teams…** lets you pick one team
  for each sport (NHL, NFL, MLB, NBA, Bundesliga) and an F1 team.
- **Game-day pop-ups:** on any day a favorite plays, a small pop-up appears in
  the bottom-right corner with the opponent, start time, venue and TV channel
  (or the live score, if the game has already started). For F1 it pops up on
  race day. Each pop-up appears once per day. Right-click → **My teams today**
  shows them again.
- **Pregame write-up** (button on each pop-up):
  - *Team sports:* the matchup, records, where both teams stand, recent form
    (last 5), the season series, players to watch, the injury report, the
    betting line and ESPN's win probability, plus a link to ESPN's preview
    when there is one.
  - *F1:* race time and circuit, your team's championship positions, where its
    drivers start, and the title fight.
- Favorite teams get a **gold star** on the ticker.
- The pop-ups can be turned off in the Favorite teams window.

## 2.10.0 — 2026-11-08
### Added
- **League leaders tab** in every game's stats window for the NHL, NFL, MLB,
  NBA and Bundesliga (not F1). It shows the season's top players in each stat
  category, side by side, with players from the two teams in the game
  highlighted in gold.
  - *NHL:* points, goals, assists, plus/minus, power-play goals, penalty
    minutes, and goalie wins, save percentage, goals-against average and shutouts.
  - *NFL, MLB, NBA:* ESPN's leader categories (passing/rushing/receiving
    yards, sacks...; batting average, home runs, RBIs, ERA...; points,
    rebounds, assists, steals per game...).
  - *Bundesliga:* top scorers and top assists.
- Leaders are fetched once and reused for 30 minutes across stats windows.

## 2.9.0 — 2026-11-01
### Fixed
- **Live F1 gaps now show without signing in.** During races the ticker now
  connects to F1's official live timing automatically. Its free feed includes
  every driver's gap to the car in front. Before, it only connected after
  signing in, so with no sign-in it showed ESPN's running order, which has no
  gaps.
- **Live F1 team colors:** the bar in front of each driver is now always their
  team color. When a live feed doesn't say which team a driver is with (ESPN
  doesn't), the team is taken from the latest race results. Before, these bars
  were grey.
### Changed
- Live F1 gaps refresh **every 10 seconds**, on the ticker and in the Live
  race tab.
- The F1 sign-in is now an optional backup. If a saved sign-in is ever
  rejected, the ticker carries on with the free feed instead of stopping.
- ESPN is now only the fallback, used while F1 live timing is connecting or
  unavailable.

## 2.8.0 — 2026-11-01
### Added
- **Uninstall Sports Ticker…** in the right-click menu.
  - If you installed with the installer, it closes the ticker and opens the
    uninstaller.
  - If you run it from a folder, it removes the ticker's settings, logos and
    shortcuts, and its own files in that folder, leaving anything else there
    untouched.
### Changed
- **F1 ticker:** after a race, each driver now shows the **time gap to the car
  directly in front** (e.g. +0.475) instead of the gap to the winner. The
  winner shows their race time; lapped and retired cars show +1 Lap, DNF and so on.
- **F1 race results:** a new **Interval** column next to Time / Gap.
### Fixed
- **F1 team colors:** the bar in front of each driver's code now always uses
  that driver's team color. Teams are matched whichever way a data source
  spells them (e.g. "Visa Cash App Racing Bulls", "Kick Sauber", "Red Bull
  Racing Honda RBPT", Audi, Cadillac). Before, unrecognized teams showed a grey bar.

## 2.7.0 — 2026-11-01
### Added
- **Windows installer** (`SportsTicker_Setup.exe`): a setup wizard that lets
  you choose:
  - a **desktop icon** (on by default);
  - **Start menu** shortcuts, including an uninstaller (on by default);
  - **start Sports Ticker when Windows starts** (off by default).
- The installer checks for Python and offers to install it automatically if
  it's missing.
- It installs just for you (no administrator rights needed), and the last page
  can start the ticker right away.
- Running the installer again updates Sports Ticker and keeps your settings.
- Uninstall from Settings > Apps or the Start menu; it asks whether to keep
  your settings.
- An app icon, used for the shortcuts, the installer and the ticker's windows.

## 2.6.0 — 2026-11-01
### Added
- **Live F1 race standings.** While a Grand Prix or sprint is running, the F1
  ticker switches to a live view: a red LIVE marker, the race, the lap, and
  any safety car, VSC, red or yellow flag. Then every driver in their current
  position with the **split to the car ahead** (the leader shows LEADER).
  Drivers in the pit lane show PIT; retirements show OUT.
- **Live race tab** in the F1 race window: position, driver, team, interval to
  the car ahead, gap to the leader, laps, pit stops and status, updating every
  2 seconds.
- **Two live sources:**
  - *Free, no setup:* the live running order from ESPN. When ESPN includes
    gaps, the splits between cars are worked out from them.
  - *Optional F1 sign-in* (right-click → **F1 live timing sign-in…**):
    connects to F1's official live timing for exact gaps and intervals between
    every driver. It uses your F1 account (F1 TV), and the window walks you
    through it. If the sign-in expires, the ticker says so and falls back to ESPN.
- The live view starts automatically 10 minutes before the race or sprint and
  hands back to the final results once they're published.

## 2.5.0 — 2026-11-01
### Added
- **F1** as a sixth choice in the league drop-down (results from the Jolpica
  F1 API, the community successor to Ergast).
- F1 ticker: the latest race's name and date, then every finisher in order:
  position (gold, silver and bronze for the podium), team color, driver code,
  and gap to the winner or DNF. A purple dot marks the fastest lap. A **NEXT**
  chip shows the upcoming race and its start time in your time zone.
- F1 race window (click any F1 chip): winner and fastest lap, a **Race
  highlights** button (finds the race highlights on the official Formula 1
  YouTube channel), and tabs for race results (grid, positions gained, points,
  fastest laps), sprint (on sprint weekends), qualifying (Q1/Q2/Q3), driver
  standings, constructor standings and the weekend schedule.
- Clicking the NEXT race opens its weekend schedule (practice, sprint,
  qualifying, race) in your local time, plus the current standings.
- For F1, the right-click menu's day buttons become **Previous race**,
  **Latest race** and **Next race**.

## 2.4.0 — 2026-11-01
### Changed
- Every league now starts on **today's date** from your PC's calendar, both
  when the ticker opens and when you switch leagues.
- The NFL now shows only today's games, like the other leagues, instead of the
  whole week. On a day with no NFL games, it says "No NFL games today" and
  shows when the next game is.
- Moving back to today with Previous/Next day returns the ticker to following
  the calendar.
### Added
- The ticker rolls over to the new day on its own at midnight.
- Just after midnight (until 4 AM), games from the night before that are still
  in progress stay on the bar until they finish.

## 2.3.0 — 2026-11-01
### Added
- A version number. It shows at the bottom of the right-click menu.
- **What's new…** in the right-click menu opens this changelog inside the app.
- This CHANGELOG file. Every future update gets a new version number and an entry here.
- Downloads are now named with their version, e.g. `Sports_Ticker_v2.3.0.zip`.

## 2.2.0 — 2026-11-01
### Added
- A clear message when a league has nothing scheduled: "No NBA games today",
  "No NFL games this week", or "No MLB games on Sat Nov 7" for another day,
  with a calendar icon.
- When the feed lists upcoming dates, the bar also shows when the next games
  are, e.g. "Next games: Tue Nov 3".

## 2.1.0 — 2026-10-31
### Added
- **Standings** tab in every game's stats window, for all five leagues. The two
  teams in the game are highlighted in gold and their division or conference
  is listed first. Columns are sortable.

## 2.0.0 — 2026-10-31
### Added
- **NFL, MLB, NBA and Bundesliga**, alongside the NHL (scores and stats from
  ESPN's public feed).
- League drop-down: click the league logo at the left end of the bar to switch
  sports. The ticker remembers your choice.
- Team logos next to each team on the ticker and in the stats window; league
  logos in the badge and the drop-down. If a logo can't be downloaded, a
  team-colored square shows instead.
- Stats windows for each league: line score, team stats, scoring plays or key
  events (game leaders for the NBA), and every player's box score.
- Highlight buttons for every league, falling back to the league's own YouTube
  channel when the team hasn't posted the video yet.
### Changed
- Renamed from "NHL Ticker" to "Sports Ticker" (new folder, launcher and
  settings location). Settings from the NHL-only version don't carry over.

## 1.3.0 — 2026-10-31
### Added
- The ticker reserves its strip of the screen like the Windows taskbar, so
  maximized windows stop at its edge and nothing is hidden behind it. It steps
  behind full-screen apps such as full-screen video.
- Right-click option to turn this off and let the bar float over windows.
### Changed
- Highlight buttons now find the game's video on the team's official YouTube
  channel and open it with autoplay, instead of opening a YouTube search.

## 1.2.0 — 2026-10-31
### Added
- The launcher finds Python wherever it's installed, and offers to install it
  automatically if it's missing.
### Fixed
- The "Python was not found" error when Python wasn't on the PC's PATH.

## 1.1.1 — 2026-10-31
### Changed
- The YouTube highlight buttons appear only in the stats window, not on the ticker.

## 1.1.0 — 2026-10-31
### Added
- YouTube highlight buttons for finished games.
- A clear X close button at the right end of the bar.
- Option to scroll right to left (left to right is the default).
### Changed
- The bar is 1.5× thicker.
- The bar always scrolls left to right in a seamless loop, even when every game fits on screen.

## 1.0.0 — 2026-10-31
### Added
- First version: an always-on-top NHL score bar for Windows that scrolls all
  of today's games, with a stats window for each game (line score, team stats,
  scoring summary, penalties, three stars, skater and goalie stats).
