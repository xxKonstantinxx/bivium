# Bivium

**Two voices, one input. A dual pitch delay for iPhone, iPad and Mac.**

Bivium (Latin for the place where two roads part) splits your sound into two voices. Each one shifts it by its own interval and sends it through its own delay, with its own feedback, tone, pan and level. Use it on its own or as an Audio Unit (AUv3) effect inside your favourite music app.

## Quick start

- **Standalone:** press **PLAY** to hear a built in test sound (Phrase, Plucks or Voice) through the two voices, or choose your microphone or a song under **SOURCE**. **ACTIVE** toggles the effect so you can compare, and you can export the processed song as a WAV file.
- **As a plugin:** load Bivium as an AUv3 audio effect in GarageBand, Logic, AUM, Loopy Pro, Cubasis, Drambo or any AUv3 host. It works on mono and stereo tracks and gives a stereo result.
- **Set an interval:** drag the ruler under a voice sideways. It snaps to semitones and names the interval (5TH, 4TH, OCT). **Fine** adds up to 50 cents either way.
- **Set the echo:** **Delay** (or switch on **Sync** for note values), **Feedback** for how many repeats, **Tone** to darken or thin each repeat, **Pan** and **Level**.
- **Pre or Climb:** in **Pre** every repeat stays at the voice's interval. In **Climb** each repeat goes back through the shifter, so the echoes step up or down in pitch.
- **Both voices:** **Cross** feeds each voice's echoes into the other, **Duck** keeps the echoes down while you play, **Drift** adds slow tape like movement, **Hold** freezes the repeats, **Mix** and **Level** set the blend.

## Support

Need help, found a bug, or have a feature request? Email **[konst.schuetz@gmail.com](mailto:konst.schuetz@gmail.com)** and I'll get back to you.

## FAQ

**How clean is the pitch shifting?**
Single notes land within a cent of the interval across two octaves each way, and chords keep their notes. Bivium places every splice where the waveform lines up instead of at fixed points, which is what removes most of the warble you hear from simple shifters.

**Does it add latency?**
The dry signal passes straight through. A pitch shifter has to look a little into the past, so each voice starts a few milliseconds late, and Bivium subtracts that from the delay time so an echo set to 375 ms arrives at 375 ms. The very first note after you press play can fade in over a tenth of a second when shifting up an octave.

**What does the echo map show?**
Every repeat of each voice as a block at its time (left to right) and pitch (up and down). Pre makes a row, Climb makes a staircase. A line sweeps across after each note you play and lights the repeats as they sound.

**Why do Climb echoes disappear off the top?**
They keep climbing past the range of the map. A small arrow marks where they leave.

## Privacy

Bivium collects nothing. No accounts, no tracking, no analytics, no ads. Read the [Privacy Policy](PRIVACY.md).

---

© 2026 Konstantin Schütz · [Privacy Policy](PRIVACY.md) · [Press](press/)
