# Changelog

What changed for users in each version of Potheon, newest first. One version number covers the desktop app, the background service and the Premiere Pro and After Effects panels.

Potheon updates itself. To install the newest version by hand, [download it here](https://api.potheon.com/download?from=readme).

## 0.5.8 (beta, 14 Dec 2026)

Updates from 0.5.7 keep everything you've scanned: nothing is rescanned. This version adds
one-click activation from the invite e-mail and clearer messages on a slow first scan.

### New
- **Activate with one click**: the beta invite now opens with an **Activate in Potheon**
  button. On your Windows PC it opens a page on potheon.com with an **Open Potheon**
  button, and Potheon activates your key by itself, with nothing to copy or paste. Potheon
  comes to the front and says "Potheon is activated: Creator beta", or what went wrong and
  how to paste the key by hand (Settings, Licence). If Potheon is already open, the link
  goes to it; if it's still starting, the key is activated as soon as it's ready. On a
  phone, the page offers to e-mail you the link so you can open it on your PC. The key is
  still in the e-mail, with the download link, if you'd rather paste it.
- **Install count**: after installing or updating, Potheon sends one anonymous note
  ("installed" or "updated" and the version number) so we know how many installs
  finish. Nothing that identifies you or your PC is sent (see the privacy policy).

### Fixed
- **A slow first scan on a PC without a graphics card explains itself**: loading the
  speech model can take about 10 minutes there the first time. The Library now says
  "Loading the speech model: 3 min so far", with "without a graphics card this can take
  up to 15 minutes; the first time is the slowest" under the progress bar instead of
  "working out the time left…", and "you can already search pictures while this loads"
  once some pictures can be searched.
- **The first search after a scan is quicker, and says why when it waits**: when a scan
  finishes, Potheon loads the search models in the background (only with memory to
  spare), so the first search doesn't wait for them. If a search does have to wait, it
  says "Loading the search model (the first search waits for this, usually under a
  minute)…".

## 0.5.7 (beta, 13 Dec 2026)

Updates from 0.5.5 keep everything you've scanned: nothing is rescanned, and search works
as in 0.5.5. This version fixes the first start and first scan on a new PC, from tests on a
slow, clean Windows PC. (0.5.6 was tested but not released; its fixes are all here.)

### Fixed
- **A slow first start waits instead of failing**: the first start after installing
  can take a minute or two on a slow PC. Potheon now shows "Starting Potheon… The first
  start can take a minute or two" with a spinner and waits up to 3 minutes, instead of
  giving up after 30 seconds with "The system cannot find the file specified. (os error
  2)". If it really doesn't start, it says what to do next in plain words, offers Retry
  and the help page, and keeps trying by itself, opening as soon as Potheon is ready.
- **Model downloads show their progress**: the first time, Potheon downloads about
  2.7 GB of AI models. The Library now says how far it is, for example "Downloading the
  speech model: 640 of 1,540 MB", instead of "Loading the speech model" and "0% ·
  working out the time left…" for about 10 minutes. The time left appears once the
  download is done, so it's never a guess.
- **Downloads resume after a dropped connection**: a model download that's cut
  off is tried again for about 4 minutes and carries on where it stopped, and a
  half-downloaded model is never used. If the connection stays down, the Library says
  "Waiting for the internet to finish 2 files" instead of "Up to date", and Potheon
  finishes them by itself once you're back online. Files with other problems now show
  "with problems" there too.
- **"Help improve Potheon" asks first**, as the privacy policy says: until now every copy
  started with it on, the Free plan included, and the question on first start never
  showed. Now everyone is asked once ("Yes, help" / "No thanks") and nothing is sent
  until you say yes; beta testers with an activated beta key keep it on, as agreed with
  the invite. If you installed an earlier version and never changed the setting, you'll
  be asked once after updating, and nothing more is sent until you answer. A choice you
  already made in Settings is kept.
- **The desktop app starts faster the first time**: it starts the background service
  straight away, while its window is still loading, instead of after.
- **Only one background service starts**: clicking Start it (or opening the app and a
  panel at once) while Potheon was still starting could start a second copy that broke
  the first one's connection. A second copy now steps aside.
- **No white window**: the desktop app's window is dark from the moment it opens.
- **The tour points at the right tabs in the desktop app**: it highlighted Settings when
  it meant Library, and the help button when it meant Settings.
- **"Add footage" opens the folder picker** straight away, instead of only switching to
  the Library tab.
