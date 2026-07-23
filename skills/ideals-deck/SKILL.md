---
name: ideals-deck
description: >
  Use this skill any time the user wants to create a slide deck, presentation, or pitch using the Ideals brand. Triggers include: "make me an Ideals deck," "create slides for Ideals," "build a presentation for Ideals," "Ideals pitch," "Ideals proposal," "sales deck for Ideals," "make slides in the Ideals style," or any request to produce a .pptx using Ideals brand colors, identity, or assets. Also triggers when the user uploads an Ideals brief, RFP, or document and wants it turned into slides. Always use this skill for any Ideals slide creation task, even if the request is casual or brief — it encodes the exact Ideals brand palette, typography, and layout patterns extracted from ideals.com.
---

# Ideals Deck Skill

Produces polished .pptx decks that match the Ideals brand precisely — deep forest greens, mint green CTAs, sage section backgrounds, and Ink Navy headings. Every deck looks native to Ideals' visual identity.

---

## Before You Start

Always read `/mnt/skills/public/pptx/pptxgenjs.md` before writing any code. It contains the canonical PptxGenJS API and critical pitfalls:
- Never use `#` in hex colors
- Never reuse shadow objects (use factory function)
- Use `bullet: true` not unicode bullets
- Always rezip after writing

---

## Ideals Design System

### Brand Palette

```javascript
const C = {
  // Primary dark backgrounds
  forest:       "0B2B26",   // Deep Forest — primary dark bg, cover slides, dark panels
  forestDark:   "0F3D35",   // Forest Dark — slightly lighter dark panel variant
  forestMid:    "1A3D37",   // Mid Forest — card fills on dark slides

  // Primary accent
  mint:         "3DD68C",   // Mint Green — all CTAs, primary accent, highlights

  // Light section backgrounds
  sageLight:    "D4F5D4",   // Sage Light — section bg, light slides
  sageMid:      "C2E5BD",   // Sage Mid — secondary light bg, borders on sage slides

  // Headline / text
  inkNavy:      "1E1C3A",   // Ink Navy — all headings on light slides

  // Neutrals
  white:        "FFFFFF",
  offWhite:     "F7F7F5",   // Off White — body slide bg (barely warm)
  lightStone:   "E8E8E3",   // Light Stone — card borders on light slides
  stoneGray:    "9B9B90",   // Stone Gray — body text, muted labels
  charcoal:     "3B3B35",   // Charcoal — dark body text on light slides
  mintDark:     "1A9E5C",   // Mint Dark — for mint text on white (badges, labels)

  // Semantic (use sparingly)
  g2Red:        "E8523A",   // G2 badge color
};
```

### Shadow Factory

Always use a factory — never reuse shadow objects:

```javascript
const makeShadow = () => ({ type: "outer", color: "000000", blur: 6, offset: 2, angle: 45, opacity: 0.08 });
```

### Icon Setup

```javascript
const React = require("react");
const ReactDOMServer = require("react-dom/server");
const sharp = require("sharp");

async function iconPng(IconComp, color = "FFFFFF", size = 256) {
  const svg = ReactDOMServer.renderToStaticMarkup(
    React.createElement(IconComp, { color: "#" + color, size: String(size) })
  );
  const buf = await sharp(Buffer.from(svg)).png().toBuffer();
  return "image/png;base64," + buf.toString("base64");
}
```

Install check: `npm list -g pptxgenjs react react-dom react-icons sharp`

---

## Slide Type Library

Never use the same layout twice in a row.

### 1. Cover Slide — Dark Forest

**Job:** First impression. Dark, authoritative, immediate.
**Background:** `C.forest`

