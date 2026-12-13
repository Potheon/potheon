# Get started with Potheon

This guide takes you from nothing to your first search: installing Potheon, telling it
where your episodes are, and finding a moment by describing it. It takes about ten
minutes of your time. The first time, Potheon then downloads its AI models (about 2.7 GB)
and scans your first episode, so allow **20-40 minutes before your first search**. You
can keep working while it runs.

**How it works:** Potheon watches your episodes once, on your own computer, and keeps
notes on what's in them. After that you type what you're looking for ("crying in the
rain", or a line someone says) and it shows you the moments that match. Your footage
never leaves your computer.

Potheon runs on Windows 10 (64-bit) and Windows 11.

---

## Words used in this guide

- **Scan**: Potheon going through your episodes once to learn what's in them. Until a
  file is scanned, you can't search it.
- **Index**: Potheon's notes from the scan: what's said, what's seen, who's in each shot.
  It's kept in a folder on your computer.
- **Library**: a folder of episodes (or a set of videos) that you've added to Potheon.
- **Shot**: one continuous piece of video, from one cut to the next.
- **Dialogue**: the words people say (and subtitles).
- **Clip**: a short piece of video, cut out of a longer episode or film.

---

## Part 1: Install Potheon

### Step 1: Download the installer

Go to [potheon.com/download.html](https://potheon.com/download.html) and click
**Download free** (beta testers: the link in your invite e-mail is the same file). The
file is called **Potheon-setup.exe** and is about 130 MB.

Your browser may say the file **isn't commonly downloaded**. Choose **Keep**. In Edge:
point at the file in the downloads list, click **…**, then **Keep**, then **Show more**
and **Keep anyway**. In other browsers, open the downloads list and choose to keep the
file.

### Step 2: Run the installer

Double-click the file you downloaded.

The installer is signed by **Potheon Ltd**, so Windows knows who made it. The browser's
"isn't commonly downloaded" warning above only means the file is new.

Then go through the installer:

1. Click **Next**.
2. Keep the suggested folder and click **Install**. It takes about a minute. Potheon
   installs for you only, so it doesn't ask for admin rights.
3. At the end, leave **Run Potheon** ticked (and **Create desktop shortcut**, if you
   like) and click **Finish**.

When Potheon opens the first time, tick the box to agree to the licence agreement and
privacy policy, and click **Continue**.

The installer also adds the Potheon panel to Premiere Pro and After Effects, if you have
them. If one of them was open, close it and open it again later.

![The installer's last page, with Run Potheon ticked](img/getting-started-0-installer-finish.png)

---

## Part 2: The first time you open it

### Step 3: Accept the terms

Potheon opens with a welcome box. Tick the box to agree to the licence agreement and the
privacy policy (click their names to read them), then click **Continue**.

![The welcome box with the tick box and the Continue button](img/getting-started-1-welcome.png)

Next, a small box asks **Help improve Potheon**: whether to send us daily counts of
searches, speed and errors (never your footage, file names or what you search for).
Click **Yes, help** or **No thanks**. It only asks once, and you can change your answer
any time in **Settings**, under **Help improve Potheon** (see
[Help improve Potheon](help-improve.md)). Beta testers aren't asked: it's already on.

### Step 4: Take the tour (or skip it)

A short tour points at the main parts of Potheon. Click **Next** to go through it, or
**Skip**. You can see it again any time: **Settings**, then **Replay the tour** under
**Help**.

![The first card of the tour, with Skip and Next](img/getting-started-2-tour.png)

Along the top you now see four tabs: **Search**, **Characters**, **Library** and
**Settings**. The **?** at the far right opens these guides.

### Step 5: Enter your licence key (beta testers)

Without a key, Potheon is on the **Free** plan: 30 minutes of new footage a month, plus 30
extra minutes in your first month. Beta testers get a key that unlocks **Creator**, which
has no monthly limit and adds characters and exports. (Want one? Leave your e-mail on
[potheon.com](https://potheon.com/#waitlist).) No key? Skip to the next step.

1. Click the **Settings** tab.
2. At the top, under **Licence**, click in the box that says *Licence key (from your
   e-mail)* and paste your key.
3. Click **Activate**.

The label at the top right of the Licence section changes from **Free** to **Creator**.
If it doesn't, or you can't find your key, see [Activate your beta licence](activate-beta.md).

![The Licence section with a key typed in and the Activate button](img/getting-started-3-licence.png)

### Step 6 (optional): Choose where the index is kept

Potheon keeps its index on your **C:** drive unless you tell it otherwise. With the AI
models it needs a few gigabytes to start with, and about 1 GB more for every 100 hours
of footage. If your C: drive is small or nearly full, move it **before** your first scan:

1. In **Settings**, scroll down to **Storage**. It says where the index is now
   ("Stored in …").
2. Click **Change location…** and choose a folder on a bigger drive. A fast drive (an
   SSD) is best.
3. Click **Move**. Potheon moves its files and restarts there.

### Step 7 (optional): Leave the quality on Automatic

Everything technical (speech recognition, search quality, the processor and so on) sits
in **Settings**, under **Advanced (you won't need these)**, and is set to **Automatic**:
Potheon checks your computer and picks what it can run well. Leave it closed.

---

## Part 3: Add your footage

### Step 8: Open the Library tab and type the show's name (optional)

Until you add footage, the **Search** tab says *Nothing scanned yet*. Clicking **Add
footage** there opens the folder picker straight away: pick the folder with your
episodes and click **Select Folder** (the picker lists only folders, not the videos
in them). To type the show's name first, click the **Library** tab at the top instead.

![The Search tab before any footage is added, with the Add footage button](img/getting-started-4-nothing-yet.png)

In the Library tab, if the episodes you're about to add are all from one show,
type its name in the box that says *Show for clips you add (optional)*. This helps
Potheon name the characters, and lets you search one show at a time later. If the folder
mixes several shows, leave the box empty.

### Step 9: Click Add, then Folder…

Click the pink **+ Add** button at the top right, then **Folder…**. Pick the folder with
your episodes and click **Select Folder**.

To add single videos instead, click **Videos & audio…**. You can also drag folders or
videos from File Explorer straight onto the Potheon window.

![The Add menu open, with Folder… and Videos & audio…](img/getting-started-5-add-folder.png)

### Step 10: Let the first scan run

Potheon starts scanning straight away. The card for your folder shows how it's going:

![A library being scanned: progress, the file being scanned, and the files up next](img/getting-started-6-scanning.png)

- The line under the pink bar says how far it's got, **when you can start searching**
  ("searchable in about 15 min") and when the whole folder will be done.
- The file with the pink **▶** is being scanned now. The labels next to it (Shots,
  Dialogue, Characters) are the steps it still has to do.
- **Up next** lists the files waiting. To have a file ready sooner, click **⤒** next to
  it to scan it next.
- **Pause** stops for now and **Resume** carries on. **Stop** ends the scan; **Rescan**
  later continues where it stopped.

The first time, Potheon also downloads its AI models (about 2.7 GB), so the first file
takes longer. The Library shows how far the download is, in MB.

**You don't have to wait for the whole folder.** Each episode can be searched as soon as
it's done. The scan carries on in the background while you search or edit, and when you
close the window (Potheon stays in the tray at the bottom right of your screen, see
[Use the Potheon desktop app](desktop-app.md)).

---

## Part 4: Your first searches

### Step 11: Open the Search tab

Click the **Search** tab. While a scan is running, a thin bar at the top shows its
progress (click it to go to the Library).

Until the first file is scanned, the Search tab says **Getting your first file ready…**
instead of showing the search box, with how long is left. It turns into the search box by
itself as soon as there's something to find. While the rest of the folder scans, a line
under the box says how many files your searches cover so far.

Under the search box there's a switch with two sides:

- **Shots** finds what you can **see**: a moment, a place, a mood, a colour.
- **Dialogue** finds what's **said**: a line, a quote, or what people talk about.

If you're not sure what to type, click one of the examples.

![The Search tab with the Shots / Dialogue switch and example searches](img/getting-started-7-search-tab.png)

### Step 12: Search for something you can see

Make sure **Shots** is picked. Click in the search box, describe the moment the way you'd
tell a friend ("rain at night", "two people talking in a kitchen", "a character
smiling") and press **Enter**.

The results appear as pictures, best match first. Under each one is the file it's from,
and in the corner, the time in that file.

![Results for "rain at night", each shown as a picture with its file and time](img/getting-started-8-shots.png)

### Step 13: Search for a line

Click **Dialogue**, type the words you remember and press **Enter**. You don't need the
exact line: Potheon also finds lines that mean the same thing. The words that match are
in **bold**.

![Dialogue results, with the matching words in bold](img/getting-started-9-dialogue.png)

### Step 14: Narrow it down (optional)

Next to the switch:

- **All folders**: pick one of the folders you added, or a folder inside it, to search
  only the files there.
- **All files**: pick one file to search only that file.
- **All shows** (appears once you've told Potheon which show your files are from, in
  Library): search one show only. Potheon never guesses a show from file or folder
  names, so name your files any way you like.
- **Action**: only shots with lots of movement, such as fights, chases and fast camera
  moves. Click it again to turn it off.
- To leave something out, put a minus in front of it: `fight -indoors`.

### Step 15: Search for a character with @

Type **@** and the start of a character's name. The names that match appear under the
box; click one. It becomes a pink label next to the switch, and your search only shows
shots with that character. Now type what they're doing ("smiling") and press **Enter**.

![Typing @al shows the character Alex to pick](img/getting-started-10-at-name.png)

![Results with the Alex label: only shots with that character](img/getting-started-11-character-filter.png)

To remove the character, click the **×** on their label.

This works once characters have names. Potheon names some by itself; you can name the
rest in a few clicks: see [Name your characters](characters.md). (Characters are part of
Creator.)

### Step 16: Search with a screenshot

Have a picture of the shot you want (a screenshot from a video, for example)? Potheon
can find where it's from:

- click the small **picture icon** at the right-hand end of the search box and choose the
  image, or
- copy the image and press **Ctrl + V** in the search box, or
- drag the image onto the search box.

The picture appears at the start of the box, and the results are the shots that look
most like it. To go back to typing, click the **×** on the small picture.

**Tip:** to take a screenshot of part of your screen, press **Windows key + Shift + S**
and drag over the part you want. It's copied, ready to paste.

![Searching by screenshot: the small picture in the search box and the shots that look like it](img/getting-started-12-screenshot.png)

### Step 17: Preview a result

**Double-click** a result's picture. It plays the moment, over and over, with sound.

![A result playing after a double-click](img/getting-started-13-preview.png)

- Press **Esc** to stop.
- Press **→** or **←** to play the next or previous result.
- In the desktop app, the preview also lets you make the clip longer or shorter: see
  [Make a clip longer or shorter before you use it](trim-a-clip.md).

---

## What next?

Now get the moments into your editing program:

- **Premiere Pro**: [Use the Potheon panel in Premiere Pro](premiere-pro.md)
- **After Effects**: [Use the Potheon panel in After Effects](after-effects.md)
- **CapCut, Vegas Pro, DaVinci Resolve or anything else**: [Use the Potheon desktop app](desktop-app.md)

## Good to know

- **Search gets better as the scan goes on.** Character searches need the characters step
  to be done for that episode.
- **Below the best results** you may see "More results: these may match only part of what
  you searched for." Those are close, but not everything you asked for.
- **The ✓ and ✗ under each result** tell us whether it was right. They're optional, and
  they help us improve search: see [Help improve Potheon](help-improve.md).
- **Something not working?** See [When something goes wrong](troubleshooting.md).