- **The folder picker says what it's for**: its title is now "Choose the folder with
  your videos (the videos themselves aren't listed here)", so an empty list no longer
  looks broken.
- **No more blank labels while scanning**: every step of a scan (Moments, Who's speaking,
  Translation, MP4 copy and others) now shows its name in the Library.
- **The first Shots search no longer waits for a download**: the model it needs (about
  570 MB) is now downloaded during the first scan, with the others. If a search still
  has to wait for a download, it says so, with the size.
- **The website and guides give the real download size**: about 2.7 GB, not about 2 GB.
- **A busy index no longer makes a video fail on the first scan**: on a slow PC, a
  video could end up "with problems" ("database is locked") because Potheon's index
  was busy saving something else for too long. Potheon now waits and tries that step
  again, so the video is scanned normally.
- **The picture search model downloads after the quick first pass**: during your first
  scan, Potheon downloads the model that Shots searches need (about 540 MB). It now
  waits until the scan has read every file, so the download doesn't slow down the first
  part of the scan on a slow disk.

## 0.5.5 (beta, 8 Dec 2026)

Updates from 0.5.4 keep everything you've scanned: nothing is rescanned, and search works
as in 0.5.4.

### Changed
- **One icon everywhere**: the app, its tray icon, the installer and the Premiere / After
  Effects panel now use Potheon's pink magnifying glass, the same as the website. The
  installer also shows the Potheon name and icon on its pages. The panel shows the new
  icon the next time you start Premiere or After Effects.

### Fixed
- **The first scan says when it's loading a model**: on a PC without a graphics card,
  loading the speech model the first time can take several minutes. The scan's status
  now reads "Loading the speech model (the first time can take several minutes)…"
  instead of showing a file name that doesn't move, so it no longer looks stuck. The
  same goes for the other models a scan loads.
- **Installer messages come to the front**: its questions and notes (an older copy
  installed for everyone, Potheon still running) opened behind other windows, so the
  installer seemed to hang. They now open on top.

## 0.5.4 (beta, 8 Dec 2026)

Updates from 0.5.3 keep everything you've scanned: nothing is rescanned. This version is
about installing and updating; search works as in 0.5.3.

### Changed
- **Signed by POTHEON LTD**: the installer and the programs it installs carry our digital
  signature, so Windows shows "POTHEON LTD" as the publisher instead of "Unknown
  publisher".

### Fixed
- **Updating while Potheon is open works**: no more "file in use" error. The installer
  now closes the app first, then its background service, and waits until both have
  stopped before replacing them. If one still won't close, it says what to quit and lets
  you try again.
- **No "stopped unexpectedly" message after an update**: Potheon no longer mistakes the
  installer closing it for a crash.
- **Older copies installed for everyone are replaced cleanly** (0.5.1 or earlier): the
  installer closes that copy first so it can be removed. If it can't be removed, it tells
  you how: Settings > Apps > Installed apps > the older Potheon > Uninstall. Your settings,
  index and libraries stay.

## 0.5.3 (beta, 7 Dec 2026)

Updates from 0.5.2 keep everything you've scanned: nothing is rescanned.

**If you relied on folder names for shows, press "Set show" once on each library.**
Potheon no longer reads shows from file or folder names, so a library that got its show
from a folder named after the show has no show until you set it.

### Changed
- **Same results however you sort your clips**: by show, by character, by mood, all in
  one folder, or not anime at all, the same search finds the same shots. Folder names no
  longer act as a hidden filter, so searching "kiss in the rain" no longer favours a
  folder that happens to be called "Rain".
- **Press Set show once per library if your shows came from folder names**. Potheon no
  longer guesses a show from file or folder names, so a folder called "AMV stuff" or
  "Episode 05" can't become a "show" by mistake. A file's show is the one you set with
  **Set show**, or one Potheon recognises from the file itself (names spoken, characters
  it knows).
- **Automatic names now ask "Is this …?"**: on the Characters tab, a name Potheon worked
  out itself shows as "Is this Alex?" with **Confirm**, **Not them** and **Rename**.
  **Not them** stops Potheon putting that name on those faces again. In search results
  and the @ list, a suggested name has a "?" after it until you confirm it. Names you
  typed yourself are unchanged.
- **No more episode numbers**: episode and season numbers are no longer shown. They were
  read from file names and were often wrong.
- **An "All folders" menu on the Search tab**: pick one of the folders you added (or a
  folder inside it) to search only there. The show menu lists only shows you've set, and
  typing "in" and a show's name in a search uses those shows.
- **A "Set the show" reminder** appears on a library with no show, only when Potheon has
  recognised anime characters in it. Live action, game footage and other libraries never
  see it.
- **Files with an unknown show are asked about one by one,** each with its own suggestion,
  instead of guessing that a whole folder is one show.
- **The Characters tab is much faster**: it loads a page at a time, and confirming,
  hiding, renaming or moving faces updates only that card instead of reloading every
  character.
- **A folder filter on the Characters tab**, like Search's "All folders", and its show
  menu lists only shows you've set.
- **Hide asks first**, so a stray click can't hide a character. "Show hidden" brings one
  back.
- **Closed captions**: sound descriptions in subtitles, such as "( gasps )" or "*sigh*",
  are kept as sounds, not dialogue, so searching a name no longer finds every gasp. A
  speaker label like "Name: line" counts as who said the line.
- **The What's new page** shows the newest three versions; older ones are on "Earlier
  versions" pages.

### Fixed
- **Wrong show labels** that came from file or folder names, and characters named from the
  wrong show's cast because of them.
- **"Set show" failing with "index busy"** when pressed on several libraries in a row.
  The show now saves at once and character names are checked in the background.
- **Characters from another show in a face group**: once you set a show, a group never
  mixes faces from files with a different show you set. Mixed groups are split, and a
  name used in two shows becomes two cards.
- **Changing a file's show** now takes effect straight away in searches (an old show could
  stay remembered).