```javascript
// Left panel
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 5.6, h: 5.625,
  fill: { color: C.forestDark }, line: { color: C.forestDark }
});
// Depth orbs (semi-transparent mint)
s.addShape(pres.shapes.OVAL, {
  x: -1.5, y: 3.2, w: 5, h: 5,
  fill: { color: C.mint, transparency: 88 }, line: { color: C.mint, transparency: 88 }
});
s.addShape(pres.shapes.OVAL, {
  x: 5.5, y: -1.8, w: 5.5, h: 5.5,
  fill: { color: C.mint, transparency: 92 }, line: { color: C.mint, transparency: 92 }
});
// Eyebrow label
s.addText("IDEALS VIRTUAL DATA ROOM", {
  x: 0.55, y: 1.0, w: 4.6, h: 0.3,
  fontSize: 8.5, fontFace: "Calibri", bold: true,
  color: C.mint, charSpacing: 3, align: "left"
});
// Title
s.addText("Deck Title Here", {
  x: 0.55, y: 1.45, w: 4.6, h: 1.6,
  fontSize: 34, fontFace: "Calibri", bold: true,
  color: C.white, align: "left"
});
// Subtitle / description
s.addText("One sentence describing the purpose and audience.", {
  x: 0.55, y: 3.2, w: 4.5, h: 0.8,
  fontSize: 13, fontFace: "Calibri", color: "9BBFB8", align: "left", lineSpacingMultiple: 1.35
});
// Attribution
s.addText("Prepared for: [Recipient]  ·  [Date]", {
  x: 0.55, y: 4.7, w: 4.5, h: 0.3,
  fontSize: 10, fontFace: "Calibri", color: C.stoneGray, align: "left"
});
// Mint CTA/stat cards (right side, 3 stacked)
const stats = [
  { num: "2M+", label: "Professionals globally" },
  { num: "800+", label: "G2 reviews" },
  { num: "#1", label: "Ease of use, Capterra 2026" },
];
stats.forEach((st, i) => {
  s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
    x: 6.1, y: 0.65 + i * 1.62, w: 3.5, h: 1.3,
    fill: { color: C.forestMid }, line: { color: C.mint, width: 0.75 },
    rectRadius: 0.1, shadow: makeShadow()
  });
  s.addText(st.num, {
    x: 6.28, y: 0.75 + i * 1.62, w: 3.2, h: 0.65,
    fontSize: 30, fontFace: "Calibri", bold: true, color: C.mint, align: "left", margin: 0
  });
  s.addText(st.label, {
    x: 6.28, y: 1.4 + i * 1.62, w: 3.2, h: 0.35,
    fontSize: 10.5, fontFace: "Calibri", color: C.stoneGray, align: "left", margin: 0
  });
});
```

### 2. Title Band Slide — Light (Sage / Off-White)

**Job:** Main content slides — features, use cases, benefits, comparisons.
**Background:** `C.offWhite` or `C.sageLight`

```javascript
s.background = { color: C.offWhite }; // or C.sageLight for section openers
// Title band
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 10, h: 1.0,
  fill: { color: C.forest }, line: { color: C.forest }
});
// Mint left accent bar
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 0.12, h: 1.0,
  fill: { color: C.mint }, line: { color: C.mint }
});
s.addText("Slide Title Here", {
  x: 0.42, y: 0.18, w: 8.3, h: 0.55,
  fontSize: 22, fontFace: "Calibri", bold: true,
  color: C.white, align: "left", margin: 0
});
s.addText("SLIDE 01", {
  x: 8.5, y: 0.3, w: 1.2, h: 0.3,
  fontSize: 9, fontFace: "Calibri", color: C.mint, align: "right", margin: 0
});
```

### 3. Title Band Slide — Dark (Forest)

**Job:** Timelines, process flows, pricing, security — content that pops on dark.
**Background:** `C.forest`

```javascript
s.background = { color: C.forest };
// Title band in mint accent
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 10, h: 1.0,
  fill: { color: C.forestMid }, line: { color: C.forestMid }
});
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 0, w: 0.12, h: 1.0,
  fill: { color: C.mint }, line: { color: C.mint }
});
s.addText("Slide Title Here", {
  x: 0.42, y: 0.18, w: 8.3, h: 0.55,
  fontSize: 22, fontFace: "Calibri", bold: true,
  color: C.white, align: "left", margin: 0
});
// Cards on dark: fill forestMid, mint border
```

### 4. White Card (Light Slides)

```javascript
s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: cx, y: cy, w: cw, h: ch,
  fill: { color: C.white },
  line: { color: C.lightStone, width: 0.5 },
  rectRadius: 0.1, shadow: makeShadow()
});
// Heading: 12pt Calibri bold, C.inkNavy
// Body: 10.5pt Calibri regular, C.stoneGray, lineSpacingMultiple 1.35
// Accent: mint left border strip (x: cx, w: 0.08, h: ch, fill: C.mint) — optional
```

### 5. Dark Card (Forest Slides)

```javascript
s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: cx, y: cy, w: cw, h: ch,
  fill: { color: C.forestMid },
  line: { color: C.mint, width: 0.5 },
  rectRadius: 0.08, shadow: makeShadow()
});
// Heading: 11pt Calibri bold, C.white
// Body: 9.5pt Calibri, color "9BBFB8" (muted mint), lineSpacingMultiple 1.25
```

