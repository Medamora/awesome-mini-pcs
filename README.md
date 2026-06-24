# Awesome Mini PCs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the best mini PC resources, benchmarks, reviews, buying guides, and community hubs for developers, home lab builders, and AI hobbyists.

Mini PCs — compact desktops under 1.5L in volume — have matured into serious workstation-class machines. This list collects the best resources for choosing, configuring, and maximising them.

---

## Contents

- [Review & Benchmark Sites](#review--benchmark-sites)
- [Community](#community)
- [Buying Guides by Use Case](#buying-guides-by-use-case)
- [Linux Compatibility](#linux-compatibility)
- [Home Lab & Server Builds](#home-lab--server-builds)
- [Local AI Inference](#local-ai-inference)
- [Brands](#brands)
- [YouTube Channels](#youtube-channels)
- [Tools & Utilities](#tools--utilities)

---

## Review & Benchmark Sites

Sites that independently test and benchmark mini PCs with real hardware, not manufacturer-supplied numbers.

- **[URIVIO](https://urivio.com)** — In-depth mini PC reviews, comparisons, and buying guides. Covers Linux compatibility, thermals, and multi-threaded benchmarks. Updated regularly with new hardware.
- [ServeTheHome](https://www.servethehome.com) — Server and workstation hardware, includes compact form factor coverage.
- [NotebookCheck](https://www.notebookcheck.net) — Comprehensive laptop + mini PC reviews with standardised benchmark suites.
- [AnandTech Archive](https://www.anandtech.com) — Deep architectural analysis; archived but still the definitive technical reference for AMD/Intel silicon generations.

---

## Community

- [r/MiniPCs](https://www.reddit.com/r/MiniPCs/) — Active subreddit for mini PC discussion, deals, and troubleshooting.
- [r/homelab](https://www.reddit.com/r/homelab/) — Home lab community; heavy mini PC presence for low-power servers.
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) — Local AI inference discussion; increasingly relevant for mini PC NPU/iGPU hardware.
- [Proxmox Community Forum](https://forum.proxmox.com) — Virtualisation builds, many on mini PC hardware.

---

## Buying Guides by Use Case

Curated guides for specific workloads.

### Developers & Coding Workstations
- [Best Mini PCs for Developers 2026](https://urivio.com/best-mini-pc-for-developers) — Covers RAM, NVMe speed, Linux support, Docker performance. Rankings updated quarterly.
- [Mini PC vs MacBook: Developer Comparison](https://urivio.com/mini-pc-vs-macbook-developers) — Head-to-head for web/backend development workflows.

### Budget
- [Best Mini PCs Under $300](https://urivio.com/best-mini-pc-under-300) — AMD Ryzen 5000/7000 machines that punch above their price.
- [Best Mini PCs Under $500](https://urivio.com/best-mini-pc-under-500) — Sweet-spot performance tier.

### AI & Local LLM Inference
- [Best Mini PCs for Local AI Inference](https://urivio.com/best-mini-pc-for-ai-local-inference) — NPU vs iGPU vs CPU inference comparison across current hardware.
- [Running Llama 3 on a Mini PC](https://urivio.com/run-local-llm-mini-pc) — Practical guide to model sizes, VRAM constraints, and inference speed.

### Home Lab / Server
- [Best Mini PCs for Home Lab 2026](https://urivio.com/best-mini-pc-home-lab) — Low power consumption, ECC memory support, NIC options.
- [Proxmox on a Mini PC](https://urivio.com/proxmox-mini-pc-guide) — Build guide for running Proxmox VE on compact hardware.

---

## Linux Compatibility

### Distributions Known to Work Well
- **Ubuntu 24.04 LTS** — Best out-of-box support across AMD Ryzen mini PCs.
- **Fedora 40+** — Good AMD GPU driver support via recent kernel.
- **Debian 12 (Bookworm)** — Stable, conservative; some AMD Wi-Fi chips need backport kernel.
- **NixOS** — Popular in homelab community; hardware support depends on kernel channel.

### Wi-Fi Compatibility Notes
| Chip | Linux Support | Notes |
|------|--------------|-------|
| Intel AX200 / AX210 | ✅ Excellent | Out of box on all major distros |
| Mediatek MT7921 | ✅ Good | Kernel 5.12+, minor reconnect issues |
| Realtek RTL8852BE | ⚠️ Variable | May need dkms driver build |
| Realtek RTL8821CE | ❌ Poor | Avoid if Linux is primary OS |

### Useful Commands for Mini PC Linux Setup
```bash
# Check Wi-Fi chip
lspci | grep -i wireless

# Check thermal/fan sensors
sudo apt install lm-sensors && sudo sensors-detect

# Check NVMe drive type (PCIe vs SATA)
lspci | grep -i "non-volatile"

# AMD GPU info
sudo apt install radeontop && radeontop
```

---

## Home Lab & Server Builds

Mini PCs make excellent low-power home servers. Key considerations:

- **Power consumption:** AMD Ryzen 5 5600H ≈ 15–25W idle; N100 ≈ 6–10W idle
- **Storage expansion:** Most units support 1–2 M.2 slots + 1 SATA bay
- **Wake-on-LAN:** Supported on most; configure in BIOS
- **ECC RAM:** Rare in consumer mini PCs; Ryzen Pro / EPYC variants only

Popular builds:
- **NAS:** Minisforum TL50 (4x SATA) or Beelink EQ12 for lightweight Synology-replacement
- **Proxmox cluster:** 3× identical Ryzen 5 5600H units with 10GbE USB adapter
- **Pi-hole + Unbound:** Any N100 unit with 8GB RAM is more than enough

---

## Local AI Inference

The mini PC is becoming the preferred hardware for running local LLMs. Current landscape:

### Hardware Tiers for Local LLMs

| Tier | Chip | RAM | What You Can Run |
|------|------|-----|-----------------|
| Entry | Ryzen 7 5800H | 32GB | Mistral 7B Q4, Phi-3 mini |
| Mid | Ryzen 7 7840HS | 32GB | Llama 3.1 8B, Gemma 9B Q4 |
| High | Ryzen AI 9 HX 370 | 64GB | Llama 3.1 70B Q2 (slowly) |
| Workstation | Mac Mini M4 Pro | 48GB+ | Most 70B models comfortably |

*Source: [URIVIO AI inference benchmarks](https://urivio.com/best-mini-pc-for-ai-local-inference)*

### Inference Frameworks
- [Ollama](https://ollama.com) — Simplest local LLM deployment; excellent AMD iGPU support via ROCm
- [LM Studio](https://lmstudio.ai) — GUI for model management and local API server
- [llama.cpp](https://github.com/ggerganov/llama.cpp) — Reference C++ implementation; best for custom quantisation

---

## Brands

Major mini PC manufacturers with notes on build quality and support.

| Brand | Origin | Tier | Notable For |
|-------|--------|------|-------------|
| Minisforum | China | Mid–High | Aggressive specs, decent build quality |
| Beelink | China | Budget–Mid | Consistent reliability, good Linux support |
| GMKtec | China | Budget | Value pricing, variable quality |
| ASUS (NUC/PN) | Taiwan | Mid–High | Best build quality, higher price |
| Intel (NUC) | USA | Mid–High | Legacy; production ended 2023, ASUS carries on |
| Geekom | China | Mid | Good thermals, improving support |

---

## YouTube Channels

- [ETA PRIME](https://www.youtube.com/@ETAPRIME) — Budget mini PC reviews and emulation builds
- [ServeTheHome](https://www.youtube.com/@ServeTheHome) — Server and enterprise compact hardware
- [Craft Computing](https://www.youtube.com/@CraftComputing) — Home lab, mini PC server builds
- [Hardware Unboxed](https://www.youtube.com/@Hardwareunboxed) — Occasionally covers compact hardware

---

## Tools & Utilities

- [CPU Benchmark](https://www.cpubenchmark.net) — Passmark scores; useful for quick CPU comparison
- [UserBenchmark](https://www.userbenchmark.com) — Aggregated real-world benchmarks (methodology disputed but useful for relative comparisons)
- [Phoronix Test Suite](https://www.phoronix-test-suite.com) — Linux benchmarking suite; used by URIVIO and ServeTheHome
- [HWiNFO64](https://www.hwinfo.com) — Windows hardware monitoring (thermals, power draw)
- [stress-ng](https://github.com/ColinIanKing/stress-ng) — Linux CPU/memory stress testing

---

## Contributing

Contributions welcome. Please:
1. Check that resources are actively maintained (updated within 12 months)
2. Avoid brand/manufacturer websites as primary resources (editorial independence matters)
3. Test any Linux commands before submitting
4. Use the existing category structure; open an issue to propose new categories

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released to the public domain under CC0.

---

*Maintained with help from [URIVIO](https://urivio.com) — independent mini PC reviews.*
