<div align="center">

<a href="https://github.com/stevensun1005/ulti360-downloads/releases"><img src="assets/banner-en.png" alt="ulti360: one 360° camera on the sideline, a broadcast-style video of every match" width="100%"></a>

[![Release](https://img.shields.io/github/v/release/stevensun1005/ulti360-downloads?include_prereleases&sort=semver&display_name=tag&label=release&color=78d6b3)](https://github.com/stevensun1005/ulti360-downloads/releases)
[![Windows](https://img.shields.io/badge/Windows-x64-0078D6?logo=windows&logoColor=white)](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-Windows.zip)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-111111?logo=apple&logoColor=white)](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-macOS-arm64.zip)
[![Local](https://img.shields.io/badge/processing-100%25%20local-2ea44f)](#faq)
[![Language](https://img.shields.io/badge/UI-English%20%7C%20中文-555)](#faq)

<h3>
  <a href="https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-Windows.zip">⬇️ Download for Windows</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-macOS-arm64.zip">⬇️ Download for Mac</a>
</h3>

[**First match in 4 steps →**](#first-match) · [**Install notes →**](#download) · [FAQ](#faq) · [Where it is heading](#roadmap) · **English** · [中文](README.zh-CN.md)

</div>

---

After a day of games, someone always has to look after the camera. Even with a 360° camera on the sideline, you come home to a memory card full of `.OSV` clips: every frame is two fisheye circles, nothing tells you which clips belong to which game, and finding how that point got broken means scrubbing through one clip after another.

**ulti360** is a desktop app made for exactly this footage. Import a whole day of DJI 360 clips, click where each match starts, and you get one ordinary 16:9 video per match that follows the players, with the score, the clock and a goal animation on screen. It all runs on your own computer: no account is needed, and nothing is uploaded unless you choose to send a match file to UltiZ.

## Real exports

| [![A real ulti360 export: the camera follows play and the scoreboard animates a goal](assets/demo.webp)](assets/demo.webp) | [![The raw 360° lens next to the ulti360 16:9 export at the same moment](assets/before-after.jpg)](assets/before-after.jpg) |
| :--- | :--- |
| **A real export, unedited**<br>ulti360 framed the 360° footage, followed play and added the scoreboard and the goal animation. | **Same moment, before and after**<br>Left: the camera's raw 360° lens. Right: the 16:9 export. |

## What it does

### Framing: one camera, the whole game in view

- One raised 360° camera, fixed near the middle of a sideline, sees the whole field. No camera operator.
- The app finds the people on the field and pans a steady 16:9 view to follow where they are and how they move, with no dizzy zooming.
- It follows players, not the disc: it never detects the disc itself, and still keeps the point in frame.
- **Natural wide** at 100° is the default; 120° shows more, 60–90° gives tighter views, and **Linear perspective** is there too. The angle you pick stays fixed for the whole export.
- Before exporting you can check three still 16:9 previews, **Center**, **Left** and **Right**, made with the export engine's own projection.

### Matches: a whole day of footage, one video per match

- Import up to 200 `.OSV` clips at once. They sort by the `00xx` number at the end of the filename, whatever order you picked them in.
- Click the first filename of each match to mark its start. Markers on `0001`, `0004` and `0008` make `0001–0003`, `0004–0007` and `0008–last`.
- When a match's first clip is at least 2:01 long, the first two minutes are skipped by default for tripod setup; set **Trim start** to `00:00:00` to keep them.
- Two matches in one file? **Split into two matches** at an offset; the later match does not lose another two minutes.
- If the camera's numbering started over, use **Top**, ↑ and ↓ to restore the order you filmed in.
- Duplicate clip numbers block export, and overlapping recording times need your confirmation after you look at the clips.

### Field: a few clicks to show it where the field is

- On the lens that faces the game (usually the rear lens, the default), click 3–50 points around the field. Keep players' feet inside; leave spectators, benches and neighbouring fields outside where you can.
- Fix mistakes with **Undo point** or **Redraw**.
- A region you checked can be reused at the same camera position, but look at it for every match; redraw after moving the camera, changing lens or changing the trim start.
- Optional **Field calibration**: click the four corners and the two end-zone lines in order, and the export carries field positions in metres.

![ulti360 workspace: media library, field drawing on the 360° lens, inspector and match timeline](assets/workspace.png)

<sub>The workspace: the media library marks where each match starts, the field is drawn on the 360° lens, the inspector sets range and lens, and the match timeline runs along the bottom.</sub>

### Score: a broadcast-style scoreboard that shows only goals you confirmed

- Turn on the overlay in **Score** and enter both team names (up to 20 Latin characters each). The video shows team names, the score, a match clock and a goal animation.
- **Goal review**: enter a time, choose **Show stills** to see eight whole-field panoramas around it, pick the one where the point is scored and press A or B. ← / → move between stills; ±2 s and ±10 s step the time.
- **Analyze score suggestions** lists likely goals from player movement. **View** opens one in Goal review; then add it for A, for B, or mark it **Not a goal**. During analysis A is light jerseys and B is dark.
- The **Goal list** shows the running score, switches a goal's team and removes entries; every goal also appears as a coloured tick on the match timeline.
- If you know the official final score, enter it to check how many goals you have.
- The clock starts at the estimated opening pull (or an offset you type) and runs continuously, timeouts included; when the opening pull is not visible it shows `--:--`.

Already kept score on paper or somewhere else? Use **Edit as text**, one goal per line, timed from 00:00 of the trimmed export:

```text
04:31 A
09:02 B
13:47 A
```

![Goal review with suggested goals, the goal list and goal marks on the timeline](assets/goal-review.png)

<sub>Goal review: eight whole-field stills across the middle, suggested goals and the goal list on the right, confirmed goals marked on the timeline.</sub>

### Export: one MP4 per match, ready to upload

- Pick a folder on your computer. Matches export one after another, with progress and **Cancel** always visible.
- Each match gets an MP4, a companion JSON, the video's camera path (`.camera.json`) and an UltiZ match file (`.ultiz.json`) holding the confirmed points, scoring teams and clock, ready for UltiZ, the team stats app. With **Analyse while exporting** on (the default), the match file also carries player tracks and suggested pulls, turnovers and goals; see [What's new](#whats-new).
- 1920 × 1080 at 25 fps by default; 720p, 2K (2560 × 1440), 4K (3840 × 2160) and 50 fps are available. Every video has a small ulti360 watermark in the lower-right corner.
- Source audio comes along as AAC when there is any.
- Encoding: on Windows, **Auto** currently uses x264; on Apple Silicon it tries HEVC VideoToolbox, then H.264 VideoToolbox, then x264. The encoder actually used is written in the result and the JSON.
- For a quick look, set **Projection quality** to **Fast** and export a short stretch.

### Local: your footage stays with you

- Everything is processed on your computer, and your footage is never uploaded. Exporting needs no account and no internet; the match file and player tracks go to UltiZ only when you sign in under **Send to UltiZ** and click upload.
- Windows has a GPU path (ONNX Runtime DirectML); on Mac, person detection uses Core ML.
- The interface comes in English and 中文.
- Clips on a mapped network drive (NAS) keep their correct durations.
- Videos, images and data you export with ulti360 belong to you.

## <a id="whats-new"></a>What's new in 0.14

- **Analyse while exporting** (Export tab, on by default, experimental). The match file also gets each player's position over time, in metres and without names (in a `.tracks.bin` beside it), and each point's suggested pull, turnovers and goal, for you to confirm or reject in UltiZ. Players are split into two teams by shirt colour; when the colours cannot be told apart, the team is left empty rather than guessed. Choose the players per side there. Before you start, the tab shows the extra time: about 11 seconds per minute of video, or 17 minutes for a 90-minute match, measured on a desktop graphics card (AMD RX 7800 XT); more without one.
- It also works without **Field calibration**: the camera is calibrated from the people standing on the field and the field is placed from the pull line-ups, to within a few metres.
- **Send to UltiZ** (Export tab, optional). Sign in with an UltiZ account, choose the team and the game, and upload the match file and the player tracks with one click. The password is never saved, and only `https://` servers are accepted (or UltiZ running on your own computer). Exporting never depends on it.
- **Write a 360 review video** (turned on under **Send to UltiZ**) and **Log in UltiZ**. With it on, the export also writes a `.360.mp4`, the field band of the lens on the MP4's clock; **Log in UltiZ** opens UltiZ's film review beside it, so stats are logged from the whole field.
- **Keep a small copy of the field lens** (off by default): a `.lens.mp4` of about 4–6 GB per 90 minutes, so the match can be analysed again without the OSV.
- **Label by hand** (header button). Go through one of your own videos person by person (playing or not, team, number) and mark where the disc is and who holds it. Preparing the video runs on your computer with the app's own person detector. Answers are saved beside the video in a `.labels.jsonl` file and never uploaded. They are training and test data for the research below; the export does not use them.
- **One colour palette.** Two fixed team colours whatever the jerseys are: pink for A (light) and light blue for B (dark). Yellow means only "team uncertain", grey is off court, and red is kept for the disc. The goal buttons, the timeline ticks and the scoreboard's goal accents use them. Label by hand and the research overlay videos draw people with thin boxes in these colours (1 px at 720p, at most 2 px at 1080p); exported match videos draw no person or disc boxes.
- The lens choice names the camera's sides: **Rear lens · video stream 1** (the default; it faced the game in every file measured) and **Front lens · video stream 0**.

**Added after 0.14.0**, in the current download:

- **After a goal, the next point starts with** (Export tab): **Auto** (speed points for 4 per side or a field under 60 m), **Speed point** or **Pull**. Speed points are read from pauses in play. They have only been tested on synthetic games, so the goals they find are not written to the match file yet; in Goal review each stop is a clue to view and add with +A or +B.
- **Sign out** also ends this computer's sign-in on UltiZ, so a copy of the tokens stops working; the account's other devices stay signed in. Sign-in names the computer "Ulti360 · Windows" or "Ulti360 · macOS" in the list of signed-in devices on UltiZ's Account page.
- Match file fixes. People the analysis marks as off the field (bench, coaches, spectators) keep that mark in the match file, so UltiZ no longer draws them as players. In **Log in UltiZ**, a click on the 360 footage sets a stat's field spot only when the field is placed (a clicked calibration, or a field fitted from the pull line-ups and trusted). If UltiZ refuses a match's player tracks, the app shows UltiZ's reason, and the match file still uploads.
- The Windows 0.14.0 package was built before Label by hand and the colour palette were added; the current Windows download has both.

Every version and its files are on the [Releases](https://github.com/stevensun1005/ulti360-downloads/releases) page; the notes for the 0.12.0 Beta 2 FFmpeg distribution repair are in [RELEASE-NOTES.md](RELEASE-NOTES.md).

## <a id="first-match"></a>Your first match in 4 steps

| Step | What you do |
|---|---|
| **1. Import** | Drop in the day's `.OSV` clips. They sort themselves by clip number. |
| **2. Mark matches** | Click the first clip of each match. The first two minutes are trimmed for tripod setup. |
| **3. Draw the field** | Click around the field on the lens that faces the game, then preview the 16:9 view. |
| **4. Export** | Pick a folder. Each match becomes its own MP4, ready for YouTube. |

## <a id="download"></a>Download and install

### System requirements

- **Windows**: x64.
- **Mac**: Apple Silicon, macOS 13 or later. Intel Macs are not supported.
- **Camera**: a DJI 360 camera that records dual-lens `.OSV` files.
- **Disk**: copy the day's original clips to a local disk, and choose an output folder with room for the MP4s and temporary render files. Keep the originals until you have checked the exports.
- No Python, Node or FFmpeg install is needed.

### Download

| Platform | Version | Download | Install |
|---|---|---|---|
| **Windows** x64 | 0.14.1 Beta | [**ulti360-Windows.zip**](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-Windows.zip) | Extract the whole folder and open `ulti360.exe`. Keep `resources` beside it. |
| **Mac** Apple Silicon, macOS 13+ | 0.14.1 Beta | [**ulti360-macOS-arm64.zip**](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-macOS-arm64.zip) | Extract and move `ulti360.app` to `/Applications`. |

### First launch

- Both apps are the same 0.14.1 release, built from the same source.
- Download the app ZIP from the table, not GitHub's "Source code" archive, which holds only this page. ZIPs in a Release whose names contain `corresponding-source` hold third-party source code; they are not the app either.
- **Check the download** (optional): each app ZIP has a `.sha256` file beside it in the Release ([Windows](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-Windows.zip.sha256), [Mac](https://github.com/stevensun1005/ulti360-downloads/releases/download/v0.14.1-beta.1/ulti360-macOS-arm64.zip.sha256)). Run `certutil -hashfile ulti360-Windows.zip SHA256` (Windows) or `shasum -a 256 ulti360-macOS-arm64.zip` (Mac) in the download folder; the hash it prints must match the one in the `.sha256` file.
- **Mac**: the app is ad-hoc signed, not notarized. If macOS blocks it, follow [Apple's steps for opening an app](https://support.apple.com/en-ca/102445). Keep the app on a local disk, not an iCloud-synced Desktop, a camera card or a network share.
- **Windows**: Windows may show a download warning for a new app.

## Filming tips

- **Go high.** Raise the camera as high as you safely can near midfield. Height means fewer hidden players.
- **Start before the pull.** The first two minutes of a match are trimmed by default; set **Trim start** to `00:00:00` to keep them.
- **Keep the camera still.** After it moves, tilts, changes lens or changes position, draw the field again.
- **Contrasting jerseys** help score suggestions tell the teams apart: A is light, B is dark.
- **Try a short export first** to check coverage, sharpness and sound.

## Why the score never guesses

- Suggested goals never count on their own. Only goals you confirm in Goal review appear on the scoreboard.
- Player tracks and suggested pulls, turnovers and goals in the match file are suggestions with no names. UltiZ never turns them into a player's goals, assists or turnovers. It does work out auto points from the match file: from the goals you confirmed in Goal review, or from the suggested goals when there are none. Auto points are marked auto, one tap leaves them all out of the stats, and AI reports never use them. If tracking or event detection fails, the video still exports.
- Suggested events have been measured on the two halves of one real game so far: pulls 7 of 7, and goals 5 of 5 in points with a pull before and after; turnovers 7 of 9 on the half they were tuned on, but only 1 of 5 within 8 s on the other half, so treat turnovers as places to look.
- Replacing a game's existing match file in UltiZ takes a second click. An upload never changes the points of a game in which a person logged or confirmed a point in UltiZ, and logging a point by hand there replaces the game's unconfirmed auto points.
- The app cannot see the disc or judge a legal catch, so the final score is always the one you reviewed.
- Clips are joined end to end; time that was not recorded is not filled in.
- Changing the clip order or which clips make up a match clears old score suggestions and goal times, and they need analysing and reviewing again.
- Duplicate clip numbers block export; overlapping recording times need your confirmation, and confirming does not quietly remove the overlapping seconds.
- The clock is continuous elapsed time, timeouts included; when the opening pull is not visible it shows `--:--` instead of guessing.
- Natural wide reduces stretching at the edges, but it cannot add detail the lens did not record, and neither can a 4K export.
- The encoder actually used, and any fallback, is written in the export result and the JSON.
- This is a beta: full-match and all-day validation of the current version is still in progress.

## <a id="faq"></a>FAQ

<details>
<summary>Which cameras work?</summary>

DJI 360 cameras that record dual-lens `.OSV` files. Mount the camera raised and fixed near the middle of a sideline. Other cameras, such as a phone or an ordinary camera on the sideline, are planned but not in the app yet: see [Where it is heading](#roadmap).

</details>

<details>
<summary>Is the score automatic?</summary>

ulti360 *suggests* goals from player movement, and you confirm each one in Goal review before it appears on screen. It cannot see the disc or judge a legal catch, so the final score is always the one you reviewed.

</details>

<details>
<summary>Does it track the disc?</summary>

No. The view follows where the players are and how they move, which keeps the play in frame without seeing the disc itself. Disc detection is still research (see [Research, not in the app yet](#research)) and is not in the app.

</details>

<details>
<summary>Do I need the internet or an account?</summary>

No. Video processing runs entirely on your computer, and your footage is never uploaded. An UltiZ account and a connection are needed only if you choose to send a match file to UltiZ or log stats in UltiZ.

</details>

<details>
<summary>What output can I get?</summary>

1080p by default, plus 720p, 2K and 4K, at 25 or 50 fps. Each export has a small ulti360 watermark in the corner.

</details>

<details>
<summary>Does it run on an Intel Mac?</summary>

No. The Mac app needs Apple Silicon and macOS 13 or later.

</details>

<details>
<summary>Can I use it for my club or for paid work?</summary>

Yes, from 0.13 on: the [ulti360 License](LICENSE-ulti360.md) allows any use of official releases, including commercial. Redistribution (other than sharing an unmodified official package), modification and removing the watermark need permission. 0.12.0 and earlier keep [PolyForm Noncommercial](LICENSE.md).

</details>

<details>
<summary>Where do I report a problem?</summary>

[Open an issue](https://github.com/stevensun1005/ulti360-downloads/issues) with the app version, your OS/chip, the error text, and clip numbers. Logs are at `%APPDATA%\ulti360\logs\ulti360.jsonl` (Windows) or `~/Library/Application Support/ulti360/logs/ulti360.jsonl` (Mac). Check them for paths or team names before sharing, and never post private footage.

</details>

## <a id="roadmap"></a>Where it is heading

ulti360 started as a tool for one 360° camera on the sideline. This is where it is going. These are plans, not promises: **none of the new uses or steps below is in the app or in UltiZ yet.** The rules in the last point already hold today and will not change.

- **For every team that records its own games.** That can be a 360° camera as today, or a phone or an ordinary camera on the sideline, fixed or panning, indoors or outdoors. The plan is for the app to open any video, such as a phone's MP4, not only a day of 360° clips.
- **For livestreamed and broadcast games, to study other teams.** See how a team plays (its offensive sets, what it runs right after the pull, its defences, who its main handlers are, where the disc goes) and prepare for an opponent before you meet. The match file for a game between two other teams would go to your team's UltiZ, filed under the team you are studying, and never count among your own games or in your team's stats. The other teams' players are known only by their numbers, and what you scout stays private to your team.
- **What the app has to learn to see, one step at a time.** First, find the disc in every frame. Then find the field's lines and corners in every frame, so positions become metres on the field even when the camera pans or zooms (drawing the field by hand stays as the fallback and the check). Then every pass: who threw to whom, from where to where, and how it ended. Finally, recognise each player through the whole game. Each step is tested on games the app has never seen, separately for each kind of video (360°, a phone or ordinary camera, broadcast), and the next step starts only after that. The first step, finding the disc, is in progress.
- **What does not change.** Anything the app finds is a suggestion until you confirm it, and it never turns into a player's stats on its own (the auto points described above stay marked auto). Processing stays on your computer, and ulti360 uploads no video. Analysing a game you can watch, on your own computer, for your own team's preparation, is not the same as using it to train ulti360's models. The models that go into the app are trained only on footage whose owner allows it; the research models further down learned from other people's games and are not used in the app.

## <a id="research"></a>Research, not in the app yet

These are things we have built and measured in research. They came before the step-by-step plan above; the disc detector now in progress for its first step is a new one and does not use these research weights. **None of them is in the app you can download today:** the app does not detect the disc, read numbers or identify players, and the exported score still uses only the goals you confirmed. Unless an item says otherwise, the figures come from other people's games that were not used for training; they are research results, not the app's accuracy. None of them has been measured on our own camera's footage yet; **Label by hand** in the app collects the labels for that.

- **Jersey numbers read from video.** 16 small windows are cut from each person box; a read counts when at least 3 windows agree on the same 1-2 digit number at confidence 0.9 or more, and a person needs 2 agreeing reads before the number counts. On the indoor benchmark (81 readable numbers, 27 players) it read 36 right and 1 wrong and named 18 players; the more conservative rule (confidence 0.99) read 28 right and 0 wrong and named 16 players. On 211 readable crops from other games: 107 right, 5 wrong, plus 7 false reads where there was no number. Players with no number get a steady letter label (such as "Light B"); a letter can move between teammates, a number never does.
- **The disc, and who has it.** On broadcasts it had not seen, at threshold 0.5, it finds about 55% of the discs at about 51% precision. About half the discs are still missed, and the "who has the disc" label is built on it, so that is not reliable either. It has not been run on 360 footage yet.
- **Goals marked without a scoreboard.** Only the disc and the players are used. A catch, then the disc stays dead (held still or set down, no throws) for at least 8 seconds while players walk: the goal is marked at the catch, and the team that held the disc is the scoring team. On a 15.5-minute broadcast of another game (panning camera; the on-screen score used only as the answer key, never as input) it found 8 of 12 real goals and got the scoring team right on 6 of those 8. It missed 4, and made 1 false mark (probably one of the missed goals, marked 9 seconds late). Marks fell 0.3 to 8 seconds before the score changed (median 2.7 s) and 1-3 seconds after the catch seen by eye. On a 2-minute clip inside it, both goals were found, with no misses and no false goals. The limit is the disc detector: a goal where the disc was never seen is missed. This is one stretch, a small sample, and every goal would still need a person to confirm it. It is also not a held-out result: the disc detector was trained on frames of the same broadcast, some inside the scored 15.5 minutes, and the rules were tuned on the 2-minute clip inside it, so expect less on a game it has not seen.
- **Field drawn by hand for 360 recordings.** The app already lets you draw the field by hand (see Field above). For 360 recordings we do not do automatic floor-line detection (we tried it and it picked up wrong lines). The plan is to use your hand-drawn field to decide who is on court when telling players apart; that step is only planned and not built yet.

## Research models

The three models behind this research (a disc detector, a jersey-number reader and a person re-identification embedding) are published as a **pre-release** at the [indoor-models-2026-11-22 release](https://github.com/stevensun1005/ulti360-downloads/releases/tag/indoor-models-2026-11-22). They are research weights only, and **the app does not use them**. They were fine-tuned on other people's public indoor ultimate game videos; those videos, frames and labels are not distributed. The disc and number weights start from Apache-2.0 models; the re-identification weights start from pre-trained weights that allow non-commercial research only, so they are for non-commercial research only. All three were trained on third-party videos; for commercial use, retrain on your own footage. On games it had not seen, the re-identification embedding's most similar other crop is the same person 83.7% of the time (76.2% for the original model), so use it only to suggest, because merging automatically makes too many wrong merges. Full benchmarks and licences: [MODELS.en.md](https://github.com/stevensun1005/ulti360-downloads/releases/download/indoor-models-2026-11-22/MODELS.en.md).

## Development and verification

The app's own source code is not public. What this repository does publish is the build recipe and source records for the FFmpeg that ships with it, so anyone can rebuild that FFmpeg:

```bash
# From this repository's root: rebuild the export FFmpeg 7.1 + x264
bash ffmpeg/build.sh windows   # Windows: MSYS2 UCRT64 GCC, make, pkgconf, NASM, Python
bash ffmpeg/build.sh macos     # Apple Silicon: Xcode command-line tools

# From a Release's ffmpeg-corresponding-source ZIP: extract it, then from its root
bash build/build.sh <platform>
```

- `ffmpeg/sources.json` locks FFmpeg 7.1 and x264 to source archives and SHA-256 values; x264 is the only external library enabled, and autodetection and network input are off.
- The build inspects runtime imports and rejects untracked non-system libraries; each platform produces a binary ZIP, a corresponding-source ZIP, a manifest and checksums.
- Source and binary hashes identify the delivered pair; byte-identical reproduction across different compilers or signatures is not claimed.
- For the FFmpeg libraries used by Electron playback and OpenCV video reading, see [runtime-sources](runtime-sources/README.md); to rebuild the Mac libraries, extract the runtime corresponding-source ZIP, copy its archives/ files to runtime-build/archives/, then run `python build/build.py` (native Apple Silicon, Python 3.13, Xcode command-line tools).
- Before an app release is published, the packaged engine on each platform must pass a real test: a synthetic dual-lens OSV exported to a 25-frame 720p H.264/AAC MP4, followed by a full decode. The Release's `distribution-windows.json` and `distribution-macos.json` record the result, the app and FFmpeg hashes and the source commit; the release goes public only when both packages were built from the same source.
- Functional, signing and source-delivery checks are not a legal certification, nor a measure of match-recognition accuracy.

Details: [ffmpeg/README.md](ffmpeg/README.md).

## Licence and third-party software

- **ulti360 0.13 and later**: [ulti360 License](LICENSE-ulti360.md). Official releases may be used for any purpose, including commercial; redistribution (other than sharing an unmodified official package), modification and removing the watermark need permission. The videos and data you export are yours.
- **0.12.0 and earlier**: [PolyForm Noncommercial 1.0.0](LICENSE.md). Anyone who received those releases keeps the rights that licence gave them.
- **Third-party components**: FFmpeg, x264, Electron, OpenCV, ONNX Runtime and YOLOX keep their own terms, and the ulti360 License does not limit the rights those licences give you. The full list is in the [third-party notices](THIRD-PARTY.md).

### FFmpeg corresponding source

- The export FFmpeg 7.1-ulti360.1 and x264 are licensed under GPL-2.0-or-later and run as a separate process. Every Release includes a platform-specific **ffmpeg-corresponding-source** ZIP beside the app ZIP: the exact source archives, their SHA-256 values, the licence texts, the configure command, build scripts, and compiler and dependency records.
- The raw FFmpeg binaries and their build manifests are also attached to the 0.12.0 Beta 2 release on the [Releases](https://github.com/stevensun1005/ulti360-downloads/releases) page, and the [public build recipes](https://github.com/stevensun1005/ulti360-downloads/tree/main/ffmpeg) document reproduction. Inside the app, `resources/licenses/ffmpeg-ulti360/source-manifest.json` links the shipped executable to its corresponding source.
- Source for the FFmpeg libraries used by Electron playback and OpenCV video reading is in **runtime-ffmpeg-corresponding-source-1.zip**, included with the app Release; the 0.12.0 Beta 2 release also holds the Mac LGPL libraries and the pinned Chromium source archives. On Mac, OpenCV uses our own LGPL-2.1-or-later FFmpeg 7.1.1 shared libraries, with no optional external codecs.
- LGPL libraries can be replaced at their original paths, and you may reverse engineer the application as necessary to debug your modifications to those libraries; the project licence does not restrict that right. A modified Mac app must be re-signed locally, and original notices and the applicable library licences must be kept.

Original match footage is not included with the project; video processing runs locally. This project does not imply an affiliation with DJI, Blackmagic Design or Megvii.