### 6. Mint CTA Banner

**Job:** Key statement or call-to-action. Full-width.

```javascript
s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: 0.4, y: cy, w: 9.2, h: 1.2,
  fill: { color: C.mint }, line: { color: C.mint }, rectRadius: 0.1
});
s.addText("LABEL", {
  x: 0.7, y: cy + 0.1, w: 3, h: 0.28,
  fontSize: 8.5, fontFace: "Calibri", bold: true, color: C.forest,
  charSpacing: 2, align: "left", margin: 0
});
s.addText("The key statement — clear, confident, one line.", {
  x: 0.7, y: cy + 0.42, w: 8.5, h: 0.6,
  fontSize: 13.5, fontFace: "Calibri", bold: true, color: C.forest, align: "left", margin: 0
});
```

### 7. Quote Slide (Testimonial)

**Job:** Customer proof. Full-slide dark treatment.
**Background:** `C.forest`

```javascript
s.background = { color: C.forest };
// Large decorative quote mark
s.addText('"', {
  x: 0.4, y: 0.6, w: 2, h: 1.6,
  fontSize: 120, fontFace: "Calibri", color: C.mint, align: "left", margin: 0
});
// Quote text
s.addText("The actual quote from the customer goes here in full.", {
  x: 0.8, y: 1.5, w: 8.4, h: 2,
  fontSize: 22, fontFace: "Calibri", bold: false, italic: true,
  color: C.white, align: "left", lineSpacingMultiple: 1.45
});
// Attribution
s.addShape(pres.shapes.RECTANGLE, {
  x: 0.8, y: 3.8, w: 0.08, h: 0.7,
  fill: { color: C.mint }, line: { color: C.mint }
});
s.addText("Name, Title", {
  x: 1.1, y: 3.82, w: 5, h: 0.3,
  fontSize: 12, fontFace: "Calibri", bold: true, color: C.mint, align: "left", margin: 0
});
s.addText("Company", {
  x: 1.1, y: 4.12, w: 5, h: 0.3,
  fontSize: 11, fontFace: "Calibri", color: "9BBFB8", align: "left", margin: 0
});
```

### 8. Sage Section Break

**Job:** Visual breathing room between major sections.
**Background:** `C.sageLight`

```javascript
s.background = { color: C.sageLight };
// Centered headline only — no cards
s.addText("Section Title", {
  x: 1, y: 1.8, w: 8, h: 1.4,
  fontSize: 38, fontFace: "Calibri", bold: true,
  color: C.inkNavy, align: "center", lineSpacingMultiple: 1.2
});
s.addText("Optional one-line framing of what follows.", {
  x: 1.5, y: 3.4, w: 7, h: 0.6,
  fontSize: 15, fontFace: "Calibri", color: C.charcoal, align: "center"
});
// Mint accent line
s.addShape(pres.shapes.RECTANGLE, {
  x: 4.5, y: 3.2, w: 1, h: 0.04,
  fill: { color: C.mint }, line: { color: C.mint }
});
```

---

## Typography Rules

| Use | Font | Size | Weight | Color |
|-----|------|------|--------|-------|
| Display title (cover) | Calibri | 34pt | Bold | `C.white` |
| Slide title (in band) | Calibri | 22pt | Bold | `C.white` |
| Section break headline | Calibri | 38pt | Bold | `C.inkNavy` |
| Card heading (light) | Calibri | 11–13pt | Bold | `C.inkNavy` |
| Card heading (dark) | Calibri | 10.5–11pt | Bold | `C.white` |
| Body text (light) | Calibri | 10–11pt | Regular | `C.stoneGray` |
| Body text (dark) | Calibri | 9.5–10pt | Regular | `"9BBFB8"` |
| Eyebrow / label | Calibri | 8.5–9pt | Bold | `C.mint` (dark) / `C.mintDark` (light) |
| Stat number | Calibri | 28–32pt | Bold | `C.mint` |
| Slide number | Calibri | 9pt | Regular | `C.mint` |

**Sentence case always** — never ALL CAPS on light slides. ALL CAPS only for eyebrow labels on dark slides.

---

## Mint Accent Bar Pattern

A thin vertical mint bar on the left edge of the title band (w: 0.12) is the Ideals visual signature. Always include it on title band slides.

---

## Badge Patterns

