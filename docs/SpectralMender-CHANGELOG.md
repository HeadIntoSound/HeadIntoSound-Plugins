# Spectral Mender: what changed

Newest first.

## 1.3.0 (2026-12-22)

- **Guitar pops: a new detector in Find & fix.** It finds the pop of a pickup switch, a bad cable or a bumped pickup: an
  edge followed by a low thump under the notes. The repair estimates the thump and takes it away, and rebuilds only the
  few milliseconds of the edge, so the notes that ring through the pop stay. It is on in the **Guitar / instruments**
  preset and in a new instance. Turn it off for drums and percussion, where a hit can look like a pop.
- Measured with synthetic pops added to five guitar DIs: 57 of 65 found, their error about 13 dB lower on average. In the
  untouched DIs it reports one event in 75 seconds, a low thump between two notes. Pops from real gear are not measured
  yet.
- A pop that lands together with a picked note can be missed, and a long thump that rings into the next note is only
  partly removed.
- The other detectors and their repairs are the same. Saved projects load as before.

## 1.2.0 (22 Dec 2026)

- **Find & fix repairs short clicks completely.** A click caught by both **Clicks** and **Mouth clicks** was repaired above
  2 kHz only, and its low part stayed as a thump. Clicks up to 2 ms are now repaired over all frequencies, on a much
  shorter span. Mouth clicks and longer noises are repaired as before: there, guessing the low notes does more harm.
  Measured on 10 recordings with added clicks: 12 clicks are 10 to 40 dB closer to the clean original, none is worse.
- Repairs in saved projects stay as they are. Press **Find & fix** again to get the new ones.

## 1.1.0 (17 Dec 2026, released with 1.2.0)

Agents can work on the repairs: see the take, search, repair by hand, measure, undo. Guide: `docs/AGENT_GUIDE.md` in the
repository's root.

- **Agent control** in the menu (⋯), on by default, saved with the project. While an agent works, the bottom bar says
  what it does ("Agent: ..."). Its edits are normal undo steps in the same history as yours.
- A search that finds nothing new no longer adds an undo step.
- **Hear removed** now includes the hum at the edges of other repairs. Before, the hum dipped out for a few
  milliseconds there. Only this listening mode was affected, not the repaired sound.

Detection, repairs and parameters are the same as in 1.0.0, and projects saved with it load as before.

Known: a click caught by both **Clicks** and **Mouth clicks** can keep a low thump (the same in 1.0.0; fixed in 1.2.0).

## 1.0.0 (26 Nov 2026)

First release.
