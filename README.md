# DrumCoach

**What should you practice tomorrow?** DrumCoach listens to your electronic kit over MIDI, marks each hit on the chart and uses your playing history to suggest the next exercise and tempo. Free for Apple silicon Macs. No account or subscription.

<p>
  <a href="https://github.com/meolsen/drumcoach/releases/latest/download/DrumCoach-mac-arm64.dmg">
    <img src="download-mac.svg" alt="Download DrumCoach for macOS" width="280" height="64">
  </a>
</p>

Version 1.37.0 · free · for Macs with Apple silicon (M1 or later) ·
signed with Developer ID and notarized by Apple · [all versions](https://github.com/meolsen/drumcoach/releases)

## What changed since last week?

Open **Coach → Weekly teacher’s report**. Compare weeks, see how your last assignment held up at the same tempo, and preview a practice built around what still needs work. The report separates your lesson grades from observations made while playing with music.

![Illustrative weekly report showing a smaller hand–kick gap and a practice goal](weekly-example.svg)

## Play along with your music

Choose **Practice → Play Along → Start listening**, then switch to your favorite music player. Return to **Finish & review**. DrumCoach hears your kit over MIDI only. It can tell you when your cymbal tends to land before your kick. It can’t tell whether you played the right notes for the song.

* Hear the steadiest passage and the one with the most variation. Slow the replay to 75% and listen for where the groove changes.
* Give takes the same name to compare backbeats with similar spacing. Takes stay on your Mac and never affect lesson grades.
* When a pattern stands out, choose **Use in my next 20 minutes** to test it against a written part.

In a lesson, **Hear the difference** plays the written bar and your hits separately. **Tempo profile** shows where the kick and hi-hat start to pull apart as you speed up.

![DrumCoach after a run](img/overview.png)

## Try a 20-minute practice

Choose **Practice → Today’s practice → 20 min practice**. Preview the steps and press Start when you’re ready. With enough history, Coach can pick a specific skill. Here’s how a session might go.

* **Check the part.** Play snare sixteenths with the hi-hat pedal at 70 bpm. A 94% overall grade can include eight late pedal strokes. See the foot separately, including how many notes you missed.
* **Use it in a groove.** Work on the motion, take it into a song, then check the same part at 70 bpm. Compare your first, latest and best attempts. Two consecutive passes that meet the goal can earn a 5 bpm increase next time.
* **Come back tomorrow.** Open the practice journal to see the session report and add your own notes. If yesterday’s groove needed work, take a Cold Check before warming up.

### How Coach adapts

Recent form compares matching conditions, including tempo and timing window. Each comparable practice day gets half the weight of a day one week newer. Trend arrows need evidence from at least three comparable days. Open the weekly teacher’s report to compare weeks or pick up after time away.

## More ways to practice

- **280 lessons** in five strands: rudiments and hand studies, feet and
  independence drills, grooves, fills, and whole songs, in five levels from first week to advanced.
- **Build it up.** Any lesson that will not come together can be played in smaller steps:
  a groove one layer at a time (hi-hat, then snare, then the bass drum a note at a time), a
  rudiment one piece at a time.
- **Grades every hit.** A green ring is on time, a yellow ring is early or
  late and shows which, a red note was missed, a blue ring is a stray hit.
  Each bar gets its own score.
- **Search.** Type "open hat", "ghost notes", "7/8" or "four on the floor" and it finds
  the lessons that have it.
- **Free play.** Just you and the click: play anything and see how tightly you hold the
  tempo, including with the click dropping out.
- **Works with your kit.** A picture of a kit to hit and confirm, for three pieces or ten.
- **Tells you where to play.** Four bands, Beginner to Advanced. The app
  recommends one from what you have mastered and suggests moving up when you
  are ready.
- **Coaches.** After each run: your score, the one thing most worth working
  on, and whether to go faster, again or slower. Coach tips go into detail.
- **Drills.** Drag across bars or choose From and Through. Raise the tempo after clean passes,
  drop the click out for a few bars, or climb a tempo ladder to find your top
  clean tempo.
- **Keeps your history** for every lesson, and can print a graded run as a PDF.
- **Private.** Your scores and notes stay on your Mac. DrumCoach connects to GitHub for updates.

![The results card after a run](img/results.png)

## What you need

- A Mac with Apple silicon (M1 or later).
- An electronic drum kit that sends MIDI over USB or Bluetooth. Without a kit,
  the computer keyboard works as practice pads.
- Headphones. Wired is better: Bluetooth headphones add delay.

## Which kits work

DrumCoach recognises the make of your kit when you plug it in and sets the
pads up for it. Then **Set up my kit** shows a picture of a kit: hit each pad
and the drum the app hears lights up. If the wrong one lights, click the right
one. Pads your kit does not have can be marked, and a neighbouring drum stands
in for them in the lessons. That works for any kit, whatever its make or size.

| Kit | Status |
|---|---|
| Roland V-Drums (V and TD series) | Built and tested on a V51, including rims, cymbal edges and bells, chokes and the hi-hat pedal |
| Alesis (Nitro, Surge, Crimson, Strike) | Set up from Alesis's published pad table. **Not yet tried on a real kit** |
| Yamaha DTX | Set up from Yamaha's published pad table. **Not yet tried on a real kit** |
| Anything else | Starts from the General MIDI layout; use Set up my kit to finish it |

If you have one of the untried kits, your report is the most useful thing you
can send.

## Tell me how it goes

DrumCoach was built and tested on one kit by one drummer, so I'd like to hear
from you, whatever happened:

- **[My kit works / doesn't work](https://github.com/meolsen/drumcoach/issues/new?template=kit-report.yml)**: in the app, open Set up my kit, press **Copy kit report** and paste it in.
- **[Something went wrong](https://github.com/meolsen/drumcoach/issues/new?template=problem.yml)**: a hit graded unfairly, a lesson that looks wrong, anything broken.
- **[An idea or request](https://github.com/meolsen/drumcoach/issues/new?template=idea.yml)**: lessons or features you'd like.

You need a free GitHub account to post. [See what others have reported](https://github.com/meolsen/drumcoach/issues).

## Installing

1. Press the download button above and open the file.
2. Drag **DrumCoach** onto **Applications**.
3. Open DrumCoach. The first time, it finds your kit, offers **Set up my kit**
   and a twenty-second timing calibration. Do both: they make the scores fair.
4. Press **?** in the app for the full manual, with pictures.

From 1.27 on, DrumCoach updates itself: when a new version is ready, a small
line in the bottom-left corner offers **Restart now**, or it installs the next
time you quit. If you have 1.26 or older, download it once more by hand. Your
progress is kept either way.

## Licence and credits

DrumCoach is free to use; see the [licence](LICENSE.md). The source code is not
published. It is built on open-source components, listed in the
[credits](CREDITS.md).
