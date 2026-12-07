# Flappy Bird Revived

A revival of the original **Flappy Bird 1.3** for modern Android phones and tablets. It plays exactly like the 2014 original, with the physics and pipe timing unchanged, and fixes what stopped it working on today's devices.

> **No game files and no APK are hosted here.** Flappy Bird, its artwork, sounds and code belong to dotGears / Dong Nguyen. This project isn't affiliated with or endorsed by dotGears.

## New features

- **Online leaderboard.** Pick a name and see the top 50 players. It's optional: the game plays fully offline, and a best score set offline uploads next time you connect.
- **More medals.** The medal list now runs from 10 points up to 1000, with new medals added past platinum:

  | Score | Medal |
  |------:|-------|
  | 10 | Bronze |
  | 20 | Silver |
  | 35 | Gold |
  | 50 | Platinum |
  | 75 | Emerald |
  | 100 | Sapphire |
  | 150 | Ruby |
  | 200 | Amethyst |
  | 300 | Diamond |
  | 500 | Rainbow |
  | 1000 | Cosmic |

- **Wide-screen view.** Tablets and wide phones show more of the scene on each side instead of black bars.
- **A hidden easter egg** on the game-over screen. Good luck finding it.

## Improvements

### Runs on modern Android
- Runs on Android 4.0 up to Android 17, on 64-bit devices that the original couldn't run on.
- Removed the ads and Google Play Games login.
- Full screen: the status and navigation bars are hidden, and it draws under notches and camera holes.

### Smoothness
- **90 / 120 / 144 Hz support.** It runs at the screen's full refresh rate, with in-between frames for smooth motion and exactly the original game speed.
- **New frame timing at every refresh rate, 60 Hz included.** The original's timer drifted against the screen and dropped frames; on a 120 Hz tablet the new timing showed zero dropped frames in a 40,000-frame test.
- Sound, saving and network work never run on the game's own threads, so they can't freeze a frame.

### Graphics
- 32-bit colour with 4x anti-aliasing (falling back to 2x or none on devices that can't).
- Crisp pixel art at native resolution. Sprites sit exactly on the screen's pixel grid, so there's no shimmer or ghosting on moving pipes.
- Fixed seams and lines at the screen edges and the shimmering ground.

### Sound
- A modern low-latency sound system with 8 voices, so fast flapping no longer cuts sounds off.
- A light remaster of the original effects: matched volumes, no clipping, click-free starts and ends, and native 48 kHz playback.
- Slight pitch variation on each flap, so rapid taps sound natural.
- A crash always plays cleanly over any flaps still ringing.
- Sound pauses when the game goes to the background.

### Reliability
- Anonymous crash and stutter reports help fix problems on devices the developer doesn't own. They contain a random install ID, the device model, the Android version and the refresh rate: no names and no accounts.
- Every change is checked with replay tests that must reproduce recorded runs step for step.

## Privacy

The leaderboard stores the name you choose and your best score. Crash and stutter reports are anonymous, as described above. Nothing else leaves your device.

## Credits

Flappy Bird was created by Dong Nguyen (dotGears). All rights to the game and its resources belong to dotGears.
