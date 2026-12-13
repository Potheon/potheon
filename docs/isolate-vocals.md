# Isolate vocals in Premiere Pro

This guide shows you how to keep **just the voices** of a clip on your Premiere timeline:
the talking and the singing, with the music and sound effects taken out. It's handy when
you want a line of dialogue without the background music, or a singer's voice without
the band.

**How it works:** you select audio clips on your timeline and click one button in the
Potheon panel. Potheon works out the voices on your own PC (nothing is uploaded) and puts
a new clip with just the voices on a free audio track, right under the original, at the
same moment. Your original clip isn't changed.

This works in **Premiere Pro** only. You need Potheon installed: see
[Get started with Potheon](getting-started.md), and
[Use the Potheon panel in Premiere Pro](premiere-pro.md) to open the panel.

---

## Words used in this guide

- **Clip**: a piece of video or audio on your timeline.
- **Timeline**: the long strip along the bottom of Premiere where you put clips in order.
- **Audio track**: one row of sound clips on the timeline. They're named A1, A2, A3 and
  so on, from the top.
- **Vocals**: the voices in a clip, both speech and singing.
- **Bin**: a folder in Premiere's Project panel.

---

## Step 1: Open the Vocals tab

Open your project and the sequence you're working on. Open the Potheon panel
(**Window › Extensions › Potheon**), then click the **Vocals** tab at the top of the
panel. Its picture is a small microphone.


## Step 2: Make room for the vocals

The vocals go on an **empty audio track below** the clip. If the clip is on the last
audio track, add one: right-click the area to the left of the audio tracks (where A1, A2
are written), click **Add Track**, and pick an audio track. If there's no empty track
below, Potheon tries the tracks above.

## Step 3: Select the clips

On the timeline, click the audio part of the clip you want (on A1, A2 and so on). To pick
several clips, hold **Ctrl** (Windows) or **Cmd** (Mac) and click each one.

Only the part of the clip that's on your timeline is used, so trim the clip first if you
only want a few seconds.


## Step 4: Click Isolate vocals

In the panel, click **Isolate vocals of the selected clips**. Each clip shows its
progress:

- **Downloading the vocals model**: only the very first time. It's 465 MB, so it can take
  a few minutes.
- **Starting the vocals model**: the first time after Potheon starts, up to a minute.
- **Isolating vocals… 40%**: a short line of dialogue takes a second or two, a whole song
  takes a minute or two on a PC with a graphics card, and longer without one.


## Step 5: Find the vocals on your timeline

When it says **Done: on track A2** (or another track), the new clip is on that track,
lined up with the original. It's also in a bin called **Potheon vocals** in your Project
panel, and saved as a WAV file in a folder called **Potheon vocals** next to your project
file.

To hear only the voices, mute the original track: click the **M** button at the left of
its track.


---

## If something goes wrong

- **"Select an audio clip on the timeline first"**: click the clip's **audio** part, on
  an A track, then click the button again.
- **"No empty audio track for the vocals"**: add an audio track (Step 2), then click
  **Place again** next to the clip in the panel. You don't need to isolate it again.
- **"Skipped a clip with a speed change"**: set the clip's speed back to 100%
  (right-click the clip, **Speed/Duration**), isolate it, then change the speed of the
  vocals clip.
- **Some sound is left in, or a shout is missing**: Potheon is best at speech and singing.
  Screams, grunts and other sounds without words can come out quieter or be left out.
- **"Update Potheon to use this"**: the Potheon app on your PC is older than the panel.
  Update it from Settings, then try again.

Still stuck? See [Troubleshooting](troubleshooting.md), or write to us from the panel:
**Settings › Report a problem**.
