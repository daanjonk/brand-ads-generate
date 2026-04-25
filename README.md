# brand-ads-generate

A Claude Code skill that turns your brand context + cross-industry inspiration into on-brand paid ad creative — with on-image CTA copy rendered inline by an image-to-image model.

One brand-context prompt + many inspiration references = many on-brand visual interpretations. The model does the creative translation; you control the brand voice and the references.

The skill is brand-agnostic. Drop it into any workspace, answer ~7 onboarding questions about your brand, drop a few reference + inspiration images on disk, and you're generating ads.

---

## Install

```bash
git clone https://github.com/daanjonk/brand-ads-generate ~/.claude/skills/brand-ads-generate
```

That's it. Claude Code picks up skills under `~/.claude/skills/` automatically — no plugin install, no manifest, no restart.

To verify:

```bash
ls ~/.claude/skills/brand-ads-generate/SKILL.md
```

---

## Prerequisites

1. **Claude Code** ≥ 1.0 with skills support.
2. **Kie AI MCP server** configured in your Claude Code settings. The skill calls `mcp__kie-ai__kie_generate_image` and `mcp__kie-ai__kie_get_task_status`. Setup: <https://docs.kie.ai/mcp>. The skill will halt with a clear pointer if the MCP isn't available.
3. **A way to host images on a public URL.** The skill never uploads — it only reads a local-path → CDN-URL map you maintain in `Images/hosted-urls.md`. Use whatever you already have: Shopify Files (via a `shopify-image-host` skill if you have one installed), Cloudinary, S3, imgur, even a personal CDN. The skill is hosting-agnostic.

---

## 5-minute quickstart

1. **Pick a workspace folder for your brand.** Anything will do — `~/work/my-brand/`, an existing repo root, etc. `cd` into it.
2. **Invoke the skill:** ask Claude Code something like *"generate ads"*, *"create ad variations for my brand"*, or *"make me 5 static ads"*.
3. **First-run onboarding** kicks in if there's no `Brand/` folder. The skill asks ~7 questions:
   - Brand name + one-liner
   - Visual signature (accent hex, on-image typeface, accent rule)
   - Ideal customer (2–3 sentences)
   - Voice in one line
   - 5–10 verbatim customer quotes (paste from reviews/Reddit/comments)
   - 3–5 forbidden words/phrases
   - The "good ad" rule — the one line that, if broken, the ad failed
4. **The skill writes your brand vault** to disk (mirrors the structure in [`brand-vault-template/`](brand-vault-template/)).
5. **Drop in images.** Save 3–6 brand anchor images (your model + product + logo) into `Images/reference-pack/` and 3–10 cross-industry inspiration images into `Images/Creative ideas/`. Get them onto a public URL using whatever hosting you use, and add the rows to `Images/hosted-urls.md`.
6. **Re-invoke the skill.** The vault now exists, so it skips onboarding and goes straight into the generation flow: pick source image(s) → pick CTA mode (auto / user-supplied) → pick aspect ratio(s) → pick image model → confirm cost → generate.
7. **Outputs** land in `Images/ads/<YYYY-MM-DD-HHMM>/` with a `BRIEF.md` describing every variant.

---

## Philosophy

This skill is the operational form of the workflow documented in [`Ad-Generation-Method.md`](Ad-Generation-Method.md). Read that file first if you want to understand *why* the skill is designed the way it is. The short version:

> One brand-context prompt + many inspiration references = many on-brand visual interpretations.

You don't prescribe the scene. You prescribe *who you are* and let the model figure out how to visualize you in the style of the inspiration. When the brand context is written well, the model pulls verbatim customer-voice lines into headlines, respects color rules unprompted, and places your logo correctly — none of which were specifically requested.

The brand vault under `Brand/` is the load-bearing piece. The skill is just an orchestrator around the prompt structure documented in `Ad-Generation-Method.md`.

---

## How the brand vault works

The skill reads a stable file contract under `<workspace>/Brand/`:

| File | What's in it | Used in |
|---|---|---|
| `visual-identity.md` | accent hex, on-image typeface, do/don't list | Prompt PART 3 (visual guardrails) |
| `customer-voice.md` | verbatim quote block, ≥5 lines | Auto CTA generation |
| `ad-playbook.md` | CTA tiers (Soft/Moderate/Direct), the "good ad" rule, words-to-avoid | CTA validation + auto generation |
| `guardrails.md` | numbered "never do" rules with why + how | Pressure-test before render |
| `tone-of-voice.md`, `icp.md`, `positioning.md` | free-form prose | Compressed into BRAND paragraph in prompt PART 1 |

A `CLAUDE.md` at the workspace root maps these into a routing table so any Claude Code session in this workspace knows which files to load for which task — not just this skill.

If a file or required section is missing on a real run, the skill warns and offers to scaffold the missing piece — never silently degrades.

The reference template lives at [`brand-vault-template/`](brand-vault-template/). The onboarding flow writes a populated copy of this template based on your answers. You can also copy it manually and fill it in by hand if you'd rather skip the conversational flow.

---

## What the skill does NOT do

- **Does not upload images.** You bring your own hosting. The skill reads `Images/hosted-urls.md`, never writes to your CDN.
- **Does not run video / Reels / TikTok scripts.** Static creative only. For video scripts, use your `Brand/ad-playbook.md` directly.
- **Does not audit ad performance.** Out of scope. The skill ships creative; measurement is up to your ads platform.
- **Does not work for multiple brands at once.** One workspace = one brand. If you run multiple brands, use one workspace per brand.

---

## Troubleshooting

**"This skill needs the Kie AI MCP server."** — Install the Kie AI MCP per <https://docs.kie.ai/mcp> and restart Claude Code so it picks up the new server.

**"No `Brand/` folder found in this workspace."** — Either you're in the wrong directory (cd to your brand workspace) or this is a fresh workspace and onboarding should kick in. Say *"set up the brand vault"* to force onboarding.

**Generated text on the image looks garbled.** — Switch the image model. GPT Image 2 is best for on-image text. Seedream 5 Lite is photorealistic but weaker on long text — keep CTAs ≤25 chars when using it.

**"No row found in `hosted-urls.md` for that file."** — You haven't hosted that image yet. Upload it to your CDN, then add the local-path → URL row to `hosted-urls.md` and re-run.

**Costs are higher than expected.** — The cost gate triggers at >12 calls. Watch the matrix the skill prints before confirming: `images × CTAs × ratios = total Kie AI calls`.

---

## Contributing

PRs welcome. Especially:
- Brand vault templates for additional verticals (skincare, food/bev, B2B SaaS, hospitality)
- Adapters for other image-to-image models beyond the three currently supported
- Additional `Ad-Generation-Method.md` recipes for non-static formats

---

## License

[MIT](LICENSE)
