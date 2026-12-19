# Forged

A mobile-friendly workout tracker. Log lifts and cardio, set daily goals, and see how close each muscle is to its goal on two body heat maps (lifting and cardio), by day, week, month, year or all time.

## Features

- **Quick tour:** the first time Forged opens, short cards explain goals, levels and title themes, boss fights and signing in, each pointing at where to find it (the You tab, or the level ring on Today). The sign-in card offers **Sign in** or **Not now**, and is left out for people already signed in. **Sign in** goes straight to the sign-in screen; the title theme is picked after it closes, and skipped if the account already has one. Skip it any time, and replay it from **You → Quick tour** or the Level screen (**Take the quick tour again**).
- **Choose a title theme:** right after the tour, a new visitor picks their title theme. Tapping a theme lists all 11 of its titles, from level 1 to 100 with their descriptions, at the bottom of the picker. It can't be closed until a theme is chosen. Anyone who already picked a theme isn't asked. Change it any time on the Level screen.

- **Log workouts:** the date, then exercises with reps and weight for each set (lb or kg). About 50 common exercises come with their muscles already mapped.
- **Exercise picker:** tap the exercise box to open a list, with no keyboard needed. The exercises you've logged most recently come first, then everything grouped by muscle: Chest, Back, Shoulders, Arms, Legs and Core. A search box at the top narrows the list as you type. If your exercise isn't there, type its name and tap **Add "…" as a new exercise**, then tap the muscles it works. Forged remembers it and lists it under its muscle group from then on. **+ Add exercise** opens the picker straight away.
- **Heat map:** switch between Day, Week, Month, Year and All, and step back through earlier periods (see **Ranges** below). Tap a muscle to see which exercises worked it.
- **Sets per muscle:** a set counts 1 for the main muscles and 0.5 for helper muscles. The weekly view marks a 10–20 sets per week target.
- **Workout summary:** tapping a saved workout, in History, the calendar, the XP list or an exercise's progress page, opens a read-only summary. **Edit** opens the form, where you can change or delete it.
  - **Lifting:** sets, volume, XP and records at the top. Then each exercise with its muscles and sets, a **New record** or **First time** tag, and a comparison with the last time you did it, such as "+5 lb on your top set · last time Nov 17: 185 lb × 5 (2 sets)". Bodyweight exercises compare reps. Tap an exercise's name to open its progress page.
  - **Cardio:** time, distance (or stories), pace or speed, and XP, compared with your last session of the same activity, such as "+2m time · +0.5 mi · 51 sec/mi faster". Then the muscles it works.
  - **Both** end with how the workout's XP was earned.
- **Calendar:** the History tab opens with a month calendar, Monday to Sunday, in whole weeks: the first and last rows are filled in with the days of the months either side, faded, so a week that crosses into another month shows in full. Each day is shaded by the XP you earned, brighter for more, with a dot for lifting, a ring for cardio and a diamond for a finished daily challenge. On Day or Week, a green line runs under the day or week you're looking at. Below the grid are the month's totals, named for the month and leaving out anything at zero, for example "December so far: 3 workout days · 2 lifting workouts · 1 daily challenge · +515 XP". Tap a day to see its workouts and XP line items, tap a workout to open it, or log lifts or cardio for that day. Use the arrows (or swipe on a phone) to change month, and **Today** to jump back to today.
- **The calendar and the range move together:**
  - Changing the range shows it on the calendar and picks a day in it: today if it's in the range, or else the latest day in it with anything logged.
  - Tapping a day outside the range moves the range to it. On Week, tapping last Thursday moves to last week; on Day, tapping a day shows that day.
  - On Month, the calendar's arrows change the month for both. On the other ranges they just look through the months.