## 0.5.2 (beta, 5 Dec 2026)

0.5.1 was never published: its changes are in this version too. Updates from 0.5.0 keep
your index; nothing is rescanned.

### Added
- **"Help improve Potheon" for every plan, asked once.** The first time you start Potheon
  it asks whether to send daily counts of searches, speed and errors. Never your footage,
  file names or what you search for. Choose **Yes, help** or **No thanks**; it won't ask
  again, and you can change it any time in Settings → Help improve. On the Free plan the
  report carries only counts and a rough description of your PC (graphics card maker, RAM
  and processor size), never linked to you. Beta testers stay switched on, as before, and
  anyone who already chose keeps their choice.
- **Beta reward progress.** Settings > Licence shows how close you are to a year of
  Creator free at launch, for example "Used on 2 of 3 days · 0.6 of 1 hour of footage
  scanned". Use Potheon on 3 different
  days and scan an hour of footage to get a year of Creator free after launch; everyone
  who activated a beta key gets 3 months. Days count from the "Help improve Potheon"
  reports, so if it's off you'll see a reminder with a link to switch it on.
- **An account page on the website** (potheon.com/account.html, "Account" at the bottom of
  every page). Enter the e-mail you bought with and we send you a link: it shows your plan,
  when it renews or ends, and your PCs. From there you can remove a PC, open Paddle's billing
  page, cancel in two clicks, or ask for a refund within 14 days.

### Changed
- **Simpler beta invite.** The licence key and one Download button come first, then three
  short steps (run the installer, open Potheon, paste the key in Settings > Licence), a line
  for people reading on their phone, and the Windows "protected your PC" warning in one
  line. The invite now says that "Help improve Potheon" is on for beta testers, what it
  sends, and links the privacy policy. The first-week list moved to the e-mail after
  activation.
- **Beta follow-ups, sent automatically, each at most once:** tips and 3 example searches
  the day after a tester activates their key; one reminder if a key isn't activated 3 days
  after the invite; a short "anything get in the way?" after a week without using it. Each
  has a link that stops them.
- **Beta places per editor:** the sign-up form asks for your main editor. When the beta for
  it is full you're told so, start on the Free plan, and get a key when a place opens. Beta
  keys have no end date until sales start; you'll get at least two weeks' notice.
- **The sign-up confirmation page** matches the website, says the beta invite comes within a
  day or two, and offers the download now, so people can start on the Free plan.
- **The Free plan is 30 minutes of new footage a month, plus 30 extra minutes in your
  first month** (was 1 hour a month plus 2 extra hours). That's about one episode a month.
  Everything you've already scanned stays searchable and nothing is rescanned. If you've
  already scanned more than 30 minutes this month, new files wait until next month. A
  file longer than 30 minutes scans in your first month if it fits, otherwise with
  Creator. Settings shows what's left in minutes.
- **A character search puts the right shot of them first more often.** Searching for a
  character doing something (their name, then "asleep in a kimono") now ranks their shots
  showing more of the words you typed ahead of their other shots. Nothing is rescanned.