```javascript
// Trust / award badge
s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: bx, y: by, w: 2.2, h: 0.5,
  fill: { color: C.sageLight }, line: { color: C.sageMid, width: 0.5 },
  rectRadius: 0.25
});
s.addText("G2 Market Leader · 800+ Reviews", {
  x: bx + 0.1, y: by + 0.1, w: 2, h: 0.3,
  fontSize: 9, fontFace: "Calibri", bold: true,
  color: C.mintDark, align: "center", margin: 0
});

// Feature pill (light bg)
s.addShape(pres.shapes.ROUNDED_RECTANGLE, {
  x: px, y: py, w: pw, h: 0.32,
  fill: { color: C.sageLight }, line: { color: C.sageMid, width: 0.5 },
  rectRadius: 0.16
});
s.addText("8 permission levels", {
  x: px + 0.1, y: py + 0.05, w: pw - 0.2, h: 0.22,
  fontSize: 9, fontFace: "Calibri", bold: true, color: C.mintDark, align: "center", margin: 0
});
```

---

## Trusted Partner Bar

Use this near the bottom of the cover or a dedicated "Trusted By" slide:

```javascript
const logos = ["Deloitte", "EY", "KPMG", "PwC", "BDO", "Accenture"];
// Light bg: render as stone-colored text logos in a horizontal row
// Or add a sage-background rectangle and place text logos inside
s.addShape(pres.shapes.RECTANGLE, {
  x: 0, y: 4.85, w: 10, h: 0.75,
  fill: { color: C.sageLight }, line: { color: C.sageLight }
});
s.addText("Trusted by 2M+ leading professionals globally", {
  x: 0.35, y: 4.95, w: 3.2, h: 0.4,
  fontSize: 9.5, fontFace: "Calibri", bold: true, color: C.inkNavy, align: "left", margin: 0
});
// Then add each logo name as text or image at equal spacing
```

---

## Deck Structures

### Sales Pitch (7 slides)
1. Cover (Dark Forest) — title, 3 key stats, trusted-by bar
2. Section Break (Sage) — "The challenge"
3. Title Band Light — problem statement (3 pain-point cards)
4. Title Band Light — solution overview (3 feature cards + mint CTA banner)
5. Title Band Dark — how it works / permissions UI screenshot area
6. Quote Slide — customer testimonial
7. Title Band Light — next steps (3 action cards + CTA)

### Product Overview (5 slides)
1. Cover (Dark Forest)
2. Title Band Light — capabilities overview (2×2 card grid)
3. Title Band Dark — security & compliance (icon + text cards)
4. Quote Slide — customer proof
5. Title Band Light — pricing & next steps

### Executive Briefing (5 slides)
1. Cover (Dark Forest)
2. Title Band Light — situation / context
3. Mint CTA Banner slide — single key decision/recommendation
4. Title Band Light — plan / detail
5. Title Band Light — next steps

### Customer Proposal (8–10 slides)
Standard structure. Cover stats = deal size, timeline, team. Include a dedicated "Trusted by" slide and a pricing/packaging slide.

---

## Full Script Template

