# A guided fitness test for my exercise bike

A personal build of Grupetto, a community-made Android app that shows and shares workout data from Peloton bikes. Its code is public. I added a guided 20-minute FTP test that talks the rider through it.

**This page is a write-up. It holds no source code and no app file.**

Numbers on this page are as of December 2026.

## Credit, and what is mine

- **Grupetto is not my work.** It was started by its original author at [selalipop/grupetto](https://github.com/selalipop/grupetto). I build from the maintained fork at [doudar/grupetto](https://github.com/doudar/grupetto). Almost everything in the app is theirs.
- **My part is small and clearly marked.** Two commits on top of 494 commits of upstream history. The main one touches 31 files and adds about 1,700 lines.
- **My build stays private.** The upstream project has no license file. Without one, I have no clear permission to hand out copies or changed versions. So I do not share the code or the app. This page only describes what I added.
- **Not affiliated.** Peloton is a trademark of its owner. My build is not affiliated with Peloton and is not supported by it. The Grupetto project says the same about itself.

## At a glance

| | |
|---|---|
| What | A guided FTP test added to an existing community-made bike app |
| Who it is for | Me, on my own bike |
| Status | Personal project, private |
| Built with | Kotlin, Android |
| Size | 7 new source files in their own package, plus 1 test file |

FTP means functional threshold power. It is the power a rider can hold for about an hour. Training zones are set from it.

## What I added

- **Its own app name and id.** My build installs next to the stock app. Only one of them should run at a time.
- **My own look.** Colors and fonts that match my training crew's site. Both fonts are open fonts, and their license files are in the project.
- **The guided test.** A button on the ride bar opens a coach card. The card runs the test in eight steps, about 53 minutes in all: warm-up, build, two short hard efforts, recovery, the 20-minute test and a cool-down.
- **A live coach card.** It shows the step, a countdown, what to do, power, cadence and heart rate. During the test it adds the running average, the FTP so far and pacing advice.
- **A voice.** The tablet's speech engine reads each step aloud, mixed over whatever is playing. Beeps count down the last 3 seconds of every step.
- **The result.** FTP is 95% of the 20-minute average power. One tap saves it as the FTP that the power zones use. The last 20 results are kept on the tablet.
- **No update offers.** My build skips the upstream project's update check. An upstream release is the stock app, so accepting one would install that app instead.

## Hard parts, and how I handled them

### 1. A number the rider can trust

- Only the 20 minutes count. Paused time is left out.
- Power is averaged over real time. It is the same number the app already sends to a sports watch, so the result matches the watch's lap for those 20 minutes.

### 2. Pacing advice that is simple enough to follow mid-effort

- The card compares the last 30 seconds with the average so far.
- More than 8% over, and it says the rider is going a touch hot. More than 8% under, and it says the pace is slipping.

### 3. Changing someone else's app without making a mess

- All of my code sits in its own package. The test rules, the test engine and the result store are separate files.
- The engine has 11 unit tests that run on a fake clock. Nobody has to ride for 53 minutes to check a change.
- My build command runs those tests first, then makes the app.
- I removed the upstream build pipeline from my copy, so a push to my repo never builds or publishes anything.

## Left out on purpose

- All source code and the app file.
- My own test results.
