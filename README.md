# Brief-to-Campaign Engine

Type a short creative brief. Get back on-brand campaign images, social sizes and listing copy, checked against written brand rules, with a human approval step before anything is final.

I'm Avery Ember Day, a brand and visual designer (B.S. Graphic Information Technology, Arizona State University). I'm building this to answer a question I keep running into with generative AI: how do you get output that's actually on brand, repeatably, without a designer redoing everything by hand? The test brand is BubbleComet, my own sticker and apparel shop, so the brand rules are real rather than invented for the demo.

> **Status:** in progress. The sections marked *planned* describe what the engine will do. Results go in only after the test runs are done.

## How it works

```mermaid
flowchart LR
  A[Brief in<br/>n8n form] --> B[Art direction<br/>Claude API, JSON]
  B --> C[Generate<br/>ComfyUI or Firefly]
  C --> D[Self-check<br/>Claude vision vs brand rules]
  D -- fails --> C
  D -- passes --> E[Human approval<br/>n8n Wait node]
  E --> F[Deliver<br/>social sizes, listing copy, cost log]
```

1. **Brief in.** A form asks for the product, audience, mood and platform.
2. **Art direction.** Claude turns the brief into structured direction (palette, image prompts, copy angles) as JSON, using the brand rules in [`brand/`](brand/).
3. **Generate.** Images are made in the brand style from reference images.
4. **Self-check.** Claude vision scores each image against the brand rules. Images that fail are regenerated.
5. **Human approval.** I pick, reject or request edits. Keepers get finished by hand in Photoshop.
6. **Deliver.** Social sizes, a listing title, tags and description, a contact sheet, and a cost log for the run.

## Stack

| Part | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| Art direction and self-check | Claude API |
| Image generation | ComfyUI, Adobe Firefly |
| Finishing | Adobe Photoshop |
| Resizing and helpers | Python (Pillow) |

## Repo layout

```
brand/       brand rules and reference images the engine checks against
briefs/      test briefs (JSON), including the 20-brief test set
workflows/   exported n8n workflows
scripts/     Python helpers (resizing, cost log)
gallery/     before-and-after pairs: raw generation next to the finished version
docs/        notes: tool comparison, decisions, what went wrong
```

## Roadmap

- [ ] Brand rules and reference set
- [ ] ComfyUI vs Firefly comparison on the same brief
- [ ] On-brand image set with a prompt library and before/after pairs
- [ ] Brief form and Claude art direction (steps 1–2)
- [ ] Generation, self-check, approval and delivery (steps 3–6)
- [ ] 20-brief test run
- [ ] Demo video and case study

## Results

*Planned.* After the 20-brief test run this section will report:

- how many images passed the self-check on the first try
- average cost per finished asset
- minutes per campaign by hand vs with the engine

## What went wrong

*Planned.* An honest list of what broke, what I changed, and what I'd do differently.

## Run it yourself

*Planned.* Setup steps once the workflow is stable. You'll need n8n, a Claude API key (copy `.env.example` to `.env`), and ComfyUI or Firefly access.

## About

Avery Ember Day · Portfolio: [averyemberday.com](https://averyemberday.com) · LinkedIn: [linkedin.com/in/averyemberday](https://www.linkedin.com/in/averyemberday)
