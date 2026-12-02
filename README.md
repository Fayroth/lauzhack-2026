<p align="center">
  <img src="docs/portfolio/hero.svg" width="100%" alt="EnergyGuard — Multimodal AI for Fatigue Detection. LauzHack 2026 at EPFL. Camera and input signals with personal calibration on desktop and Android.">
</p>

# EnergyGuard — Multimodal AI for Fatigue Detection

**Team project built at LauzHack 2026, EPFL, Lausanne.**

[Original repository](https://github.com/Fayroth/lauzhack-2026) · [LauzHack projects](https://lauzhack.com/projects) · [Installation and demo runbook](docs/RUNBOOK.md)

## Project Overview

EnergyGuard is a desktop and Android hackathon prototype that estimates fatigue from webcam-derived cues and mouse and keyboard behavior. It learns a personal baseline, explains changes in the live dashboard, and can suggest a break or trigger haptic feedback. A local link guardrail uses the fatigue estimate when deciding whether to show a warning.

## Application Screenshots

<table>
<tr><th>Desktop dashboard</th><th>Android companion</th></tr>
<tr>
  <td><img src="docs/screens/today-dark.png" width="660" alt="EnergyGuard desktop demo showing energy, concentration, recovery, live sensor summaries and a break suggestion."></td>
  <td><img src="docs/screens/phone-today-dark.png" width="175" alt="Android Today screen mirroring the desktop fatigue indicators and coach message."></td>
</tr>
</table>

Original screenshots from the team repository. The desktop dashboard is shown with demo data. [Journal screenshot](docs/screens/journal-light.png)

## Key Features

- **Live fatigue estimates.** Webcam-derived eye metrics and behavioral input features feed a personalized score with readable reasons.
- **Coaching and hardware feedback.** Optional LLM-powered break suggestions, offline templates, and haptic feedback on a supported Logitech mouse or the Android phone.
- **Context-aware link warnings.** The desktop prototype combines local URL rules with fatigue state in the demo inbox and optional Chrome extension.
- **Kotlin Multiplatform.** Desktop JVM and Android share the engine and Compose UI. The Android companion can mirror the desktop state over the local network.

## System Architecture

<p align="center">
  <img src="docs/portfolio/architecture.svg" width="94%" alt="Camera and desktop input features feed a local personal baseline and weighted fatigue score, which drives the dashboard, haptics, coaching and link guardrail.">
</p>

The Python vision sidecar sends eye metrics to the desktop over WebSocket. Native input listeners provide aggregate behavioral features. Shared Kotlin code evaluates fatigue and drives the feedback surfaces. [API and deployment boundaries](https://github.com/Fayroth/lauzhack-2026/blob/ec14292af505c37c704b88d26ee14fac0e94390e/docs/API.md)

## AI & Multimodal Signal Processing

| Layer | Implementation |
| --- | --- |
| Computer vision | LogiInsight face landmarks on the Logitech webcam prototype, with a MediaPipe fallback. The sidecar derives features such as blink rate, eye closure and PERCLOS. |
| Behavioral features | Mouse overshoot and direction changes, inter-key timing and correction counts. The keyboard stream represents timing and correction events. |
| Fatigue estimation | Statistical calibration against a personal baseline, rolling windows and weighted fusion across available signals. Smoothing and hysteresis stabilize the reported fatigue level. |
| LLM coach | OpenRouter generates optional coaching from a compact numerical summary, with requests limited to at most one per ten minutes. Offline templates cover the same feedback flow. |

The fatigue engine uses statistical scoring and heuristics. Face landmark estimation uses existing vision components, and the LLM is used for coaching.

## My Contributions

**Zyad Tajeddine · Desktop signal processing and hardware integration**

- Implemented `JNativeHookInputSource` and `InputStatsCalculator` to collect live mouse and keyboard signals and compute behavioral features over rolling windows. Added unit tests for overshoot, jitter, timing, corrections and window expiry. [Input and unit-test commit](https://github.com/Fayroth/lauzhack-2026/commit/21f109f)
- Adapted input-only calibration to the five-second cadence of the real input source and added a regression test for the 60-second baseline. [Calibration commit](https://github.com/Fayroth/lauzhack-2026/commit/6c0cdf0)
- Integrated Logitech MX Master 4 haptics over Bluetooth HID in Kotlin using hid4java, with fallback feedback when the mouse is unavailable. [Haptics commit](https://github.com/Fayroth/lauzhack-2026/commit/b687281)

## Technical Stack

**Kotlin Multiplatform · Compose Multiplatform · Python · LogiInsight · MediaPipe · WebSocket · JNativeHook · hid4java · OpenRouter · Chrome Extensions · Gradle**

## Installation & Demo

Install **JDK 17+**. The desktop demo runs with scripted inputs. On Windows, from the repository root:

```powershell
$env:EG_DEMO = "1"
.\gradlew.bat :composeApp:run
```

On macOS or Linux, use `EG_DEMO=1 ./gradlew :composeApp:run`. The dashboard supports **1–3** for its tabs, **F2** for the demo inbox and **F5** to replay. The [runbook](docs/RUNBOOK.md) preserves the live sensor setup, Android install and pairing, optional Chrome extension, hardware requirements and test commands.

## Team & Acknowledgements

**Ali El Bouiri · Ismail Ibnmajah · Mehdi Boutaleb · Zyad Tajeddine**

Built for the **Logitech** multimodal webcam challenge, **JetBrains** Kotlin Multiplatform challenge, and **AXA** frugal multimodal AI challenge. The [official challenge descriptions](https://lauzhack.com/challenges) explain the themes. The [team build log](https://raw.githubusercontent.com/Fayroth/lauzhack-2026/ec14292af505c37c704b88d26ee14fac0e94390e/docs/BUILD_LOG.md) documents contributions, reused components and attribution.
