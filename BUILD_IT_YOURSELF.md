# Build it yourself

Build a small air piano from an empty folder, in 6 steps. Each step works by itself, so you can
test before moving on. The full app in `index.html` uses the same ideas with better sound, more
keys and more forgiving controls.

You need a text editor, Python 3 to serve the page, and basic JavaScript.

## Before you start

Make a folder with a file called `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<meta charset="utf-8">
<title>My piano</title>
<style>
  body { margin: 0; background: #14171c; color: #fff; font: 18px sans-serif; }
  button { font: inherit; }
  #stage { position: relative; width: 800px; height: 400px; margin-top: 10px; overflow: hidden; }
  video { position: absolute; width: 100%; height: 100%; object-fit: cover; transform: scaleX(-1); }
  .key { position: absolute; top: 0; width: 100px; height: 100%; padding-top: 320px; background: #ffffff80; }
  .black { z-index: 1; width: 60px; height: 50%; padding-top: 130px; background: #000c; color: #fff; }
  .next { background: #2f9e8f; }
  #dot { position: absolute; z-index: 2; width: 20px; height: 20px; margin: -10px; border-radius: 50%; background: orange; }
</style>
<button id="start">Start</button>
<button id="camera">Camera</button>
<span id="message"></span>
<div id="stage"><video id="video" muted playsinline></video><div id="dot" hidden></div></div>
<script src="piano.js"></script>
</html>
```

Next to it, make an empty file called `piano.js`. **In every step, add the code to the end of that
file.** Then serve the folder and open <http://localhost:8000>:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Refresh the page after each step.

## Step 1: Make a piano note from sine waves

```js
let audio;
const notes = {};                                        // finished notes, so each is made once

function pianoNote(midi) {
  if (notes[midi]) return notes[midi];
  const hz = 440 * 2 ** ((midi - 69) / 12);
  const buffer = audio.createBuffer(1, audio.sampleRate * 3, audio.sampleRate);
  const out = buffer.getChannelData(0);
  for (let n = 1; n <= 12; n++) {                        // the note, then 2x, 3x, 4x its frequency...
    for (let i = 0; i < out.length; i++) {
      const t = i / audio.sampleRate;
      const loudness = 0.15 / n * Math.exp(-t * (1.5 + 0.6 * n));
      out[i] += loudness * Math.sin(2 * Math.PI * hz * n * t);
    }
  }
  return notes[midi] = buffer;
}

function play(midi) {
  if (!audio) return;
  const source = audio.createBufferSource();
  source.buffer = pianoNote(midi);
  source.connect(audio.destination);
  source.start();
}

document.getElementById("start").onclick = () => {
  audio ??= new AudioContext();
  play(60);
};
```

**Test it:** press Start. You should hear middle C.

- MIDI numbers count keys: 60 is middle C, and the next key is 61. Note 69 is A at 440 Hz, and 12 keys double the frequency.
- `0.15 / n` makes higher waves quieter. Change `n <= 12` to `n <= 1` to hear a plain sine wave, and you will notice how much the others add.
- `Math.exp` makes the note fade, and `0.6 * n` makes high waves fade sooner.
- Browsers only allow sound after a click, which is why there is a Start button.

## Step 2: Add the keys

```js
const NAMES = ["C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B"];
const LETTERS = "AWSEDFTGYHUJK";                         // what to type, from middle C upwards
const stage = document.getElementById("stage");
const keys = {};
let onPress = () => {};                                  // filled in by step 4

function press(midi) {
  play(midi);
  onPress(midi);
}

let white = 0;
for (let midi = 60; midi <= 72; midi++) {
  const black = NAMES[midi % 12].includes("#");
  const key = document.createElement("button");
  key.className = black ? "key black" : "key";
  key.style.left = (black ? white * 100 - 30 : white * 100) + "px";
  key.textContent = LETTERS[midi - 60];
  key.onpointerdown = () => press(midi);
  stage.append(key);
  keys[midi] = key;
  if (!black) white++;
}
```

**Test it:** press Start, then click the keys.

A black key sits on the line between two white keys, so it is placed 30 pixels (half its width) to
the left of the next white key.

## Step 3: Play by typing

```js
onkeydown = e => {
  const place = LETTERS.indexOf(e.key.toUpperCase());
  if (e.key.length === 1 && place >= 0 && !e.repeat) press(60 + place);
};
```

**Test it:** press Start, then type `A` `S` `D` `F` `G` `H` `J` `K`. That is a scale.

`e.repeat` is true when a key is held down. Without that check, holding a key would play the note
again and again. `e.key.length === 1` skips keys with names, such as Shift.

