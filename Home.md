# Skippy

Skippy is a Kodi add-on for timed **video segments**: intros, recaps, credits, ads and anything else you define.
While a video plays it skips them or asks first. It can also **mark** new segments, **edit** the files that hold them,
look them up **online** and offer the **next episode**.

<img src="https://jonnypuma.github.io/assets/service.skippy/skip-states.webp" alt="Skip dialog during an intro">

This page is a guide with examples. The [README](https://github.com/jonnypuma/service.skippy#readme) describes the
options in full, and the [changelog](https://github.com/jonnypuma/service.skippy/blob/main/CHANGELOG.md) lists what
changed.

**Contents**

- [Install](#install)
- [Quick start](#quick-start)
- [Segment types](#segment-types)
- [Segment files](#segment-files)
- [Starting setups](#starting-setups)
- [The skip dialog](#the-skip-dialog)
- [Marking and editing segments](#marking-and-editing-segments)
- [Online lookup](#online-lookup)
- [Next episode](#next-episode)
- [Remembering what you skip](#remembering-what-you-skip)
- [For skin makers and keymaps](#for-skin-makers-and-keymaps)
- [Backups and statistics](#backups-and-statistics)
- [Troubleshooting](#troubleshooting)

---

## Install

The easiest way is the **Skippy Repo**, which also keeps Skippy up to date.

1. In Kodi, open **Settings, System, Add-ons** and allow **Unknown sources**.
2. Open **Settings, File manager, Add source** and enter `https://jonnypuma.github.io/repository.skippyrepo/`.
3. Open **Add-ons, Install from zip file**, pick that source and choose `repository.skippyrepo.zip`.
4. Open **Add-ons, Install from repository, Skippy Repo** and install Skippy.

Settings are under **Add-ons, My add-ons, Services, Skippy**. Many options only show at a higher **settings level**
(Standard, Advanced or Expert).

| Platform | Kodi 21.3 | Kodi 22 | Kodi 23 Alpha 1 |
|---|---|---|---|
| CoreELEC | Tested | Tested (RC2) | No CoreELEC build of Kodi 23 yet |
| Windows 11 | Tested | Tested (RC2) | Tested |
| Android (Nvidia Shield) | Tested | Not tested | Not tested |

## Quick start

1. Put a segment file next to a video, with the same name (see [Segment files](#segment-files)).
2. Play the video.
3. When the playhead reaches an **Ask** segment, press **OK** to skip or **Back** to carry on.

No files yet? Turn on [online lookup](#online-lookup), or the [Segment Marker](#marking-and-editing-segments).

## Segment types

Every segment has a type, and the type decides what happens. Change it under
**Segment Settings, Segment types and skip behavior**: **Always** skips without asking, **Ask** shows the dialog,
**Never** plays through.

| Type | By default | EDL number | Also matched in chapter files |
|---|---|---|---|
| Intro | Ask | 5 | opening, titles, introduction |
| Recap | Ask | 9 | previously on, last time on |
| Preview | Ask | 15 | next time on, sneak peek, teaser |
| Behind the scenes | Ask | 18 | bts |
| Featurette | Ask | 19 | |
| Commercial | Always | 7 | ad, ads, sponsor |
| Credits | Never | 8 | outro, closing, ending, end credits |
| Prologue | Never | 10 | cold open |
| Epilogue | Never | 11 | |
| Main | Never | 12 | |
| Segment | Never | 4 | |

To have credits offered for skipping, set **Credits** to **Ask**. You can add your own types and change the numbers.

## Segment files

Skippy reads a **chapters XML** or an **EDL** file with the same name as the video. When a chapters XML is found, the
EDL is not read.

### EDL

One segment per line: start, end (in seconds) and the type's number. For `Show S01E02.mkv`, the file
`Show S01E02.edl`:

```
46.0	134.0	5
2585.0	2890.0	8
```

That is an intro from 0:46 to 2:14 and credits from 43:05 to 48:10.

- Only the number decides the type. Text after it is ignored, and a line starting with `#` is a comment.
- Numbers that no type uses are ignored while **Ignore unmapped EDL actions** is on (it is by default).
- Kodi's own actions 0 to 3 are ignored unless you turn that off. Kodi may log a warning about the other numbers;
  that is expected.

### Chapters XML

Matroska style, with times as `HH:MM:SS.mmm`. The `ChapterString` is matched against the type names and their other
names, in any case:

```xml
<Chapters><EditionEntry>
  <ChapterAtom>
    <ChapterTimeStart>00:00:46.000</ChapterTimeStart>
    <ChapterTimeEnd>00:02:14.000</ChapterTimeEnd>
    <ChapterDisplay><ChapterString>Intro</ChapterString></ChapterDisplay>
  </ChapterAtom>
</EditionEntry></Chapters>
```

### Where Skippy looks

For `Show S01E02.mkv`, in this order:

1. `Show S01E02_chapters.xml`, also with `-chapters`, `.chapters` or the singular `chapter`.
2. `Show S01E02.edl`.
3. The same names in a `.chapters` subfolder (as the Jellyfin chapters and EDL exporter writes them).
4. A plain `chapters.xml` in the folder.

With no file at all, **Use embedded chapters as fallback** reads the chapters inside the video.

Files are not written next to `plugin://`, `.strm` or stream addresses.

### Overlapping and nested segments

With **Ignore overlapping segments** on (the default), a segment that overlaps an earlier one is dropped. With it off,
Skippy steps through them. For an intro from 0 to 50 s with a recap from 20 to 40 s inside it:

| At | The dialog offers |
|---|---|
| 0 s | Skip to Recap at 00:20 |
| 20 s | Skip to remaining Intro at 00:40 |
| 40 s | The usual Skip, to the end of the intro |

## Starting setups

| | Local files only | Local first, online fills in | Online first |
|---|---|---|---|
| Use local chapter / EDL files | On | On | On |
| Use online segment lookup | Off | On | On |
| Prefer when both local and online are enabled | Local first | Local first | Online first |
| Save online segments | Off | Your choice | On, with backup |
| Good for | A library that already has files | Most TV libraries | Few or no local files |

TV episodes and movies have their own copies of these settings, under **Segment Sources**.

**Online first** waits for the online answer before the first dialog, usually a few seconds and up to about ten on a
slow start. **Local first** never delays it.

## The skip dialog

**Skip dialog style** chooses **Custom** (Skippy's own, with all the options below) or **Native** (the skin's own
notification or Yes/No box, with no progress bar, position or colours).

A new installation shows the **Stack card** layout in **Compact Full**. There are 16 drawn layouts besides the
classic **Card**:

Stack card, Corner slab, Dial, Cinema band, Float, Split, Timeline, Side rail, Where you'll land, Filmstrip,
Letterbox, Caption, Segment map, Logo card, Big count and Edge line.

Every drawn layout comes in **Full**, **Compact Full** and **Minimal** sizes, in the Aeon Fuse looks and fourteen
looks of its own.

<img src="https://jonnypuma.github.io/assets/service.skippy/skip-looks.webp" alt="Skip dialog layouts in six looks">

**Playback & Skip Dialog, Customize skip dialog** opens the **Studio**, with a live preview and six tabs: Look,
Layout, Text, Buttons, Motion and Behaviour. **OK** on the **Preset** row opens a wall of 340 ready-made presets, and
you can save your own.

Two switches on the **Behaviour** tab are off by default: **Time saved this season**, and **Scene after the credits**,
which says when something follows the credits and skips to it.

<img src="https://raw.githubusercontent.com/wiki/jonnypuma/service.skippy/images/skip-studio-scene-after-credits.png" alt="Studio preview of Scene after the credits">

## Marking and editing segments

Both are off until you enable them.

### Segment Marker

1. Turn on **Segment Marker**.
2. While a video plays, press **Ctrl+E** where the segment starts.
3. Press it again where the segment ends.
4. Pick the type.

<img src="https://raw.githubusercontent.com/wiki/jonnypuma/service.skippy/images/marker-type-picker.png" alt="Choosing the segment type">

A thin bar at the foot of the video shows the mark for a few seconds, and then the saved segment in its type's colour.

<img src="https://raw.githubusercontent.com/wiki/jonnypuma/service.skippy/images/marker-seekbar-saved.png" alt="A saved recap shown on the bar">

For a remote, use **Remote marker button**, or **Discover remote button code** and press the button you want. The
Marker does not open while the Segment Editor is open.

**How to save marked segments** decides what happens when the file already has entries: merge, remove overlaps,
append, replace or ask. New chapter files are named `<video>_chapters.xml`.

### Segment Editor

Turn on **Segment Editor** and press **Ctrl+Shift+E** while a video plays. It lists the segments with a timeline, and
lets you add, change, delete and save them. If there are none, it can import the video's own chapters. **Editor
layout** chooses how it sits over the video.

<img src="https://jonnypuma.github.io/assets/service.skippy/editor.webp" alt="Segment Editor">

## Online lookup

Skippy can ask **TheIntroDB.org** (TV and movies) and **IntroDB.app** (TV) for segments. Titles are matched by their
**TMDB** or **IMDb** ids. For reliable matches, give it a TMDB v3 key under **Segment Sources**, or use the key of
**TheMovieDB Helper**.

**Save online segments** writes what was found next to the video. When a file is already there, choose to skip,
overwrite, merge or update, with an optional backup.

Uploading your own times to those services is separate, off by default, needs your own API keys and sits under
**Upload to online sources**.

## Next episode

Off by default. Turn on **Enable play next episode**. Near the end of an episode a popup offers the next one, with
**Play now** and **Close**.

- **Start at the credits** is on by default: the popup comes with the Credits segment when there is one, otherwise
  **Seconds before the end** (45) applies.
- **Play the next episode automatically** starts it without asking.
- **Ask if you are still watching** steps in after several episodes without a button press.
- It also offers the next movie of a Kodi movie set.
- The next episode comes from the playlist or your library. A file outside the library counts as an episode when its
  name has `S01E02` or `E02`. Add-ons that send Up Next's signal work too.
- If the Up Next add-on is enabled, Skippy's popup stays off.

<img src="https://jonnypuma.github.io/assets/service.skippy/next-cards.webp" alt="Up next popup forms">

**Customize next episode popup** (with **Popup style** set to **Custom**) opens the **Up Next Studio**: Look, Layout,
Picture, Buttons, Motion and Autoplay. The Autoplay tab has five extras, all off by default:

| Extra | What it adds |
|---|---|
| Bedtime | When the next one would end, and a **Stop after this** button |
| Season progress | How far through the season you are |
| Rate what you watched | Stars for the episode that just ended |
| Spoiler-safe | Hides the next episode's picture and plot |
| Premiere and finale mark | Marks the first and last episode of a season |

<img src="https://raw.githubusercontent.com/wiki/jonnypuma/service.skippy/images/upnext-studio-autoplay-extras.png" alt="Up Next Studio, Autoplay tab">

A finale is only marked when a later season is in your library or the show has ended.

## Remembering what you skip

- **Ask to auto-skip per show or movie** (Title autoskip, off): after you have skipped the same type in three
  episodes, Skippy asks whether to do it automatically for that show from then on.
- **Binge mode** (**Show the intro on the first episode only**, off): the intro plays on the first episode of a
  sitting and is skipped from the second.
- **Remember autoplay per show** (Next episode, off): each show gets its own answer.

## For skin makers and keymaps

While a video plays, Skippy publishes the segment, the time left and the next episode as properties on the Home
window, and a skin can draw its own skip button or next episode popup. The
[README](https://github.com/jonnypuma/service.skippy#skin-integration-properties) lists every property.

Commands for a key or a button:

| Command | Does |
|---|---|
| `RunScript(service.skippy,skip_current)` | Skips the current segment |
| `RunScript(service.skippy,open_segment_editor)` | Opens the editor |
| `RunScript(service.skippy,next_episode_play)` | Plays the next episode while it is offered |
| `RunScript(service.skippy,next_episode_close)` | Closes the offer |
| `RunScript(service.skippy,show_statistics)` | Opens Statistics |
| `RunScript(service.skippy,show_diagnostics)` | Opens Current video |

## Backups and statistics

**Backup & Restore** saves two JSON files: the **settings** (including API keys, so keep that file private) and the
**profile data** (autoskip rules, saved looks, statistics, segment types).

**Statistics** shows the time saved in total, today and over 7, 30 and 365 days, by segment type and by show or film.
Daily figures count from version 8.36.0.

## Troubleshooting

Start with **Debug Logging, Current video** while the video plays: it says where the segments came from, what each one
will do and why, and the last error.

| Problem | What to check |
|---|---|
| Nothing is skipped | The file name matches the video; the type is **Ask** or **Always**; skipping is on for movies or episodes |
| The EDL is ignored | A chapters XML was found first, or the numbers belong to no type |
| Credits are never offered | **Credits** is **Never** by default |
| No online segments | Online lookup is on for TV or movies; the title has a TMDB or IMDb id |
| No next episode popup | The feature is on; the Up Next add-on is off; the next episode is in the library or playlist |
| No **Stop after this** button | Turn on **Bedtime** in the Up Next Studio, Autoplay tab |
| Rows of asterisks named "Popup layout" | Update: fixed in 8.35.2 |
| "Error loading keymap … skippy_editor.xml" in the log | Harmless, fixed in 8.36.0 |
| Text colour is ignored | Some skin themes override add-on colours; try another theme or Estuary |
| Time saved this season is empty | Counting started in 8.35.0, and under a minute is not shown |

For a log: turn on **Enable verbose logging**, repeat the problem and look for `[service.skippy` in `kodi.log`.
Remove API keys before you share it.
