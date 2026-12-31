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
| **Level** | quieter | louder |

## The rig
The blocks at the top are the signal chain, from the guitar on the left to the reverb on the right.
- **Click** a block to see its controls below.
- **Click its lamp** to switch it on or off.
- **Right-click** it to choose another module.
- **Drag Drive A onto Drive B** to swap them. **Drag Mod** to put the modulation before the amp or after the cabinet.

Hold the mouse over any control to read what it does. Changing a module fades over, so you can do it while playing.

- **Guitar** makes your pickup behave like the one the style was made for. It also has a hum remover: choose 50 Hz (Europe)
  or 60 Hz (the Americas), then leave a second of silence so that it can learn the hum.
- **Match** is a gentle ten-band EQ at the end of the tone. Leave it on: several word sliders work through it.
- **Delay** follows the song when **Sync** is on; the Time knob is then dimmed. **Tap** sets the time by hand. Delays go up to 2 seconds; a longer note
  value plays at half or a quarter of its length, and the panel shows the time you hear.
- **The same module in two places**, for example in Drive A and Drive B, shares one set of controls. The panel tells you.

## Comparing sounds
- **A** and **B** hold two sounds. **Copy** puts the current one on the other side, so you can change one and compare.
- **Same loudness** turns the louder one down while you compare. Louder always seems better, so leave it on.
- **Undo** and **Redo** (Ctrl+Z, Ctrl+Shift+Z) cover everything: dials, sliders, loaded styles and what an AI agent did.

## At the bottom
- **Input**: hard playing should peak near -8 dBFS.
- **Measured while you play**: loudness, distortion, brightness and more. Where the style has a target, the lamp shows
  whether you are inside it. **Again** starts over. **Details** opens all measurements (the quietest moments only where a style has a target for them), each with the range the style wants
  and how far off you are; click a block to go back to its controls.
- **Tuner**: always listening. **Mute** silences the output while you tune.
- **Output**: the level of the finished sound, saved with it. A safety stage after it keeps the output below -1 dBFS. It
  does nothing at normal levels; if it works often, turn the output down.

## Good to know
- **Latency** is constant, about 0.5 ms, whatever is in the chain.
- **Automation**: every control can be automated. In Ableton Live, use **Configure** to choose the ones you want on the device.
- **Files**: your sounds are in `%APPDATA%\HeadIntoSound\Last Tone\Presets`, one file per sound, in folders by category.

## With an AI agent
Click the AI badge to allow or block agents. An agent can find and load styles, change the chain, move the sliders and
measure the result ("like this, but warmer and less fizzy"). It can also try several sounds on what you just played
without changing what you hear. Give it a recording you like and play for 5 to 10 seconds, and it looks for a rig that
comes close (about 20 seconds); tell it whether the sound is clean, crunchy or high gain. It matches tone balance and
distortion, not the part, the player or the room. Everything it does in one go is one step of **Undo**.
