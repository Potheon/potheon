# When something goes wrong

The most common problems, what they mean, and how to fix them. If yours isn't here, or
the fix doesn't work, tell us: see [Report a problem](#report-a-problem) at the end.

---

## Words used in this guide

- **Background service** (sometimes called the agent): the part of Potheon that works in the background. It scans your footage and
  answers searches. The desktop app and the Premiere and After Effects panels are windows
  onto it.
- **Scan**: Potheon going through your episodes once to learn what's in them.
- **Library**: a folder of episodes you've added to Potheon.

---

## The panel says "Potheon isn't running."

![The panel when Potheon isn't running, with a Start it button](img/troubleshooting-1-cant-connect.png)

The panel couldn't find the background part of Potheon.

1. Click **Start it** in the panel (Premiere and After Effects show it; elsewhere the
   button says **Retry**).
2. Still the same? Click the Windows **Start** button and open **Potheon**. Opening the
   desktop app starts it.
3. Wait. While it starts, the panel shows *Starting Potheon…* with a spinning circle.
   The first start after installing can take a minute or two on a slower PC. The panel
   connects by itself once Potheon is ready.

If it says *Potheon is taking longer than usual to start* or *Potheon stopped while it
was starting*, click **Retry**. The panel also keeps trying by itself.

Still not working? Restart your computer, open Potheon, and try again. If it still says
the same, e-mail us at **support@potheon.com** with what happened (the
[report form](#report-a-problem) needs Potheon running).

---

## Results are missing

### The episode isn't scanned yet

While a scan is running, a thin bar at the top of the Search tab shows how far it's got.
Episodes can only be found once they're scanned.

![A notice that a drive isn't connected, and the scan bar at the top](img/troubleshooting-2-drive-and-scanning.png)

- Click the bar to see the **Library**: the file being scanned has a **▶**, and **Up
  next** lists the files waiting.
- To have a file ready sooner, click **⤒** next to it to scan it next.
- Searching for a character needs the **Characters** step to be done for that episode
  too.

### The drive isn't connected

If your episodes, or Potheon's own index, are on a USB or network drive, Potheon can't
use them while it's unplugged. A pink bar says so (as in the picture above). Connect the
drive: Potheon picks it up again by itself. Nothing scanned is lost.

### A filter is still on

Look under the search box:

- Is the right side picked? **Shots** finds what's seen, **Dialogue** what's said.
- Is there a pink label with a character's name? Click its **×** to remove it.
- Is **All folders**, **All files** or **All shows** set to one folder, file or show?
  Set it back.
- Is **Action** on (pink)? Click it to turn it off.

### The free plan's minutes are used up

On the Free plan, Potheon scans 30 minutes of new footage a month (1 hour in your first
month): about one episode. Files over that wait until next month. A file longer than
30 minutes (a film, a long special) only scans with Creator, and Settings says so. **Settings**, under **Licence**, says how many
files are waiting. Beta testers: enter your licence key there to remove the limit (see
[Get started with Potheon](getting-started.md), Step 5).

---

## A clip won't open, or a library says "Folder not found"

This usually means Windows gave your drive a **different letter** (for example, your USB
drive was **E:** and is now **F:**), or the folder was moved or renamed. Potheon still
looks in the old place.

1. Click the **Library** tab.
2. On the library's card, click **Rescan**. It stops with *Failed: Folder not found…*.
3. Click **Folder moved?** and choose the folder where it is now.

![A library card saying "Folder not found", with Rescan and Folder moved?](img/troubleshooting-3-folder-moved.png)

Everything already scanned is kept: nothing has to be scanned again.

**In Premiere Pro or After Effects**, clips you'd already added to a project show as
**offline** (usually red) until you link them to the new place. In Premiere, right-click
the clip in the Project panel, choose **Link Media…** and find the file.

If the drive is simply unplugged, plug it back in instead and click **Rescan**.

---

## The scan is slow

- **The first file is always slower.** The first time, Potheon downloads its AI models
  (about 2.7 GB). The Library shows how far the download is, in MB.
- **A graphics card makes a big difference.** In **Settings › Advanced**, **Processor for image
  models** should say **Automatic** with your graphics card's name. If it says there's
  no supported graphics card, everything runs on the processor, which is slower.
- **Other heavy programs slow it down**, such as games, rendering or exporting. Scanning
  carries on, just more slowly.
- **Scan faster (editing may lag)** (in **Settings › Advanced**) uses all your processor's cores. Scans are faster,
  but editing feels slower while it runs.
- **Shot descriptions** (in **Settings › Advanced**): if it's set to *Everything, including anime*,
  scans are much slower. Set it back to *Live-action only*.
- **Want dialogue sooner?** In **Settings › Advanced**, **Scan order**, choose *Dialogue and shots of
  every file first*. Character searches then wait until the whole library is done.

You can **Pause** a scan on the Library tab while you edit, and **Resume** it later.

## The Library says "Waiting for the internet"

Potheon couldn't finish downloading an AI model because the internet connection dropped.
You don't need to do anything: what was already downloaded is kept, and once you're back
online Potheon carries on by itself (within about a minute) and finishes those files.
Clicking **Rescan** also tries again straight away.

If it says **"files with problems"** instead, open the library (the arrow on its left):
each file with a problem shows what went wrong.

## The first search takes a while

The first search after starting Potheon, or after a while without searching, loads the
search models (Potheon unloads them when they're not in use, to leave memory for your
editor). That can take a few seconds; the next searches are quicker. Clicking
in the search box starts loading them while you type.

---

## "Your search data looks damaged"

1. Click **Open Backups** in the message. (Or: **Settings**, open **Advanced (you won't
   need these)**, then click **Backups…**.)
2. Next to the newest backup, click **Restore**.

Potheon makes a backup of its search data every day. Files added since that backup are scanned
again.

---

## Report a problem

1. Click the **Settings** tab. **Help** is below **Storage**.
2. Click **Report a problem**.
3. Under **What happened?**, write what you did, what you expected, and what happened
   instead.
4. Under **Where?**, choose the part of Potheon it's about.
5. Leave **Include the app's recent log** ticked: it helps us find the cause.
6. Click **Review before sending**. You see exactly what will be sent. Your user name,
   e-mail addresses and licence are taken out, and no footage, searches or transcripts
   are included.
7. Click **Send report**. Potheon says *Sent. Thank you!*

![The Report a problem form filled in](img/troubleshooting-4-report.png)

### After Potheon stopped unexpectedly

If Potheon crashed, or froze and restarted itself, the panel says so the next time you open
it: *"Potheon stopped unexpectedly last time"*. To help us fix it:

1. If you remember, write what you were doing in the box (it's optional).
2. Click **See what's sent**. You see exactly what will be sent: the end of Potheon's log
   from that time, its version and your PC's hardware. Your user name, e-mail addresses
   and file names are taken out.
3. Click **Send report**.

**Not now** hides it this time. **Don't ask again** stops these offers; to turn them back
on, tick *After Potheon stops unexpectedly, offer to send a report* at the bottom of
**Settings**. Nothing is ever sent without you clicking Send.

If Potheon won't open at all, e-mail us at **support@potheon.com** with what happened.
