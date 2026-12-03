<div align="center">

# Crateful

**Sort your rekordbox playlists at the speed you listen.**<br>
Hear a track, press a key, next. Put a track into several playlists in one press.<br>
Free to sort, split and rate. **PRO** finds what you already own, gathers playlists into folders, clears out duplicates, shows any track's full history and sends you your week or month in Crateful.

![macOS app](https://img.shields.io/badge/macOS-app-000000?logo=apple&logoColor=white)
![Windows app (beta)](https://img.shields.io/badge/Windows-beta-0078D4?logo=windows&logoColor=white)
![Apple Silicon and Intel](https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-555555)
![Runs locally](https://img.shields.io/badge/runs-locally-3ad0bd)
![Free + PRO](https://img.shields.io/badge/free-%2B%20PRO-ffb020)

[![Download for Mac](https://img.shields.io/badge/Download%20for%20Mac-ffb020?style=for-the-badge&logo=apple&logoColor=black&labelColor=ffb020)](https://github.com/SeanCreaney/crateful/releases/latest/download/Crateful-mac.zip) [![Download for Windows (beta)](https://img.shields.io/badge/Download%20for%20Windows%20(beta)-2a2a2e?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/SeanCreaney/crateful/releases/latest/download/Crateful-windows.zip)

<sub>Free · [all releases and what's new](https://github.com/SeanCreaney/crateful/releases/latest)</sub>

![Sorting with one key per track, and one key for two playlists](docs/screenshots/crate-sort.gif)

[Free tools](#free-tools) · [PRO tools](#pro-tools) · [Get started](#get-started) · [Keys](#keys) · [FAQ](#faq) · [Report a bug](https://github.com/SeanCreaney/crateful/discussions)

</div>

## Get started

1. [Download **Crateful-mac.zip**](https://github.com/SeanCreaney/crateful/releases/latest/download/Crateful-mac.zip) and unzip it.
2. Drag **Crateful** into your **Applications** folder.
3. Open it. The first time, macOS says it can't check the app (it isn't from the App Store). Go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway** and confirm. You only do this once.
4. Drop a rekordbox `.m3u8` export onto Crate Sort and start sorting. Everything saves as you go.

Needs macOS 11 (Big Sur) or newer. Works on Apple Silicon and Intel Macs.

**On Windows (beta):** [download **Crateful-windows.zip**](https://github.com/SeanCreaney/crateful/releases/latest/download/Crateful-windows.zip), unzip it into a folder of your own (Documents or your Desktop, not Program Files, so it can update itself) and open **Crateful.exe**. The first time, Windows may say it protected your PC: click **More info** → **Run anyway**. Needs Windows 10 or 11 (64-bit). Your sessions are kept in the `crateful` folder inside your Music folder.

| | Free | PRO |
|---|:---:|:---:|
| **Crate Sort**: sort a playlist with your keys | ✓ | ✓ |
| **Crate Split**: one playlist per BPM | ✓ | ✓ |
| **Crate Rate**: stars, tags and a tempo fader | ✓ | ✓ |
| **Crate Stats**: your pace and the hours you've saved | ✓ | ✓ |
| **Crate Find** (beta): which tracks of a Spotify, YouTube or SoundCloud playlist you already own | | ✓ |
| **Crate Move** (beta): gather a playlist's files into one folder | | ✓ |
| **Crate Dedupe**: see every playlist each copy of a track is in, before you remove one | | ✓ |
| **Activity**: undo your choices, trace any track's history, and get your week or month in Crateful | | ✓ |
| | **Free** | **Thank-you for a £5+ tip** |

---

# Free tools

## Crate Sort

Drop a `.m3u8` export and sort every track with your keys: **1–9 and 0** for your playlists, **Enter** for Trash, **M** for part of a mix, **↓** to decide later. Nothing to drag, nothing to scroll.

**Several playlists in one go**, the thing rekordbox can't do quickly. Put a track into **Club** *and* **Peak Time** without dragging it twice:

- **Quick** (the default): one key per track and straight on to the next. Make a **combo** once (say **4 = Club + Peak Time**) and every press of 4 puts the track in both.
- **Manual**: press **1** and **3**, they light up, press **Enter**. Any mix of playlists, no setting up.

A **master playlist** collects every track you keep, **↺ Previously used** brings back playlists from your other sessions, and **Finish** writes everything into `for_importing/`, ready for rekordbox. **Pick a Crateful playlist** starts a session from one Crateful already made (a split, or a playlist from another session) without hunting for the file.

![Crate Sort: one key per track, and combo 4 putting a track into Club and Peak Time](docs/screenshots/crate-sort.gif)

## Crate Split

Drop a rekordbox `.txt` export and get **one playlist per BPM**, e.g. `2026-10 Downloaded Tracks - 120.01-120.99`. Tracks on an exact whole BPM can get their own playlist, and each one can start a sorting session straight away.

![Crate Split: a .txt export becomes one playlist per BPM](docs/screenshots/crate-split.gif)

## Crate Rate

Drop a playlist, or use **Pick a Crateful playlist** to rate one you've sorted. **1–5 stars** plus your own **tags** (e.g. *Dreamy Vocals*, *Rolling Bassline*), then **Enter** to save and move on. A **tempo fader** (±6 / 10 / 16 / WIDE) with master tempo lets you hear how a track holds up sped up, and **[ ]** jumps to the next whole BPM.

![Crate Rate: stars, a tag, the tempo fader, next](docs/screenshots/crate-rate.gif)

## Crate Stats

Tracks sorted and rated, duplicates cleared, your real pace, and **the time you've saved** compared with doing the same in rekordbox. Every key press is timed, with breaks left out.

![Crate Stats: tracks sorted and rated, your pace and the time you've saved](docs/screenshots/crate-stats.png)

With PRO, **Activity** shows everything you've done in every tool ([see below](#activity-pro)).


---

# PRO tools

<div align="center">

**Crate Find · Crate Move · Crate Dedupe · Activity**<br>
Crateful is free, made by one developer/DJ. Tip **£5 or more** and you get the PRO tools as a thank-you.

<a href="https://buymeacoffee.com/seancreaney"><img alt="Support Crateful" src="https://img.shields.io/badge/Support%20Crateful-ffb020?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>

</div>

### How to get them

1. Tip **£5 or more** in one go on [Buy Me a Coffee](https://buymeacoffee.com/seancreaney).
2. Your **supporter code** arrives by email within a few minutes.
3. In Crateful, click any PRO tool, open **Already have a code?**, paste it in and press **Unlock**.

One code unlocks all the PRO tools on one Mac, **for life**. It works offline too: Crateful checks the code online about once a week, and needs a good check at least every 30 days.

> [!NOTE]
> Crate Find and Crate Move are new in 2.0, so they're marked **beta**: there may be rough edges. Found a bug or have an idea? [Tell me in Discussions](https://github.com/SeanCreaney/crateful/discussions) or email dev.crateful@gmail.com.

![A PRO tool before and after unlocking with a supporter code](docs/screenshots/pro-unlock.gif)

## Crate Find <sup>PRO · BETA</sup>

**Paste a Spotify, YouTube or SoundCloud playlist link and see which tracks you already own.** Crate Find checks every track against your rekordbox collection and sorts them into three tabs:

- **Owned**: you have this exact version. Saved as `<name>_owned.m3u8`, in the playlist's order, ready to import.
- **Different version**: you have the song, but another mix or edit of it.
- **Missing**: not in your collection. Listed in `<name>_missing.txt`, ready to search for (or **Copy all**).

![Crate Find: paste a Spotify link, see what you own, what's a different version and what's missing](docs/screenshots/crate-find.gif)

**Check the matches as you go.** **▶** plays your copy right there. On **Different version**, **Add anyway** uses your version in the playlist and **Same track** tells it yours is the same song under another name. On **Owned**, **Incorrect** marks a wrong match. Crate Find remembers your choices.

![Hearing your version, Add anyway and Same track](docs/screenshots/crate-find-versions.gif)

**Keep finds up to date.** Every find is kept. **Re-check** reads the playlist again, and when you give Crateful a newer collection `.xml`, old finds show which missing tracks you now own. Send the owned tracks straight to **Crate Sort** or **Crate Move**.

<details>
<summary><b>How Crate Find works, step by step</b></summary>

1. In rekordbox, choose **File → Export Collection in xml format** and drop the file on Crate Find. You only do this once; give it a newer one whenever your collection has changed (Crate Dedupe uses the same one).
2. Paste a playlist link from **Spotify**, **YouTube** or **SoundCloud**, or switch to **Paste a list** (one `Artist - Title` per line), and press **Find tracks**.
3. Crateful reads the tracklist and looks for every track in your collection, on your Mac.
4. Check the matches, then import `<name>_owned.m3u8` into rekordbox (**File → Import → Import Playlist**), or press **Sort Playlist in Crate Sort**.

Every find is kept in `~/Music/crateful/crate_find/`.

</details>

<details>
<summary><b>How it matches</b></summary>

Crate Find only uses your collection `.xml` (each track's artist, title and file name). Nothing is guessed from the audio.

1. **It reads each track as Artist and Title.** Spotify gives both. YouTube and SoundCloud only give a video or upload title, so Crate Find tidies it first: things like `(Official Video)`, `[HQ]`, `Premiere:` and `free download` come off, and it's split where the artist and title meet. If a title has no artist in it, the channel or uploader's name is tried as the artist.
2. **It looks for the song's name, by that artist.** The song's name is the title before any brackets (`Paper Moon` in `Paper Moon (Extended Mix)`). Capitals, accents, punctuation and `&` / `and` don't matter. Folder names are never used.
3. **It decides Owned or Different version.** It compares the full titles, leaving out what doesn't change the recording: `Original Mix`, `Album Version`, `Remastered`, `feat.` and featured artists, and a label or catalogue number in square brackets. Words like `Extended Mix`, `Dub` or `Someone Remix` on one side only mean a different version. For Spotify, the lengths must match too (within about 20 seconds), so a 3:08 radio edit isn't matched to your 7:59 original.
4. **It picks your best copy**: the one you kept in Crate Dedupe, then your preferred file type (Preferences), then the highest bitrate.

| In the playlist | In your collection | Result |
|---|---|---|
| Example Artist A – Night Drive | Example Artist A – Night Drive (Original Mix) | **Owned** |
| Example Artist B & Friend – Glass Rooms | Example Artist B and Friend – Glass Rooms [LABEL001] | **Owned** |
| Example Artist C – Paper Moon | Example Artist C – Paper Moon (Extended Mix) | **Different version** |
| Example Artist D – Slow Signal (Dub) | Example Artist D – Slow Signal | **Different version** |
| Example Artist E – Afterglow | Example Artist F – Afterglow | **Missing** (another artist's song) |

Your **Same track** and **Incorrect** choices always win over all of the above.

</details>

## Crate Move <sup>PRO · BETA</sup>

**Gather a playlist's music files into one folder, named after the playlist.** Drop a playlist (a rekordbox `.m3u8`, a Crate Sort playlist or a Crate Find `_owned.m3u8`), or several at once, and see exactly what will happen before anything moves.

- **Move or copy**, into `crateful/crate_move/<name>` or a folder you choose.
- A track in **more than one playlist** is moved once, never copied twice.
- **Nothing is ever overwritten**: a different file with the same name goes into a `Duplicates` folder. Moves to another drive are copied and checked before the original is removed.
- Run it again later and **only the new tracks move**. **Put back** undoes any move, each track back to its own folder. If a track can't go home yet (say its drive isn't plugged in), press Put back again later for the rest.
- Every move is listed in `crate_move/your_moves.csv`, to open in Numbers or Excel: what moved, where to, when, and whether it was put back. A move you've put back can be hidden or deleted from the list; the csv keeps it.
- After a newer collection `.xml`, Crate Move shows how many moved tracks rekordbox has found again.
- **Crate Dedupe's duplicates** are in **Pick a Crateful playlist** too: their files go into one folder for you to delete in Finder, with nothing to relocate.

![Crate Move: a playlist's files gathered into one folder](docs/screenshots/crate-move.gif)

## Crate Dedupe <sup>PRO</sup>

**See every playlist each copy is in, before you remove one.** rekordbox's Duplicated File Manager lists your duplicates, but doesn't tell you which playlists each copy is in.

Go through your duplicates one song at a time, every copy side by side: its rekordbox and Crate Sort playlists, file type, bitrate, artwork, album, key, BPM, plays, date added and folder, each with its own player so you can hear the difference. Each copy's **hot cues and memory cues** sit on its waveform like rekordbox's: click one to play from there.

- The **best copy is suggested** (your preferred file type first). **1–9** changes what you keep, **Enter** moves on.
- It **warns you** before you lose a playlist, your cues or a Crate Sort playlist, and points out cues on a copy you're removing that the one you keep doesn't have.
- **Crateful deletes nothing**: the copies to get rid of go into one playlist, `DupedTracksToDelete.m3u8`, to remove in rekordbox. Changed your mind? Undo any choice from **Crate Stats → Activity**.
- **Your dedupes** keeps count: copies deduped, how many are still in rekordbox and still on your drive, and the room they take. **Move** puts their files in one folder (`crate_move/DupedFilesToDelete`) for you to delete in Finder. It asks first whether you've removed them in rekordbox: moved before, they show there as missing.

![Crate Dedupe: hear each copy, keep the suggested FLAC, next](docs/screenshots/crate-dedupe.gif)

## Activity <sup>PRO</sup>

**Everything you've done in every tool**, with Undo where it's safe.

- Step through any **week, month or year**. Each bar is split by tool, and hovering over it shows that day's figures.
- **Look up a track** to see its full history: sorted, rated (each session's rating), found, kept in Crate Dedupe, moved.
- **Your week** and **Your month** pop up at 9am on a Monday and on the 1st of the month. You can choose weekly, every two weeks or monthly, or turn them off, in Preferences.

![Activity: week, month and year, a day's figures, and one track's history](docs/screenshots/activity.gif)

<p align="center"><img src="docs/screenshots/recap-month.png" width="380" alt="Your month in Crateful"></p>

---

## Crateful vs sorting in rekordbox

| | rekordbox | Crateful |
|---|:---:|:---:|
| One key per track, no dragging or scrolling | ✗ | ✓ |
| **Add a track to several playlists in one go** (e.g. Club + Peak Time) | ✗ | ✓ |
| One playlist of everything you kept, filled in as you go | ✗ | ✓ |
| Park unsure tracks and get taken back to them at the end | ✗ | ✓ |
| Split a dump into one playlist per BPM in one go | ✗ | ✓ |
| See how long it took and the time you saved | ✗ | ✓ |
| Check a Spotify, YouTube or SoundCloud playlist against your collection | ✗ | ✓ <sup>PRO</sup> |
| Gather a playlist's files into one folder, and put them back if you change your mind | ✗ | ✓ <sup>PRO</sup> |
| See every playlist each duplicate copy is in, before you remove one | ✗ | ✓ <sup>PRO</sup> |
| Time per 100 tracks (real sessions) | ~30 min | **~5 min** |

## Keys

<details>
<summary><b>Crate Sort</b></summary>

**Quick** (the default)

| Key | Does |
|---|---|
| 1–9, 0 | your playlists and combos: one press and on to the next track. A combo is one key for several playlists, e.g. 4 = Club + Peak Time |
| Enter | Trash |
| M | Mixed (part of a mix) |
| ↓ | Pending Decision: revisited at the end |

**Manual**

| Key | Does |
|---|---|
| 1–9, 0 | switch a playlist on or off for this track: as many as you like |
| Enter | confirm and go to the next track |
| T | Trash |
| M | Mixed (part of a mix) |
| ↓ | Pending Decision: revisited at the end |

T, M and ↓ only work while no playlist is switched on. Going back to a track (↑) keeps you on it until you press Enter.

**With a master playlist** (either mode): **Enter** keeps a track in the master playlist only, and **T** is Trash.

**Both**

| Key | Does |
|---|---|
| + | add a playlist (or **↺ Previously used** to pick ones from your other sessions) |
| ↑ | back to the last track |
| Space | play / pause |
| ← → | jump 15 s (Shift: 60 s), or click the waveform |
| N | next unsorted track |
| C | colour (RGB) waveform |

</details>

<details>
<summary><b>Crate Rate</b></summary>

| Key | Does |
|---|---|
| 1–5 | star rating (press again to clear) |
| 6–9, 0 | your tags: switch on or off, as many as you like |
| Enter | save and continue |
| ↓ | Pending Decision |
| [ ] | BPM down / up to the next whole number |
| \ | tempo back to 0 |
| T | master tempo on / off |

</details>

<details>
<summary><b>Crate Dedupe</b> <sup>PRO</sup></summary>

| Key | Does |
|---|---|
| 1–9 | tick / untick Keep on a copy (keep more than one if you like, e.g. the FLAC and one MP3) |
| Enter | done with this song, next |
| A | keep all: they aren't duplicates |
| ↓ | Pending Decision |
| ↑ | back to the last song (choosing again replaces what you picked) |
| Space | play / pause |
| ← → | jump 15 s (Shift: 60 s), or click a waveform |
| Tab | the next copy at the same point (Shift+Tab: the one before) |
| C | colour the waveforms by sound, like rekordbox (again: Crateful's colours) |
| Esc | stop for now (the song you were on stays undecided) |

</details>

## Getting results into rekordbox

Drag the `.m3u8` files from a session's `for_importing/` folder into rekordbox (or **File → Import → Import Playlist**). Tracks match your existing collection by file location, so cues, grids and ratings stay intact.

**Crate Find:** import `<name>_owned.m3u8` from the find's folder (**Show in Finder** on its results).

**Crate Move:** after a move (not a copy), rekordbox still points at the old places, so relocate them:

1. In rekordbox: **File → Display All Missing Files**.
2. Select them all and click **Relocate**.
3. rekordbox names the track it's looking for at the top of its window: find that one in its folder and choose it.
4. When it asks to use that location for the other missing files, click **Yes**.
5. Still some missing? Do steps 2 to 4 again until none are left.

Relocate is the only way that keeps your cues, beat grids and playlists: rekordbox keeps those in its own library, not in the music files, so removing the tracks and adding them again would lose them. On a big playlist, rekordbox can take a while. Crate Move shows these steps when it's done.

**Duplicates:** import `crate_dedupe/for_importing/DupedTracksToDelete.m3u8`, select all its tracks and choose **Remove from Collection**. The copies you kept stay, with their cues and playlists. Removing from the collection doesn't delete the files from your drive: export a fresh collection `.xml` for Crate Dedupe, then its **Move** puts those files in one folder, for you to delete in Finder.

## Where things are saved

Everything lives in one folder, `~/Music/crateful`, with a folder per tool (`crate_sort`, `crate_split`, `crate_rate`, `crate_find`, `crate_move`, `crate_dedupe`). Each session has its own folder, named with the date:

```
crate_sort/sessions/2026_11_03--Downloaded_Tracks/
├── for_importing/      ← drag these into rekordbox when you finish
├── your_playlists/     ← your playlists, filled in as you sort (your_ratings/ in Crate Rate)
├── basics/             ← Trash, Mixed and Pending Decision
└── rekordbox_export/   ← the playlist you started from
```

**Nothing is erased.** Delete a session, a split or a context playlist and it moves, as it is, into that tool's deleted folder (`deleted_sort_sessions`, `deleted_rate_sessions`, `deleted_split_sessions`, `deleted_context`). **Undo** on the note that appears puts it straight back; later, drag it back into place. Clear the deleted folders out whenever you like: Crate Stats keeps counting the work either way.

Crateful's own working files sit in hidden `.crateful` folders, so you never need to touch them. Updating from an older version tidies your folder into this layout once, after making a backup.

## Settings

Open **Crateful → Preferences…** in the menu bar (or press ⌘,):

- **Music folder:** where your sessions, splits and ratings are saved (`~/Music/crateful` to start with).
- **Where each track starts playing:** at the start, or further in (say 30%) to skip long intros.
- **Collection .xml:** the rekordbox collection Crate Find and Crate Dedupe use, and a reminder to export a fresh one. **Backups** shows the one in use and the one before it, with what changed, and lets you go back to the older one (and forward again); every one you've given it stays zipped in `collection_backups`.
- **Preferred file type:** which copy Crate Find and Crate Dedupe pick first.
- **Your recap** <sup>PRO</sup>: weekly, every two weeks, monthly or off.
- **Export everything / Import:** all your Crateful data in one `.zip` (never your music), to move to another Mac or keep safe.

## FAQ

**Found a bug or have an idea?**<br>
*Post it in [Discussions](https://github.com/SeanCreaney/crateful/discussions): others can see it and add to it. For anything private (like your supporter code), email dev.crateful@gmail.com. Crateful is made by one developer/DJ in their spare time, so thanks for your patience.*

**What's free and what's PRO?**<br>
*Crate Sort, Crate Split, Crate Rate and Crate Stats' overview are free, with no limits. Crate Find, Crate Move, Crate Dedupe and Crate Stats → Activity are PRO: tip £5 or more and you get them as a thank-you. Every 3rd session, free users see a short note about PRO; supporters never do.*

**How does the supporter code work?**<br>
*Tip £5 or more in one go on [Buy Me a Coffee](https://buymeacoffee.com/seancreaney) and your code is emailed to you within a few minutes. Paste it into any PRO tool's **Already have a code?** box. Each code unlocks Crateful on one Mac, for life. Changing Mac? Reply to your code email. Questions: dev.crateful@gmail.com.*

**Do I need to be online for PRO?**<br>
*Only now and then. Crateful checks your code online about once a week, and keeps working offline for up to 30 days between good checks. A week before that, a note in the sidebar tells you how many days are left, with **Check now**. After 30 days the PRO tools lock until you're online and press **Check again**. If your code has been replaced by a newer one or moved to another Mac, they say so, and what to do.*

**Does it change my music or my rekordbox library?**<br>
*Your rekordbox library: never. Nothing reaches rekordbox until you import a playlist yourself. Your music files are only read, except by **Crate Move**, which moves (or copies) a playlist's files when you ask it to, after showing you exactly what will happen. It never overwrites or deletes a file, and any move can be put back.*

**Can a track go into more than one playlist, say Club and Peak Time?**<br>
*Yes. In **Manual**, press 1 and 3, then Enter. In **Quick** (the default), make a combo once and one press of it puts the track in both and moves on.*

**What happens when I import into rekordbox? Are my old playlists affected?**<br>
*Each `.m3u8` in `for_importing/` comes in as a new playlist. Your existing playlists aren't touched, and tracks aren't duplicated: rekordbox matches them to the tracks already in your collection.*

**Do I need rekordbox?**<br>
*Not for Crate Sort, Crate Rate or Crate Move: they work with any `.m3u8` playlist. Crate Split, Crate Find and Crate Dedupe need rekordbox's exports (the `.txt` for BPMs, the collection `.xml` for Find and Dedupe).*

**I deleted a session by mistake. Is it gone?**<br>
*No. Press **Undo** on the note that appears, or later drag it from `deleted_sort_sessions` (or `deleted_rate_sessions`) back into `sessions`. Crateful never erases anything on your Mac.*

**Does Crate Dedupe delete my duplicates?**<br>
*No. The copies you don't keep go into one playlist, `DupedTracksToDelete.m3u8`, and you remove them in rekordbox yourself. **Move** then puts their files in one folder, for you to delete in Finder.*

**Which playlists can Crate Find read?**<br>
*Public (or unlisted) playlists from **Spotify** (playlists and albums), **YouTube** and YouTube Music, and **SoundCloud** sets. Spotify only shares the first 100 tracks of a playlist, so split a longer one or paste the rest. Lists private to your account (like Liked videos) can't be read: copy the tracks and use **Paste a list**.*

**Is my library uploaded anywhere?**<br>
*No. Crateful runs on your Mac and never sends anything about your library. It goes online to check for a new version (and download it when you press Update now), to read a small status file from this repository (this counts how many times each version is opened, and, from 2.5.0, how many copies are in use, using a random number Crateful makes for itself that isn't linked to you, your Mac or your music), to read a playlist's public page when you give Crate Find a link, and, if you unlock PRO, to check your supporter code (the code and an anonymous id for your Mac, nothing else). See the [privacy policy](https://crateful-codes.dev-crateful.workers.dev/privacy).*

**My music lives on an external drive. Does that work?**<br>
*Yes. Crateful plays each track from wherever the playlist says it is. Just have the drive plugged in while you sort.*

**How do I update?**<br>
*From 2.4.2, when there's a new version a note appears in the sidebar. Press **Update now**: Crateful downloads it, checks it really came from this repository, installs it and restarts. The old version goes to your Bin. Your sessions and your PRO unlock are kept.<br>On a version before 2.4.2, download the latest once and drag it into Applications, replacing the old one. After that, updates are one click. (Crateful has to be in Applications to update itself.)*

**Which audio formats play?**<br>
*MP3, WAV, AIFF, FLAC and M4A/AAC. Video files in a playlist are left out and listed in `~/Music/crateful/unplayable_tracks/`. On Windows, AIFF and ALAC can't be played, so Crate Sort and Crate Rate leave them out too (Crate Split, Find, Move and Dedupe handle them as normal).*

**Is there a Windows version?**<br>
*Yes, in beta, for Windows 10 and 11: every tool, with Update now. It's new, so tell us how it goes ([Discussions](https://github.com/SeanCreaney/crateful/discussions) or Help → Report a Bug).*

**Why does macOS warn me the first time I open it?**<br>
*Crateful isn't sold through Apple, so it isn't signed with a paid Apple developer account. Use **Open Anyway** (see Get started) once. Only download it from this repository's Releases.*

**Does it work with Serato, Traktor or Engine DJ?**<br>
*Crate Sort, Crate Rate and Crate Move use plain `.m3u8` playlists, so they should. Crate Split, Crate Find and Crate Dedupe read rekordbox's own exports. Not tested yet: feedback welcome.*

## Disclaimer

Crateful is an independent project and isn't affiliated with or endorsed by AlphaTheta or Pioneer DJ. rekordbox is a trademark of AlphaTheta Corporation. Nor is it affiliated with Spotify, YouTube or SoundCloud; Crate Find only reads playlists you could open in a browser. Provided as is, without warranty. Only download Crateful from this repository's Releases.

<div align="center">
<br>

<a href="https://buymeacoffee.com/seancreaney"><img alt="Support Crateful" src="https://img.shields.io/badge/Support%20Crateful-ffb020?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>

<br><br>
<sub>A Lucky Cat Collective Creation</sub>
<br>
<sub><sub>ssentif eht ssentiw</sub></sub>
</div>
