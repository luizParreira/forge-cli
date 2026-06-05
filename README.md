<div align="center">

# Forge

### The camera for digital assets.

Point Forge at a one-line brief. It forges the asset, a logo, a hero image, a product shot, production-ready, without leaving your terminal.

[![install](https://img.shields.io/badge/install-curl%20%7C%20sh-FF5A1E?style=flat-square)](https://forge.cam)
[![signed releases](https://img.shields.io/badge/releases-minisign%20verified-16130F?style=flat-square)](#security)
[![forge.cam](https://img.shields.io/badge/forge.cam-FAF7F2?style=flat-square&labelColor=16130F)](https://forge.cam)

</div>

---

A camera turns a moment into a photo. **Forge turns a sentence into a finished asset.**

You write a brief. Forge runs an agentic best-of-N pipeline behind a single API: it sharpens your brief, generates several candidates across multiple image models, has a vision model score each one against what you asked for, refines the prompt or escalates to a stronger model when a draw falls short, and keeps the best result, then hands back a quality receipt. You stay in the terminal; Forge does the art direction.

## Install

```sh
curl -fsSL https://forge.cam/install.sh | sh
```

The installer downloads the binary for your platform and verifies a **publisher signature** (minisign) against a pinned key before it runs anything, so a tampered release is rejected, not executed. Update in place any time with `forge self-update`.

## Quickstart

```sh
forge login                 # paste your Forge API key (stored in ~/.forge/credentials)
forge generate "a minimalist wordmark for a coffee subscription, warm and modern" --out logo.png
```

New accounts start with **$3 of free credits, no card required**, enough to forge your first batch.

## Commands

| Command | What it does |
|---|---|
| `forge generate <brief>` | Full agentic loop: enhance → best-of-N → vision-score → refine/escalate → keep best. Prints a quality receipt. |
| `forge image <brief>` | One-shot routed image, fast, no loop. |
| `forge logo <prompt>` | Generate an SVG logo and write it to a file. |
| `forge login [key]` | Store your API key (prompts when omitted). |
| `forge auth <key>` | Store a key non-interactively (for CI). |
| `forge logout` | Remove stored credentials. |
| `forge self-update` | Update `forge` in place to the latest signed release. |

Common flags: `--out <path>` (output file), `--kind <png\|svg>`, plus the global `--token` / `--gateway` (see below). Run `forge <command> --help` for the full set.

## How it works

Forge is **open writes, closed judges**. Cheap, capable open-weight models (GLM, Kimi, DeepSeek via OpenRouter) draft the prompt and copy; frontier closed models (Opus, GPT-5, Gemini) judge the images and polish the drafts. The loop:

1. **Enhance** the brief into a model-specific prompt.
2. **Generate** N candidates, fanning across image providers (Flux, Recraft, gpt-image, Imagen, and more).
3. **Critique** each candidate with a vision model against your brief on alignment, naturalness, artifacts, and brand fit.
4. **Refine or escalate**, fix the prompt, or move up the quality ladder to a stronger model.
5. **Keep the best**, and return it with a receipt of what it cost and why it was chosen.

The same pipeline runs whether you call it from the CLI, the MCP server, or the API.

## The difference

A bare model call versus the full Forge loop, same one-line brief:

| Bare model call | Forged |
|:---:|:---:|
| ![bare](https://forge.cam/media/product-bare.jpg) | ![forged](https://forge.cam/media/product-forge.jpg) |

## Configuration

| Setting | Flag | Env | Default |
|---|---|---|---|
| API key | `--token` | `FORGE_TOKEN` | `~/.forge/credentials` |
| Gateway URL | `--gateway` | `FORGE_GATEWAY` | the hosted Forge gateway |

```sh
# CI / scripted use
export FORGE_TOKEN=forge_sk_...
forge image "open-graph card for a launch post, bold type on a dark field" --out og.png
```

## Credits and pricing

Runs are billed in prepaid credits. Buy a top-up pack (**$10 / $25 / $100**, no expiry) and credits draw down per run based on the actual work, the cheap drafts plus the frontier judge. Your `$3` trial is enough to feel the product before you pay. Check your balance any time:

```sh
curl -H "Authorization: Bearer $FORGE_TOKEN" "$FORGE_GATEWAY/v1/billing/balance"
```

## Security

- **Signed releases.** Every release ships a `manifest.json` signed with an offline minisign key; `install.sh` and `forge self-update` verify that signature against a pinned public key before trusting any binary. The per-binary SHA-256 is checked too.
- **Your key stays yours.** Credentials live in `~/.forge/credentials` on your machine and are sent only to the Forge gateway over TLS.

## Links

- Site: **[forge.cam](https://forge.cam)**
- Pricing: [forge.cam/pricing](https://forge.cam/pricing)

<div align="center">

Forged with care. © Forge.

</div>
