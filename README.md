<div align="center">

<img src="assets/logo.png" alt="Golfable" width="96" height="96">

# Golfable

**Score smarter. Track every round. Play with your crew.**

A phone-first golf companion for keeping score with friends, running your own tournaments,
and actually learning something from the rounds you play.

[**Open the app →**](https://golfable.nilssonjonathan.com)&nbsp;&nbsp;·&nbsp;&nbsp;
[Report a bug](https://github.com/jnilssonn/golfable/issues/new?template=bug_report.yml)&nbsp;&nbsp;·&nbsp;&nbsp;
[Suggest a feature](https://github.com/jnilssonn/golfable/issues/new?template=feature_request.yml)

<br>

<img src="screenshots/home.png" width="230" alt="Home screen">&nbsp;&nbsp;
<img src="screenshots/scorecard-gps.png" width="230" alt="Live scorecard with GPS distance">&nbsp;&nbsp;
<img src="screenshots/round-summary.png" width="230" alt="Round summary">

</div>

<br>

## What is Golfable?

Golfable is a website you open on your phone on the first tee. One person starts a game, the
others join by scanning a QR code, and from then on every score shows up on everyone's phone
straight away. No more "what did you get on 7?" on the walk to the next tee.

Behind the scorecard is everything a group of friends needs to turn casual rounds into a proper
season: tournaments, golf trips, weekly groups, knockouts and leagues, GPS distances, practice
drills, and stats that go far deeper than the total.

It's **free**, works on any phone with a web browser, and you can add it to your home screen so
it opens like a normal app. Nothing to download from an app store.

<br>

## At a glance

| ✅ You get | ❌ You don't get (yet) |
|---|---|
| A shared live scorecard for up to 4 players per group | An app in the App Store or Google Play (it's a web app you add to your home screen) |
| 8 game formats, from stroke play to scramble and foursome | An official handicap: Golfable keeps its own estimate, the *Golfable HCP* |
| Every golf club in Sweden in the course list | Courses outside Sweden in the list (you can still play without picking a course) |
| GPS distances to the green on courses that are mapped | GPS on every course: only about a third of Swedish courses are mapped so far |
| Optional shot tracking, stats and an AI coach | Strokes gained, swing video analysis or launch monitor imports |
| Tournaments, golf trips, weekly groups, knockouts and leagues | Money games, bets or skins |
| A live follow link for friends at home and a leaderboard for the TV | Push notifications when the app is closed |
| Practice drills for putting, chipping and the range | Offline play: the scorecard needs a mobile connection |
| Badges, titles and avatar rings you earn by playing | Other languages: the app is in English only |

More detail on each of these below, and a full list of what's missing at the end.

<br>

## Start a round in under a minute

Pick how many players, a game format and a course, then tap **Let's play**. The course list holds
every golf club in Sweden, with your favourites at the top. Friends join by scanning the QR code
or typing the game code. **Guests can play without an account**, and if they sign in later the
round is still theirs.

<div align="center">
<img src="screenshots/new-game.png" width="230" alt="New game setup with friends invited">&nbsp;&nbsp;
<img src="screenshots/format-picker.png" width="230" alt="Game format picker">&nbsp;&nbsp;
<img src="screenshots/invite-qr.png" width="230" alt="Invite by QR code">
</div>

<br>

**Game formats**, each with a short explanation when you pick it:

| Type | Formats |
|---|---|
| Everyone plays their own ball | **Stroke play** (count every stroke) · **Stableford** (points per hole, using your handicap) |
| Head to head | **Match play** (one on one, win the most holes) · **Barracuda** (three players share points on every hole) |
| Teams | **Scramble** (everyone plays from the best shot) · **Best ball** (own ball, best score on the hole counts) |
| Pairs sharing one ball | **Greensome** (both drive, pick one, then take turns) · **Foursome** (take turns from the tee) |

Team handicaps are worked out for you using the usual allowances, and you can change them.

<br>

## A scorecard built for thumbs

One tap per hole, live totals for everyone, and the full 18-hole card one tab away. Whoever
keeps score, everybody's card is always up to date.

<div align="center">
<img src="screenshots/scorecard-gps.png" width="230" alt="Scorecard on hole 15">&nbsp;&nbsp;
<img src="screenshots/scorecard-gps-dark.png" width="230" alt="Scorecard in dark mode">&nbsp;&nbsp;
<img src="screenshots/live-scorecard-grid.png" width="230" alt="Full scorecard grid">
<br><sub>The middle picture is the same scorecard in dark mode.</sub>
</div>

- **Play holes in any order.** Jump to any hole, skip ahead and come back. Handy for shotgun starts or when the group in front is slow.
- **Pause and come back.** Leave the round from the scorecard without ending it. An unfinished round is offered back to you when you open the app.
- **Switch phones safely.** If your seat is opened on another phone, you're told, and you can take it back. You're also told if someone else changes your score.
- **Honest about bad signal.** If a score can't be sent, the app says so and lets you try again. Nothing is lost silently.
- **Vibes.** Add a drink or an emoji to a hole. It shows up in the round summary.
- **9 or 18 holes.** Short rounds work too. Every hole needs a score before a round can be finished.

<br>

## GPS distances on the course

On courses that are mapped, the scorecard shows how far you are to the **front, middle and back
of the green**. Open the **hole map** to see a drawing of the hole, drag to any spot to measure,
and pinch to zoom. Distances are hidden when you're nowhere near the hole, so nobody gets a
silly number from the car park.

Fill in your bag's distances and Golfable adds a **club tip**: "148 m to the middle, your 7-iron
usually comes up short, take the 6". On the hole map it suggests a club for each shot as you drag.

> **Good to know:** the maps come from OpenStreetMap, a free map made by volunteers. Golfable
> never uses satellite photos, only its own drawings. Around a third of Swedish courses are mapped
> so far. Where a hole is missing, Golfable draws a simple green, fairway and tee instead. There
> are no per-tee lengths or yardage books.

<div align="center">
<img src="screenshots/hole-map.png" width="230" alt="Hole map with distances and a club tip">&nbsp;&nbsp;
<img src="screenshots/share-position.png" width="230" alt="Asking before sharing the group position">
<br><sub>Left: the hole map with front, middle and back distances and a club tip. Right: players are asked before their group shows on the live map.</sub>
</div>
<br>

## Track your game, if you want to

Turn on **Advanced tracking** for any player and Golfable asks a few quick questions after each
hole: where the tee shot went and with which club, how the approach went, chips, bunker shots,
penalties and putts. It's optional for each player and each hole, and it never slows down
someone who just wants to keep score. It warns you if the numbers don't add up for the hole.

<div align="center">
<img src="screenshots/tracking-1.png" width="230" alt="Tracking a hole">&nbsp;&nbsp;
<img src="screenshots/stats-approach.png" width="230" alt="Where approach shots finish">&nbsp;&nbsp;
<img src="screenshots/stats-putting.png" width="230" alt="Putting stats">
</div>

<br>

## Every round ends with a story

When the last putt drops, Golfable turns the card into a summary: the full card, a score
breakdown, par 3/4/5 averages, and **The Big 5**, five checks on the mistakes that really cost
strokes (three-putts, missed up-and-downs, bogeys with a short iron in hand…).

<div align="center">
<img src="screenshots/round-summary.png" width="230" alt="Round summary">&nbsp;&nbsp;
<img src="screenshots/summary-the-big-5.png" width="230" alt="The Big 5">&nbsp;&nbsp;
<img src="screenshots/summary-vibes.png" width="230" alt="Vibes and score breakdown">
</div>

- **Share a recap image** of the round to your group chat.
- **Email the scorecard** to yourself with one tap.
- **Register it in Min Golf quickly.** A helper lays out exactly what to type into Min Golf's manual round form, and keeps a list of rounds you haven't registered yet. (Golfable can't send rounds to Min Golf for you, see below.)
- **New badges** you unlocked in the round show up on one card.

<br>

## Your profile, your numbers

Every round feeds your profile: your Golfable HCP, average and best scores, a score-over-time
chart, your mix of birdies, pars and bogeys, and sand saves. Pick a year to see that season on
its own. With tracking on, **Advanced insights** shows how each club does off the tee and into
the green, and your average putts.

<div align="center">
<img src="screenshots/profile.png" width="230" alt="Player profile">&nbsp;&nbsp;
<img src="screenshots/profile-stats.png" width="230" alt="Stats with year picker and score over time">&nbsp;&nbsp;
<img src="screenshots/ai-coach.png" width="230" alt="AI Coach">
</div>

<div align="center">
<img src="screenshots/trophies.png" width="230" alt="Badges, titles and rings">&nbsp;&nbsp;
<img src="screenshots/profile-dark.png" width="230" alt="Profile in dark mode">&nbsp;&nbsp;
<img src="screenshots/friends.png" width="230" alt="Friends">
<br><sub>The middle picture is the profile in dark mode.</sub>
</div>

- **AI Coach.** After a few tracked rounds the coach reads your stats and gives you **one thing to work on**, shows where your strokes go, and points you to a drill. It checks in again every 3 tracked rounds and tells you whether you've improved since last time.
- **Badges, titles and rings.** Earn badges for things you do on the course, a title to show under your name, and a ring around your profile picture. Titles are earned only, nobody gets one for free.
- **Golfable HCP.** A handicap that updates as you play. New players can enter their current handicap to start from (plus handicaps work too). Rounds shorter than 9 holes don't count. You can also type in your official handicap to show beside it.
- **My Bag.** The clubs you actually carry, with carry and total distances, so tracking and the club tip only offer those.
- **Friends.** Add friends, see their profiles, see when they're out on the course, and invite them straight into a game. You can hide your own live rounds from friends.
- **Your history.** Every round is saved. Remove the ones you don't want to keep.
- **Light or dark.** The whole app has a dark mode.

<br>

## The home screen

Open the app and swipe down through four screens: **Play** (start or join a game), **On the
course** (friends playing right now), **Your game** (your latest form) and **Coming up** (your
next tournament rounds and matches). New players get a short, skippable setup the first time.

<div align="center">
<img src="screenshots/home-2-dark.png" width="230" alt="Friends on the course, in dark mode">&nbsp;&nbsp;
<img src="screenshots/home-3.png" width="230" alt="Your game">&nbsp;&nbsp;
<img src="screenshots/home-4.png" width="230" alt="Coming up">
<br><sub>"On the course" is shown in dark mode.</sub>
</div>
<br>

## Practice with a purpose

The **Practice** tab has drills with pictures and animations instead of long instructions, and
it remembers every session so you can see yourself getting better.

- **Putting:** Ladder putting, and the Clock drill at 3 or 6 feet, with a sloped green, an aiming guide, and your phone as a slope meter
- **Chipping:** Up-and-down 9
- **Range:** Target ladder and the Fairway game

The AI Coach points you to the drill that fits your weak spot.

<div align="center">
<img src="screenshots/practice.png" width="230" alt="Practice drills">&nbsp;&nbsp;
<img src="screenshots/clock-drill.png" width="230" alt="The Clock drill">
</div>
<br>

## Follow along and put it on the TV

- **Follow link.** Anyone with the link can watch a round or a tournament live, no account needed. They can't touch the scores.
- **Where's everyone?** Players can choose to show their group's position on the course map. It's off unless you switch it on, and positions are deleted when the round is saved.
- **Show on TV.** Open golfable on the TV's own web browser, go to `/tv`, type the tournament number, and the leaderboard fills the screen. It keeps the screen awake and looks sharp on 4K TVs. (There's no Chromecast or AirPlay casting.)

<div align="center">
<img src="screenshots/follow.png" width="230" alt="Follow page leaderboard">&nbsp;&nbsp;
<img src="screenshots/follow-map.png" width="230" alt="Follow page map with group positions">
</div>

<div align="center">
<img src="screenshots/tv-course.png" width="720" alt="Tournament board on a TV, with groups on the course map">
<br><sub>The TV board turns between the leaderboard, the groups on the course and the side games.</sub>
</div>

<br>

## Run a tournament

This is where Golfable stops being a scorecard and becomes a tournament desk in your pocket.
Pick a starting point and change anything you like:

| Rounds on a course | Matches, outdoors or in a simulator |
|---|---|
| **Day competition**: one day, one course | **Knockout**: head to head, win and go on |
| **Golf trip**: a few days, total over all rounds | **League**: everyone meets everyone, with a table |
| **Weekly group**: rounds all season, with a standings table | **Groups + knockout**: a group stage, then a bracket |
| **Barracuda**, **Pairs day** and **Team scramble** days | |

<div align="center">
<img src="screenshots/new-event.png" width="230" alt="Pick what you are planning">&nbsp;&nbsp;
<img src="screenshots/event-leaderboard.png" width="230" alt="Golf trip leaderboard">&nbsp;&nbsp;
<img src="screenshots/trip-groups.png" width="230" alt="Groups and codes">
</div>

<br>

Players **apply to join**, get added from your friends list, or get typed in by name and
handicap if they don't use the app. Put them into groups, tap **Start all**, and each group gets
its own live scorecard. The leaderboard updates hole by hole, shows how far each group has
played, and a chart shows who's climbing and who's fading.

<div align="center">
<img src="screenshots/season.png" width="230" alt="Weekly group standings">&nbsp;&nbsp;
<img src="screenshots/bracket.png" width="230" alt="Knockout bracket">&nbsp;&nbsp;
<img src="screenshots/league.png" width="230" alt="League table">
</div>

<br>

**Weekly groups (seasons).** Collect every round your group plays all season in one table.
Score it on points per round, Stableford points or total strokes, count only your best 5, 8 or
10 rounds, and start next season with the same players while the champions list stays.

**Knockouts and leagues.** A bracket that's easy to read on a phone, group tables, and a
"Coming up" reminder for your next match. Players report their own result and the opponent or
organiser can correct it. On a course you can play the match in the app; in a simulator you just
type the final result (like "2 up" or 18–19 points).

<div align="center">
<img src="screenshots/bracket-dark.png" width="230" alt="Bracket in dark mode">&nbsp;&nbsp;
<img src="screenshots/event-sidegames.png" width="230" alt="Side games">&nbsp;&nbsp;
<img src="screenshots/event-activity.png" width="230" alt="Event activity feed">
<br><sub>The bracket in dark mode, side games, and the event feed.</sub>
</div>
<br>

**Organiser tools** live on one page:

<table align="center">
<tr>
<td width="230" valign="top"><img src="screenshots/event-tools.png" width="230" alt="Organiser tools"></td>
<td valign="top">

- **Schedule**: plan each day's date, club and course
- **Players and applications**: approve who's in, set a max handicap, reuse the list across rounds
- **Groups**: drag and drop, fill them automatically, a QR code for each group
- **Side games**: longest drive, closest to the pin, or your own; players enter their result from the scorecard
- **Announcements**: "tee times for round 3 are up" reaches everyone in the event's feed
- **Score corrections**: fix a mis-tapped score after the round without touching anything else
- **Export**: the whole event as CSV or PDF

</td>
</tr>
</table>

<br>

## What Golfable doesn't do (yet)

Being straight about the gaps, so nobody is surprised on the first tee:

- **No official handicap.** The Golfable HCP is the app's own estimate. It doesn't use course or slope ratings and isn't a WHS handicap. Golfable isn't connected to the Swedish Golf Federation, so rounds don't reach Min Golf by themselves. The Min Golf helper makes typing them in quick, and Golfable never asks for your Golf-ID or password.
- **No app store app.** It's a web app. Add it to your home screen from the browser and it opens like an app.
- **No push notifications.** Friend requests, game invites and news show up while the app is open, not on a locked phone.
- **Needs a connection.** Scores are shared live, so the scorecard needs mobile data. Short drops are fine, but there's no offline mode.
- **Courses are Swedish only.** Outside Sweden you can still keep score without picking a course.
- **GPS on mapped courses only,** about a third of Swedish courses so far, and no choice of tees or per-tee lengths.
- **Sign in with Google only.** Or play as a guest with no account. Apple and email sign-in aren't there yet.
- **Simulator rounds aren't tracked hole by hole.** For simulator matches you type in the end result.
- **Up to 4 players per group,** and Barracuda is for exactly 3.
- **No money games, bets or skins.**
- **No smartwatch app, launch monitor import (TrackMan, FlightScope), swing video analysis or strokes gained.**
- **English only.**

Want one of these? [Suggest it](https://github.com/jnilssonn/golfable/issues/new?template=feature_request.yml).
Most of what's in Golfable started as someone asking.

<br>

## Project activity

Golfable is built in the open, but the source code is private. This section is updated
automatically from the development repository on every release.

<!-- activity:start -->
**570 commits** since 2026-02-02 · **273** in the last 30 days · last updated 2026-12-12

**Contributors**

- jnilssonn — 477 commits
- Claude (AI pair programmer) — 221 commits
- Morgan Johansson — 4 commits
- Sebastian Fröberg — 3 commits
- Mojjozz — 2 commits

**Recent changes**

| Date | Change |
|---|---|
| 2026-12-12 | Show no title until you earn one, instead of a free random title |
| 2026-12-11 | Keep chip and bunker shots apart and show the new badges, sand saves and diamond ring |
| 2026-12-11 | Make the max handicap row in Manage shorter |
| 2026-12-11 | Let organizers set a max handicap for a tournament |
| 2026-12-11 | Show badges, a title and an avatar ring on your profile, with one card for what a round unlocked |
| 2026-12-10 | Let the AI coach card on your profile fold away to just your focus |
| 2026-12-10 | Say unknown when the API version can't be read |
| 2026-12-10 | Show the app and API versions at the bottom of the account menu |
| 2026-12-10 | Spell out Semi-final and Quarter-final on the bracket's round chips when they fit |
| 2026-12-10 | Put the group matches under Groups and the bracket under a Knockout tab, show last names in the groups, and post joined on a player's first visit |
<!-- activity:end -->

<br>

## Feedback

Golfable is used by real groups every week, and most of what's in it started as someone saying
"you know what would be nice…". If that's you:

- 🐛 **Something broke?** [Open a bug report](https://github.com/jnilssonn/golfable/issues/new?template=bug_report.yml)
- 💡 **Have an idea?** [Suggest a feature](https://github.com/jnilssonn/golfable/issues/new?template=feature_request.yml)
- 👀 **Just curious?** Browse the [open issues](https://github.com/jnilssonn/golfable/issues) to see what's being worked on

<br>

## Under the hood

A React + TypeScript web app talking to a .NET API over REST and SignalR (that's what keeps
every phone's scorecard in sync). Sign-in is handled by Firebase, course maps come from
[OpenStreetMap](https://www.openstreetmap.org/copyright) (© OpenStreetMap contributors), and the
AI Coach runs on Anthropic's Claude. Hosted at [golfable.nilssonjonathan.com](https://golfable.nilssonjonathan.com).

<br>

<div align="center">
<sub>Built in Luleå, Sweden by <a href="https://github.com/jnilssonn">Jonathan Nilsson</a>. Source code is private; this repository is the project's public home.</sub>
</div>