## Step 4: Teach a song

```js
const SONG = [..."AASAFDAASAGFAAKHFDSUUHFGF"].map(letter => 60 + LETTERS.indexOf(letter));
let place = 0;

function showNext() {
  for (const key of Object.values(keys)) key.classList.remove("next");
  keys[SONG[place]].classList.add("next");
  document.getElementById("message").textContent = `Next: ${LETTERS[SONG[place] - 60]}`;
}

onPress = midi => {
  if (midi !== SONG[place]) return;                      // a wrong key does no harm
  place = (place + 1) % SONG.length;                     // after the last note, start again
  showNext();
};
showNext();
```

**Test it:** follow the green key. You are playing Happy Birthday.

## Step 5: Turn on the camera and find your finger

```js
const LIBRARY = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.5.0";
const MODEL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";
const video = document.getElementById("video");
const dot = document.getElementById("dot");
let useHand = () => {};                                  // filled in by step 6

// The video fills the stage and is mirrored, so camera positions need converting.
function onStage(point) {
  const scale = Math.max(800 / video.videoWidth, 400 / video.videoHeight);
  return {
    x: 400 + (0.5 - point.x) * video.videoWidth * scale,
    y: 200 + (point.y - 0.5) * video.videoHeight * scale,
  };
}

document.getElementById("camera").onclick = async () => {
  video.srcObject = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } });
  await video.play();

  const { FilesetResolver, HandLandmarker } = await import(LIBRARY + "/vision_bundle.mjs");
  const files = await FilesetResolver.forVisionTasks(LIBRARY + "/wasm");
  const tracker = await HandLandmarker.createFromOptions(files, {
    baseOptions: { modelAssetPath: MODEL, delegate: "GPU" }, runningMode: "VIDEO", numHands: 1,
  });

  let lastFrame = -1;
  requestAnimationFrame(function look(now) {
    requestAnimationFrame(look);
    if (video.currentTime === lastFrame) return;         // only look at new frames
    lastFrame = video.currentTime;
    const points = tracker.detectForVideo(video, now).landmarks[0];
    dot.hidden = !points;
    if (!points) return;
    const hand = points.map(onStage);
    dot.style.left = hand[8].x + "px";
    dot.style.top = hand[8].y + "px";
    useHand(hand, now);
  });
};
```

**Test it:** press Camera and allow it. An orange dot should follow your index fingertip. The first
time takes a few seconds, while the library and model download.

MediaPipe gives 21 points per hand, with x and y from 0 to 1. The ones used next are the wrist (0),
the index fingertip (8) and the middle finger's knuckle (9).

## Step 6: Tap the air

```js
let path = [], ready = true, lowest = 0;

useHand = (hand, now) => {
  const y = hand[8].y;
  const size = Math.hypot(hand[0].x - hand[9].x, hand[0].y - hand[9].y);
  if (!ready) {                                          // wait until the finger is lifted
    lowest = Math.max(lowest, y);
    if (y > lowest - size * 0.15) return;
    ready = true;
    path = [];
  }
  path = path.filter(p => now - p.t < 250);              // remember the last quarter of a second
  path.push({ y, t: now });
  const highest = Math.min(...path.map(p => p.y));
  if (y - highest > size * 0.33) {                       // a quick dip: that is a tap
    ready = false;
    lowest = y;
    press(SONG[place]);                                  // always the next correct note
  }
};
```

**Test it:** press Start, then Camera. Dip your finger quickly, lift it, and repeat. Each tap plays
the next note of Happy Birthday.

- Distances are measured in hand lengths, so it works near to or far from the camera.
- After a tap, the finger must lift before it can tap again. Without that, one dip could play several notes.

You have built an air piano.

## What the full app adds

| Improvement | Where to look in `index.html` |
|---|---|
| Hammer knock, and paired strings for a fuller sound | `pianoNote` |
| Much faster sine waves | `addSine` |
| Room sound, and no distortion when many notes play | `setUpAudio` |
| Notes that stop when you let go, and a sustain pedal | `release` and `setSustain` |
| More keys on wider screens, and octave buttons | `fitKeys` and `changeOctave` |
| Sliding across the keys | `touch` |
| Hearing the song first | `listen` |
| Pointing at a key in the air | `keyAt` |
| Following two hands without mixing them up | `followHands` |
| Clear messages when the camera fails | `cameraProblem` |

[CODE_EXPLAINED.md](CODE_EXPLAINED.md) goes through all of it line by line.

## Ideas to try next

- Write your own song by changing the letters in `SONG`.
- Play the key under the fingertip instead of the next note of the song.
- Record the time of each press, and give a score for rhythm.
