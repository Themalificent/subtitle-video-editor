# Subtitle burner 3.7: jump between chosen lines, sharp subtitles, tweet text in one line per group

## The goal (user, 2026-12-17, their words)
1. "A 'jump to previous/next of the group of subs selected' otherwise i have to keep scrolling manually to each sub to edit it which can take a while (figure out how)"
2. "Also I understand that the video can come out a bit blurry but the subs really shouldn't."
3. "When copying tweet text, only put space break between groups of tweets otherwise it looks off and I have to manually delete them to make them into one line, which takes a long time." Their paste into their notes came out like this:

```
🐰 Since phones have video calls now,
I thought smells coming out of TVs
and stuff like that would exist too,
but we still don't have that.
🐰 I think the fans would like it here.
Since my fans seem to like drinking...
I always see the food photos
that fans post.
They always seem to eat dishes
that pair with alcohol.
You take photos holding up
a photocard like this, right?
It definitely gives the vibe
that they're having drinks.
```

What they want instead: each group is one line of text (words joined by single spaces), and a blank line only between groups.

## What finished means
- Jumping: with a set of subtitle lines chosen (work out which set the user means from the app: the lines ticked to keep, or whatever selection the editor offers), Previous and Next controls move straight to the chosen line before or after the current one, scroll it into view and put it ready to edit, on a phone screen, with no manual scrolling. At the first or last chosen line it says so or wraps; pick one and say why.
- Sharp subtitles: in a burned video, subtitle text is as crisp as the same text drawn at the output size, at every crop and output size the app offers, while the picture itself may stay as it is. Prove it with numbers from real burned frames (an edge sharpness or similar measure of the subtitle area, before and after), and with a zoomed picture of one subtitle before and after.
- Tweet text: copied text has one line per group and a blank line between groups only; no line breaks inside a group, no doubled spaces. Work out from the app and the example what a group is (Gemini blocks, speaker marks like 🐰, or both). The 280 count stays right for the joined text. Plain subtitles with no groups behave as before.
- Proof: your own tests for the three changes; the existing tests in `D:\Projects\subtitle-burner-testkit` that cover the editor, the burn and the tweet text; one check that a session saved by 3.6 (with no new data) opens and burns as before. Nothing beyond that. The whole suite runs only on the user's word.
- How it will be used: on the user's Android phone, installed from the web address, in portrait. They tick lines, jump, edit, untick one mid-way, burn, refresh the page and come back later to an old session, paste Gemini text with and without blocks, and copy tweet text per clip and for everything. The run may hand the finished version to a fresh session of its own to use it and try to break it; whether and when is its choice.
- Measure the finished version on the S22 in Chrome: page open time and one burn of `media/G_blocks.mp4` (time taken), against 3.6.
- Landing: bump the version to 3.7, merge into `main` and push to GitHub. That publishes the live site at https://themalificent.github.io/subtitle-video-editor/ within minutes; check the live page serves 3.7. All the proof above passes first.

## Where this comes from
- App: `D:\Projects\Subtitle Burner` (git, `main` = the live site, one file `index.html` plus `sw.js`, `manifest.webmanifest`, icons). `PUBLISHING.md` describes the user's old manual publishing from a laptop folder; pushing from this folder does the same.
- `D:\Projects\subtitle-burner-testkit`: `serve.py`, test videos and Gemini sample in `media/`, the 3.4 test harness (`media/harness-3.4.js`), `results-3.4.md`, and `subtitle-burner-technical-description.md` (how 3.3 works: input, timing, clips, the burn). Outside git on purpose (90 MB of video).
- The repo's `CLAUDE.md` asks for a separate planner session on Opus. That route is retired (user, 2026-12-15): this run plans its own work.

## Limits
- Keep the app one self-contained page that works offline once installed: the user installs it on the phone from the web address and uses it without internet.
- Sessions and settings saved by earlier versions in the phone's browser keep working: the user's work lives there.

## Facts you cannot see
- The user's phone is Android; they open the web address in the phone browser and "install" it after each update (user, 2026-11-12).
- `sw.js` serves the cached copy first and refreshes it in the background, so a new version shows on the second open after publishing.
- The S22 is reachable from the distro now (`adb -P 5038 devices` listed R5CT70MEEGK at 12:3x on 2026-12-17).

## How the result is judged
The user tries it on their phone with a real clip: jumps through ticked lines without scrolling, burns, looks at the subtitles up close, and pastes copied tweet text into their notes.

## Your final message
Plain words for a non-programmer: what changed, what you checked and how (with the sharpness numbers and S22 timings), what you could not check, the `LANDED: merge <sha>` line, and how to go back to 3.6. Write one line per real decision as you work (what and why).
