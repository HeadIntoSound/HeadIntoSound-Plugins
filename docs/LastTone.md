# Last Tone

A whole guitar rig in one plug-in: pickup matching, gate, compressor, filter, two drives, amp, cabinet, EQ, modulation,
delay and reverb. Start from one of over 100 styles, then shape it with words (warmer, tighter, more bite) instead of
dozens of knobs. The knobs are there too.

![Last Tone](img/lasttone/lasttone.png)

## Quick start
1. Put Last Tone on the track with your dry guitar.
2. Choose your guitar at the top right, for example **Single coil bridge**.
3. Click **Calibrate** and play as hard as you ever will for 5 seconds. This sets the input level, so the drives and amps
   react the way they should. New instances start with the same guitar and level.
4. Pick a style on the left. The search field knows moods, eras and genres: try "surf", "80s" or "warm lead".
   **Rhythm**, **Lead**, **Clean** and **Ambient** narrow the list; click again for all. **<** and **>** step through what
   the list shows.
5. Move the word sliders until it sounds right, then click **Save...**. Your sounds are listed under **My sounds**.

## The word sliders
In the middle, a slider changes nothing. Each one moves several controls in the chain at once. A dot on a block's dial
shows where the slider has moved it.

| Slider | Left | Right |
|---|---|---|
| **Gain** | cleaner | dirtier, at about the same loudness |
| **Tightness** | loose | tight |
| **Bite** | smooth | biting |
| **Warmth** | cold | warm |
| **Body** | thin | full |
| **Sparkle** | dark | sparkling |
| **Feel** | stiff | saggy, giving way under the pick |
| **Vintage / Modern** | vintage | modern |
| **Size** | small | huge |
| **Space** | dry | wet (needs a delay or reverb that is on) |
| **Wobble** | still | swirling (needs a modulation that is on) |
| **Level** | quieter | louder, as far as the peaks stay clean |

**Level** stops where more would only push the peaks into the safety stage. Hold the mouse over it to read how much it really adds, and turn
the track up in your DAW instead. After you load a style, turning Level up does nothing for the
first two seconds you play: it has to hear the sound first. If you play harder later, it gives way at once. Your own presets remember it.

## The rig
The blocks at the top are the signal chain, from the guitar on the left to the reverb on the right.
- **Click** a block to see its controls below.
- **Click its lamp** to switch it on or off.
- **Right-click** it to choose another module.
- **Drag Drive A onto Drive B** to swap them. **Drag Mod** to put the modulation before the amp or after the cabinet.

Hold the mouse over any control to read what it does. Changing a module fades over, so you can do it while playing.

- **Guitar** makes your pickup behave like the one the style was made for. It also has a hum remover: choose 50 Hz (Europe)
  or 60 Hz (the Americas), then leave a second of silence so that it can learn the hum.
- **Cab** can play your own speaker recording: **Load IR...** takes an impulse response as WAV or AIFF, or drop the file on
  the panel. **IR Blend** mixes it with the modelled cabinet. The file is saved with your project and with your own sounds.
- **Match** is a gentle ten-band EQ at the end of the tone. Leave it on: several word sliders work through it.
- **Delay** follows the song when **Sync** is on; the Time knob is then dimmed. **Tap** sets the time by hand. Delays go up to 2 seconds; a longer note
  value plays at half or a quarter of its length, and the panel shows the time you hear.
- **The same module in two places**, for example in Drive A and Drive B, shares one set of controls. The panel tells you.

## Comparing sounds
- **A** and **B** hold two sounds. **Copy** puts the current one on the other side, so you can change one and compare.
- **Same loudness** turns the louder one down while you compare. Louder always seems better, so leave it on.
- **Undo** and **Redo** (the two curved arrows, or Ctrl+Z and Ctrl+Shift+Z) cover everything: dials, sliders, loaded styles and what an AI agent did.

### Up to four at once
**Add to compare** puts the sound as it is now under a letter. Load or change something and add it again, up to four times.
Then switch while you play: all of them are equally loud, and so is **Before**, the sound you started from. The keys 1 to 4
and 0 do the same. A change goes to the sound you hear. **Keep this one** makes it your sound; **Cancel** goes back.

## Match a song
Last Tone can look for the settings that come closest to a recording.
1. In your DAW, choose the song's track as the sidechain input of Last Tone.
2. Click **Match a song**, then **Learn reference**, and play the song. Best is a part where the guitar plays alone or
   clearly in front. You don't hear the sidechain through Last Tone.
3. Stop the song and play the same part yourself for 5 to 10 seconds.
4. Say how the guitar in the song sounds (**Clean**, **Crunch** or **High gain**) and click **Match**.

It says how sure it is and why. It matches tone balance and distortion, not the part, the player or the room. The song stays
in memory only, until you close the project.

## Learn my guitar
Styles are corrected for the kind of guitar you chose at the top right. **Learn my guitar...** measures your own instead: play
open chords the way it asks, for about a minute. It also sets the input level. Learn it again after new strings or for another
guitar. New instances use it too; projects you saved before keep their sound.

## At the bottom
- **Input**: hard playing should peak near -8 dBFS.
- **Close to the style?** Play, and it tells you in words what is off, such as "Too dark", or "Right on" when nothing is.
  **Restart** measures afresh. **Details** opens all measurements (the quietest moments only where a style has a target for them), each with the range the style wants
  and how far off you are; click a block to go back to its controls.
- **Tuner**: always listening. **Mute** silences the output while you tune.
- **Output**: the level of the finished sound, saved with it. A safety stage after it keeps the output below -1 dBFS. It
  does nothing at normal levels; if it works often, turn the output down.

## Good to know
- **Projects from version 1.0** open and sound exactly as before. When you load a style or change something in the window,
  that project gets the newer safety stage and the held-back Level.
- **Latency** is constant, about 0.5 ms, whatever is in the chain.
- **Automation**: every control can be automated. In Ableton Live, use **Configure** to choose the ones you want on the device.
- **Files**: your sounds are in `%APPDATA%\HeadIntoSound\Last Tone\Presets`, one file per sound, in folders by category.

## With an AI agent
Click the AI badge to allow or block agents. An agent can find and load styles, change the chain, move the sliders and
measure the result ("like this, but warmer and less fizzy"). It can also try several sounds on what you just played
without changing what you hear. It can put up to four sounds side by side for you to choose from by ear, and remembers what you picked and why. Give it a
recording you like, or let it listen to the song on the sidechain input, and play for 5 to 10 seconds: it looks for a rig
that comes close (about 20 seconds). Tell it whether the sound is clean, crunchy or high gain. Everything it does in one go is one step of **Undo**.
