<p align="center"><img src="screenshots/logo.png" alt="3DMark 2026 logo" width="96"></p>
<h1 align="center">3DMark 2026</h1>
<p align="center">UL Solutions benchmark suite for testing GPU, CPU and storage performance on Windows</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-BSD-3-Clause-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-2.32.8919-informational">
</p>

<p align="center"><a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#how-to-install">How to install</a> · <a href="#requirements">Requirements</a> · <a href="#faq">FAQ</a></p>

<p align="center">
  <a href="https://software-expert.cc/download_3dmark-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

3DMark 2026 is the current Windows release of UL Solutions' benchmark suite, version 2.32.8919, published on 13 October 2026. The installer bundles the app and its SystemInfo component, which reads the hardware and driver details that go into every result. The home screen opens on a Recommended list chosen for the machine it is running on: Time Spy on a DX12 desktop, Steel Nomad on a newer GPU, Steel Nomad Light on laptops, and Wild Life or Solar Bay on phones and always-connected devices.

Time Spy and Time Spy Extreme measure DX12 performance, Port Royal does real-time ray tracing, Speed Way covers DX12 Ultimate features such as mesh shaders and variable rate shading, and Solar Bay runs the same ray-traced workload on mobile-class hardware. Steel Nomad came in as a cross-platform non-ray-traced test that works on GPUs from any vendor, from desktop cards to handhelds, and CPU Profile, Storage Benchmark and the stress tests round out the suite. The Basic edition on Steam is free and runs the benchmarks, while Advanced and Professional unlock custom runs, result comparisons, offscreen tests, looping and frame-time charts. This repository covers the Windows edition: requirements, features, install steps, screenshots and a short FAQ. It is an independent reference page, and the button above leads to our own download page.

## Screenshots

![3DMark home screen with the Recommended benchmarks list, CPU Profile and Storage Benchmark tiles](screenshots/3dmark-2026-2.jpg)

![3DMark graphics test render from the Steel Nomad scene](screenshots/3dmark-2026-1.jpg)

<p align="center">
  <a href="https://software-expert.cc/download_3dmark-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Features


- **Time Spy and Time Spy Extreme:** DirectX 12 benchmarks at 1440p and 4K that test the GPU and CPU separately and combine the scores into an overall result.
- **Steel Nomad and Steel Nomad Light:** A modern non-ray-traced test for any GPU vendor, with a lighter variant for laptops, handhelds and phones.
- **Port Royal:** Real-time ray tracing benchmark for DX12 Ultimate graphics with a separate score and feature tests.
- **Speed Way:** DX12 Ultimate benchmark with mesh shaders, sampler feedback and variable rate shading, aimed at the newest cards.
- **Fire Strike, Wild Life and Solar Bay:** Older DX11 hardware gets Fire Strike, mobile devices get Wild Life, and Solar Bay measures ray tracing on phones and thin laptops.
- **CPU Profile and Storage Benchmark:** CPU Profile measures gaming-class processor performance across thread counts, and Storage Benchmark tests real-world loading and throughput of SSDs.
- **Stress tests:** Looped runs with frame-rate and temperature monitoring, used to check stability after overclocking or to test cooling.
- **Feature tests:** Small built-in tests for VRS, mesh shaders, DLSS, FSR, XeSS, DirectStorage, PCIe and sampler feedback, each with a frame-rate chart.
- **Result charts and comparison:** Every run stores a result file with hardware details and an online comparison, and the paid editions add custom settings and offline modes.

## What's new in 2.32.8919

- **Time Spy and Time Spy Extreme**
- **Steel Nomad and Steel Nomad Light**
- **Port Royal**
- **Speed Way**

## How to install

1. Press the download button on this page and save the 3DMark installer from the landing page, then run setup on Windows 10 or 11.
2. Follow the wizard to pick the install folder and the benchmarks to download. The installer can fetch test content on demand to keep the download small.
3. Open the Benchmarks tab and pick a test from the Recommended list or the full list. Each test shows the required hardware and expected score range.
4. Run the test, then read the score card: graphics, physics and combined scores, the frame-rate graph and a comparison with similar systems.
5. Use the Stress Tests tab to run a loop of 5 to 50 passes and watch frame-rate stability and temperatures over time.
6. Switch to Results to keep a history of runs on the machine, export results, or compare a run against the online database.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 10 64-bit or Windows 11 | Windows 11 64-bit, latest updates |
| Processor | Dual-core x86 with SSE2 | Quad-core desktop or mobile CPU |
| Memory (RAM) | 4 GB | 8 GB or more for Steel Nomad and Port Royal |
| Graphics | DirectX 12-capable GPU, 2 GB VRAM | Discrete GPU with 8 GB VRAM or more for ray-tracing tests |
| Disk Space | About 10 GB free | SSD with 30 GB free for all test content |
| Display | 1280 x 720 or higher | 1920 x 1080 display |

## Compatibility

- Windows 10 and 11, 64-bit; the app is also on Steam and Microsoft Store
- DirectX 12 hardware, with separate tests for DX11 and DX12 Ultimate cards
- Steel Nomad Light and Solar Bay run on Windows on Arm devices and laptops with integrated graphics
- Free Basic edition on Steam; Advanced and Professional editions are paid upgrades on the UL store
- Benchmarks are also available for Android, iOS, macOS and Linux, with cross-platform results for Steel Nomad and Solar Bay

## FAQ

<details>
<summary>Is 3DMark free?</summary>

Yes, the Basic edition is free on Steam and runs the main benchmarks. Advanced and Professional editions, sold on UL's store, add custom test settings, offscreen runs, looping and deeper result comparison. The installer is not hosted here; the button above points to our download page.

</details>

<details>
<summary>What is new in version 2.32.8919?</summary>

It is a minor update that does not change scores. It fixed Explorer mode for the VRS feature test, fixed Explorer mode for Steel Nomad Light on Windows on Arm, and updated the benchmark recommendations for Windows on Arm devices.

</details>

<details>
<summary>Why is my score different from other results?</summary>

Scores depend on the GPU, the CPU, the driver, memory speed and the display resolution. The app records those details with the run, and the result page compares your run with systems using the same hardware.

</details>

<details>
<summary>Which test should I run first?</summary>

Use the Recommended tab. On a DX12 desktop it suggests Time Spy and Steel Nomad, on a laptop it adds Steel Nomad Light, and for ray tracing it points to Port Royal or Speed Way.

</details>

<details>
<summary>Does 3DMark work offline?</summary>

The benchmarks and stress tests run without a connection once the test content is downloaded. Result submission, online comparisons and content downloads need internet access.

</details>

<details>
<summary>Can 3DMark test a new PC build?</summary>

Yes. Run a suite, then the stress tests for a loop, and watch the frame-rate graph and temperatures. A stable result across the loop is the usual sign that the cooling and clock settings hold up.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_3dmark-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>


*Search tags: 3dmark 2026 · 3dmark 2026 free download · 3dmark 2026 full version · 3dmark 2026 offline installer · 3dmark 2026 windows 11 · 3dmark 2026 windows 10 · 3dmark 2026 setup · 3dmark 2026 x64*

## Credits

This guide and its screenshots were prepared by independent maintainers. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands are property of their respective owners.

## License

Released under the BSD-3-Clause License. Copyright (c) 2026 Lukas Brandt.