```javascript
const pptxgen = require("pptxgenjs");
const React = require("react");
const ReactDOMServer = require("react-dom/server");
const sharp = require("sharp");
const { FiShield, FiUsers, FiBarChart2, FiLock, FiCheck } = require("react-icons/fi");

async function iconPng(IconComp, color = "FFFFFF", size = 256) {
  const svg = ReactDOMServer.renderToStaticMarkup(
    React.createElement(IconComp, { color: "#" + color, size: String(size) })
  );
  const buf = await sharp(Buffer.from(svg)).png().toBuffer();
  return "image/png;base64," + buf.toString("base64");
}

const C = {
  forest: "0B2B26", forestDark: "0F3D35", forestMid: "1A3D37",
  mint: "3DD68C", mintDark: "1A9E5C",
  sageLight: "D4F5D4", sageMid: "C2E5BD",
  inkNavy: "1E1C3A",
  white: "FFFFFF", offWhite: "F7F7F5", lightStone: "E8E8E3",
  stoneGray: "9B9B90", charcoal: "3B3B35",
  g2Red: "E8523A",
};

const makeShadow = () => ({ type: "outer", color: "000000", blur: 6, offset: 2, angle: 45, opacity: 0.08 });

async function buildDeck() {
  const pres = new pptxgen();
  pres.layout = "LAYOUT_16x9";
  pres.title = "Ideals Deck";

  // ── SLIDE 1: COVER ─────────────────────────────────────────────────────
  {
    const s = pres.addSlide();
    s.background = { color: C.forest };

    s.addShape(pres.shapes.RECTANGLE, { x: 0, y: 0, w: 5.6, h: 5.625, fill: { color: C.forestDark }, line: { color: C.forestDark } });
    s.addShape(pres.shapes.OVAL, { x: -1.5, y: 3.2, w: 5, h: 5, fill: { color: C.mint, transparency: 88 }, line: { color: C.mint, transparency: 88 } });
    s.addShape(pres.shapes.OVAL, { x: 5.5, y: -1.8, w: 5.5, h: 5.5, fill: { color: C.mint, transparency: 92 }, line: { color: C.mint, transparency: 92 } });

    s.addText("IDEALS VIRTUAL DATA ROOM", { x: 0.55, y: 1.0, w: 4.6, h: 0.3, fontSize: 8.5, fontFace: "Calibri", bold: true, color: C.mint, charSpacing: 3, align: "left" });
    s.addText("Deck Title Here", { x: 0.55, y: 1.45, w: 4.6, h: 1.6, fontSize: 34, fontFace: "Calibri", bold: true, color: C.white, align: "left" });
    s.addText("One sentence describing purpose and audience.", { x: 0.55, y: 3.2, w: 4.5, h: 0.8, fontSize: 13, fontFace: "Calibri", color: "9BBFB8", align: "left", lineSpacingMultiple: 1.35 });
    s.addText("Prepared for: [Recipient]  ·  [Date]", { x: 0.55, y: 4.7, w: 4.5, h: 0.3, fontSize: 10, fontFace: "Calibri", color: C.stoneGray, align: "left" });

    const stats = [
      { num: "2M+", label: "Professionals globally" },
      { num: "800+", label: "G2 reviews" },
      { num: "#1", label: "Ease of use, Capterra 2026" },
    ];
    stats.forEach((st, i) => {
      s.addShape(pres.shapes.ROUNDED_RECTANGLE, { x: 6.1, y: 0.65 + i * 1.62, w: 3.5, h: 1.3, fill: { color: C.forestMid }, line: { color: C.mint, width: 0.75 }, rectRadius: 0.1, shadow: makeShadow() });
      s.addText(st.num, { x: 6.28, y: 0.75 + i * 1.62, w: 3.2, h: 0.65, fontSize: 30, fontFace: "Calibri", bold: true, color: C.mint, align: "left", margin: 0 });
      s.addText(st.label, { x: 6.28, y: 1.4 + i * 1.62, w: 3.2, h: 0.35, fontSize: 10.5, fontFace: "Calibri", color: C.stoneGray, align: "left", margin: 0 });
    });
    s.addNotes("Cover slide — customize title, description, stats, and recipient.");
  }

  // ── SLIDE 2+ (add slides here using patterns above) ────────────────────

  await pres.writeFile({ fileName: "/home/claude/ideals-output.pptx" });
  console.log("Done.");
}

buildDeck().catch(console.error);
```

After running:
```bash
python /mnt/skills/public/pptx/scripts/rezip.py /home/claude/ideals-output.pptx
```

---

## QA Checklist

```bash
# 1. Visual check — convert to PDF then images
python /mnt/skills/public/pptx/scripts/office/soffice.py --headless --convert-to pdf /home/claude/ideals-output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 /home/claude/ideals-output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

Check every slide image for:
- Mint accent bars present on all title band slides
- No text overflow at card edges
- Stat numbers readable against forest background
- Sage backgrounds only on section breaks and light slides (not mixed randomly)
- No placeholder text remaining ("Deck Title Here", "[Recipient]", etc.)
- Speaker notes on every slide
- No two consecutive slides with the same layout

---

## Hard Rules

- Never use `#` prefix on hex colors — corrupts the file
- Never use 8-character hex — use the `opacity` property instead
- Never reuse shadow objects — always call `makeShadow()`
- Never use unicode bullets — use `bullet: true`
- Never put charts on dark/forest backgrounds
- Never use ALL CAPS on sage or off-white slides
- Never put 5+ cards in a single row
- Never skip the mint accent bar on title band slides — it's the Ideals visual signature
- Mint (`3DD68C`) is for CTAs and highlights only — not for body text
- Ink Navy (`1E1C3A`) is for headings on light slides only — not on dark

---

## File Output

Write to `/home/claude/` during build, then copy to outputs:

```bash
python /mnt/skills/public/pptx/scripts/rezip.py /home/claude/ideals-output.pptx
cp /home/claude/ideals-output.pptx /mnt/user-data/outputs/Ideals-Deck.pptx
```

Then call `present_files` with the output path.