- **One details panel:** a day's details show once, right under what you tapped: under the calendar for a day, or under the XP chart for a bar. The other one marks the same day (or the week, for a week's bar on Year) without repeating it. When a panel above the chart closes, the page holds still so the chart stays under your finger.
- **Logging a workout: the + button offers four choices.**
  - **Gym mode** (highlighted, "Lift now: plan your exercises and cardio, then log one set at a time") opens gym mode for today, starting at Plan. If you've already lifted today, it says "Lift now, carrying on with today's workout" with the sets so far, and that workout's sets show as done.
  - **Add or edit a past workout** opens the workout form on yesterday (or on the day you're looking at in the Day view), with that day's lifts and cardio: for example "Opens your workout from yesterday (Chest, Run)". If that day has a lifting workout, it opens so you can change it or add to it; change the date for another day. Tap **Start a separate workout** at the top of the form to log a new session instead.
  - **Cardio** opens the cardio form, the quickest way to log a run, ride or swim on its own.
  - **Daily challenge** opens today's challenge (see [Daily challenge](#daily-challenge)), with how many of the four you've done.
- **Lifts and cardio in one form:** the workout form ("Today's workout", "Yesterday's workout", "New workout" or "Edit workout") lists the day's cardio under the exercises, and **+ Add cardio** sits next to **+ Add exercise**. Each activity has the same fields as the cardio form (activity, minutes, distance or stories, name). Change one, remove it (with Undo; a saved one is deleted when you save) or add more, then save once. Each activity is still saved as its own cardio session, so goals, XP, bosses and the leaderboard count it exactly as before. You can save cardio alone from this form too. A new activity left empty is skipped; one with a distance but no minutes asks for the minutes. On a day with cardio but no lifts yet, the form says "Your cardio from yesterday is below. Add lifts or more cardio, then save."
- **Changing the date in the list form:** if the new day already has a lifting workout, it opens, and anything you'd already entered is added to it. Editing a workout from History is different: changing its date moves it. Either way, the cardio shown switches to the new day's (new activities you'd entered come along), so the old day's cardio stays where it is.
- A new user starts with a clean slate: no example workouts, and the maps stay empty until you log your first one.
- **Gym mode:** log as you train, in three steps shown at the top: **1 Plan › 2 Lift › 3 Save**. Start it with **+ → Gym mode**, **Start this session** on the suggestion card, or the gym mode box at the top of today's lifting form.
  - **1 Plan:** list the exercises you'll do and how many sets of each. **+ Add exercise** opens the exercise picker. Each exercise you've done before gets as many sets as last time (2–5) and the next step up, for example "Suggested: 3 × 10 at 125 lb". A new one gets 3 sets. Use **− / +** to change the sets, tap a name to swap the exercise, or **×** to remove it (with Undo). With an empty plan, **Today's suggestion** offers the whole session: tap **Use it**. **Start workout ›** is ready once there's an exercise or cardio. From the suggestion card, the plan is already filled in.
  - **Cardio in gym mode:** **+ Add cardio** (on Plan, and under each exercise in Lift) adds an activity after your exercises, starting from your last session's minutes (20 if it's new). In the plan, pick the activity from its menu, set the minutes with **− / +** (5-minute steps), or remove it. Cardio already saved today shows as done.
  - **2 Lift:** one exercise at a time, with its suggestion and last time's sets. Move between exercises with ‹ and ›, or by swiping left and right. The set you're on is shown large, with big − / + buttons for reps and weight and a **Done** button. After Done, the next set starts from what you just did: the same weight, and the same reps unless different reps were planned. Tap a done set to change it, or **Skip this set** (with Undo). When an exercise is finished, **Next: …** moves on, and after the last one **Review and save ›** appears. If cardio is planned, the last set says "Every set is done. Next: Run." and **Next: Run** takes you there: choose the activity, set the minutes and distance (or stories), and tap **Done**. There's no rest timer after cardio. Tap a done activity to change it.
  - **Rest timer:** ticking a set starts a 90-second rest. **−15s** and **+15s** adjust it, and the next rest starts from your new length. When it ends, the timer flashes "Rest's up", a soft chime plays (three rising bell notes, then once more, quieter, about 2½ seconds) and the phone vibrates (iPhones can't vibrate from a web page, so they only beep). The beep is booked the moment you tick the set, while your tap has sound switched on, so it still plays on time if the browser would block sound later. It also plays if you've switched to **Edit as a list**, with a "Rest's up" message there. **−15s** / **+15s** rebook it; **Skip**, closing gym mode or turning the sound off cancels it. **Timer sound** turns the beep off. **After locking the phone:** iPhone Safari can leave a page's sound silent once the screen has been locked or you've switched apps. So when you come back, the rest timer says "Sound paused while your phone was locked. Tap anywhere to turn it back on", and your next tap (anywhere, or Done) starts the sound fresh and rebooks the chime for the rest that's running. What a web page can't get past: on iPhone the ring/silent switch mutes it, and while the screen is locked or another app is in front the browser is paused, so keep gym mode on screen (it keeps the screen on where the browser supports it).
  - **Progress strip:** for example "Set 7 of 14 · Lat Pulldown 2 of 5", with a bar across the top. On a phone it stays in view as you scroll.
  - **3 Save:** a review of what you ticked: sets done, exercises and XP from the sets, then each exercise with its sets. Planned sets you didn't do are listed as not saved, and so is cardio you didn't tick. **Save workout** saves only the ticked sets and cardio and opens the workout summary (the cardio's, if that's all you did).
  - **Moving around:** tap a step at the top, or **‹ Plan** and **Finish ›** at the bottom, to go back and forth; nothing is lost. Going back to Plan mid-workout shows each exercise's progress, and **Continue ›** returns you to where you were. Sets already saved in today's workout count as done.
  - **Edit as a list** (on the Plan step) switches to the list form. If you haven't ticked any sets yet, it becomes a plain form where every set you fill in is saved. If you have, the form marks done sets (✓), dims the rest and explains that only ticked sets are saved; **Save every set** switches to the plain form, and **Back to gym mode** returns you.
  - Gym mode is saved as a draft like the form, so a reload brings it back on the same step, with the sets you've ticked and the rest timer still running.
- **Nothing gets lost:**
  - **Drafts:** while the lifting or cardio form is open, your changes are saved on this device as you go. If the page reloads (iPhone Safari often does this when you switch apps), the form comes back with a note: "Restored the changes you hadn't saved, from 6:42 PM", and a **Discard** button. Drafts older than two days are dropped. Saving, deleting or closing the form clears the draft.
  - **Closed by accident:** closing a form with changes shows "Closed without saving your workout" with **Undo**, which reopens it as it was. Closing a form you didn't change says nothing.
  - **Undo instead of "Are you sure?":** deleting a workout happens straight away, with **Undo** for 6 seconds, which saves it back exactly as it was. Removing an exercise, set or cardio activity from a form, and ending a boss fight early, offer Undo too.
  - **Swipe to remove:** on a phone, swipe a set row in the lifting form, or an entry in History, to the left to remove it (with Undo). A short swipe springs back, and scrolling up and down isn't affected.

## On your phone

The app is split into five sections: Today, Maps, Stats, History and You. On phones, the bar at the bottom holds Today, Maps, **+**, Stats and History, with **+** in the middle. On wider screens all five are in the left sidebar.

**The top bar:**
- **Flame** (left): the Forged mark, a forge flame in the heat-map greens. Tap it to go back to Today.
- **Crown:** your boss fights. It glows and shows a badge with the number waiting when a boss is ready.
- **Trophy:** the leaderboard (on the web; not in the Claude artifact version).
- **Level:** your level (and title on wider screens). Tap it for the Level screen: XP, **How to earn XP** (a one-line summary, then a card each for **Workouts**, **Weekly goals**, **Daily challenge** (marked On or Off), **Boss fights** and **Losing XP**, one rule a line with the XP on the right and any detail underneath; set XP by weight shows as chips, from bodyweight +10 to 400+ lb +15, with worked examples such as "15 sets at 135 lb ≈ +220 XP" and how much XP levels 2, 5 and 10 need), titles and title theme.
- **Profile** (phones only; You is in the sidebar on wider screens): opens the You tab. It shows your initial once you're signed in. The sync status is a quiet line under your email on the You tab's Account row (red only when Forged can't reach your account), and in full on the Account screen.

- **Today:** the leaderboard card, the at-a-glance strip with your level, the daily challenge, the suggestion for today, the boss, the get-started checklist and your progress summary (folded until you open it).
- **Ranges:** Today is always about this week, so it has no range bar. Maps, Stats and History each have the Day / Week / Month / Year / All bar and ‹ › arrows at the top, and each remembers its own setting; for example, History can stay on Month while Maps stays on Week. Looking at an earlier range shows a **Back to this week** chip (or day, month or year) under the dates; tap it to return to now. In History, the calendar moves with the range (see Calendar above). Tapping a muscle under "Most behind" on Today opens the map for this week. Saving a workout while on Maps, Stats or History moves that tab to the workout's date; Today stays on this week.
- **Maps:** the lifting heat map.
- **Stats:** cardio gauges, lifting goal bars and the cardio breakdown.
- **History:** your workout list, including daily challenge days with any reps logged: "Daily challenge · done · 14 sets", the XP it earned (its sets, plus the bonus and streak once all four are done) and what you did ("Push-ups 60 · Squats 60 · Plank 3:00 · V-sits 100"; today's says "so far"). Tap today's to open the challenge, or an earlier one to see that day on the calendar. A day with more than one entry (say lifts and a run, or a workout and the challenge) shows them in one card under a single date. Each workout still opens, and swipes to delete, on its own.
- **You:** your profile and every setting in one place (see below).

The **+** button in the middle logs a workout: **Gym mode**, **Add or edit a past workout** (the list form, with lifts and cardio), **Cardio** or **Daily challenge**. On phones, forms open full screen and fit the space above the keyboard. The Save button stays pinned at the bottom, and the field you're typing in scrolls into view. Number fields have **− / +** buttons, so you rarely need the keyboard. Each tap changes reps by 1, weight by 5 lb (2.5 kg), cardio minutes by 5 and distance by 0.5. Weight snaps to whole steps: from 37.5 lb, + goes to 40 and − to 35. Tapping + on an empty set starts from the set above, or from what you did last time for that exercise. New sets copy the set above. Reps, weight, distance and stories can't be negative; Save points out which exercise or field to fix. A set with no reps (or 0) isn't saved and doesn't count as a set. Number boxes are wide enough to show five characters (102.5 lb, a 26.25-mile run) on any phone: the cardio form's **mi / km** switch sits under the distance box, and gym mode stacks its two boxes when the phone is too narrow to fit them side by side.

Wider screens put all five in a left sidebar, with a **Log workout** button at the top. Each tab lays its panels out in two columns, and the Maps tab uses the full width.

**Look and readability:**
- **Icons:** one simple line-icon set, matching the tab bar, built into the page (no downloads):
  - **History and the XP list:** each workout has an icon tile: a dumbbell for lifts, and the activity for cardio (run, walk, hike, cycle, swim, row, elliptical, stairs, HIIT, jump rope). Bonuses get a star, bosses a crown, penalties a minus. A named cardio session shows its activity next to the name, for example "Commute · Cycle". Screen readers hear the icon's name.
  - **The + menu:** a stopwatch for Gym mode, a calendar for a past workout, and a pulse line for Cardio.
  - **You:** every row and setting has its icon.
  - **Cardio activity buttons and gym mode's cardio step.**
- **Readable text:** nothing on screen is smaller than 11 px. Labels are 12 px, and notes are 13 px. The cardio and lifting rings show just the number inside; the goal ("of 2h 30m") sits under the label at a readable size.
- **Colours, each with one job:**
  - **Green** is progress: the heat maps, goal bars, week dots and done ticks.
  - **Gold** is XP and rewards: XP amounts, the level chip, ring and badge, the XP bar, bonus stars, bonus bars in the XP chart, the level-up screen and the leaderboard.
  - **Purple** is bosses, and **red** is a goal at risk.
- **Heat steps you can tell apart:** the five greens get brighter in even steps (each about 1.5× the one below), starting clearly above the grey for "None yet". A muscle with a set or two no longer looks untrained.
- **A little depth:** the greys and borders lean slightly toward the green, with the same brightness, so contrast is unchanged. The at-a-glance card and gym mode's current set sit on a slightly raised tone. The level ring, the + button and today on the calendar have a soft glow.
- **Calmer labels:** card titles and big names keep their condensed capitals; the small labels (Suggestion for today, Most behind, Next, Sessions, table headings, form labels) are bold sentence case.
- **Disabled buttons** are clearly off: no fill, a dashed outline and grey text. An empty gym mode plan says "Nothing planned yet. Add an exercise or cardio to start."
- **Explanations fold away:** the paragraphs explaining how a chart works sit behind a small **ⓘ How this works** line: on the cardio rings, the lifting gauges, the lifting goals, personal records, the cardio breakdown, the XP chart and the weekly bonuses. Tap it to open it in place; it stays open until you leave the app. The map's **How to read this map** works the same way. The cardio goals with their change links stay in view.

## Today at a glance

A strip just below the leaderboard card shows where your week stands:

- **Level ring:** your level, with the ring filling as you earn XP toward the next one. Tap it for the Level screen.
- **Title and XP:** your title and "70 / 300 XP to level 4 · Gold Cloak at 10". Tap for the Level screen. (Today no longer has a separate level card: your level shows in the header chip and this ring.)
- **This week:** seven dots, Monday to Sunday, filled for days you trained. Today is outlined and the days ahead are dashed. Below them: "2 of 4 days this week" (or the days trained, with no days goal) and your streak.
- **What's at stake:** for example "Train 2 more days by Sunday (3 days left, including today) for +50 XP and your streak. Falling short costs 80 XP", or "Days goal met: +50 XP", followed by last week's result: everything the week earned (workouts, challenge sets, bonuses) less any penalties, and what the penalties were for, for example "Last week you earned +1,149 XP, including −45 XP for 3 missed daily challenges." When the red streak warning below is showing, this line keeps only the cost.
- **Urgent lines,** shown only when they apply:
  - **Boss fight:** a running fight with what's left and the time left, for example "Road Wraith · 3.2 of 6.2 mi · 21h 40m left". Tap to open it.
  - **Streak:** when your streak breaks unless you train every day left this week and you haven't trained today, for example "Train today and every day through Sunday to keep your 2-week streak". Tap to log a workout.

**Left open past midnight:** when you come back to the app (or within a minute if it's on screen), it moves on to the new day: the week dots, the daily challenge, the calendar's month and each tab that was on the current week, month or year. A tab you'd moved back to an earlier week stays where you left it.

**Below the strip:** the daily challenge, then the suggestion for today, so the first screen shows what to do next. Your progress comes last.

**Fold cards to one line:** the boss card, Your progress and the suggestion each have a small ⌃ button that folds them to a single line, such as "Your progress · 4 of 15 muscle goals · 60% of cardio · Nov 16–22". Tap the line to open the card again. Your progress starts folded, since Stats has the same numbers in full; open it once and it stays open. Forged remembers which cards you folded or opened (across devices when you're signed in), and the order stays the same.

## The You tab

Everything about you, and every setting, in one place.

- **Profile:** your level, title and XP (tap for the Level screen), then rows for **Level and titles**, **Title theme** (opens the Level screen at the themes), **Bosses** (says which boss is ready or how a fight is going, with a badge; the You tab itself shows the badge and glows while a boss waits), **Leaderboard** (on the web), **Goals** (a one-line summary, such as "4 days · 113 sets · 2h 30m of cardio a week") and **Share progress**.
- **Settings:**
  - **Weight unit** (lb or kg) and **Distance unit** (mi or km), applied everywhere. The lifting and cardio forms still have their own unit switches.
  - **Rest timer:** − / + changes gym mode's rest length in 15-second steps (15 seconds to 10 minutes). **Timer sound** turns the chime on or off; **Test** plays it now, so you can check the volume (and, on iPhone, that the ring/silent switch is on ring).
  - **Level-up voice:** each time a save takes you to a new level, says "You have leveled up, you are now level 7", a little slower than normal speech. When the level brings a new title it adds it: "You have leveled up, you are now level 10, and your new title is Gold Cloak". **Test** says your current level now; On / Off turns it on or off. On iPhone any speech pauses music playing in another app, so the app only touches the phone's speech when you actually level up: a save that will level you up readies the voice during your tap (so it still speaks when the save takes a moment to sync), and a challenge tap that levels you up speaks straight away. Other saves and challenge taps leave your music alone. The rest timer and plank chimes are set to mix with other audio rather than interrupt it.
  - **Body weight:** your latest weigh-in; tap to record a new one.
  - **Account** or **Sign in** (on the web), with your email and sync status.
  - **Backup and restore** and **Quick tour**.

## Goals

Open **Goals** from the You tab, or **Change goals** under Your progress on Today.

**Three quick questions:** the first time you set goals (from the Get started checklist or Goals), Forged asks how many days a week you train (2–6), your focus (balanced, upper body, lower body or cardio first) and how experienced you are (new, some experience, experienced). It then fills in every goal and shows a summary: days, total sets and cardio a week, and each muscle's sets. **Use these goals** saves them; **Fine-tune** opens the full form with them filled in, not yet saved. Each muscle keeps its usual share (big muscles most): experience sets the base (8, 12 or 16 sets a week for a big muscle at 4 days), fewer days scale it down and more days up, and the focus moves sets between upper and lower body (cardio first lightens lifting and sets 4 hours of cardio). Distance and stairs goals stay as they were. The full form offers the questions again at the top, and they offer **Use the full form** on the first question.

**Change one goal where you see it:** tap the pencil next to a muscle's bar on Stats, **Change goal** on a muscle selected on the map, the cardio, distance or stairs goal in the Stats cardio panel, or "2 of 4 days this week" in Today's at-a-glance strip. A small screen explains the goal, shows how you're doing this week, and has − / + and **Save**. **All goals** opens the full form.

All goal changes are saved with the date, so earlier weeks are still judged by the goals that applied then.

**The full form** sets every weekly target: workout days, sets per week for each muscle, and cardio minutes, distance and stairs. The defaults are 4 days, 10 sets a week for big muscles, 5–8 for smaller ones, 150 minutes of cardio and 10 miles.

- **Summary at the top**, updating as you change numbers: "4 days · 113 sets · 2h 30m cardio a week", then about how many sets a workout that takes. Since one set of an exercise counts toward about two muscles on average (the main ones fully, helpers by half), 113 goal sets over 4 days is about 15 sets a workout. If it's more than 25, it suggests more days or fewer sets.
- **− / + on every goal**, or type a number.
- **This week so far** next to each goal, such as "7 done" or "3 so far" for days. It turns green once the goal is met, and updates as you change the goal.
- **How goals work** opens a short explanation. **Start over** (or "Not sure where to start?" before you've saved goals) offers the 3 quick questions. **Reset to defaults** is a link at the end; it fills the defaults in without saving.
- The bottom bar is just **Cancel** and **Save goals**.

Other ranges scale by their number of days. A day's target is a seventh of the weekly goal, and a 31-day month is 31/7 of it. A year uses 365 or 366 days, and all time counts from your first workout to today.

Each muscle is coloured by how close it is to its target: four shades for each quarter of the way, and the darkest once the goal is met. Set a goal to 0 to leave that muscle off the map.

**Cardio breakdown:** for the selected range, each activity shows sessions, time, distance, and average pace (min/mi or min/km) for runs, walks and hikes, or speed for rides. Highlight cards show your longest session and best pace or fastest speed for each activity. Each session in the workout list also shows its pace or speed. Pace and speed use only sessions logged with a distance.

## XP, levels and titles

Every workout earns XP:

- **Lifting:** 25 XP per workout plus 10–15 XP per set, counting up to 40 sets. Heavier sets earn a little more on a gentle curve: bodyweight is 10, 45 lb is 12, 135 lb is 13, 225 lb is 14, and 400 lb or more is 15. A 15-set workout at 135 lb earns 220 XP and one at 315 lb earns 235, so lighter lifters aren't left far behind.
- **Cardio:** 25 XP per session plus 2 XP per minute, counting up to 180 minutes.

Each level needs 100 XP more than the one before. Level 1 to 2 takes 100 XP, 9 to 10 takes 900 XP, and level 10 is 4,500 XP in total.

Every 10 levels unlocks a new title. Pick a **title theme** on the Level screen (or **You → Title theme**): Game of Thrones (default), Warriors, Greek mythology, Norse mythology, Egyptian mythology, Red Rising (Reaper at level 100), Disney, Solo Leveling (Shadow Monarch at level 100), Star Wars, Dragon Ball, Marvel heroes (Phoenix at level 100), Marvel villains (Thanos at level 100), DC heroes (Superman at level 100), DC villains (Darkseid at level 100), Hunter x Hunter (Meruem at level 100), Attack on Titan (Levi Ackerman at level 100), Naruto (Naruto Uzumaki at level 100), military ranks for each branch (Army, Navy, Air Force, Marine Corps, Space Force and Coast Guard), Famous warriors (legendary fighters, with Miyamoto Musashi at level 100), Martial artists (proven fighters, with Khabib Nurmagomedov at level 100), Immortal Great Souls (the ranks from Phil Tucker's series, with Scorio at level 100) or Martial arts belts. The picker groups them under headings: Fantasy and sci-fi, Mythology, Anime, Comics, Military, and Warriors and martial arts. Each theme has 11 titles from a humble start at level 1 to the top at level 100, each with a short description. Picking a theme there scrolls straight to its titles. Switching themes only changes the names; your level and XP stay the same. The theme is saved on your device.

### Weekly bonuses and penalties

Weeks run Monday to Sunday. Each week is judged by the goals in effect that week, so changing a goal doesn't rewrite past weeks.

| Event | XP |
|---|---|
| Each muscle's weekly sets goal met | +20 |
| Every muscle goal met | +100 |
| Weekly cardio time goal met | +75 |
| Weekly distance goal met | +75 |
| Workout-days goal met (set in Goals, default 4 days) | +50 |
| Streak: days goal met several weeks in a row | +20 per extra week, up to +200 |
| Each workout day missed in a finished week | −40, and the streak resets |

Your first week is never penalised. Total XP never goes below 0, but penalties can take you down a level.

The at-a-glance strip on Today shows this week's workout days, what you'll earn by hitting your goal, what you'll lose if you fall short (days left always count today), and last week's result with any penalties named.

The **History** tab has an XP chart for the selected range:

- one bar per day for a week or month, per week for a year, and per month beyond that
- workout XP in green, weekly bonuses stacked on top, and missed-day penalties below the zero line
- your total for the range and your best day or week

Tap a bar to list where its XP came from, right under the chart (the details under the calendar close, so they're never shown twice). The bar for the day picked on the calendar is highlighted, with its total in the line under the chart. The list shows:

- each workout, broken down into the 25 XP for logging it and each exercise's sets, or the cardio minutes. Notes appear when the 40-set or 180-minute caps apply.
- each weekly bonus, boss reward and missed-day penalty
- a total that matches the bar

Tap a workout in the list to open it. This week's bonuses appear on today's bar until the week ends.

Saving a workout shows the XP earned. Reaching a new level or title brings up a celebration, and a voice says "You have leveled up, you are now level 7", plus "and your new title is …" when you earn one (using the phone's built-in speech; turn it off under You → **Level-up voice**). Tap your level (the chip at the top, or your title in the at-a-glance strip) to see the title ladder and recent XP.

XP is worked out from your logged workouts, so editing or deleting a workout updates it.

## Body weight

Record your body weight from **You → Body weight**, the **Update weight** button on the Stats weight chart, or the Get started checklist: type it in or use the − / + buttons (1 lb or 0.5 kg per tap), then **Save**. It's saved with today's date, and the screen lists your last five weigh-ins.

- Changing it on a later day adds a new dated entry, so you build a history. Changing it again the same day updates that day's entry.
- Saving without changing the number doesn't add an entry.
- It isn't used for XP or goals.
- The **Stats** tab shows your current weight, the change over the last 30 days and since your first entry, and a line chart of every weigh-in. Tap a point to see its date and weight.
- "Record your body weight" is a step in the Get started checklist.

## Personal records

Forged keeps the heaviest set you've logged for each exercise. kg and lb are compared correctly.

- **While logging:** your best shows under the exercise name, for example "Your best: 185 lb × 5 · Oct 20".
- **When you beat it:** the save message says so, for example "New record: Bench Press 190 lb". The first time you log an exercise sets its record without announcing one.
- **On the Stats tab:** all your records are listed, newest first, including bodyweight exercises such as pull-ups (most reps in a set).

## Exercise progress

Tap an exercise in your records, or **See progress** under an exercise while logging, to open its progress page:

- **Summary:** your best set, estimated one-rep max, last time, and how your top set has changed since about a month ago.
- **Chart:** every session, switchable between top weight, estimated one-rep max (weight × (1 + reps ÷ 30), from sets of 1–12 reps) and volume. Bodyweight exercises chart most reps and total reps instead. Tap a point to see that session, and the best is highlighted.
- **Every session, newest first:** each with its sets and volume. Tap one to open that workout. Opened from the logging form, the page sits on top of it, so nothing you've entered is lost.

## Sharing your progress

Tap **Share progress** on the You tab, or on the Level screen, to make two share images for this week. Swipe between them on a phone; wider screens show them side by side.

1. **Overview:** your level, title, XP bar and next title; this week's workouts, workout days, streak and total XP; the lifting heat map with your muscle goals (closest to done first) and any records you beat this week; and the title ladder.
2. **Gauges:** the cardio rings for time, distance and stairs; the four lifting gauges (sets, muscle goals, volume against last week, and push / pull); and your boss: the fight in progress, the boss waiting, or the next one to unlock. Each gauge shows whether you're on pace, and the white dot marks today's even-pace point.

**Share** sends both images through your phone's share menu. Where a browser can't share images, they're saved to your downloads instead. **Save images** saves both.

Everything is generated on your device; nothing is uploaded.

## Boss fights

Every 5 levels a **boss** appears. When you're ready, tap **Start fight**: you then have 24 hours, and every workout you log during the fight counts toward the challenge. The boss falls the moment you reach it. If time runs out, the boss stays and you can start again. You can also end a fight early.

Four types take turns, and each comes back harder:

| Type | Levels | Challenge within 24 hours |
|---|---|---|
| Runner | 5, 25, 45 ... | 10K, 15K, half marathon, 30K, marathon, 50K |
| Stairs | 10, 30, 50 ... | 150, 200, 275, 350, 425, 500 stories |
| Iron | 15, 35, 55 ... | 40, 45, 50, 55, 60, 70 lifting sets |
| Volume | 20, 40, 60 ... | 25k, 30k, 35k, 45k, 55k, 65k lb lifted |

Each reward equals the XP of the next two levels, plus 5% more for every boss before it. Rewards keep pace with the steeper level costs and keep growing: about 1,100 XP at level 5, 2,200 at 10, 14,650 at 50 and 39,200 at 100.

A boss beaten later on the same day it appeared counts too.

A new boss is announced with a popup. The **crown** at the top shows a badge and glows while one is waiting, and the You tab's **Bosses** row says which (also **Bosses** in the desktop sidebar). The Today tab shows the boss with a **Start fight** button, and during a fight, the time left and your progress.

## Daily challenge

A short bodyweight challenge you can do at home or in the office, any time of day and in as many goes as you like:

- **The four:** 60 push-ups, 60 squats, a 3-minute plank and 100 V-sits. (Until December 2026 it was 100 push-ups and 100 squats; a challenge still on those numbers moved to 60 and 60 from that day, and earlier days kept the targets they had.)
- **Starting it:** the first time, a card on Today offers **Start today** (or **Not for me**). It's also under **+ → Daily challenge** and **You → Daily challenge** (On / Off).
- **Logging:** **+ → Daily challenge**, or tap the card on Today. Each exercise has its count and a bar, with **+10**, **+20** and **+25** buttons (and **−10** to fix a mistake). The plank has a timer: **Start plank**, hold, **Stop** adds the time (the screen stays on while it runs, so the phone doesn't lock mid-plank), and the soft chime plays when the day's plank target is reached; **−30s** / **+30s** adjust it by hand. Closing the sheet with the timer running logs the time.
- **Today:** the card shows four rings (for example "45 / 60") and what's at stake: "+90 XP from sets so far. Finish today for +60 XP (a 2-day streak). Missing today costs 100 XP." With the rest day on and unused this week, the last part says "Missing today would use this week's rest day: no penalty, and your streak is kept." It turns gold when you're done ("Done for today: +200 XP (+140 from sets, +60 bonus with your 2-day streak)").
- **Each tap says what it earned,** for example "+10 XP · Push-ups done for today, 2 to go." Reaching a new level mid-challenge brings up the level-up celebration (and voice), as in the gym.
- **It counts as a workout day.** A day with all four done counts toward your weekly workout-days goal, the weekly streak and missed-day penalties, just like a day with a logged workout: it lights up that day's dot on Today ("3 of 4 days this week"), and shows on the History calendar with a diamond. A challenge and a workout on the same day count as one day. A partly done challenge still earns its set XP but isn't a workout day.
- **XP:**
  - **Every set earns XP, the same as a bodyweight set in the gym: +10 XP.** About 20 reps, or a minute of plank, is a set, rounded to half sets (so +10 reps is +5 XP), up to 40 sets a day like a gym workout. A full day at the default targets is 14 sets (3 push-ups, 3 squats, 3 plank, 5 V-sits), +140 XP. Sets earn XP whether or not you finish all four.
  - **+50 XP** more for a day with all four done.
  - **+10 XP for each day in a row** before it, up to +50 (day 2 earns +60, day 6 and on +100).
  - **−100 XP** for a missed day, which also ends your streak. Never the day you turn it on. (Until December 19, 2026 it was −15; days missed before then keep −15.)
  - **Rest day (optional):** **You → Challenge rest day** (On / Off, shown while the challenge is on, off at first). With it on, the first day you miss in each Monday–Sunday week costs nothing and your streak carries on; the rest day doesn't add to the streak, and a second miss that week costs the usual −100. It counts from the day you switch it on, so it never refunds earlier misses, and switching it off counts from that day too.
  - In History, the day's sets count as workout XP (green in the XP chart) and show in the XP list as "Daily challenge · 14 sets", broken down by exercise ("Push-ups · 60 reps = 3 sets +30"). The bonus, streak and penalty show like other bonuses, with a medal icon. The Level screen's **How to earn XP** lists all of it.
- **Muscles:** the reps count toward your muscle goals and heat map: about 20 reps, or a minute of plank, is one set (rounded to half sets). 60 push-ups is 3 sets for chest, and half that for triceps, shoulders and abs. These are the same sets that earn the set XP.
- **Targets:** **Change targets** in the challenge sheet raises or lowers each one (reps in 10s, plank in 30-second steps). New targets count from today; earlier days keep theirs.
- **Turning it off** (You → Daily challenge) stops it from today, with no more penalties (different from the rest day, which keeps the challenge going); turning it back on the next day carries on where you left off.
- **Saved with your goals,** so it syncs to your account and is in backups.

## Leaderboard

A global leaderboard for signed-in users, with four tabs:

- **This week** and **This month:** all XP earned in the current week (Monday to Sunday) or month, the same total as the History page: workouts, weekly bonuses, daily challenge XP and boss rewards, minus any missed-day penalties. A countdown shows when the board resets.
- **Total XP:** all-time XP, including weekly bonuses and boss rewards.
- **Bosses:** bosses defeated.

**Each row shows:**
- the rank, with gold, silver and bronze for the top three
- the display name, title and title theme
- the level
- the score
- the workouts in that period, the weekly streak and bosses defeated

Your own row is highlighted, even if you're outside the top 100, and the top of the board shows your rank, for example "#2 of 42 players this week".

**Joining is opt-in.** Pick a display name (2–24 characters, unique). Others only see your name, title, level, scores, streak and how many workouts you've logged, never your email or the workouts themselves. You can change the name or leave any time. Your entry updates itself as you train.

**Finding it:** a card on the Today tab shows your weekly rank. There's also the **trophy** at the top, a **Leaderboard** row on the You tab and **Leaderboard** in the desktop sidebar. The Claude artifact version doesn't have a leaderboard, because it doesn't use Supabase.

The app reports your XP, matching what you see in Forged, and the database checks every number against what your logged workouts, weekly bonuses, daily challenge days (up to 100 XP of bonus each, plus 10 XP a set up to 40 sets) and boss fights in that period could earn. **After this update, run [`supabase/leaderboard.sql`](supabase/leaderboard.sql) again** (SQL Editor, paste, Run) so the check counts challenge XP, and counts weeks (for weekly bonuses and the streak) from your first challenge day as well as your first workout; it's safe to run again. Anything above that is capped, and the level is recalculated, so the numbers can't be inflated by editing the app. It can't tell a real workout from a made-up one, though: like any leaderboard built on what people log, someone who logs fake workouts can climb it. The setup is in [`supabase/leaderboard.sql`](supabase/leaderboard.sql), run once in the SQL Editor after `schema.sql`.

## Suggestion for today

The Today tab shows an idea for what to train, worked out from your week so far. It's only a suggestion, so train whatever feels right.

- **At a glance:** the card shows the focus and one line, for example "Legs · 5 exercises · about 18 sets · +283 XP", with **Start this session** and **See the plan** under it and the other ideas (including **Cardio** when you're behind on it or do cardio) on one line at the bottom. **See the plan** opens everything below (the reasons, the exercises, XP within reach and the cardio note) in place, and **Hide the plan** folds it again. The XP is for the whole session at the suggested weights (the workout and its sets), plus any muscle goals it would meet. When there's no session to start, the details show straight away.

- **The focus:** Push, Pull, Legs or Core. It's the group with the most sets still to go toward this week's goals, counting only muscles that have had at least two days' rest. A lift counts as training a muscle whether it's a main or a helper muscle.
- **Late in the week** (Saturday and Sunday), it favours the goals closest to being met instead: the group with the most muscles 5 sets or less from their goal. Those are the ones a session can still finish, and each finished goal is worth XP. The card says so when this applies.
- **Why:** each of those muscles with its sets to go and when it was last trained, for example "Lats: 8 sets to go · last trained 6 days ago".
- **A session you could do:** for those muscles, the exercises you did most recently, or a common pick for one you haven't trained. A muscle that needs more than 5 sets gets a second exercise. Tap a name to see its progress.
- **How many sets:** the sets still to go are spread across the exercises, 2–5 sets each. Helper muscles count half, so a Lat Pulldown also counts toward biceps. The session is kept to about 18 sets; anything over that is left for another day, and the card says roughly how much.
- **The next step up,** worked out from last time:
  - Every set at your top weight hit its reps: one weight step more, the same step as the − / + buttons (5 lb, or 2.5 kg), so suggestions always land on weights you can load. For example "Back Squat 4 × 5 at 230 lb · Up 5 lb: you hit every rep at 225 lb".
  - Light weights, where one step is more than a 10% jump (under 50 lb, or 25 kg), go up in reps first: "4 × 12 at 35 lb · Same weight, more reps: you hit every rep at 35 lb. Add 5 lb once you reach 12". Two more reps each time, up to 12; then one step up and back to 8 reps ("3 × 8 at 40 lb").
  - A weight between steps (say 37.5 lb from before) rounds up to the next step (40 lb).
  - Reps dropped off: the same weight, aiming for the full reps on every set.
  - Bodyweight exercises: one more rep than your best.
  - Exercises new to you: a set count only, with a tip to pick a weight you can manage for 8–12 reps.
- **Start this session:** opens gym mode on its Plan step with those exercises and set counts filled in, each marked "Suggested:" with the reason (the note isn't saved). Change anything, then **Start workout**. If you've already lifted today, they're added to that workout. Prefer one form? **Edit as a list** on the Plan step switches to it, and every set you fill in there is saved. A suggested exercise left without reps is skipped.
- **XP within reach:** the parts of the game today's workout can move forward.
  - **The session itself:** for example "The session itself: about 18 sets at the suggested weights for +243 XP".
  - **A running boss fight:** what's left, the time left and the reward, for example "Boss fight: Road Wraith. 3.2 mi to go, 21h 40m left. Win for +1,100 XP", with a **Log a run** or **Log stairs** button. For a sets boss it says how many sets the suggested session adds.
  - **Workout days:** if you haven't trained today and are short of your days goal, what training today earns, for example "Training today reaches your 4-day goal for +50 XP and a 2-week streak (+20 XP)". If the goal is out of reach, it says each day you train still saves 40 XP in missed-day penalties.
  - **Muscle goals:** which goals the suggested session would finish, for example "This session would meet the lats and biceps goals for +40 XP", plus the +100 XP bonus when it would finish every muscle goal.
- **Other ideas** switch to another focus. **Cardio** appears when you're behind on cardio time or distance, or whenever you've logged cardio before (including on a rest-day suggestion).
- **Cardio as the focus:** a session from the activities you've logged before, never one you haven't. Before you've logged any cardio, **Cardio** opens the cardio form instead.
  - **Which activity:** the one you did most recently. **Or another you've done** in the plan switches to your others.
  - **How long:** your usual, the median of that activity's last three sessions, with the distance (or stories, for stairs) at your usual pace, for example "Run · 32 min · about 3.2 mi · +89 XP". If what's left of this week's cardio or distance goal is a little more than that (up to a third more), it stretches to finish it: "A little longer than usual, to finish this week's cardio goal."
  - **The XP:** the session's own (25 + 2 a minute), plus +75 for each cardio goal it would meet. The plan lists them, or says what the session leaves to go ("It leaves 1h 58m to go toward your cardio goal"), along with the days goal and any boss fight.
  - **Start this session** opens the cardio form filled in with the activity, minutes and distance; change anything before you save. The lifting focuses (or **Rest day**) switch back.
- **If every muscle goal is met,** or everything behind was trained in the last two days, it suggests a rest day instead.
- **Hide for today** hides the card until tomorrow.

## Understanding your progress

- **Get started checklist:** walks new users through setting goals, logging lifts and logging cardio. Each step ticks off when done. You can hide it.
- **Your progress:** shows how many muscle goals are met, how much of the cardio goal is done, the days left in the range, and the muscles furthest behind. Tap one to see it on the map.
- **Pace:** in the current week, month or year, each goal is on pace, behind, or met. The comparison is with how far through the range you are; for example, 2 of 7 days in, you'd be on pace with 2/7 of the goal. The thin line on each bar marks that point. Past ranges show *Goal met* or *Missed*.
- **Red only when it matters**, everywhere: on Stats, under the cardio rings (where the pill just says "At risk"; the amount left is above it, and the full reason is read out by screen readers) and in Today's **Most behind** chips, which are outlined in grey unless that muscle is at risk.
- **How the red is decided:** a goal a little behind just shows what's to go ("2h to go") in a neutral colour. It turns red, "At risk · 10 sets to go", only when what's left looks hard to fit into the days left, today included. For sets, a muscle can take about half its weekly goal (at least 5 sets) per session with a day's rest between, so with 3 days left 10 shoulder sets is fine but on Sunday it's at risk. For cardio time, distance and stairs, it's red when you'd need more than twice the usual daily pace.
- **Lifting goals on Stats** are grouped: **Behind** (open, with how many are at risk, those listed first), **On pace** and **Goal met** (folded), and **Missed** or **To go** for past ranges and All. Tap a heading to open or close it. Each row is one line (muscle, bar, sets done / target); only an at-risk row adds a red line saying why.
- **The lifting map's numbers** (Workouts, Sets, Volume, Goals met) cover the selected range. A daily challenge day with any reps counts as a workout, and its sets count toward Sets, the same sets that colour the muscles. Volume is weights only, so the challenge adds nothing there. The share image's Workouts count includes challenge days too.
- **Legend:** each map labels its colour steps (none yet, under 25%, 25–49%, 50–74%, 75–99%, goal met). "How to read this map" explains how sets and minutes are counted.

## Cardio

The **Stats** tab also has a **Lifting** panel with four gauges:

- **Sets:** sets counted toward your muscle goals, out of your total weekly goal. Helper muscles count half, and sets beyond a muscle's goal don't add more.
- **Muscle goals:** a ring with one segment per muscle, coloured like the heat map. Tap a segment to see that muscle's numbers.
- **Volume:** total reps × weight against the previous week, month or year, with a note when you're up on last time.
- **Push / pull:** a dial comparing push sets (chest, shoulders, triceps) with pull sets (lats, traps, biceps). 40–60% push counts as balanced.

**Stairs** sessions are logged in stories climbed (− / + in steps of 5) instead of distance.

Tap **+ → Cardio** to log cardio: the date, then one or more activities, each with its type, minutes, optional distance (mi or km), or stories for stairs, and an optional name. Tap **+ Add activity** to log several at once, such as a run and a stair climb. Each activity is saved as its own session. If the day already has cardio, the form opens with that day's sessions and a new activity ready to fill in. You can change or remove any of them (✕) and save. The menu shows "Continue today's cardio" with the activities so far. Picking another date in the form, or using the Day view on an earlier date, does the same for that day. Editing a session from History changes just that session, and a new date moves it. Each activity maps to the muscles it works. For example, a cycle works quads fully and calves, hamstrings and glutes partly. Cardio progress shows as three doughnut gauges, **Time**, **Distance** and **Stairs**, each filling toward your weekly goal for the selected range (default 150 minutes, 10 miles and 50 stories a week, set in Goals). A white dot on each ring marks where you'd be today at an even pace.

## Running it

It's a single static file with no build step. Open `index.html` in a browser, or host it on any static host. For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

Without an account, workouts are saved in the browser's `localStorage`, so they stay on that device and browser only. Sign in to sync them (below).

## Accounts and sync

On the You tab, tap **Sign in**. Sign in with **Google**, or with your email: Forged emails you a sign-in link, and tapping it opens Forged signed in. Open the email on the device you want to sign in on. If you use Forged from your home screen, sign in with Google, because email links open in the browser instead. If the email ever contains a code (see the setup notes), tap **Email has a code instead?** and type it in.

**Profile:** once you're signed in, the Account screen (You → Account) has a **Profile** section:

- **Signed in with:** Google or Email link, so you know which to use on your other devices.
- **Display name:** the name others see on the leaderboard. **Change** edits it in place (Enter saves). It's the same name as on the Leaderboard screen, so changing it in either place changes both.
- **Show me on the leaderboard:** a switch. Turning it on asks for a display name (suggested from your email) and joins the board. Turning it off asks first, then removes your entry; you can rejoin any time.
- **How others see you this week:** a preview of your leaderboard row, with your name, title and theme, level, workouts this week and this week's XP. It follows the name as you type. Before you join, it shows "How you'd appear".
- The You tab's Account row shows your display name too.

Once you're signed in:

- **What's stored in your account and synced to every device you sign in on:**
  - workouts, exactly as logged (custom exercises come with them)
  - goals, with their dated history, body weight entries and boss fights
  - settings: title theme, weight and distance units, last cardio activity, rest timer length and sound, the level-up voice, folded Today cards, each tab's range, whether you've done the quick tour, picked a title theme or hidden the Get started checklist, which bosses have already been announced, and a suggestion hidden for today
  - your leaderboard entry, if you've joined
- **Not synced, on purpose:** the tab you were last on, and an unsaved form (each device keeps its own draft).
- When a device that has its own settings signs in, the account's settings win, except that anything done on either device stays done (the tour, the theme pick, a hidden checklist) and bosses announced on either aren't announced again.
- An open app picks up changes from another device within a few seconds, or when you switch back to it.
- Everything is also kept on the device. If you log a workout with no signal, it's saved and sent when you're back online. The You tab's Account row shows the sync status (red only when Forged can't reach your account); the Account screen has the details.
- **Data from before you signed in:**
  - **Goals:** if the account has none yet, this browser's goals (with their history, body weight entries and boss fights) and settings are added automatically.
  - **Workouts:** Forged offers to add them, since a shared browser might hold someone else's.
  - **Extra weigh-ins and boss fights:** if the account already has goals, any of these this browser has that the account doesn't are offered too, for example "This browser has 2 workouts, 1 weigh-in and 1 boss fight from before you signed in". **Add them to my account** merges them, and nothing already in the account is added twice.
- **Sign out** removes the account's copy from the device, and this browser's own workouts are shown again. If changes haven't synced yet, Forged warns you first.

Accounts use [Supabase](https://supabase.com) (sign-in and a Postgres database). The database's row-level security rules mean each person can only read and change their own rows, so the public key in the page is safe to share. The Claude artifact version keeps using its own built-in storage.

### Setting up Supabase

1. Create a Supabase project. Turn on the **Email** and **Google** sign-in providers, and set the **Site URL** and **Redirect URLs** to the GitHub Pages address.
2. The standard Supabase sign-in email works as it is. Optional: once you've set up custom SMTP (Supabase only lets you edit email templates with it), you can add `Your Forged code: {{ .Token }}` to the **Magic Link** template, so the email also includes a code.
3. Open the **SQL Editor**, paste [`supabase/schema.sql`](supabase/schema.sql) and tap **Run**. It creates the `workouts` and `profiles` tables, the security rules and live updates, and is safe to run again.
4. The project URL and publishable key are set at the top of the storage code in `index.html` (`const SB`).

## Backup and restore

On the You tab, **Backup and restore → Export backup** saves a single `.json` file with your workouts, goals (including their history), body weight entries and settings (title theme, units, rest timer, folded cards, each tab's range and the other synced settings).

On another phone or browser, choose **Import backup** and pick that file. Forged shows what's in it, then lets you choose:

- **Merge into this device:** adds the backup's workouts, weigh-ins, boss fights and daily challenge days, and keeps what's already there. The same workout or fight is never added twice; on a day both have, this device's weigh-in and challenge reps win. The backup only knows up to when it was saved, so a challenge it had running counts up to then, and the days between aren't counted as missed. This device's goals, challenge targets and settings stay as they are.
- **Replace everything:** makes this device match the backup exactly, including goals and settings.

Nothing changes until you pick one.

A damaged or hand-edited backup still imports. Each workout is tidied on the way in: values that aren't numbers become 0, negative numbers become 0, unknown muscles are dropped, an unknown cardio activity becomes a run, sets with no reps are skipped and an exercise with no name is called "Exercise". A workout that can't be read (no date, no sets, cardio with no minutes) is left out, and the summary says how many: "…and 2 workouts that couldn't be read and will be left out". Damaged weigh-ins, goal history and boss fights are skipped the same way. Settings in a backup are checked too: only known values (lb or kg, mi or km, a real theme and activity, a rest timer of 15 seconds to 10 minutes and so on) are restored, and anything else is ignored.

## Security and privacy

- **Your data is yours:** the database's row rules let each signed-in person read and change only their own workouts, goals and settings. The public key in `index.html` alone gets nothing. Others only see what you put on the leaderboard, and only if you join it.
- **Nothing you or a backup brings in runs as code:** names and every setting are shown as plain text, and settings from a backup or another device are checked against the values Forged knows before they're used.
- **The sign-in library is pinned:** Forged loads one exact version of the Supabase library and checks its fingerprint (`SB.sri` in `index.html`), so the browser refuses it if the CDN ever serves anything else. When you update the version, update the fingerprint with it.
- **Limits per account:** a workout can be up to 64 KB (a big one is a few KB), goals up to 2 MB, settings up to 64 KB, and an account can hold 20,000 workouts. This keeps one account from filling the shared database or slowing the leaderboard for everyone. If a change ever goes over, Forged says so and carries on syncing everything else, rather than getting stuck.
- **Leaderboard names** can't contain `<` `>`, control characters or invisible characters (zero-width spaces, right-to-left overrides), so one name can't pass for another. Forged removes invisible characters as you save a name.

**After this update, run both SQL files again** in the Supabase SQL Editor: [`supabase/schema.sql`](supabase/schema.sql) (the account limits), then [`supabase/leaderboard.sql`](supabase/leaderboard.sql) (the name rules). Both are safe to run again; entries already saved aren't rechecked.
