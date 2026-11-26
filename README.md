<div align="center">

# Lichii Switch 2 Emulator — High-Performance Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://alarabymohamed007-png.github.io/lichii-switch-2-emulator/)

[![ps-core](https://img.shields.io/badge/PS--CORE-SCRIPT-e11d48?style=flat-square&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-2.8K-f43f5e?style=flat-square&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_11-be123c?style=flat-square&labelColor=0d1117)]()

</div>

---

Lichii Switch 2 Emulator is a Windows-native emulation environment engineered for high-fidelity execution and sustained throughput under demanding workloads. core leverages a Vulkan 1.3 rendering backend with asynchronous shader compilation, driven synchronization tuning, and optional or upscaling to balance image quality against frame delivery across NVIDIA, AMD, and Intel hardware. An extensible configuration layer exposes fine-grained control over submission lag, memory behavior, and advanced rendering paths, allowing operators to tailor performance to their specific silicon. Portable by design, emulator keeps keys, firmware, saves, and settings in a self-contained profile directory, with diagnostic logging and runtime telemetry available for profiling and troubleshooting. A separate companion launcher supplies local services and title-specific provisioning, while emulator itself remains an openly accessible, openly extensible foundation for legitimate personal use.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Native x86-64 execution pipeline:** Lichii translates guest ARM64 instructions through a tiered JIT with block-level caching, so hot code paths are compiled once and reused across frames instead of being re-decoded each time.

- **Vulkan 1.3 rendering backend:** All work is submitted through a modern Vulkan command pipeline with asynchronous shader compilation, keeping frame pacing stable while new pipelines build in background.

- **Multi-threaded CPU emulation:** Guest cores are mapped onto host worker threads with a scheduler that respects emulated title's synchronization primitives, so multi-core workloads scale across modern desktop processors.

- **Persistent shader and pipeline caches:** Compiled shaders and pipeline state objects are stored on disk between sessions, cutting first-run stutter and shortening warm-start times on repeat launches.

- **Configurable frame synchronization:** An adjustable submit-lag mechanism lets guest title run ahead of renderer by a tunable margin, balancing raw frame rate against texture stability per class.

- **Per-title configuration profiles:** Settings are stored per application ID, so resolution scale, upscaler choice, and performance switches can differ between titles without manual reconfiguration.

- **Resolution scaling with upscaling:** Internal render resolution can be multiplied from native baseline and reconstructed to display size, letting lower-end trade image sharpness for frame rate.

- **Detailed diagnostic logging:** Frame-time summaries, busy share, and per-session statistics are written to structured logs, giving maintainers reproducible data when investigating regressions.

- **Portable, self-contained layout:** Keys, firmware, saves, and configuration live inside a single application folder, so installation can be moved or backed up as one unit.

- **Integrated update mechanism:** Version checks run in background and report availability without interrupting a running title; installation is deferred until emulation session is stopped.

- **Keyboard and gamepad input mapping:** Controller bindings are remappable per profile, with support for common desktop gamepad APIs and configurable dead zones.

- **Save-state and suspend support:** Emulation state can be captured and restored, allowing quick iteration during testing without replaying introductory sequences.

- **Modular graphics backends:** renderer is abstracted behind a backend interface, so alternative rasterization paths can be selected without altering emulation core.

## How it works

Lichii Switch 2 pairs a high-level emulation core with a Vulkan 1.3 rendering backend and a translation layer that maps console's native graphics commands onto your desktop. On launch, emulator loads decryption keys and firmware from portable `user` directory, mounts game image, and begins intercepting CPU instructions, translating them through a just-in-time recompiler before they reach host processor. JIT compiles hot code paths once and caches them, so repeated frames execute from native code rather than being reinterpreted.

graphics pipeline works in two stages. A side command processor decodes console's submission stream and reconstructs draw calls, render passes, and resource barriers for host API. Shader programs are decompiled from their native form and recompiled to SPIR-V for Vulkan, with a shader cache persisted to disk so later sessions start without recompilation stutter. Texture and buffer data live in a unified memory pool managed by emulator, which tracks which resources game has written and which still needs, keeping reads and writes coherent across boundary without redundant synchronization.

Audio is synthesized by a dedicated DSP emulation thread that runs ahead of rendering and feeds a low-latency output ring, while input events are polled from host and injected into console's controller state at start of each frame. Save data is written through a virtualized filesystem backed by portable `user` folder, so game saves remain self-contained and travel with installation. configuration layer exposes resolution scaling, upscaling modes, and asynchronous shader compilation, and emulator exposes its own remote transport for local multiplayer sessions. Timing is driven by a cycle-accurate scheduler that keeps CPU,, and audio threads in step, with configurable leeway so stronger hardware can run renderer ahead of simulation without desynchronizing game logic.

Every frame emulator records diagnostics — average frame rate, percentile lows, and utilization — which are summarized at shutdown for troubleshooting. Advanced users can override defaults through a plain-text switches file beside executable, letting them trade latency for throughput or disable individual subsystems when isolating a problem.

## Compatibility

emulator is designed for Windows 10 and 11 on x64 hardware, and it depends on a Vulkan 1.3-capable graphics adapter. NVIDIA receive most validation, with AMD cards confirmed working on recent drivers such as RX 9070 XT; Intel graphics are supported in principle but have not been verified. A current vendor driver is required for stable rendering and upscaling.

Firmware and title support follow emulator's general compatibility model. A firmware version of 23.0.1 is tested baseline, and project expects your own legally obtained console keys and firmware files. Title compatibility varies by software: emulator targets broader Switch 2 library, with most thorough testing applied to titles project was around. Software that relies on unusual peripheral configurations or unverified system services may require adjustments or may not yet render correctly.

Online functionality is scoped to locally hosted sessions. emulator supports local play through its companion launcher, including host redirection over IPv4 and IPv6 and loopback-only networking. Public matchmaking services are not part of compatibility scope, and titles that depend on official servers will not connect outside local setup.

Upscaling is handled through AMD on every, with optional NVIDIA available on RTX-class hardware when vendor runtime files are supplied locally. Resolution scaling from 1x through 2x is supported, and recommended preset depends on tier and display resolution.

Known compatibility boundaries include memory pressure causing texture pop-in on systems with limited RAM plus page file, first-launch shader compilation stutter after an update, and untested Intel behavior. Save data compatibility follows emulator's save format; corrupted saves caused by force-closing during a write are recoverable by moving affected save folder aside and restarting.

## FAQ

**What hardware do I need to run Lichii Switch 2 Emulator?** A Windows 10/11 x64 machine with a Vulkan 1.3-capable. NVIDIA cards are recommended and best tested; AMD and Intel work through but are less validated. A current driver is required, and more VRAM helps when raising internal resolution multiplier.

- **Which firmware and keys does emulator require?** Lichii needs your own `prod.keys` and `title.keys` plus a Switch 2 firmware dump. Place key files in `user\keys\` or use built-in key installation option, and install firmware from a folder or archive through Tools menu. Firmware is version-sensitive, so keep a known-good dump on hand when troubleshooting.

- **How does resolution multiplier interact with upscaling?** Resolution setting scales game's native 1108x624 render target before or upscales it to your display. Higher multipliers raise cost roughly linearly, so pair 1x or 1.5x with mid-range cards and reserve 2x for high-end. mode has a minor effect on frame rate compared with resolution multiplier, so keep on Quality.

- **Can I use instead of?** Yes, on NVIDIA RTX cards. Enable NVIDIA option in graphics configuration panel and let emulator fetch NVIDIA's runtime files, or supply them manually in expected folder. can be switched live during play with upscaler hotkey; if it fails to initialize, emulator falls back to automatically.

- **Why does first launch stutter?** Shader compilation runs on first boot and after each version change, producing temporary hitches while pipeline cache fills. Asynchronous shader compilation reduces impact, and subsequent launches are markedly smoother once cache is populated.

- **How do I update Lichii Switch 2 Emulator?** Recent builds check for updates themselves and offer an in-app install verified against a checksum. Updates never run mid-session; they wait until emulation is stopped. A rollback option restores previous version, and your keys, saves, and configuration files are preserved across updates.

- **Where are logs and diagnostic output written?** Runtime logs live under emulator's `user\log` directory, and per-session summaries are appended when game closes. These files record average frame rate, low percentiles, and utilization, which are details needed for a useful bug report. Review logs for private information before sharing them.

- **Does emulator include any game files?** No. Lichii ships without games, keys, or firmware. You must supply dumps you created yourself from hardware you own. project is unaffiliated with any platform holder or game publisher.

- **Which settings give best stability-to-performance ratio?** Keep mode on Fast, enable asynchronous shader compilation, use Mailbox VSync, and leave anti-aliasing off since upscaler handles it. bundled configuration already applies these values; adjust resolution multiplier first when tuning for your.

- **What should I do if a title fails to boot or shows graphical artifacts?** Delete shader cache under `user\cache\shader\` and relaunch, then confirm your firmware and keys match a known-good dump. Toggle frame-ahead and synchronization switches in `nx2_switches.txt` one at a time to isolate timing-related flicker. If problem persists, capture log from affected session and report it with your model and driver version.

## Disclaimer

This software is provided strictly for interoperability and preservation purposes. Lichii Switch 2 Emulator is an independent, clean-room-compatible runtime that reproduces documented behavior of target console's system services on Windows hosts. It ships with no game content, no cryptographic keys, and no firmware images; operation requires user-supplied dumps that you have produced from hardware you own. maintainers do not distribute, link to, or facilitate acquisition of copyrighted material.

emulator's compatibility layer, JIT recompiler, graphics translation pipeline, and audio backend are engineered to execute legally obtained software dumps in a research and archival context. Accuracy and performance characteristics vary by title, driver, and host configuration; compatibility matrix documents tested titles and known regressions. Features such as save-state serialization, controller mapping, resolution scaling, and shader caching are provided to support legitimate use of your own dumped content.

Running emulator outside scope permitted by your local copyright law, or using it to execute software you did not lawfully obtain, is not a supported use case. You are solely responsible for ensuring that your use of this software and any associated files complies with applicable law and with terms under which original software was licensed to you. project accepts no liability for misuse, data loss, or damages arising from operation of emulator, including but not limited to hardware instability caused by untested graphics drivers or overclocked configurations.

Bug reports and compatibility data are welcome through project's issue tracker; reports that reference or request copyrighted material will be closed. Trademarks and product names referenced in documentation remain property of their respective owners and are used only for identification and descriptive purposes.

## License

Lichii Switch 2 Emulator is distributed under GNU General Public License v3.0 or later (GPL-3.0-or-later). complete license text accompanies every release and governs use, modification, and redistribution of software.

Under these terms, you may run emulator for any purpose, study and modify its source code, and redistribute copies or modified versions, provided that derivative works remain under same license and that copyright notices are preserved. source code for Lichii Switch 2 Emulator, including any modifications distributed in binary form, is made available in accordance with these obligations.

Lichii Switch 2 Emulator is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with software or its use.

No proprietary firmware, decryption keys, or game content is distributed with Lichii Switch 2 Emulator. Operation requires user-supplied `prod.keys`, `title.keys`, and firmware dumped from hardware you own. Users are solely responsible for ensuring their use of emulator and any associated files complies with applicable law in their jurisdiction.

NVIDIA support is implemented through NVIDIA Streamline, which is distributed under MIT license. NVIDIA's runtime files are obtained by user and are not bundled with Lichii Switch 2 Emulator.

For authoritative terms, refer to `LICENSE.txt` file included with each release.