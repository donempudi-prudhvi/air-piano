# Air Piano

A piano in your browser that teaches you a song. Play it by typing, mouse or touch, or turn on
your webcam and tap the keys in the air.

**[Play it now](https://donempudi-prudhvi.github.io/air-piano/)** on a phone or computer, with nothing to install.

![The piano teaching Happy Birthday, showing which letter to type next](screenshot.png)

There are no recordings of a piano in here. Every note is calculated by **adding sine waves
together**.

| Guide | What it is for |
|---|---|
| [CODE_EXPLAINED.md](CODE_EXPLAINED.md) | Every line of the code, in plain words |
| [BUILD_IT_YOURSELF.md](BUILD_IT_YOURSELF.md) | Build a small version from an empty folder, in 6 steps |

Its sister project, [air-guitar](https://github.com/donempudi-prudhvi/air-guitar), makes its sound
the opposite way: it starts with noise and removes what does not fit.

## Run it

You need Git, Python 3 (only to serve the page) and a recent browser. Chrome is a good choice.

```bash
git clone https://github.com/donempudi-prudhvi/air-piano.git
cd air-piano
python3 -m http.server 8643 --bind 127.0.0.1
```

Open <http://localhost:8643>. There is nothing to install or compile.

- **"Address already in use"** means something is already running there. Try another number, such as `8700`, and open that address instead.
- **You still see an old version after changing the code?** Refresh with `Cmd+Shift+R` on a Mac, or `Ctrl+Shift+R` on Windows and Linux.
- **Why not just double-click `index.html`?** The normal piano works that way, but browsers may refuse the camera unless the page comes from `localhost` or `https`.

## Play it

### Learn a song

1. Choose Happy Birthday, Twinkle Twinkle or Ode to Joy.
2. Press **Listen** to hear it first.
3. Type the green letter, or press the green key. The piano waits for you, and a wrong key does no harm.

The big letter is what you **type**. The small "note C" under it is the note's musical name.

Happy Birthday, letter by letter:

| Line | Type |
|---|---|
| 1 | `A` `A` `S` `A` `F` `D` |
| 2 | `A` `A` `S` `A` `G` `F` |
| 3 (the name) | `A` `A` `K` `H` `F` `D` `S` |
| 4 | `U` `U` `H` `F` `G` `F` |

### All the controls

| To do this | Do this |
|---|---|
| Play white keys | `A` `S` `D` `F` `G` `H` `J` `K` `L` `;` |
| Play black keys | `W` `E` `T` `Y` `U` `O` `P` |
| Move down or up an octave | `Z` or `X`, or **Lower** and **Higher** |
| Play by mouse or touch | Press a key, or slide across them. Nearer the front edge is louder |
| Keep notes ringing | **Sustain** |

### Air piano

Press **Air piano**, allow the camera, and hold one hand where the camera can see all of it. Point
your index finger, dip it quickly as if pressing a doorbell, then lift it.

- **Easy tap on:** in a song, every tap plays the next correct note, wherever you point. You only keep the rhythm. Keep your other hand out of view, because its taps count too.
- **Easy tap off, or free play:** the tap plays the key you point at, which gets an orange outline. Black keys are in the upper part of the picture.
- **Hold a note** by keeping your finger down.

It follows one index finger per hand. Air mode is experimental, and works best in good light.

## What it is built with

| Used for | What | Notes |
|---|---|---|
| Page and logic | HTML, CSS and JavaScript | One file, with no framework and no build step |
| Piano sound | Additive synthesis | Written from scratch in `pianoNote` |
| Playing the sound | [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | Built into browsers |
| Touch and mouse | [Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) | Built into browsers |
| Webcam | [getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) | Built into browsers |
| Finding hands | [MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker/web_js) 1.5.0 | The only library, loaded only in air mode |

## How it works

**Sound.** A piano note is many sine waves at once: the note itself, plus quieter ones at about
2, 3, 4 and more times its frequency. The high ones fade sooner, so the note starts bright and
turns mellow. Each wave is really a pair, very slightly apart in pitch. One fades quickly and one
slowly, which gives a strong start and a long tail.

**Air piano.** MediaPipe finds 21 points on each hand in every camera frame. If an index fingertip
drops by a third of a hand length within a quarter of a second, that is a tap. Trembling, slow and
sideways movements are ignored.

## Privacy

Hand tracking runs on your own device. The video is never uploaded or saved. Air mode does
need internet, to download the MediaPipe library and Google's hand model.

## Put it online

It is a static page, so any static host works. On GitHub Pages: fork this repository, open
**Settings > Pages**, choose **Deploy from a branch**, and select `main` and `/ (root)`. Pages
uses `https`, so the camera works there too.
