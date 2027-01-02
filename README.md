## Projects

| Project | Summary |
| --- | --- |
| [Higher-Ed GRC Case Study: Canvas & UTSA (2026)](https://github.com/NotRob-gif/canvas-utsa-grc-assessment-2026) | Comparative GRC case study of the 2026 Instructure Canvas breach and UTSA's August network containment event, based on public disclosures. I mapped both incidents to NIST CSF 2.0, MITRE ATT&CK, FERPA, and Texas compliance frameworks, rated 10 risks, and built a four-phase remediation plan. [Executive brief (PDF)](https://github.com/NotRob-gif/canvas-utsa-grc-assessment-2026/blob/main/exports/canvas-utsa-grc-executive-brief-2026.pdf) |
| [Vimm's Lair Supply Chain Attack: Risk Assessment](https://github.com/NotRob-gif/ai-cyber-risk-vimms-lair) | Independent case study of a December 2026 attack on a download site, based on public reporting. I rated 14 risks, found 9 above an acceptable level, and prioritized 22 fixes mapped to NIST guidance. |
| [Vimm Check](https://github.com/NotRob-gif/vimm-check) | PowerShell script that checks a Windows PC for published indicators of compromise from the same attack. I researched the indicators and defined the detection logic. |
| [SOC Shift](https://github.com/NotRob-gif/soc-shift) | Interactive phishing investigation exercise with 45 practice questions across all five Security+ domains. I designed the scenario and learning goals. [Open in browser](https://notrob-gif.github.io/soc-shift/) |
| [Desk Shift](https://github.com/NotRob-gif/desk-shift) | Active Directory help desk simulator with eight tickets on account recovery, permissions, and escalation. I proposed the concept and the progression from guided practice to independent work. [Open in browser](https://notrob-gif.github.io/desk-shift/) |
| [Seeded Orthographic Steganography](https://github.com/NotRob-gif/sos-steganography) | C++ research project that hides data in text, then tests how easily it can be detected. All 500 experiments recovered the hidden message, but the detector caught every encoded sample. |
| [Fallout: New Vegas — NVForever Engineering & Contributions](https://github.com/NotRob-gif/nvforever-fixes) | I diagnosed and resolved compatibility and performance issues in modded Fallout: New Vegas through engine-level debugging, custom scripts, and compatibility patches. My work covered [11 documented issues](https://github.com/NotRob-gif/nvforever-fixes#find-a-fix), including missing assets, broken enemy behavior, split-screen failures, and performance degradation. I developed six PowerShell tools, [adapted seven vehicles](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Split-Screen-Vehicles/README.md) for split-screen multiplayer, and contributed two fixes that were merged into the NVForever engine. |
| [PS2 Patches](https://github.com/NotRob-gif/ps2-patches) | Frame rate, widescreen, and controller patches for 11 PlayStation 2 games, using Ghidra for reverse engineering. For one game, I converted the Wii version's motion controls to the PS2 controller. |

I used Claude and OpenAI Codex to write much of the code in these projects. Each repository includes a note on AI use.

<details>
<summary><strong>NVForever</strong> · Technical details and test results</summary>## Projects

| Project | Summary |
| --- | --- |
| [AI-Assisted Double Extortion: GRC Case Study](https://github.com/NotRob-gif/ai-double-extortion-grc) | Fictional AI-assisted ransomware case study covering business impact, control gaps, recovery, and disclosure decisions. I scored 9 risks, mapped treatments to NIST CSF 2.0 and CIS Controls v8.1 across a 90-day plan, and built a 13-action post-incident corrective action tracker. |
| [Higher-Ed GRC Case Study: Canvas & UTSA (2026)](https://github.com/NotRob-gif/canvas-utsa-grc-assessment-2026) | Comparative GRC case study of the 2026 Instructure Canvas breach and UTSA's August network containment event, based on public disclosures. I mapped both incidents to NIST CSF 2.0, MITRE ATT&CK, FERPA, and Texas compliance frameworks, rated 10 risks, and built a four-phase remediation plan. [Executive brief (PDF)](https://github.com/NotRob-gif/canvas-utsa-grc-assessment-2026/blob/main/exports/canvas-utsa-grc-executive-brief-2026.pdf) |
| [Vimm's Lair Supply Chain Attack: Risk Assessment](https://github.com/NotRob-gif/ai-cyber-risk-vimms-lair) | Independent case study of a December 2026 attack on a download site, based on public reporting. I rated 14 risks, found 9 above an acceptable level, and prioritized 22 fixes mapped to NIST guidance. |
| [Vimm Check](https://github.com/NotRob-gif/vimm-check) | PowerShell script that checks a Windows PC for published indicators of compromise from the same attack. I researched the indicators and defined the detection logic. |
| [SOC Shift](https://github.com/NotRob-gif/soc-shift) | Interactive phishing investigation exercise with 45 practice questions across all five Security+ domains. I designed the scenario and learning goals. [Open in browser](https://notrob-gif.github.io/soc-shift/) |
| [Desk Shift](https://github.com/NotRob-gif/desk-shift) | Active Directory help desk simulator with eight tickets on account recovery, permissions, and escalation. I proposed the concept and the progression from guided practice to independent work. [Open in browser](https://notrob-gif.github.io/desk-shift/) |
| [Seeded Orthographic Steganography](https://github.com/NotRob-gif/sos-steganography) | C++ research project that hides data in text, then tests how easily it can be detected. All 500 experiments recovered the hidden message, but the detector caught every encoded sample. |
| [Fallout: New Vegas — NVForever Engineering & Contributions](https://github.com/NotRob-gif/nvforever-fixes) | I diagnosed and resolved compatibility and performance issues in modded Fallout: New Vegas through engine-level debugging, custom scripts, and compatibility patches. My work covered [11 documented issues](https://github.com/NotRob-gif/nvforever-fixes#find-a-fix), including missing assets, broken enemy behavior, split-screen failures, and performance degradation. I developed six PowerShell tools, [adapted seven vehicles](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Split-Screen-Vehicles/README.md) for split-screen multiplayer, and contributed two fixes that were merged into the NVForever engine. |
| [PS2 Patches](https://github.com/NotRob-gif/ps2-patches) | Frame rate, widescreen, and controller patches for 11 PlayStation 2 games, using Ghidra for reverse engineering. For one game, I converted the Wii version's motion controls to the PS2 controller. |

I used Claude and OpenAI Codex to write much of the code in these projects. Each repository includes a note on AI use.

<details>
<summary><strong>NVForever</strong> · Technical details and test results</summary>

- **Mod compatibility.** I merged weapon lists from three mods to restore 38 missing entries. I also traced missing creatures to spawn rules lost when a save loaded and adjusted 166 spawn lists to allow more enemy types.
- **Asset troubleshooting.** I found 14 PNG images mislabeled as DDS files. Converting them to DDS restored the dashboard instruments in game.
- **PowerShell tools.** The [six tools](https://github.com/NotRob-gif/nvforever-fixes/tree/main/Compatibility-Fixes) include a save editor that preserves the original, a model copier that verifies files with SHA-256 and a reversible iron sights patch. [13 automated checks](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Compatibility-Fixes/Test-Helpers.ps1) cover the save and model tools.
- **Performance profiling.** I reduced repeated searches for the second player by caching a reference. In a two-player simulation, [average host script time](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Performance-Analysis/Performance.md) fell from 0.65 to 0.11 ms per frame.

</details>

- **Mod compatibility.** I merged weapon lists from three mods to restore 38 missing entries. I also traced missing creatures to spawn rules lost when a save loaded and adjusted 166 spawn lists to allow more enemy types.
- **Asset troubleshooting.** I found 14 PNG images mislabeled as DDS files. Converting them to DDS restored the dashboard instruments in game.
- **PowerShell tools.** The [six tools](https://github.com/NotRob-gif/nvforever-fixes/tree/main/Compatibility-Fixes) include a save editor that preserves the original, a model copier that verifies files with SHA-256 and a reversible iron sights patch. [13 automated checks](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Compatibility-Fixes/Test-Helpers.ps1) cover the save and model tools.
- **Performance profiling.** I reduced repeated searches for the second player by caching a reference. In a two-player simulation, [average host script time](https://github.com/NotRob-gif/nvforever-fixes/blob/main/Performance-Analysis/Performance.md) fell from 0.65 to 0.11 ms per frame.

</details>
