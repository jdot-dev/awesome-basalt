# Awesome Basalt [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="https://basaltllm.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jesdga95/basalt/main/assets/basalt-lockup-dark.png">
      <img src="https://raw.githubusercontent.com/jesdga95/basalt/main/assets/basalt-lockup-light.png" alt="Basalt" width="360">
    </picture>
  </a>
</p>

Tools, tuning guides, and client integrations for [Basalt](https://github.com/jesdga95/basalt), a local inference engine optimized for NVIDIA Blackwell. Find a launcher, tune a model pack, or connect a coding agent to a running server.

Entries marked **Official** are maintained by the Basalt project.

## Contents

- [Desktop & terminal](#desktop--terminal)
- [Tuning](#tuning)
- [Coding agents](#coding-agents)
- [Client setup](#client-setup)
- [Other GPUs](#other-gpus)

## Desktop & terminal

- [Basalt Desktop](https://github.com/jesdga95/basalt-desktop) - **Official.** Install and configure Basalt, then chat with a local or remote engine from macOS, Windows or Linux. ![Stars](https://img.shields.io/github/stars/jesdga95/basalt-desktop?style=social)

Two projects use the name **Basalt Launcher**. Check the owner before installing.

- [cdsama/BasaltLauncher](https://github.com/cdsama/BasaltLauncher) ![Stars](https://img.shields.io/github/stars/cdsama/BasaltLauncher?style=social) - Windows launcher with a Chinese, English or Japanese UI for engine releases, Hugging Face model downloads and conversion, launch profiles and model tests.
- [Hjialiang/basalt-launcher](https://github.com/Hjialiang/basalt-launcher) ![Stars](https://img.shields.io/github/stars/Hjialiang/basalt-launcher?style=social) - Single-file Windows launcher for engine versions, models, launch parameters, hardware metrics and LAN access.
- [Basalt Control Panel](https://github.com/Autoramurp/basalt-control-panel) ![Stars](https://img.shields.io/github/stars/Autoramurp/basalt-control-panel?style=social) - Windows launcher and control panel with hardware-aware tuning, benchmarks, model management and live monitoring.
- [bexe](https://github.com/PierpaoloPernici/bexe) ![Stars](https://img.shields.io/github/stars/PierpaoloPernici/bexe?style=social) - Start and monitor Basalt servers from a terminal on Linux or Windows.
- [BibuLM](https://github.com/Capybaraclette/BibuLM) ![Stars](https://img.shields.io/github/stars/Capybaraclette/BibuLM?style=social) - Run and benchmark Basalt alongside other engines, including llama.cpp and vLLM, in one desktop app for Windows, Linux or macOS on Apple silicon.
- [Basalt Studio](https://github.com/ProteusFR/Basalt-Studio) ![Stars](https://img.shields.io/github/stars/ProteusFR/Basalt-Studio?style=social) - Windows x64 desktop app for NVIDIA Blackwell that installs Basalt, imports or discovers `.basalt` models, chats with them and monitors the server.

## Tuning

- [Basalt Forge](https://github.com/giveen/Basalt.Forge) ![Stars](https://img.shields.io/github/stars/giveen/Basalt.Forge?style=social) - Estimate a profile for your hardware or benchmark several configurations for the same pack on Linux or Windows.
- [GPU planning guide](https://github.com/jesdga95/basalt/blob/main/docs/configuration/gpus.md) - **Official.** Check what fits with `--gpu-plan` before loading weights. Use the same GPU order, context and KV format you intend to serve.
- [Qwen4-35B-A3B NVFP4 recipes](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) ![Stars](https://img.shields.io/github/stars/aktor-lab/Qwen4-Basalt-NVFP4?style=social) - Benchmarked recipes and pinned engine builds for running Qwen4-35B-A3B NVFP4 on Blackwell GPUs from 16 GB cards to a DGX Spark.
- [Qwen4 language fix](https://github.com/yi-sudo/qwen4-langfix-basalt) ![Stars](https://img.shields.io/github/stars/yi-sudo/qwen4-langfix-basalt?style=social) - Patch for Basalt v0.7.0 that reduces cross-language token leakage in Qwen4-35B-A3B answers, with measured leak and accuracy results.
- [DGX Spark Qwen4 recipe](https://github.com/Blackwellboy/qwen4-be-spark) ![Stars](https://img.shields.io/github/stars/Blackwellboy/qwen4-be-spark?style=social) - Benchmarked single-DGX Spark setup for Qwen4-35B-A3B with Basalt patches, a DFlash2 drafter pack and tuning notes.
- [Community runs](https://basaltllm.com/community/) - **Official.** Compare benchmark runs from other users and submit your own with `basalt-bench --community`.
- [Buckwell](https://github.com/fawnster/buckwell-v1) ![Stars](https://img.shields.io/github/stars/fawnster/buckwell-v1?style=social) - Patch and five launch tiers for running Qwen4-35B-A3B NVFP4 on NVIDIA Blackwell (`sm_120`) GPUs on Windows and Linux, with reproducible benchmarks and known limitations.
- [SSDamn](https://github.com/selimsengil/ssdamn) ![Stars](https://img.shields.io/github/stars/selimsengil/ssdamn?style=social) - Basalt fork with an SSD-backed decode path that runs DeepSeek-V4.1-Flash and Mistral 5 Nano on one 16 GB GPU with 16 to 64 GB of RAM on Linux and Windows.
- [NemoChonk-95B recipe](https://github.com/aktor-lab/NemoChonk-95B-Basalt) ![Stars](https://img.shields.io/github/stars/aktor-lab/NemoChonk-95B-Basalt?style=social) - Verified serving recipe, pinned engine build and `.basalt` pack for Mistral NemoChonk-Nano-95B-A7B on NVIDIA Blackwell, tested on a DGX Spark and an RTX PRO 6000.

## Coding agents

Two projects use the name **pi-basalt**. Check the owner before installing.

- [PierpaoloPernici/pi-basalt](https://github.com/PierpaoloPernici/pi-basalt) ![Stars](https://img.shields.io/github/stars/PierpaoloPernici/pi-basalt?style=social) - Discovers models across one or more local or remote Basalt servers and keeps Pi's model list up to date.
- [aimenux/pi-basalt](https://github.com/aimenux/pi-basalt) ![Stars](https://img.shields.io/github/stars/aimenux/pi-basalt?style=social) - Keeps a single model alias in Pi or Oh My Pi in sync when the serving model changes, including its context and image support.
- [pi-gpu-handoff](https://github.com/bilbo290/pi-gpu-handoff) ![Stars](https://img.shields.io/github/stars/bilbo290/pi-gpu-handoff?style=social) - Lets a Pi session release Basalt's GPU for ComfyUI or another job on single-GPU Linux machines. It can unload the model; avoid shared servers.
- [llama-sync](https://github.com/mattzink/llama-sync) ![Stars](https://img.shields.io/github/stars/mattzink/llama-sync?style=social) - OpenCode V2 plugin that keeps a live Basalt model inventory with limits, capabilities and reasoning variants, without editing opencode.jsonc.
- [opencode-basalt](https://github.com/indicozy/opencode-basalt) ![Stars](https://img.shields.io/github/stars/indicozy/opencode-basalt?style=social) - OpenCode V2 plugin for Linux and Windows that finds a running Basalt server and adds its models, with context limits, thinking levels and image support. Requires OpenCode 2.2.6 or newer.
- [dsh-plugin-basalt](https://github.com/thefirmStone/dsh-plugin-basalt) ![Stars](https://img.shields.io/github/stars/thefirmStone/dsh-plugin-basalt?style=social) - DeepSeek Harness plugin for Windows that registers a local Basalt server as a model provider, adds control tools and plans which model packs fit an NVIDIA Blackwell GPU.

## Client setup

For a Basalt server on the same machine, check the model list first. Substitute your server's port if needed.

```sh
curl -fsS http://127.0.0.1:8080/v1/models
```

For OpenAI-compatible chat clients, use `http://127.0.0.1:8080/v1` as the base URL and an exact `data[].id` from the response. For authenticated servers, use the client's secret store. Don't put keys in a shared config. Check the [Basalt API reference](https://github.com/jesdga95/basalt/blob/main/docs/api.md) or your server's `/docs` for supported routes.

### OpenCode: discover models automatically

Merge the `providers.basalt` entry from [the example config](examples/opencode.json) into your `opencode.json` or `opencode.jsonc`. Keep other providers and your default model. Adjust `settings.baseURL` to match the URL you checked above. In OpenCode, use `/models` to select a model under Basalt.

This uses [OpenCode's gateway discovery](https://opencode.ai/docs/providers/#gateway-model-discovery), not a plugin. It discovers **IDs**. Check the served context, tool calling and vision separately; discovery alone doesn't verify them.

### Moving a client from LM Studio or vLLM

[LM Studio](https://lmstudio.ai/docs/developer/openai-compat) and [vLLM](https://docs.vllm.ai/en/latest/serving/online_serving/) also provide OpenAI-compatible servers. Add Basalt as a separate connection **in the client**, using its own URL, credentials and model ID. Test a short chat before enabling tools. This does not make either engine a Basalt model loader or imply a native integration.

## Other GPUs

- [Basalt Ada](https://github.com/ilfarpro/basalt-ada) ![Stars](https://img.shields.io/github/stars/ilfarpro/basalt-ada?style=social) - Fork adding NVIDIA Ada Lovelace support (RTX 40 series) on Linux and Windows; experimental, requires a source build and currently limited to Qwen3.8 Flash Next.
- [Basalt Ampere Next](https://github.com/Nevern1y/Basalt-Ampere-Next) ![Stars](https://img.shields.io/github/stars/Nevern1y/Basalt-Ampere-Next?style=social) - Independent fork for NVIDIA Ampere GPUs (RTX 30 series) on Windows and Linux; Qwen4 and Inkling 2 are verified locally, other models are experimental.
- [basalt-3060-12gb](https://github.com/ildargiv/basalt-3060-12gb) ![Stars](https://img.shields.io/github/stars/ildargiv/basalt-3060-12gb?style=social) - Turnkey fork and Qwen4-35B-A3B pack for a single RTX 3060 12 GB on Windows and Linux; self-built binaries are slower than official releases.
- [Caldera](https://github.com/yassinsolim/caldera) ![Stars](https://img.shields.io/github/stars/yassinsolim/caldera?style=social) - Independent AMD Radeon port of Basalt for supported RDNA 2 to RDNA 4 GPUs using native ROCm/HIP on Linux and Windows.
- [Basalt Turing](https://github.com/hicaonmb/basalt-turing) ![Stars](https://img.shields.io/github/stars/hicaonmb/basalt-turing?style=social) - Fork adding two-card Turing (`sm_75`) tensor-parallel support for Qwen4-35B-A3B and Muse Glimmer 1.5 30B on RTX 2080 Ti GPUs, built from source on Linux.
- [Basalt Volta](https://github.com/sbalbale/basalt-volta) ![Stars](https://img.shields.io/github/stars/sbalbale/basalt-volta?style=social) - Linux fork that ports the Qwen4-35B-A3B path to Tesla V100 GPUs (`sm_70`) and builds with CUDA 12.x.
- [basalt-rocm](https://github.com/dardeaw/basalt-rocm) ![Stars](https://img.shields.io/github/stars/dardeaw/basalt-rocm?style=social) - Linux AMD ROCm/HIP fork for RDNA 4 (`gfx1200` and `gfx1201`) GPUs with native WMMA and hipGraph optimizations; RDNA 3 support is experimental.
- [Emerald](https://github.com/BenGoldfeder17/Emerald) ![Stars](https://img.shields.io/github/stars/BenGoldfeder17/Emerald?style=social) - Windows on Arm fork for RTX Spark N1X laptops that adds N1X engine options, tested model presets and a single installer with an optional DeskDive controller.
- [Nest-LLM](https://github.com/ouroborosofficial/Nest-LLM) ![Stars](https://img.shields.io/github/stars/ouroborosofficial/Nest-LLM?style=social) - Basalt fork with NVFP-Dual and EXL3 quantization and hardware-matched recipes for 16 GB and larger Blackwell GPUs on Windows and Linux.

## Contributing

See [contributing.md](contributing.md) for the full contribution guidelines.

Open a **Suggest a Basalt tool** issue or send a PR adding one entry in the appropriate section. Include the canonical project link, supported platforms and a public example showing how it works with Basalt. Mention any affiliation. For client recipes, give the tested versions, discovery steps and what worked. Leave out keys, private URLs and raw logs.

Listings describe the linked projects' documentation, not a security review or an endorsement by Basalt. Report broken links and changed names here; report tool bugs to their own maintainers.
