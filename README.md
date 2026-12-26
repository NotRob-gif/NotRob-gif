# Game Security & Technology Risk

**UTSA Cybersecurity Student · USAA Ascent Scholar · Seeking a 2027 Internship**

Governance, Risk & Compliance | Reverse Engineering | Game Security

---

I'm working toward a career in governance, risk, and compliance (GRC). I'd especially like to work in security or GRC at a video game company.

I've been taking games apart on my own time, from patching PS2 games to getting two-player driving working in Fallout: New Vegas split screen.

[Read my one-page risk assessment](https://github.com/NotRob-gif/ai-cyber-risk-vimms-lair/blob/main/docs/one-page-summary.md) · [Play SOC Shift](https://notrob-gif.github.io/soc-shift/)

## Cybersecurity and risk management

| Project | What to look for |
| --- | --- |
| [Vimm’s Lair risk assessment](https://github.com/NotRob-gif/ai-cyber-risk-vimms-lair) | An independent case study using public reporting. I worked with Claude to rate 14 risks, plan 22 fixes and compare rules with machine learning on simulated data. |
| [Vimm Check](https://github.com/NotRob-gif/vimm-check) | A PowerShell tool developed with Claude to look for known indicators on Windows. Tests used recreated traces. A clean result cannot rule out infection. |
| [SOC Shift](https://github.com/NotRob-gif/soc-shift) | A browser RPG about investigating campus phishing. I designed the scenario and learning goals. Codex implemented the game. [Try the investigation](https://notrob-gif.github.io/soc-shift/). |

## Open-source contributions to NVForever

The NVForever maintainer assigned me [issue #10087](https://github.com/LootJunkieAzza/NVForever/issues/10087). I tested radio playback and fast travel in game before the latest revisions, and used OpenAI Codex to implement the Rust changes and regression tests.

- **[Radio playback #10096](https://github.com/LootJunkieAzza/NVForever/pull/10096)** uses the MP3 decoder’s reported duration when available so the game can start a track without decoding the entire file first.
- **[World Map input #10097](https://github.com/LootJunkieAzza/NVForever/pull/10097)** keeps the A button used to confirm fast travel from also triggering a scripted action, such as entering a nearby vehicle.

Both pull requests are **awaiting maintainer review**. All Linux and Windows checks passed on my fork, including the regression tests for [radio playback](https://github.com/NotRob-gif/NVForever/actions/runs/51978921256) and [map input](https://github.com/NotRob-gif/NVForever/actions/runs/51978722839).

**Earlier bug reports**

| My investigation | What happened upstream |
| --- | --- |
| [Iron sights drifted during early fire · #9839](https://github.com/LootJunkieAzza/NVForever/issues/9839). I identified when the engine saved a half-raised weapon pose and tested a fix on Windows. | A contributor reproduced the timing error. The project merged [drac38's fix in #9859](https://github.com/LootJunkieAzza/NVForever/pull/9859). |
| [Weapon animations failed to load · #9842](https://github.com/LootJunkieAzza/NVForever/issues/9842). I traced the problem to exact filename matching and tested a workaround across 238 files. | The project merged [flAMeDev96's fix in #10028](https://github.com/LootJunkieAzza/NVForever/pull/10028) and closed the issue. |

## Game security and reverse engineering

- **[Manhunt 2 on PS2](https://github.com/NotRob-gif/ps2-patches/tree/main/manhunt-2)** · I mapped 269 Wii inputs across 99 sequences to the right stick and rebuilt the episode score screen. The motion system uses about 730 MIPS instructions to handle timing and draw prompts. [All PCSX2 patches](https://github.com/NotRob-gif/ps2-patches)
- **[Fallout split-screen driving](https://github.com/NotRob-gif/fnv-split-screen-cars)** · Both players can drive the same vehicle. I tested driver handoff, fast travel and dashboard rendering. In simulation, average host script time fell from 0.65 to 0.11 ms per frame. [Performance measurements](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Performance.md)
- **[NVForever fixes](https://github.com/NotRob-gif/nvforever-fixes)** · Troubleshot split-screen startup, camera controls, hit detection and model paths. I also reduced the Ghoul Tyrant model from 40 shapes to 6 while keeping all 13,710 triangles.

I use Ghidra, PCSX2 and Dolphin with assistance from Claude and OpenAI Codex. My project notes distinguish playtests from simulated measurements.

## Research and software development

- [Seeded Orthographic Steganography](https://github.com/NotRob-gif/sos-steganography): A C++ study of text changes and message recovery across 500 experiments using 100 synthetic texts.
- [RPG character builder](https://github.com/NotRob-gif/Basic-RPG-character-builder-): An early C++ exercise in classes and input validation.

## Tools and frameworks

`C++` · `PowerShell` · `Ghidra` · `Wireshark` · `Kali Linux` · `Git` · `NIST CSF 2.0` · `NIST SP 800-30`

I serve as Campus Liaison for UTSA’s Online Cybersecurity Alliance, participate in Cyber Jedis and am preparing for CompTIA Security+.
