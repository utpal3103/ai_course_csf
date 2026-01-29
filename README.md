# AI Workshop Presentation

A 3-hour workshop presentation: "Prompt Engineering - Getting More from AI"

## Project Structure

```
presentation/
├── index.html          # Main presentation file
├── styles.css          # Styling (fonts, colors, layout)
├── content.json        # All slide content (85 slides)
├── README.md           # This file
├── IMAGE_REQUIREMENTS.md  # Image specifications
└── assets/             # Images (18 SVGs)
    ├── 1.1a-monkey-calculator-person.svg
    ├── 1.1b-intelligence-reveal.svg
    ├── 1.1c-intelligence-cycle.svg
    ├── 1.2a-coin-toss.svg
    ├── 1.2b-data-progression.svg
    ├── 1.2c-text-prediction.svg
    ├── 1.2d-llm-blackbox.svg
    ├── 1.3b-model-app-layers.svg
    ├── 2.1e-employee-equals-ai.svg
    ├── 2.4d-prompt-chaining.svg
    ├── 2.6f-mode2-to-mode1.svg
    ├── 3.1b-data-constraint.svg
    ├── 3.1f-iterative-loop.svg
    ├── 3.1h-two-files-to-prompt.svg
    ├── 3.3b-mode2-generates-techniques.svg
    ├── 4.2a-layers-stack.svg
    ├── 4.3a-agent-layer.svg
    └── 4.3b-agent-ingredients.svg
```

## Running the Presentation

Due to browser security (CORS), you need a local server:

```bash
cd presentation
python3 -m http.server 8080
```

Then open: http://localhost:8080

If port is busy, kill it first: `lsof -ti:8080 | xargs kill -9`

## Navigation

| Key | Action |
|-----|--------|
| → or Click right arrow | Next slide |
| ← or Click left arrow | Previous slide |
| ↓ or Space | Reveal next element |
| ↑ | Hide last revealed element |
| Home | Go to first slide |
| End | Go to last slide |

### Console Commands (for presenters)
```javascript
goToSlide('2.1a')      // Jump to slide by ID
goToSlideIndex(15)     // Jump to slide by number
revealAll()            // Reveal all content on current slide
getCurrentSlide()      // Get current slide data
```

## Features

### Progressive Reveal
Content appears one element at a time when pressing ↓ or Space:
- Paragraphs, list items, table rows reveal sequentially
- Images reveal at specified position (via `imageRevealOrder`)
- Takeaway (green italic text) always reveals last

### Image Position Options
The `imagePosition` field controls layout:
- `"top"` (default) - Stacked: image on top, text below
- `"bottom"` - Stacked: text on top, image below
- `"right"` - Side-by-side: text on left (50%), image on right (50%)

### Image Reveal Order
The `imageRevealOrder` field controls when images appear:
- `0` = Image appears first (before any text)
- `1` = Image appears after first text element
- `2` = Image appears after second text element
- etc.

### Automatic Takeaway Detection
The last `<p><em>...</em></p>` in slide text is auto-detected as the takeaway and positioned at the bottom of the slide in green.

## Font Sizes

| Element | Regular Slides | Slides with Images |
|---------|---------------|-------------------|
| Title | 2.8rem | 2.4rem |
| Body text | 1.5rem | 1.3rem |
| Tables | 1.3rem | 1.1rem |
| Blockquotes | 1.4rem | 1.2rem |
| Takeaway | 1.6rem | 1.4rem |
| Inquiry question | 2rem | - |

## Color Scheme

```css
--color-gold: #c9a227      /* Highlights, borders */
--color-green: #4ade80     /* Takeaways, emphasis */
--color-white: #ffffff     /* Titles */
--color-text: #e8e8e8      /* Body text */
--color-muted: #888888     /* Secondary text */
```

## Slide Types

1. **content** - Standard slide with title and text
2. **inquiry** - Question slide (centered, no title)
3. **break** - Break indicator slide

## Adding/Editing Slides

Edit `content.json`. Each slide has:

```json
{
  "id": "1.2a",
  "type": "content",
  "section": "Section 1: Opening",
  "title": "Slide Title",
  "image": "assets/filename.svg",      // Optional
  "imageRevealOrder": 0,               // Optional (default: 0)
  "imagePosition": "top",              // Optional: "top", "bottom", "right"
  "text": "<p>HTML content...</p>"
}
```

### HTML in text field:
- `<p>` - Paragraphs
- `<strong>` - Bold (gold color)
- `<em>` - Italic (green color, or takeaway if last)
- `<ul>/<ol>/<li>` - Lists
- `<table>` - Tables
- `<blockquote>` - Quotes
- `<code>` - Inline code

## Workshop Sections

1. **Title** (Slide 1) - "Prompt Engineering"
2. **Section 1: Opening** (Slides 2-13) - What is AI/LLM
3. **Section 2: Prompting** (Slides 14-47) - Mode 1 (Delegation) & Mode 2 (Thinking Partner)
4. **Section 3: Application** (Slides 48-66) - Data workflow, Context/Process files
5. **Section 4: Closing** (Slides 67-85) - AI landscape, agents, trends, skills, Q&A

## Key Slides

- **Slide 1**: Title - "Prompt Engineering"
- **Slide 85**: Q&A - "Questions & Answers"
- **Slide 84**: Skills summary - Critical thinking, Problem decomposition, Communication

## Session Resources

The `session_resources/` folder contains handout materials:
- `context_file_template.md` - Template for building context files
- `process_file_template.md` - Template for building process files
- `sample_context_file.md` - Example: School Visit Analysis context
- `sample_process_file.md` - Example: School Visit Analysis process
- `schools.csv` - Sample data: 15 schools across 3 districts
- `school_visits.csv` - Sample data: 138 visits with observation scores