- **Simpler Settings.** At the top: your licence, where your data is kept, help and
  reporting a problem, and Help improve. Everything technical (speech recognition, scan
  speed and order, the processor, search quality and the rest) is inside a closed
  **Advanced (you won't need these)** section, all on Automatic. "Transcription model" is
  now "Speech recognition" and "Fast indexing" is "Scan faster (editing may lag)".
- **Plain words instead of "agent", "index" and "host".** The panel says "Starting
  Potheon…" while it connects, and "Potheon isn't running." with a **Start it** button in
  Premiere and After Effects when it can't. An out-of-date Potheon says to install the
  latest from the website.
- **Switching Shots / Dialogue re-runs your search** when results are showing, and the
  search box says what to type on each side ("Describe what you see…" / "Type a line
  someone says…").
- **One progress number for scans.** The strip above the tabs used steps done while the
  Library used expected time, so they could say 20% and 42% at once; both use the time now.
  Waiting files keep ⤒ "Scan next" (the ▲ ▼ buttons are gone), and only the file being
  scanned shows its steps.
- **Clearer Library and notices:** "Indexed" is now "Ready to search"; an empty Library
  says "Add a folder of episodes to start."; the free-plan notice has an **Enter licence
  key** link that opens the key box; the "looks damaged" notice has an **Open Backups**
  button; "No named character matches" links to the Characters tab.
- **The ✓ / ✗ buttons on a result** show on hover, or once you've previewed it, instead of
  on every result all the time.
- **Anyone can download Potheon.** potheon.com has a real Download button: the newest
  installer, free, with the Free plan. Want everything in Creator free during the beta?
  Leave your e-mail on the site, as before.
- **Shorter install steps on the download page:** run it, open it, add a folder. It also
  shows how to get past Windows' "Windows protected your PC" warning (More info, then Run
  anyway) until the installer is signed.
- **Potheon installs for you only, without admin rights.** The installer no longer asks
  "everyone on this PC or just me", and neither installing nor updating shows a Windows
  permission prompt. If Potheon was installed for everyone (in Program Files), the next
  update or install moves it to your account: Windows asks for permission one last time
  to remove the old copy, and your settings, index and libraries stay as they are. Start
  at login and your shortcuts carry over.

- **Clips go into the bin you're working in.** In Premiere Pro, a clip Potheon adds to the
  project (Insert, Open in Source Monitor, the MP4 copy of an mkv) goes into the bin
  selected in the Project panel, as Premiere's own Import does, instead of the project's
  top level. In After Effects, into the selected folder. Nothing selected: the top level,
  as before.
- **Searches for an action find it when it happens late in a shot.** A shot that starts on a
  dark close-up and ends in a blast was found by the blast, then pushed out of the results
  by the stage that compares how shots look, which only sees the middle of each shot. Now a
  shot found clearly by a later moment keeps its place, and shows that moment. On our
  action test searches, all 11 are found and 8 come first (was 10 found, 6 first). Nothing
  is rescanned.
- **A quote typed from memory finds its line.** Typing a line with one word wrong ("chased
  by a giant robotic claw" for "chased by this giant robotic claw") found nothing, because
  no line had every word in it, and the search was then read as a picture search. Now a
  search of 6 words or more also finds lines with one word added, left out or changed, and
  puts them first, like exact quotes.

### Fixed
- **A day you used Potheon is no longer missed when your PC is off the next day.** With
  "Help improve Potheon" on, any day from the last two weeks that wasn't sent goes the next
  time Potheon runs. Days with nothing to report aren't sent at all.
- **Footage scanned counts once.** The daily report counted a file again whenever a later
  step (like naming characters) touched it; now it counts on the day the file first became
  searchable. Nothing is rescanned.
- **Rows fit a slim panel.** Docked narrow in Premiere (260-320 px), the Library's "Audio
  with several languages" label was squeezed onto three lines, and two buttons in
  Settings › Help improve were pushed off the side. These rows now wrap onto a second line.
- **A crash after a wrong clock is still offered as a crash.** Potheon doesn't count a stop
  as a crash when Windows shut down or lost power meanwhile. A power-loss record with a
  time in the future (logged while the PC's clock was wrong) made every later crash look
  like a shutdown until that time; such records are now ignored.

### Security
- **Licence server:** per-network limits on sign-ups and account links, addresses kept only
  as a keyed code, e-mail links that act only on a click (not when a mail scanner opens
  them), a copied licence file frees only its own PC, and beta keys end on their date.
- **The licence server ties a licence to at least 2 of a computer's ids** (it accepted 1). A
  key copied to another PC with the same processor no longer counts as the same computer.
- **The app no longer remembers the e-mail you bought with.** Manage subscription,
  Cancel subscription and Request a refund ask for it each time, so a copy of your
  computer's files isn't enough to cancel or refund your plan. An e-mail saved by an
  earlier version is deleted when the panel starts.

## 0.5.0 (beta, 30 Nov 2026)

Updates from 0.4.2 keep your index; nothing is rescanned.

### Added
- **Isolate vocals (Premiere Pro panel, Vocals tab).** Select an audio or video clip on the
  timeline and click Isolate: Potheon keeps only the voices, speech and singing, and puts
  a WAV of them on a free audio track under the clip (and in a "Potheon vocals" bin). It
  runs on your PC, on the graphics card when it's faster: about 10 s for a 20-second clip,
  a little longer the first time. Works on mp4 and on the MP4 copy Potheon makes of mkv.
- **After a crash, Potheon offers to send us a report.** If Potheon stopped unexpectedly or
  froze and restarted itself, the panel says so next time and asks whether to send a
  report. You see exactly what's sent first (the end of the log from that time, the
  version and your PC's hardware, with your user name, e-mail addresses and file names
  taken out), and nothing is sent unless you click Send. "Don't ask again" turns it off;
  Settings turns it back on. A PC shutting down or an update doesn't count as a crash.

### Changed
- **The panel speaks of files and videos, not episodes**, since your footage may be clips,
  films or anything else.

### Fixed
- **Search waits until there's something to find.** During your first scan, the Search tab
  shows "Getting your first file ready…" with the scan's progress instead of a search box
  that would come back empty, and opens by itself as soon as the first file can be
  searched (Shots and Dialogue each as soon as they can). While the rest scans, a line
  says how many files a search covers so far.
- **When Potheon's background service stops, it starts again.** The panel and the desktop
  app now restart it and reconnect by themselves ("Potheon stopped. Starting it again…")
  instead of showing an error, and an unexpected error says what to do instead of
  a technical error code.
- **Potheon no longer stays frozen.** If its background service stops answering (on one PC
  it went half an hour without answering while short of disk space and memory), it notices
  within about three minutes, notes what it was stuck on in its log folder for us, and
  starts again by itself; a scan carries on where it stopped.
- **Inserting several results from one mkv no longer freezes Potheon.** While the MP4 copy
  for Premiere is being made, other inserts from the same file wait their turn in the
  panel instead of inside Potheon, where enough of them stopped it answering anything.
- **Bug reports include your graphics card** (it was always left blank).
- **MP4 copies of single videos land beside the video.** For an mkv (or other file Premiere
  can't open) added one by one with Videos & audio…, Potheon's MP4 copy went into a folder
  under the program's own folder, and Premiere couldn't import it. It now goes in
  "<the video's folder> (MP4)", and a video at the top of a drive gets "MP4 copies" there.
- **"Closest matches" shows again when nothing exact is found.** A Shots search for
  something that isn't in your library now says so above the nearest shots, instead of
  just listing results.

## 0.4.2 (beta, 8 Nov 2026)

Updates from 0.4.1 keep your index; nothing is rescanned.

### Changed
- **The Storyboard tab is hidden for this beta.** Search, Characters, Library and Settings
  are unchanged; Storyboard comes back in a later version.

### Fixed
- **A new library's first days:** while the PC is still preparing the best-quality search
  in the background, results no longer favour the files it has finished; every file is
  searched fairly.

## 0.4.1 (beta, 6 Nov 2026)

Updates from 0.3.0 keep your index: one new setting per folder is added in a moment, no rescan.

### New
- **Faces of real people, under your control:** when faces are found in live-action
  footage, the folder's card in the Library tab says so. From there you can turn faces off
  for that folder, or **Delete face data**: every face found there, its face groups and
  their names, and the face pictures. Faces stay on this PC either way.

### Fixed
- **Improvement offers that don't keep coming back:** switching Fast indexing on or off
  no longer offers "Better speech recognition" (it only changes how many processor cores
  transcribe, not the words), and "Better translations" goes away once accepted, even for
  files that no longer have foreign dialogue (it came back after every scan).
- **"Try again in a minute" instead of an error** when you click something while a scan
  is saving its face results (for example Update on an improvement offer).

## 0.3.0 (beta, 1 Nov 2026)

Everything since the first beta (0.2.1). No rescan: updates redo only what changed, while the PC is idle.

### New
- **Help, one click away:** the **?** at the end of the tabs (and Help guides in
  Settings) opens a step-by-step guide on our website for the program you're in:
  Premiere Pro, After Effects or the desktop app. Guides for getting started, characters,
  storyboards, DaVinci Resolve, CapCut and fixing problems are there too.
- **Send to Resolve (desktop app, free DaVinci Resolve):** pick clips and click **Send to
  Resolve**, then in Resolve click Workspace › Scripts › Potheon - import picks. The clips
  arrive in a "Potheon picks" bin, each the whole episode with its start and end set to
  your moment (so it can still be lengthened), named after the search, the episode and the
  time. There's a step-by-step guide in Help.
- **Trim a clip before you use it (desktop app):** double-click a result and its preview
  gets play/stop, a bar to move through a few seconds either side of the moment, and
  start/end handles (or Set start / Set end, or the I and O keys). Export and drag-out
  then use your start and end. For clips dragged into CapCut, Alight Motion or Vegas, or
  taken to free DaVinci Resolve, which can't be lengthened afterwards. The Premiere and
  After Effects panels don't have it: you trim there on the timeline as usual.
  There's a step-by-step guide in Help.

### New (beta)
- **Help improve Potheon:** an occasional one-tap question after a search ("Did you find
  what you were looking for?"), after your first scan, and once after a week, inline and
  never mid-edit (at most one a day; "Don't ask again" stops them). While **Settings →
  Help improve Potheon** is on (on for beta testers), a small daily report of counts and
  answers goes to us; what you searched for only with its own tick. Settings shows the
  report exactly as sent, and can delete what was sent.

### Better
- **Clips for CapCut, Vegas and Resolve start on the right shot:** a picture result is
  cut at exactly its shot (lines keep half a second either side so no word is cut).
  Before, a dragged clip began with a second of the shot before, so CapCut showed the
  wrong scene as its picture. In the desktop app you can also drag a result by its
  picture, and after an export it says where to import it in Resolve.
- **Less memory while you edit:** with an editing app open (Premiere Pro, After Effects,
  DaVinci Resolve, CapCut, Vegas Pro, Filmora), search models are freed 2 minutes after
  your last search instead of 5 to 30: Potheon then holds about 0.8 GB instead of 7.3.
  Dialogue searches no longer load the picture models (3.8 GB at most), and the reranker
  needs 0.4 GB less. Models load again while you type, so searches stay as fast.
- **Picture searches use 0.84 GB less memory, and that step is 3x faster:** the
  picture search text model gets a smaller copy, made once on your PC (about 20 seconds,
  only when no editing app is open and the PC is idle). Same results on our tests.
- **Ratings of results past the 30th are kept:** using a result further down a long list was
  lost from the search log.
- **One card per character:** a character found in many episodes was a separate card for
  each (hundreds for a main character on a long series), and the Characters tab was slow to
  open. Now each person is one card with all their appearances, episodes and offers;
  renaming, hiding, "Same as" and checking faces apply to all of them.
- **You confirm who's who across episodes:** groups of faces that look like a character you
  named are no longer joined to them automatically. The Characters tab's **To check** lists
  them, most alike first, 20 at a time: Yes, No, or Someone else (a name), or "Yes to all".
  Look-alikes had collected other people's faces (one character over a thousand on a long
  series). A "No" isn't asked again. Needs the updated panel.
- **Fewer wrong character names on long series:** after the cast list names more of a show's
  characters, every face is matched again, so faces that had gone to the nearest named
  look-alike move to the right person (thousands of faces on a 342-episode library).
- **Updates improve character names without a rescan:** when an update changes how
  faces are matched or named from the cast, Potheon redoes just that, from what's
  already scanned, the next time the PC is idle ("Updating character names" on the
  Library card; about 3.5 minutes for 342 episodes). Names you gave are kept.
- **Dialogue searches with a name no longer come back empty:** "thanks to <name>" is
  searched as the line, not as that character thanking someone; a plain name isn't read
  as the character's alternate version ("<name> (alternate world)" in the cast list);
  and when none of the lines found were said with that character on screen, the lines
  are shown anyway.
- **Names from cast portraits stay right:** a face group named from a portrait is re-checked after each scan: it's unnamed again if its clips turn out to be from another show, and named after the character's main version, not an alternate version of them.
- **Each moment of speech once:** a line found by its words and the exchange it's in
  found by meaning were listed separately (the same moment twice in a row).
- **A folder named with the start of a show's title** (a folder named with the
  first part of a two-part title) counts as that show.
- **"Which show is this?" per folder:** in a library with several shows, the Library card
  lists the clips whose show couldn't be worked out, by folder, each preselected with a
  guess: choose once for a folder, or clip by clip when it mixes shows. Their characters
  are then named from that show's cast.
- **A folder of clips from several shows:** a clip whose name doesn't say its show gets
  it from what's in it (character names said or recognised, then its drawing style
  against each show's cast), so its characters and show searches work; clips whose show
  isn't worked out still come up in show searches ("explosions in <show>").
- **Camera searches** ("close up of a hand", "shot from behind", "aerial view of a city")
  rank by what the picture models see more strongly at the top of the list.
- **A character known under two spellings** (family name first from the scan, given
  name first from the cast list) is searched as one person, so their shots from every clip are found.
- **Character searches learn from your names:** once a few characters are named (by
  the scan or by you), Potheon learns on your PC what tells this library's faces apart,
  and searches for a named character compare faces that way (finding a character's
  faces in other episodes went from 0.76 to 0.85 in our tests). Nothing leaves your PC.
- **Clips in a show's folder:** the Characters tab now offers "Same as Unknown character
  N?" when someone's face group in one clip looks like a group in another clip of the
  same folder, so a person found in ten clips can be joined in a few clicks and named
  once. Nothing is joined without you.
- **Lighter while you edit:** search models free the graphics card 5 minutes after your last
  search (was 30), and the dialogue model uses less of it: Premiere's preview no longer has
  to share 4+ GB with idle search models.
- **Searching for characters in short clips:** characters are found by how they look, not
  only by the names the scan gave their faces, so searching a character's name works
  even when the clip never says it.
- **Searches that mix what's seen and what's said** ("<name> announcing they will retire",
  "two characters talking about school in a cafe") find the moment where the line, the
  person and the place all match, not just one of them.
- **Long series:** a character search ranks all of their shots ("<name> crying" across 300
  episodes finds them crying, not just their most typical face).
- **Shows named in a search** work for plainly named clips too: "<place> in <show>" uses the show's folder or the show you picked.
- **Quotes said over two lines** are found as exact quotes.
- **A whole drive as a library:** the recycle bin and system folders aren't scanned, and
  files loose in the drive's root are kept apart by series.

### Fixed
- **Activating a licence key failed** ("not available yet", then refused): the app now
  reaches our licence service reliably.
  Beta keys, licence refreshes, Manage subscription, cancelling, refunds and the beta
  feedback report all depended on it.
- **Searches never finished on a PC without a working graphics driver** (a virtual
  machine, or Windows before its drivers are installed): the search helper was started
  on Windows' stand-in "Basic Render Driver" and hung. It's ignored now, and a helper
  that stops answering on the graphics card restarts on the processor.
- **A new PC couldn't scan anything:** the installed app started its background service
  without a console, so every video it opened failed ("The handle is invalid"). Found on
  a clean Windows 11 PC.
- **Downloads failed on a new PC** ("certificate verify failed"): a fresh Windows doesn't
  have every root certificate yet; the app now also trusts the list it ships.
- **Exports mixing frame rates started on the wrong frame in DaVinci Resolve:** a clip from
  a film at 48 fps (or any clip whose rate differs from the others) came in at about half
  its time. The desktop app's XML and Send to Resolve now number each clip's frames the
  way Resolve reads them. Premiere's XML is unchanged, since Premiere reads them the other
  way. A 47.952 fps file was also taken as 48 fps, which put a film's moment seconds off.
  EDLs can't carry mixed frame rates into Resolve, so use the XML for those.
- **Send to Resolve: a pick from a film ended too early** when its frame rate differed
  from the other picks'.
- **Premiere: XML timelines came in without sound** for files with 5.1 audio. The audio
  track no longer insists on stereo.
- **Narrow panels:** the feedback question was squeezed to one word a line, the tabs'
  names were cut off below about 460 px (now icons only, with names on hover), "Update
  now" offers squeezed their text, the picked-clips bar cut "1 clip picked" off, and Set
  start / Set end overflowed small previews (now In / Out). In a wide window, results
  get more columns instead of huge thumbnails.
- **DaVinci Resolve: XML timelines came in without sound:** the audio clips showed as not found. Each file in the XML now carries a timecode and reel name, which Resolve needs to link audio.
- **Previews jumped or closed:** a preview opened by double-clicking could close or switch
  to another clip when the results refined. It now stays on its clip.
- **A Shots search with a name failed with an error when memory ran out:** it now answers
  without the look check instead.
- **A show filter showed another show:** an episode of another show came first in a
  search filtered to one show. Its show was read from its file name instead of the show
  picked for its library, and counted as not known.

## 0.2.1 (beta, 25 Oct 2026)

The first beta (0.2.0 was built but never released). Everything since 0.1.0 (20 October 2026). Your search index is upgraded on first start
(a backup is made first).

### New in the beta
- **A new name, Potheon:** the app, the panels and the installer have their new name and the
  website's magenta colour.
- **A Windows installer:** everything in one download, ffmpeg included. It installs to
  Program Files (or just for you, without admin rights), and you can choose the folder.
- **Automatic updates:** the app checks for new versions, verifies them and installs them
  (app, background service and panels together).
- **Licences:** the Free plan (1 hour of new footage a month, plus 2 extra hours in your
  first month; everything scanned stays searchable). A licence key unlocks Creator;
  beta testers get one free for the beta.
- **Report a problem** in the app: sends us what we need to fix it, without your file names.
- **A first-run tour:** pick a folder, try a first search, see what the free hours cover.
- **Mood searches** ("badass moments", "someone crying alone") and a show filter that
  works while results are ranked.
- **Moved or renamed library folders** keep their index: point the library at the new place.
- **Characters named from the show's cast:** more characters get their name automatically,
  and only when the match is clear.

### Fixed in the beta
- A model download could hang at 0% when the app ran without a console window (as the
  installed app does), stopping the scan until the app was restarted.
- Some speech was transcribed as the same line repeated over and over, losing the real
  dialogue. Affected files are repaired automatically (only the damaged parts are redone).
- A drive or folder that couldn't be read during a scan no longer removes its files from
  the index.
- A face group could collect several different characters under one name.

### New (since 0.1.0)
- **Who says each line:** voices are told apart and tied to characters, so "X saying Y"
  finds X's lines even when X is off screen (Dialogue and Shots tabs).
- **MP4 copies for editors:** files Premiere and After Effects can't open get an MP4
  copy (only the parts they can't read are re-encoded), next to the folder or wherever
  you choose. Copies keep just the audio language you search in.
- **Original or dubbed audio** per library.
- **Character names from AniList:** pick the show and clear matches are named from the
  cast; "@name" picks a character in the search box.
- **Live action and 3D:** footage type is detected, and real people are never named
  automatically (you name someone once, and their other faces follow).
- **Test the search** (Settings): rate searches to measure accuracy on your footage.
- **Works on more PCs:** if the graphics card drops out (a driver update, sleep, a
  laptop switching chips), scanning carries on and switches back when the card returns.
  On PCs with less memory, the models for refining picture searches load only while
  needed, so results stay the same.
- **Memory guard:** if the PC is about to run out of memory, scans pause and idle models
  are freed so your editing app doesn't crash. Scans resume by themselves.

### Changed
- **Scans finish about a third sooner:** picture refinement is made afterwards, while the PC is idle (it stops the moment you search, and starts again later). Until then, a new episode's picture searches aren't refined yet.
- **Each episode is searchable with its characters as soon as it's scanned** (before, character searches waited for the whole library). Settings, Scan order, keeps the old order as an option.
- **PCs without a graphics card use the large speech model too** (8 GB or more): it
  stays close to a graphics card's transcript in English and Japanese, where the small
  models it used to pick missed many foreign words. Files already transcribed aren't redone.
- **Search is one step:** results arrive already in their best order.
- **Closest matches** are shown as results, without a "no sure match" warning.
- Potheon's background service uses less than half the memory (about 8.5 GB with all models, from 20 GB); 1.3 GB of search data can be handed back to Windows whenever an editing app needs it.
- The Characters tab shows 100 groups at a time, with "Show more".

### Fixed
- The panel went blank on large libraries (thousands of face groups).
- Moving faces could make a search fail; corrections are now instant.
- Faces from one show were added to characters from another show.
- Previews and searches failed when the PC ran low on memory.
- Previews stayed slow after a temporary graphics problem until Potheon restarted.
- HEVC files' copies didn't import into Premiere (they're now H.264).
