# Image Requirements for Presentation

## Status: COMPLETE

All 19 images have been created/added.

---

## Section 1: Opening (9 images)

| Slide ID | Filename | Status | Type |
|----------|----------|--------|------|
| 1.1a | `1.1a-monkey-calculator-person.svg` | ✓ Done | SVG |
| 1.1b | `1.1b-intelligence-reveal.svg` | ✓ Done | SVG |
| 1.1c | `1.1c-intelligence-cycle.svg` | ✓ Done | SVG |
| 1.2a | `1.2a-coin-toss.svg` | ✓ Done | SVG |
| 1.2b | `1.2b-data-progression.svg` | ✓ Done | SVG |
| 1.2c | `1.2c-text-prediction.svg` | ✓ Done | SVG |
| 1.2d | `1.2d-llm-blackbox.svg` | ✓ Done | SVG |
| 1.3a | `1.3a-chatgpt-interface.png` | ✓ Done | PNG (screenshot) |
| 1.3b | `1.3b-model-app-layers.svg` | ✓ Done | SVG |

---

## Section 2: Prompting (3 images)

| Slide ID | Filename | Status | Type |
|----------|----------|--------|------|
| 2.1e | `2.1e-employee-equals-ai.svg` | ✓ Done | SVG |
| 2.4d | `2.4d-prompt-chaining.svg` | ✓ Done | SVG |
| 2.6f | `2.6f-mode2-to-mode1.svg` | ✓ Done | SVG |

---

## Section 3: Application (4 images)

| Slide ID | Filename | Status | Type |
|----------|----------|--------|------|
| 3.1b | `3.1b-data-constraint.svg` | ✓ Done | SVG |
| 3.1f | `3.1f-iterative-loop.svg` | ✓ Done | SVG |
| 3.1h | `3.1h-two-files-to-prompt.svg` | ✓ Done | SVG |
| 3.3b | `3.3b-mode2-generates-techniques.svg` | ✓ Done | SVG |

---

## Section 4: Closing (3 images)

| Slide ID | Filename | Status | Type |
|----------|----------|--------|------|
| 4.2a | `4.2a-layers-stack.svg` | ✓ Done | SVG |
| 4.3a | `4.3a-agent-layer.svg` | ✓ Done | SVG |
| 4.3b | `4.3b-agent-ingredients.svg` | ✓ Done | SVG |

---

## Total: 19 images (18 SVG + 1 PNG)

## Image Reveal Order

Each image has an `imageRevealOrder` field in content.json:

| Slide | Order | When Image Appears |
|-------|-------|-------------------|
| 1.1a | 0 | First (setup visual) |
| 1.1b | 0 | First (reveal visual) |
| 1.1c | 2 | After 2nd text element |
| 1.2a | 0 | First (coin visual) |
| 1.2b | 1 | After 1st text element |
| 1.2c | 0 | First (prediction visual) |
| 1.2d | 0 | First (flow diagram) |
| 1.3a | 0 | First (ChatGPT UI) |
| 1.3b | 2 | After 2nd text element |
| 2.1e | 0 | First (comparison) |
| 2.4d | 0 | First (chaining flow) |
| 2.6f | 3 | After 3rd text element |
| 3.1b | 1 | After 1st text element |
| 3.1f | 0 | First (loop diagram) |
| 3.1h | 1 | After 1st text element |
| 3.3b | 2 | After 2nd text element |
| 4.2a | 1 | After 1st text element |
| 4.3a | 0 | First (agent layer) |
| 4.3b | 0 | First (ingredients) |

## SVG Style Guide

All SVGs use the presentation color scheme:
- Gold: `#c9a227`
- Green: `#4ade80`
- White: `#ffffff`
- Text: `#e8e8e8`
- Muted: `#888888`
- Background: transparent (works on black slides)

Font: `monospace` for consistency with presentation
