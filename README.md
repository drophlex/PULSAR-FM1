# PULSAR · FM-1

<p align="center"><img src="docs/images/fmhub-card.png" width="240" alt="PULSAR on the FM-1"></p>

<p align="center"><b>A drum machine for broken beats, inside the M-VAVE FM-1.</b><br>
Dark Funk Durcal design · built at <b>Polaris Sound Lab</b> · Mérida, Yucatán, México</p>

<p align="center">
<a href="https://drophlex.github.io/PULSAR/firmware/"><b>⤓ Install (Chrome / Edge)</b></a> &nbsp;·&nbsp;
<a href="https://drophlex.github.io/PULSAR/firmware/pulsar-fm1-demo.mp4"><b>▶ 60-second demo</b></a> &nbsp;·&nbsp;
<a href="https://drophlex.github.io/PULSAR/firmware/cheatsheet.html"><b>Cheat sheet</b></a> &nbsp;·&nbsp;
<a href="https://drophlex.github.io/PULSAR/"><b>Play it in the browser</b></a> &nbsp;·&nbsp;
<a href="https://drophlex.github.io/PULSAR/firmware/editor.html"><b>Editor</b></a> &nbsp;·&nbsp;
<a href="https://github.com/drophlex/PULSAR#licence"><b>♥ Donate</b></a>
</p>

PULSAR is also a web app and a VST3 / AU plug-in: [drophlex/PULSAR](https://github.com/drophlex/PULSAR). This repository is its FM-1 firmware, as The Firmware Hub lists it.

> **★ Like it? Rate it on [The Firmware Hub](https://thefirmwarehub.com/firmware/pulsar/)** – one click, and it helps other FM-1 players find it. Its native Vibe is in the **VIBE Box Challenge**: [vote 19–26 December](https://thefirmwarehub.com/lab/#contest).
>
> **★ ¿Te gusta? Califícalo en [The Firmware Hub](https://thefirmwarehub.com/firmware/pulsar/)** – un clic, y ayuda a que otros lo encuentren. Su versión Vibe participa en el **VIBE Box Challenge**: [vota del 19 al 26 de diciembre](https://thefirmwarehub.com/lab/#contest).

## What it does

- **The web version's patterns, hit for hit**: 13 styles, the 6 families and the 18 scenes of the Polaris community, 6 patterns each. **OCT+** GENERATE · **OCT−** VARY · **SAVE** UNDO.
- **Four parts**: KIT A and a layer KIT B (synthesized kits 80 · 10 · 66 · 55 · 77 · DEEP · TIGHT · PERC) and **two real breaks** — FUNKY, RIOT, BIG (CC0), 16 slices, pitched to the tempo, plus **your own** in USR1–3.
- **Every bar is alive**: each hit keeps its chance, roll and condition; DENSITY, ROLLS and CHAOS on the knobs.
- **Scenes A–D** (GROOVE · VARIATION · BREAKDOWN · PEAK) on the bar with **ARP**; **AUTO** (**SEQ**) plays a whole arrangement: intro, fills, a build with a riser, the drop.
- **The keys**: black 1–8 are pads, white 1–8 mute KICK SNARE CLAP HATS PERC LAYER BREAK A/B, and **11 one-key tricks** — STUTTER ROLL DRILL REVERSE TAPE FILTER DUB FILL CRUSH WARP DROP (tap = latch, hold = momentary). **REC** records the pads and the tricks.
- **MEMORY A–D** (hold SAVE): the sounds, the pattern, the knobs and the recorded tricks.
- **With a computer**: USB audio into your DAW, the DAW's clock over USB, MIDI OUT of the pattern (KIT A ch 10, KIT B 11, breaks 12–13).
- English by default; **EDIT** switches the screen to Spanish.

## Install

Open **[the installer](https://drophlex.github.io/PULSAR/firmware/)** in Chrome or Edge, connect the FM-1 with a USB-C data cable and press **Install**. It backs up your music first. Or install it from [The Firmware Hub](https://thefirmwarehub.com/). To go back: any other firmware from the hub, or M-VAVE's own updater for the official firmware. Identity **FM-1_962002**.

Tested on a real FM-1. It is new: please report anything odd in [Issues](https://github.com/drophlex/PULSAR-FM1/issues). You install it at your own risk.

## Build

`./build.sh --release 1.8.2-pz2 --identity FM-1_962002` (the JieLi toolchain and AC79 SDK: [BUILDING.md](BUILDING.md)); tests: `sh tests/run_tests.sh`. Releases are built, tested and signed by GitHub from the tag ([.github/workflows/release.yml](.github/workflows/release.yml), The Firmware Hub's `fm1-build`). PULSAR's own code is `firmware/src/pulsar.c`; `firmware/src/pulsar_tables.h` is written from the web version's generator by `tools/pulsar/gen_pulsar_tables.mjs` (run in the [PULSAR](https://github.com/drophlex/PULSAR) repository).

## Credits and licence

GPL-3.0 ([LICENSE](LICENSE)). Built on **[Felucca](https://github.com/hugelton/Felucca) 1.8.2** by Leo Kuroshita (Hügelton Instruments), GPL-3.0: its drivers, sequencer, DRUM and SLICE engines and FX ([docs/FELUCCA-README.md](docs/FELUCCA-README.md), [CREDITS.md](CREDITS.md)). Breaks: [assets/breaks-cc0/CREDITS.txt](assets/breaks-cc0/CREDITS.txt) (CC0). Not affiliated with M-VAVE.

---

## Español

**PULSAR** es una caja de ritmos para beats rotos que corre dentro del M-VAVE FM-1. Abre **[el instalador](https://drophlex.github.io/PULSAR/firmware/)** en Chrome o Edge con el FM-1 conectado por USB y pulsa **Install** (primero respalda tu música).

Los patrones de la web golpe por golpe (19 estilos y 18 escenas de la comunidad), dos kits y dos breaks reales afinados al tempo (y tus propios breaks), escenas A–D en el compás, **AUTO** arma un tema completo, 11 trucos a una tecla que **REC** graba, **MEMORIA A–D** (mantén SAVE), audio USB, reloj USB y MIDI OUT. **EDIT** cambia la pantalla a español. [Hoja de controles](https://drophlex.github.io/PULSAR/firmware/cheatsheet.html) · [demo](https://drophlex.github.io/PULSAR/firmware/pulsar-fm1-demo.mp4).

Diseño de Dark Funk Durcal · hecho en **Polaris Sound Lab**, Mérida, Yucatán, México · [Instagram @polaris.sound.lab](https://instagram.com/polaris.sound.lab) · [YouTube](https://www.youtube.com/PolarisSoundLab) · Si te gusta, **[♥ invítame un café](https://github.com/drophlex/PULSAR#licence)**.
