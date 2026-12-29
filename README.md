# My lil

Twelve modules for [VCV Rack 2](https://vcvrack.com/Rack): voices, sequencers, a looper, a mixer and two visual tools.
By A_Development.

They share one panel style. Jack rings show what a jack is for: blue is clock, reset and triggers, lime is pitch,
magenta is modulation. The face on the panel moves its mouth with the signal.

## Modules

| Module | What it does |
|---|---|
| [Acid Bass](docs/readme/acid.md#my-lil-acid-bass-40-hp) | Acid bass voice with a 32-step sequencer and 32 pattern slots |
| [Acid Voice](docs/readme/acid.md#my-lil-acid-voice-14-hp) | The same voice on its own, played from your own sequencer or keyboard |
| [Drums](docs/readme/drums.md) | Drum sequencer with 16 sample pads and a 64-step piano roll |
| [Looper](docs/readme/looper.md) | Five-track stereo live looper with overdub and undo |
| [Arpeggio](docs/readme/toolbox.md#my-lil-arpeggio) | Dual quantizer and arpeggiator that share one scale |
| [Ripple](docs/readme/toolbox.md#my-lil-ripple) | Polyrhythm trigger generator with an envelope |
| [Slider](docs/readme/toolbox.md#my-lil-slider) | Two 8-step slider sequencers that can record CV and gates |
| [Filter](docs/readme/toolbox.md#my-lil-filter) | Resonant 24 dB low-pass, polyphonic |
| [Mixer](docs/readme/toolbox.md#my-lil-mixer) | Eight-strip stereo mixer with sidechain ducking and loudness metering |
| [Duck](docs/readme/toolbox.md#my-lil-duck) | Sidechain ducker for sounds outside the Mixer |
| [Synthscope](docs/readme/synthscope.md) | Grows 3D structures from short scripts and turns them into CV |
| [VJ Link](docs/readme/vjlink.md) | Links a patch to the My Lil VJ visuals app over MIDI |

VJ Link needs the My Lil VJ app and a virtual MIDI port. The other modules need no other app.

## Quick start

1. Add **Acid Bass** and patch its **AUDIO** jack to your audio module.
2. Click a few cells in the step grid. It is already running, so notes play as you place them.
3. Turn the big red **CUTOFF** knob. **RUN** stops and starts the sequencer.

Right-click any module for its extra options.

## Build from source

You need the [Rack SDK](https://vcvrack.com/downloads) (2.6.6 is the version tested here) and Rack's
[build tools](https://vcvrack.com/manual/Building).

```
export RACK_DIR=/path/to/Rack-SDK
make test      # runs the core checks
make install   # builds, then copies the plugin into Rack's plugins folder
```

Linux x64, Mac x64 and Mac ARM64 are built on every pull request. Windows x64 is built locally.

## Problems and ideas

Open an [issue](https://github.com/Adev-io/my-lil/issues). Please include your Rack version, your system, and a small
patch that shows the problem.

## Licence

The Rack plugin is [MIT](LICENSE). The separate VST3 version of VJ Link in [`fl/`](fl) is AGPL-3.0-or-later.
