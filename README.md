<div align="center">

# Lossy Audio Character Shaper — Media Editor 🎛️

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://teacherpleng.github.io/goodhertz-lossy/)

[![setup](https://img.shields.io/badge/setup-847-e11d48?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-5%2B-f43f5e?style=plastic&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-production-2ea44f?style=plastic&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/os-win_11-be123c?style=plastic&labelColor=0d1117)]()

</div>

---

Goodhertz Lossy turns codec damage into a paintbrush for your mix, letting you dial in the grit of MP3, the warble of streaming, and the crunch of vintage digital converters with tactile precision. Every bitcrush, filter sweep, and loss artifact sits on its own control surface, so you can sculpt degradation per track or wash a full mix in lo-fi character. Built for Windows 10 and 11, it moves fluidly between DAW plugin and standalone re-encoder, with a batch workflow that keeps your texture consistent across folders of stems. Reach for it whenever you want to hear your audio through the lens of distribution, or simply to make something beautifully broken.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Codec Profiles** — choose from MP3, streaming, and vintage digital profiles, each with its own quantization curve and band-limit signature.
- **Bitrate Targeting** — set an effective bitrate floor and let the engine sculpt artifacts to match.
- **Bitcrush Section** — dial bit depth and sample-rate reduction independently from codec loss.
- **Pre and Post Filters** — band-limit input before encoding, then color the output after.
- **Artifact Scope** — toggle loss artifacts, quantization noise, and high-frequency smear per module.
- **Mix and Bypass** — blend dry and degraded signal with a single control, then A/B compare with latency compensation.
- **Preset Library** — load factory presets for radio, phoneline, and streaming-approximation contexts.
- **Batch CLI** — re-encode whole folders through `lossy-cli.exe` using the same profile parameters.

## How it works

Lossy treats audio like a signal pushed through a chain of imperfect pipelines. Audio enters the plugin, gets band-limited by a pre-filter that mimics the input stage of a codec, then passes through a modeled quantizer that reproduces the coarseness of MP3, streaming, or early digital transmission. The engine shapes artifacts according to the chosen profile: pre-echo, high-frequency smear, warble, and quantization grit are all parameterized rather than random, so you can dial in the exact texture of a degraded stream and reproduce it across sessions.

Each codec profile carries its own fingerprint. MP3 profiles introduce gentle high-end rolloff and subtle pre-echo; streaming profiles tighten the band-limit and raise quantization noise; vintage digital profiles crush the signal with a harder, more digital character. The Bitcrush section sits alongside the codec engine, letting you push bit depth and sample-rate reduction independently from the loss stage. A post-filter colors the output after encoding, so you can warm, dull, or sharpen the degraded signal before it leaves the plugin. Artifact Scope lets you isolate which modules are active, so you can audition loss alone, crush alone, or any combination.

The workflow is built for auditioning. Mix blends dry and degraded signal on a single control, and A/B compare swaps between latency-compensated slots so you can hear the difference without a timing jump. Presets capture a full profile plus all module settings, and the same parameters carry over to the standalone processor and the batch re-encoder, so a texture you craft on one track can be stamped across a whole folder of stems. Every stage reports its latency to the host, keeping parallel processing phase-aligned.

## Workflow

Start by dropping a source onto the canvas: a single stem, a folder of takes, or a full mix bus. Lossy reads the file, paints a waveform, and waits for a codec profile before it touches a single sample.

Pick a profile from the rack, MP3 320 for a gentle shimmer, Streaming 64 for dialogue grit, Vintage 32 for shredded digital texture, or Custom to sculpt your own. Each profile previews its artifact character in real time, so you can hear the band-limit tighten and the quantization bloom as you scroll.

Shape the damage with the module strip. The Bitcrush section reduces bit depth and sample rate on its own, the Pre and Post filters carve the spectrum before and after encoding, and the Artifact Scope lets you solo loss, crush, or filter so each layer stays audible while you tweak.

Set your blend and compare. The Mix control fades between the untouched signal and the degraded version, while A/B slots hold two full settings side by side for instant swaps. Latency compensation keeps the comparison seamless when hosted in a DAW.

When the character is right, save it. Custom presets land in the shared preset bank and follow you between the plugin and the standalone app. Send a folder through the batch CLI with matching profile parameters and every file inherits the same texture.

For per-track work, process each stem through an identical profile with make-up gain off, then sum them in the host for a coherent degraded mix. For quick auditions, the standalone app opens a single file and renders a preview without a DAW session.

The workflow stays deliberately visual: hear the artifact, adjust the layer, compare the blend, commit the render.

## FAQ

### Which codec profile best captures the feel of a streaming service?

The Streaming 64 profile channels the warble, band-limiting, and high-frequency drizzle typical of low-bitrate delivery. Reach for MP3 128 when you want a gentler, more forgiving approximation that still whispers "compressed" without shouting it.

### Can I process stems individually and reassemble them cleanly?

Absolutely. Run every stem through the same profile with make-up gain switched off so relative levels stay glued together, then sum them back in your DAW. The batch mode in the helper CLI stamps identical settings across an entire folder, so a dozen stems land in the same sonic neighborhood without manual matching.

### Does the tool ever transmit my audio anywhere?

No. Optional usage telemetry, when you switch it on, counts anonymous feature touches only. Audio, preset contents, and file names stay on your machine and never leave the building.

### How do I audition degradation without committing to it?

Park the mix control at a comfortable blend point and flip the A/B compare shortcut to hear dry versus degraded side by side. Latency compensation keeps the swap seamless, so you hear the character shift, not a timing hiccup. When a setting earns its keep, save it as a preset and the same fingerprint follows you into the CLI.

### What is the difference between the Bitcrush section and the codec profiles?

The codec profiles model the loss, band-limit, and quantization behavior of real-world encoders. The Bitcrush section is a separate, hands-on texture tool that reduces bit depth and sample rate independently, letting you stack deliberate grit on top of codec character or dial in crushed artifacts with the codec stage bypassed entirely.

### Can I keep plugin and batch processing in sync?

Yes. Presets live in a shared bank that both the plugin and the standalone CLI read from, so a profile you sculpt inside your DAW travels straight into folder-wide re-encoding runs. Settings sync is on by default and can be toggled per machine.

### What happens if a batch run skips a file?

Skipped files usually mean an unsupported input format or a mismatched codec token. Re-run with the dry-run flag to preview planned actions, check the session log, and confirm every flag value matches a supported profile before the real pass.

## License

Goodhertz Lossy ships under the MIT License, giving you a clear, permissive path to fold codec degradation into your own creative workflow. In practice, that means you can drop the VST3, standalone processor, preset library, and batch CLI into personal sessions, client projects, or commercial releases without friction, and reshape the code to match your studio's signal flow. The license keeps attribution intact while leaving the canvas open: fork the modeling curves, extend the artifact scope, or wire the CLI into a larger rendering pipeline. Think of it as a studio key rather than a locked door — the codec character is yours to sculpt, and the terms simply ask that the original credit travels alongside your derivative work. Review the full license text in the repository to understand the exact permissions and warranty disclaimers before you begin mixing, distributing, or adapting the tool.