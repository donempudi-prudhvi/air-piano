# The code, line by line

How the program works, in plain words. Everything is in `index.html`, and the line numbers
refer to that file.

**The journey of one key press**

1. You type a letter, and the `keydown` listener works out which note it stands for.
2. `press` plays the note, which `pianoNote` calculated earlier, and lights up the key.
3. `checkSong` sees whether it was the next note of the song, and moves the green key along.
4. You let go, and `release` stops the note.

**The journey of one air tap**

1. The webcam delivers a picture, and MediaPipe finds 21 points on each hand.
2. `followHands` matches each hand to where it was before.
3. `followFinger` notices the fingertip crossing below the line and calls the same `press`.

**Contents**

1. [The page and its styling](#1-the-page-and-its-styling-lines-1137)
2. [Notes and songs](#2-notes-and-songs-lines-139165)
3. [Making a note from sine waves](#3-making-a-note-from-sine-waves-lines-167217)
4. [Setting up the sound](#4-setting-up-the-sound-lines-219262)
5. [Pressing and releasing](#5-pressing-and-releasing-lines-264313)
6. [The keys](#6-the-keys-lines-315408)
7. [Learning a song](#7-learning-a-song-lines-410486)
8. [Starting the air piano](#8-starting-the-air-piano-lines-488584)
9. [Understanding the hands](#9-understanding-the-hands-lines-586683)
10. [Showing the player](#10-showing-the-player-lines-685718)
11. [Start-up](#11-start-up-lines-720737)

---

## 1. The page and its styling (lines 1–137)

| Lines | What they do |
|---|---|
| 1–3 | Say that this is an HTML page in English, and open the head, which holds settings. |
| 4 | Allows any character, such as ♯. |
| 5 | Fits the page to a phone's screen, including phones with a notch. |
| 6 | The title on the browser tab. |
| 7 | Styling (CSS) starts here. |
| 8 | Names five colours, so each is defined only once. |
| 9 | Makes sizes include padding and borders, which is easier to reason about. |
| 10 | Fills the window exactly, with no scrolling. |
| 11–15 | Stacks the buttons, message and piano from top to bottom, sets the font, and stops text being selected while you play. |
| 16 | Buttons and menus use the page's font and colour. |
| 17–21 | The row of buttons at the top, and their look. They are at least 44 pixels tall, which is easy to hit with a finger. |
| 22–24 | Their look under the mouse, when switched on, and when unavailable. |
| 25 | Pushes the two octave buttons to the right. |
| 26–28 | The dark panel for the message. `clamp` scales the text with the screen, within limits. |
| 29–32 | The row of upcoming notes. The first one is green, and an empty row disappears. |
| 33–35 | On a computer, each box is bigger: a large letter to type, and the small note name. |
| 36–39 | The board that holds the keys, with a red line along the top like a real piano's felt. |
| 40 | The keys fill the board. `touch-action: none` stops a slide from scrolling the page. |
| 41–42 | The message and the upcoming notes, kept together so the picture can sit beside them. |
| 43–44 | The player's picture, mirrored like in air mode. |
| 45–50 | While it shows, the keys get a little shorter to make room. On a wide screen the picture goes beside the message. |
| 51–53 | The camera picture fills the board behind the keys. `scaleX(-1)` mirrors it. |
| 54–55 | In air mode, the board takes all the space it can. |
| 56–57 | In air mode, note names are larger and typing letters are hidden. |
| 58–62 | In air mode, keys are see-through, and black keys end at the bar. The next key is green, the one you point at has an outline, and a pressed one is orange. |
| 63–64 | The bar across the middle. Passing below it plays a note. It ignores the mouse, so it never blocks a key. |
| 65–70 | The label on the bar. The bar is green when ready, and white while a note plays. |
| 71–75 | The dot on your fingertip, which turns white during a tap. |
| 76–80 | What black and white keys have in common. |
| 81–87 | The letter to type, drawn like a computer key. Its colours change on black keys and on the green key. |
| 88–89 | White keys are full height. Black keys are shorter and sit on top, because of `z-index`. |
| 90–91 | Pressed keys look darker or lighter. |
| 92–93 | The next key of a song is green. |
| 94 | Hides the typing letters on phones. |
| 95–104 | Makes everything above the keys smaller on short screens, such as a phone on its side. |
| 105 | A clear outline for people using the keyboard. |
| 106–112 | The start screen, which covers everything until it is tapped. |
| 113–115 | Styling and head end, and the visible page begins. |
| 116–124 | The song menu and the buttons. Easy tap stays hidden until the camera is on. |
| 125–131 | The message and the upcoming notes. `role="status"` makes screen readers announce new messages. |
| 132–136 | The board, with the camera picture and the keys. The keys are added by the code at line 327. |
| 137 | The start screen. It is a button because browsers only allow sound after a tap. |

## 2. Notes and songs (lines 139–165)

| Lines | What they do |
|---|---|
| 139–140 | The program starts. Strict mode turns silent mistakes into errors. |
| 142 | `$` is a short way to find an element by its id. |
| 143 | Names of the 12 notes in an octave. |
| 144 | `isBlack` tells whether a note is a black key. `% 12` gives its position within the octave. |
| 145 | `midiToHz` turns a note number into a frequency. Note 69 is A at 440 Hz, and every 12 notes doubles it. |
| 147–156 | The songs as text: a note and its octave, then its length in beats. |
| 157–158 | `readSong` splits that text into pieces. |
| 159–160 | Takes them two at a time, and separates a name such as `A#` from an octave such as `4`. |
| 161 | Turns them into a note number. C4 becomes 60. |
| 162–165 | Collects each note with its length, and returns the list. |

## 3. Making a note from sine waves (lines 167–217)

A sine wave is the plainest possible sound, like a tuning fork. Add more of them at two, three
and four times the frequency, and it becomes a richer note. This is called **additive synthesis**.

### `pianoNote` (lines 167–201)

| Lines | What they do |
|---|---|
| 167–171 | The idea in short, and the note's frequency. |
| 172 | How long it rings. Low strings ring for longer, up to 9 seconds. |
| 173 | Makes room for the sound, up to 6 seconds of it. |
| 174 | Piano wire is stiff, which makes the higher waves slightly sharp. Shorter strings are stiffer. |
| 175 | High notes get fewer strong overtones, so they are not harsh. |
| 177 | Adds up to 32 waves, one at a time. |
| 178–179 | The frequency of this wave: about `n` times the note, plus a little for stiffness. |
| 180 | Stops at frequencies too high to matter, or too high for the sound system. |
| 181–182 | Its loudness. Higher waves are quieter. A hammer hitting an eighth of the way along cannot set off every eighth wave. |
| 183 | How long it lasts. Higher waves fade sooner, so the note turns mellow. |
| 184–188 | Adds it twice, a hair apart in pitch. A loud one fades quickly and a quiet one slowly, like a piano's paired strings. |
| 190–195 | Adds 0.03 seconds of soft noise: the knock of the hammer. |
| 196–197 | Finds the loudest point. |
| 198–199 | Softens the very start, fades the end, and brings every note to about the same loudness. |
| 200–201 | Returns the finished note. |

### `addSine` (lines 203–217)

Calling `Math.sin` for every sample of every wave would be slow. This uses a shortcut: in a fading
sine wave, each value can be worked out from the **two values before it**, with two
multiplications and a subtraction.

| Lines | What they do |
|---|---|
| 203–206 | How far the wave turns in one sample. |
| 207 | How much it shrinks in one sample, so that it falls by 60 dB in the given time. |
| 208 | The two fixed numbers the shortcut needs. |
| 209 | The first two values of the wave. |
| 210 | Stops early if the wave becomes too quiet to hear. |
| 211–212 | Adds the current value to the sound. |
| 213 | Works out the next value from the last two. |
| 214–217 | Moves along by one. |

It is the same kind of step as in the Fibonacci sequence: remember two values, and make the next.

## 4. Setting up the sound (lines 219–262)

| Lines | What they do |
|---|---|
| 219 | The audio system and its volume control, created after the first tap. |
| 220 | A cache of finished notes. |
| 222–230 | `noteBuffer` returns a note from the cache. The first time, it calculates the note and saves it. |
| 232–233 | On iPhones that support it, plays even when the mute switch is on. |
| 234 | Starts the audio system and asks for the shortest delay. Older Safari uses the `webkit` name. |
| 235–236 | The overall volume. |
| 237–238 | A limiter, so many notes together do not distort. |
| 239–244 | Makes 1.6 seconds of fading noise, which is what an echo in a room looks like. |
| 245–246 | Uses it as a reverb, kept quiet at 20%. |
| 247–249 | Sends the dry sound and the reverb to the limiter, then to the speakers. |
| 250–251 | Starts preparing the notes. |
| 253–257 | `prepareNotes` cancels any earlier run, and waits until there is sound. |
| 258 | Lists the notes on screen that are not ready, starting with the middle ones. |
| 259–260 | Stops if there are none. Otherwise makes one. |
| 261–262 | Books the next one with `setTimeout`. In between, the browser can react to you, so the page never freezes. |

## 5. Pressing and releasing (lines 264–313)

| Lines | What they do |
|---|---|
| 264–265 | The notes you can hear now. |
| 266 | Who is holding which note. "Who" can be a finger, a typed letter or an air finger. |
| 267 | Whether the sustain pedal is on. |
| 269–271 | `silence` stops a note, if it is playing. |
| 272–275 | Fades it instead of cutting it, which would click, and then forgets it. |
| 277–279 | `press` does nothing before the start tap, and wakes the audio if the browser paused it. |
| 280–281 | Releases whatever this finger held before, and records the new note. |
| 282 | If the same note is still ringing, fades it, because a real string can only play one note. |
| 283–284 | Creates a player for the note. |
| 285–286 | A harder press lets more high sound through, so it is brighter. |
| 287–288 | It is also louder. |
| 289–290 | Connects note, tone, volume and output, and starts it. |
| 291–292 | Remembers it as playing. |
| 293 | Tidies up when it ends, unless a newer press has replaced it. |
| 294 | Shows the key as pressed. |
| 295–296 | Checks it against the song, unless the app itself is playing the song. |
| 298–301 | `release` finds which note this finger held, and lets go. |
| 302 | If another finger holds the same note, it keeps sounding. |
| 303–305 | Lifts the key, and stops the note unless sustain is on. |
| 307–309 | `setSustain` switches the pedal and its button. |
| 310–311 | When the pedal is lifted, stops every note that nobody is holding. |
| 313 | `releaseAll` lets go of everything. |

## 6. The keys (lines 315–408)

### Building them (lines 315–367)

| Lines | What they do |
|---|---|
| 315–316 | The letters to type, in note order from C. The letters in the row above, such as W and E, are the black keys. |
| 317 | `letterFor` gives the letter for a note, or nothing if it is out of reach. |
| 318–319 | Typing letters are shown on a computer, and not in air mode. |
| 320 | Finds the key on screen for a note. |
| 321 | Everything air mode needs to remember. |
| 322 | How many octaves you have moved, and how many white keys there are. |
| 324–325 | The lowest and highest notes on screen. Small screens start at middle C, and others an octave lower. |
| 327–331 | `buildKeys` lets go of everything and removes the old keys. |
| 332–333 | The width of a white key, as a percentage, half the width of a black key, and a count of white keys so far. Black keys are slimmer in air mode, which leaves more room to hit the white ones between them. |
| 334–336 | Goes through every note, checking its colour and name. |
| 337–338 | Creates its button, and stores the note number on it. |
| 339 | Skips it when pressing Tab, since you play it by typing. |
| 340 | Its name for screen readers, such as C4. |
| 341–342 | Its position and width. A black key sits across the line between two white ones. |
| 343–344 | Adds the letter to type. |
| 345 | White keys also show the note's name. |
| 346–348 | Remembers the key and puts it on the page. |
| 349–350 | Switches off an octave button when there is nowhere further to go. |
| 351–353 | Shows the next note of the song, and prepares the new notes' sounds. |
| 355–356 | `fitKeys` picks 8, 15 or 22 white keys to suit the screen. Air mode always uses 8, so they are easy to point at. |
| 357–361 | Rebuilds the keys only if that number has changed. |
| 363–367 | `changeOctave` moves up or down, unless that would leave the piano. |

### Mouse and touch (lines 369–397)

| Lines | What they do |
|---|---|
| 369–371 | `touch` finds the key under the finger. |
| 372 | If there is none, lets go of the last one. |
| 373–374 | Does nothing if the finger is still on the same key. |
| 375–377 | Otherwise presses it. Lower on the key is louder. |
| 378 | The fingers that are down now. |
| 379–382 | A finger goes down. Ignores right clicks, and stops the app if it is playing the song. |
| 383 | Phones normally tie a touch to the key where it began. This undoes that, so you can slide. |
| 384–386 | Remembers the finger and presses the key. |
| 387 | While it moves, keeps checking which key is under it. |
| 388–390 | When it lifts, releases the note. |
| 391–397 | Screen readers send only a click, so this plays a short note for them. `e.detail` is 0 for those clicks. |

### Typing (lines 399–408)

| Lines | What they do |
|---|---|
| 399–401 | Ignores browser shortcuts, held keys, the song menu, and anything before the start. |
| 402 | Finds the letter's place in the list. |
| 403–404 | `Z` and `X` change octave. |
| 405–406 | Any other listed letter presses its note. |
| 407 | Letting go releases the note. |
| 408 | If you switch to another window, lets go of everything, so no note gets stuck. |

## 7. Learning a song (lines 410–486)

| Lines | What they do |
|---|---|
| 410–411 | The chosen song, your place in it, and the timer used by Listen. |
| 413–415 | `showNext` clears the green key and the row of notes. |
| 416 | Stops if there is no song, or it is finished. |
| 417 | Makes the next key green. |
| 418–419 | Chooses between typing letters and note names. |
| 420–421 | Goes through the next 6 notes. |
| 422–424 | On a computer, shows the letter to type with the note's name under it. |
| 425–428 | Otherwise shows only the note's name. |
| 430–434 | `showAdvice` writes the message that suits the mode and song. |
| 436–440 | `chooseSong` loads the song and starts from the first note. |
| 441–443 | Shows the advice, and returns to the normal octave if you had moved. |
| 445–446 | `checkSong` runs after every press, but only matters during a song. |
| 447 | After the end, the next press starts again. |
| 448 | A wrong note changes nothing. |
| 449–451 | A right one moves you along and shows how many are left. |
| 452 | At the end, ignores air taps for 2.5 seconds, so the song does not restart by accident. |
| 453–454 | Shows the next note. |
| 456–457 | `listen` plays the song, or stops it if it is already playing. |
| 458–461 | Starts from the first note, in the normal octave. |
| 462–464 | Each step releases the last note, and stops at the end of the song. |
| 465–468 | Shows and plays the next note. |
| 469–473 | Holds it for its length, then pauses for a twentieth of a second, so repeated notes are heard separately. |
| 474–475 | Plays the first note. |
| 477–478 | `stopListening` does nothing if nothing is playing. |
| 479–486 | Otherwise stops, and gives you your turn from the beginning. |

## 8. Starting the air piano (lines 488–584)

| Lines | What they do |
|---|---|
| 488–492 | The addresses of the MediaPipe library and Google's hand model. The versions are fixed, so an update cannot break the app. |
| 493 | Finds the camera picture on the page. |
| 495–497 | `loadTracker` downloads the library, but only when air mode is first used. |
| 498–500 | Sets it up for video and two hands. |
| 501–502 | Tries the fast graphics chip first, and falls back to the processor. |
| 504–509 | `cameraProblem` turns technical errors into messages that say what to do. |
| 511–515 | `hasCamera` checks that the browser offers the camera, which it only does on `https` or `localhost`. Explains that if it is missing. |
| 517–518 | `startAir` ignores a second press while it is loading, and stops if there is no camera. |
| 519 | Closes the plain picture from **Show my face**, since air mode has its own. |
| 520–522 | Disables both camera buttons and shows "Starting…". |
| 523–526 | Asks for the front camera. A small, fast picture is better here than a sharp, slow one. |
| 527 | Loads the tracker the first time only. `??=` means "set this if it is empty". |
| 528–529 | Shows the camera. |
| 530 | Switches air mode off if the camera is unplugged. |
| 531–533 | Starts looking for hands. |
| 534–537 | If anything failed, prepares a message. |
| 538–541 | Enables the button, then shows air mode, or turns the camera off and explains the problem. |
| 543–544 | `stopAir` really turns the camera off, so its light goes out. |
| 545–550 | Lets go of every air finger and returns to the normal piano. |
| 552–560 | `showAirMode` updates the page to match whether air mode is on. Setting `whites` to 0 makes `fitKeys` build the keys again, at the right width. |
| 562–570 | `watchFrames` makes a note each time the camera has a new picture. It stops when the camera does. |
| 572–574 | `airLoop` runs before every screen refresh while air mode is on. |
| 575 | Waits until the camera is ready. |
| 576–578 | Skips pictures it has already seen. |
| 579–582 | Does the same in browsers without that feature, by checking the video's time. |
| 583–584 | MediaPipe finds the hands. Their points are converted to board positions and passed on. |

## 9. Understanding the hands (lines 586–683)

### Following hands (lines 586–639)

| Lines | What they do |
|---|---|
| 586–591 | `toBoard` converts a camera position (0 to 1) into a place on the board. `0.5 - point.x` mirrors it. |
| 593 | `apart` is the distance between two points. |
| 595–596 | `followHands` gets the hands in this picture. |
| 597 | If two hands are almost on top of each other, they are one hand found twice, which happens when it moves fast. Keeps the newer one. |
| 598–599 | Measures the distance from every hand to every known finger. Fingers seen in the last picture choose first, then the nearest. |
| 600 | Marks every finger as not seen yet. |
| 601–603 | Takes the nearest pairs. Skips any already matched, or too far apart to be the same finger. The limit is generous, because a fast dip covers a lot of ground between two pictures. |
| 604–607 | Updates the matched finger. |
| 608–609 | Any hand left over is new. |
| 610–615 | Gives it a dot and a memory of its own. `Symbol` creates a unique name, so two fingers can hold different notes. |
| 616–617 | A finger that vanishes for under 0.4 seconds is kept, since a fast hand blurs and tracking loses it for a moment. |
| 618–620 | After that, it is dropped and its note stops. |
| 621–634 | Outlines the key each finger points at, unless easy tap is choosing the notes. |
| 623–624 | Updates the label on the bar. |
| 626–627 | `showState` writes what the bar is waiting for. |
| 628–629 | Which notes your fingers are holding, and whether any finger is above the bar. |
| 630–634 | Sets the bar's colour and words: playing, ready, lift your finger, or show your hand. |
| 636–639 | `dropFinger` releases the note and removes the dot. |

### Spotting a tap (lines 641–665)

| Lines | What they do |
|---|---|
| 641–644 | Finds the index fingertip, and the length of the hand on screen. |
| 645 | Remembers where the finger was in the last picture, and finds the line, halfway down the board. |
| 646–647 | Stores the new position, and moves the dot there. |
| 648–649 | If the finger is down, waits until it is above the line by a tenth of a hand length. The note keeps sounding. |
| 650–653 | It has lifted, so stops the note and gets ready for the next tap. |
| 654 | Remembers which key it is over, so that key gets the outline. |
| 655–656 | Still above the line means silence. Otherwise it has just crossed, and that is a tap. |
| 657 | Ignores it while the app is playing the song, or just after the end. |
| 658–659 | The finger moves between two pictures, so works out where it crossed the line, and uses the key there. |
| 660 | With easy tap in a song, uses the next correct note. Otherwise uses the key at the crossing. |
| 661 | Does nothing if the finger was outside the keys. |
| 662 | Turns the dot white. |
| 663–665 | A faster tap is louder. |

Crossing the line starts a note, but ending it takes a little more: the finger must rise clearly
above. That is called **hysteresis**. With only one limit, a shaky finger near the line would play
again and again.

### Which key, and the buttons (lines 667–683)

| Lines | What they do |
|---|---|
| 667–669 | `keyAt` finds the key at a left-to-right position. |
| 670–672 | Skips keys that are not under it. |
| 673–676 | Where a black and a white key overlap, the black one wins, because it is on top. |
| 678 | One button starts and stops the camera. |
| 679–683 | Switches easy tap on or off. |

## 10. Showing the player (lines 685–718)

| Lines | What they do |
|---|---|
| 685–687 | Finds the picture on the page. This is only for people watching, so it has no hand tracking. |
| 689–691 | `showFace` stops if there is no camera, and leaves air mode if it is on. |
| 692 | Disables both camera buttons, so two starts cannot overlap. |
| 693–696 | Asks for the front camera, with a sharper picture than air mode uses. It never asks for the microphone. |
| 697 | Closes the picture if the camera is unplugged. |
| 698–701 | Shows the picture and changes the button. |
| 702–706 | If anything failed, puts everything back and says what to do. |
| 707–708 | Enables the buttons again. |
| 710–716 | `hideFace` really turns the camera off, so its light goes out, and returns to the normal page. |
| 718 | One button shows and hides the picture. |

## 11. Start-up (lines 720–737)

| Lines | What they do |
|---|---|
| 720–721 | Fills the song menu from the list at line 148, so a new song appears by itself. |
| 722 | Choosing a song loads it. `blur` leaves the menu, so that typing plays the piano again. |
| 723–726 | Connects the other buttons. |
| 727–731 | The start tap hides the start screen and sets up the sound. |
| 732 | Refits the keys when the window changes size. |
| 733 | Updates the letters if a mouse is connected or removed. |
| 734 | Builds the first set of keys. |
| 735–737 | The end of the program and the page. |
