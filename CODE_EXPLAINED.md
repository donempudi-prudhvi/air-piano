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
3. `followFinger` spots a quick dip of the fingertip and calls the same `press`.

**Contents**

1. [The page and its styling](#1-the-page-and-its-styling-lines-1114)
2. [Notes and songs](#2-notes-and-songs-lines-116142)
3. [Making a note from sine waves](#3-making-a-note-from-sine-waves-lines-144194)
4. [Setting up the sound](#4-setting-up-the-sound-lines-196239)
5. [Pressing and releasing](#5-pressing-and-releasing-lines-241290)
6. [The keys](#6-the-keys-lines-292385)
7. [Learning a song](#7-learning-a-song-lines-387463)
8. [Starting the air piano](#8-starting-the-air-piano-lines-465557)
9. [Understanding the hands](#9-understanding-the-hands-lines-559650)
10. [Start-up](#10-start-up-lines-652669)

---

## 1. The page and its styling (lines 1–114)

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
| 41–43 | The camera picture fills the board behind the keys. `scaleX(-1)` mirrors it. |
| 44–45 | In air mode, the board takes all the space it can. |
| 46–47 | In air mode, note names are larger and typing letters are hidden. |
| 48–52 | In air mode, keys are see-through. The next key is green, the one you point at has an outline, and a pressed one is orange. |
| 53–57 | The dot on your fingertip, which turns white during a tap. |
| 58–62 | What black and white keys have in common. |
| 63–69 | The letter to type, drawn like a computer key. Its colours change on black keys and on the green key. |
| 70–71 | White keys are full height. Black keys are shorter and sit on top, because of `z-index`. |
| 72–73 | Pressed keys look darker or lighter. |
| 74–75 | The next key of a song is green. |
| 76 | Hides the typing letters on phones. |
| 77–86 | Makes everything above the keys smaller on short screens, such as a phone on its side. |
| 87 | A clear outline for people using the keyboard. |
| 88–94 | The start screen, which covers everything until it is tapped. |
| 95–97 | Styling and head end, and the visible page begins. |
| 98–105 | The song menu and the buttons. Easy tap stays hidden until the camera is on. |
| 106–109 | The message and the upcoming notes. `role="status"` makes screen readers announce new messages. |
| 110–113 | The board, with the camera picture and the keys. The keys are added by the code at line 304. |
| 114 | The start screen. It is a button because browsers only allow sound after a tap. |

## 2. Notes and songs (lines 116–142)

| Lines | What they do |
|---|---|
| 116–117 | The program starts. Strict mode turns silent mistakes into errors. |
| 119 | `$` is a short way to find an element by its id. |
| 120 | Names of the 12 notes in an octave. |
| 121 | `isBlack` tells whether a note is a black key. `% 12` gives its position within the octave. |
| 122 | `midiToHz` turns a note number into a frequency. Note 69 is A at 440 Hz, and every 12 notes doubles it. |
| 124–133 | The songs as text: a note and its octave, then its length in beats. |
| 134–135 | `readSong` splits that text into pieces. |
| 136–137 | Takes them two at a time, and separates a name such as `A#` from an octave such as `4`. |
| 138 | Turns them into a note number. C4 becomes 60. |
| 139–142 | Collects each note with its length, and returns the list. |

## 3. Making a note from sine waves (lines 144–194)

A sine wave is the plainest possible sound, like a tuning fork. Add more of them at two, three
and four times the frequency, and it becomes a richer note. This is called **additive synthesis**.

### `pianoNote` (lines 144–178)

| Lines | What they do |
|---|---|
| 144–148 | The idea in short, and the note's frequency. |
| 149 | How long it rings. Low strings ring for longer, up to 9 seconds. |
| 150 | Makes room for the sound, up to 6 seconds of it. |
| 151 | Piano wire is stiff, which makes the higher waves slightly sharp. Shorter strings are stiffer. |
| 152 | High notes get fewer strong overtones, so they are not harsh. |
| 154 | Adds up to 32 waves, one at a time. |
| 155–156 | The frequency of this wave: about `n` times the note, plus a little for stiffness. |
| 157 | Stops at frequencies too high to matter, or too high for the sound system. |
| 158–159 | Its loudness. Higher waves are quieter. A hammer hitting an eighth of the way along cannot set off every eighth wave. |
| 160 | How long it lasts. Higher waves fade sooner, so the note turns mellow. |
| 161–165 | Adds it twice, a hair apart in pitch. A loud one fades quickly and a quiet one slowly, like a piano's paired strings. |
| 167–172 | Adds 0.03 seconds of soft noise: the knock of the hammer. |
| 173–174 | Finds the loudest point. |
| 175–176 | Softens the very start, fades the end, and brings every note to about the same loudness. |
| 177–178 | Returns the finished note. |

### `addSine` (lines 180–194)

Calling `Math.sin` for every sample of every wave would be slow. This uses a shortcut: in a fading
sine wave, each value can be worked out from the **two values before it**, with two
multiplications and a subtraction.

| Lines | What they do |
|---|---|
| 180–183 | How far the wave turns in one sample. |
| 184 | How much it shrinks in one sample, so that it falls by 60 dB in the given time. |
| 185 | The two fixed numbers the shortcut needs. |
| 186 | The first two values of the wave. |
| 187 | Stops early if the wave becomes too quiet to hear. |
| 188–189 | Adds the current value to the sound. |
| 190 | Works out the next value from the last two. |
| 191–194 | Moves along by one. |

It is the same kind of step as in the Fibonacci sequence: remember two values, and make the next.

## 4. Setting up the sound (lines 196–239)

| Lines | What they do |
|---|---|
| 196 | The audio system and its volume control, created after the first tap. |
| 197 | A cache of finished notes. |
| 199–207 | `noteBuffer` returns a note from the cache. The first time, it calculates the note and saves it. |
| 209–210 | On iPhones that support it, plays even when the mute switch is on. |
| 211 | Starts the audio system and asks for the shortest delay. Older Safari uses the `webkit` name. |
| 212–213 | The overall volume. |
| 214–215 | A limiter, so many notes together do not distort. |
| 216–221 | Makes 1.6 seconds of fading noise, which is what an echo in a room looks like. |
| 222–223 | Uses it as a reverb, kept quiet at 20%. |
| 224–226 | Sends the dry sound and the reverb to the limiter, then to the speakers. |
| 227–228 | Starts preparing the notes. |
| 230–234 | `prepareNotes` cancels any earlier run, and waits until there is sound. |
| 235 | Lists the notes on screen that are not ready, starting with the middle ones. |
| 236–237 | Stops if there are none. Otherwise makes one. |
| 238–239 | Books the next one with `setTimeout`. In between, the browser can react to you, so the page never freezes. |

## 5. Pressing and releasing (lines 241–290)

| Lines | What they do |
|---|---|
| 241–242 | The notes you can hear now. |
| 243 | Who is holding which note. "Who" can be a finger, a typed letter or an air finger. |
| 244 | Whether the sustain pedal is on. |
| 246–248 | `silence` stops a note, if it is playing. |
| 249–252 | Fades it instead of cutting it, which would click, and then forgets it. |
| 254–256 | `press` does nothing before the start tap, and wakes the audio if the browser paused it. |
| 257–258 | Releases whatever this finger held before, and records the new note. |
| 259 | If the same note is still ringing, fades it, because a real string can only play one note. |
| 260–261 | Creates a player for the note. |
| 262–263 | A harder press lets more high sound through, so it is brighter. |
| 264–265 | It is also louder. |
| 266–267 | Connects note, tone, volume and output, and starts it. |
| 268–269 | Remembers it as playing. |
| 270 | Tidies up when it ends, unless a newer press has replaced it. |
| 271 | Shows the key as pressed. |
| 272–273 | Checks it against the song, unless the app itself is playing the song. |
| 275–278 | `release` finds which note this finger held, and lets go. |
| 279 | If another finger holds the same note, it keeps sounding. |
| 280–282 | Lifts the key, and stops the note unless sustain is on. |
| 284–286 | `setSustain` switches the pedal and its button. |
| 287–288 | When the pedal is lifted, stops every note that nobody is holding. |
| 290 | `releaseAll` lets go of everything. |

## 6. The keys (lines 292–385)

### Building them (lines 292–344)

| Lines | What they do |
|---|---|
| 292–293 | The letters to type, in note order from C. The letters in the row above, such as W and E, are the black keys. |
| 294 | `letterFor` gives the letter for a note, or nothing if it is out of reach. |
| 295–296 | Typing letters are shown on a computer, and not in air mode. |
| 297 | Finds the key on screen for a note. |
| 298 | Everything air mode needs to remember. |
| 299 | How many octaves you have moved, and how many white keys there are. |
| 301–302 | The lowest and highest notes on screen. Small screens start at middle C, and others an octave lower. |
| 304–308 | `buildKeys` lets go of everything and removes the old keys. |
| 309–310 | The width of a white key, as a percentage, and a count of white keys so far. |
| 311–313 | Goes through every note, checking its colour and name. |
| 314–315 | Creates its button, and stores the note number on it. |
| 316 | Skips it when pressing Tab, since you play it by typing. |
| 317 | Its name for screen readers, such as C4. |
| 318–319 | Its position and width. A black key sits across the line between two white ones. |
| 320–321 | Adds the letter to type. |
| 322 | White keys also show the note's name. |
| 323–325 | Remembers the key and puts it on the page. |
| 326–327 | Switches off an octave button when there is nowhere further to go. |
| 328–330 | Shows the next note of the song, and prepares the new notes' sounds. |
| 332–333 | `fitKeys` picks 8, 15 or 22 white keys to suit the screen. Air mode always uses 8, so they are easy to point at. |
| 334–338 | Rebuilds the keys only if that number has changed. |
| 340–344 | `changeOctave` moves up or down, unless that would leave the piano. |

### Mouse and touch (lines 346–374)

| Lines | What they do |
|---|---|
| 346–348 | `touch` finds the key under the finger. |
| 349 | If there is none, lets go of the last one. |
| 350–351 | Does nothing if the finger is still on the same key. |
| 352–354 | Otherwise presses it. Lower on the key is louder. |
| 355 | The fingers that are down now. |
| 356–359 | A finger goes down. Ignores right clicks, and stops the app if it is playing the song. |
| 360 | Phones normally tie a touch to the key where it began. This undoes that, so you can slide. |
| 361–363 | Remembers the finger and presses the key. |
| 364 | While it moves, keeps checking which key is under it. |
| 365–367 | When it lifts, releases the note. |
| 368–374 | Screen readers send only a click, so this plays a short note for them. `e.detail` is 0 for those clicks. |

### Typing (lines 376–385)

| Lines | What they do |
|---|---|
| 376–378 | Ignores browser shortcuts, held keys, the song menu, and anything before the start. |
| 379 | Finds the letter's place in the list. |
| 380–381 | `Z` and `X` change octave. |
| 382–383 | Any other listed letter presses its note. |
| 384 | Letting go releases the note. |
| 385 | If you switch to another window, lets go of everything, so no note gets stuck. |

## 7. Learning a song (lines 387–463)

| Lines | What they do |
|---|---|
| 387–388 | The chosen song, your place in it, and the timer used by Listen. |
| 390–392 | `showNext` clears the green key and the row of notes. |
| 393 | Stops if there is no song, or it is finished. |
| 394 | Makes the next key green. |
| 395–396 | Chooses between typing letters and note names. |
| 397–398 | Goes through the next 6 notes. |
| 399–401 | On a computer, shows the letter to type with the note's name under it. |
| 402–405 | Otherwise shows only the note's name. |
| 407–411 | `showAdvice` writes the message that suits the mode and song. |
| 413–417 | `chooseSong` loads the song and starts from the first note. |
| 418–420 | Shows the advice, and returns to the normal octave if you had moved. |
| 422–423 | `checkSong` runs after every press, but only matters during a song. |
| 424 | After the end, the next press starts again. |
| 425 | A wrong note changes nothing. |
| 426–428 | A right one moves you along and shows how many are left. |
| 429 | At the end, ignores air taps for 2.5 seconds, so the song does not restart by accident. |
| 430–431 | Shows the next note. |
| 433–434 | `listen` plays the song, or stops it if it is already playing. |
| 435–438 | Starts from the first note, in the normal octave. |
| 439–441 | Each step releases the last note, and stops at the end of the song. |
| 442–445 | Shows and plays the next note. |
| 446–450 | Holds it for its length, then pauses for a twentieth of a second, so repeated notes are heard separately. |
| 451–452 | Plays the first note. |
| 454–455 | `stopListening` does nothing if nothing is playing. |
| 456–463 | Otherwise stops, and gives you your turn from the beginning. |

## 8. Starting the air piano (lines 465–557)

| Lines | What they do |
|---|---|
| 465–469 | The addresses of the MediaPipe library and Google's hand model. The versions are fixed, so an update cannot break the app. |
| 470 | Finds the camera picture on the page. |
| 472–474 | `loadTracker` downloads the library, but only when air mode is first used. |
| 475–477 | Sets it up for video and two hands. |
| 478–479 | Tries the fast graphics chip first, and falls back to the processor. |
| 481–486 | `cameraProblem` turns technical errors into messages that say what to do. |
| 488–489 | `startAir` ignores a second press while it is loading. |
| 490–493 | Browsers only offer the camera on `https` or `localhost`. Explains that if it is missing. |
| 494–496 | Disables the button and shows "Starting…". |
| 497–500 | Asks for the front camera. A small, fast picture is better here than a sharp, slow one. |
| 501 | Loads the tracker the first time only. `??=` means "set this if it is empty". |
| 502–503 | Shows the camera. |
| 504 | Switches air mode off if the camera is unplugged. |
| 505–507 | Starts looking for hands. |
| 508–511 | If anything failed, prepares a message. |
| 512–515 | Enables the button, then shows air mode, or turns the camera off and explains the problem. |
| 517–518 | `stopAir` really turns the camera off, so its light goes out. |
| 519–524 | Lets go of every air finger and returns to the normal piano. |
| 526–533 | `showAirMode` updates the page to match whether air mode is on. |
| 535–543 | `watchFrames` makes a note each time the camera has a new picture. It stops when the camera does. |
| 545–547 | `airLoop` runs before every screen refresh while air mode is on. |
| 548 | Waits until the camera is ready. |
| 549–551 | Skips pictures it has already seen. |
| 552–555 | Does the same in browsers without that feature, by checking the video's time. |
| 556–557 | MediaPipe finds the hands. Their points are converted to board positions and passed on. |

## 9. Understanding the hands (lines 559–650)

### Following hands (lines 559–601)

| Lines | What they do |
|---|---|
| 559–564 | `toBoard` converts a camera position (0 to 1) into a place on the board. `0.5 - point.x` mirrors it. |
| 566 | `apart` is the distance between two points. |
| 568–569 | `followHands` gets the hands in this picture. |
| 570 | If two hands are almost on top of each other, they are one hand found twice. Keeps one. |
| 571 | Marks every known finger as not seen yet. |
| 572–573 | Measures the distance from every hand to every known finger, nearest first. |
| 574–576 | Takes the nearest pairs. Skips any already matched, or too far apart to be the same finger. |
| 577–580 | Updates the matched finger. |
| 581–582 | Any hand left over is new. |
| 583–588 | Gives it a dot and a memory of its own. `Symbol` creates a unique name, so two fingers can hold different notes. |
| 589–590 | A finger that vanishes for under a quarter of a second is kept, since tracking often blinks. |
| 591–593 | After that, it is dropped and its note stops. |
| 594–596 | Outlines the key each finger points at, unless easy tap is choosing the notes. |
| 598–601 | `dropFinger` releases the note and removes the dot. |

### Spotting a tap (lines 603–631)

| Lines | What they do |
|---|---|
| 603–606 | Finds the index fingertip, and the length of the hand on screen. |
| 607–608 | Remembers its position, and moves the dot there. |
| 609–611 | If the finger is down, waits until it rises by 15% of a hand length. The note keeps sounding. |
| 612–616 | It has lifted, so stops the note and gets ready for the next tap. |
| 617–618 | Keeps only the last quarter of a second of movement. |
| 619 | Finds the highest point in that time. |
| 620 | The key under that point is the one you aimed at, before the dip moved your finger. |
| 621–622 | It must drop by a third of a hand length, and mostly downwards. Trembling, slow and sideways movements fail this test. |
| 623–624 | It is a tap. |
| 625 | Ignores it while the app is playing the song, or just after the end. |
| 626 | With easy tap in a song, uses the next correct note. Otherwise uses the key you aimed at. |
| 627 | Does nothing if you pointed outside the keys. |
| 628 | Turns the dot white. |
| 629–631 | A faster tap is louder. |

Using a large movement to start and a smaller one to end is called **hysteresis**. With only one
limit, a shaky finger near it would play again and again.

### Which key, and the buttons (lines 633–650)

| Lines | What they do |
|---|---|
| 633–635 | `keyAt` finds the key at a point on the board. |
| 636–638 | Skips keys that are not under the point. |
| 639 | Black keys are short, so skips one if the point is below it. |
| 640–643 | Where a black and a white key overlap, the black one wins, because it is on top. |
| 645 | One button starts and stops the camera. |
| 646–650 | Switches easy tap on or off. |

## 10. Start-up (lines 652–669)

| Lines | What they do |
|---|---|
| 652–653 | Fills the song menu from the list at line 125, so a new song appears by itself. |
| 654 | Choosing a song loads it. `blur` leaves the menu, so that typing plays the piano again. |
| 655–658 | Connects the other buttons. |
| 659–663 | The start tap hides the start screen and sets up the sound. |
| 664 | Refits the keys when the window changes size. |
| 665 | Updates the letters if a mouse is connected or removed. |
| 666 | Builds the first set of keys. |
| 667–669 | The end of the program and the page. |
