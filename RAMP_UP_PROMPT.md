# Goalie Coach AI — Partner Ramp-Up Prompt

> **Purpose:** Drop this entire document into your AI assistant's context to give it full working knowledge of the Goalie Coach AI project, its architecture, design system, data model, and extension points.

---

## Project Overview

**Goalie Coach AI** is a goalkeeper performance analysis tool that takes video footage of training sessions, runs AI analysis (via Gemini 3 Pro), and produces a structured coaching report. The current deliverable is a **single-file HTML application** (`v3_goalie_report.html`) that serves as the interactive report UI.

**Stage:** Alpha / Proof-of-Concept  
**Input:** Desktop soccer footage (3 clips analyzed)  
**Output:** Session-level analysis with clip-by-clip breakdown, aggregated metrics, scout report, biomechanical data, peer benchmarking, and AI-prescribed training drills.

---

## Architecture

### Single-File Stack
- **HTML5** — semantic structure
- **Vanilla CSS** — custom design system (no frameworks, no Tailwind)
- **Vanilla JavaScript** — tab switching, filmstrip interaction, Chart.js radar
- **Chart.js v4.4.1** — loaded via CDN for the radar chart
- **Inter** — loaded via Google Fonts CDN

### Three-Tab Navigation
| Tab | Purpose | Content |
|---|---|---|
| **Session** (default) | Film room — clip-by-clip review | Clip viewer + context panel (assessment, metrics, coach's note) + filmstrip |
| **Report** | Aggregated analytics | Overall score, 5-metric summary, radar chart, goal-face shot map, scout report, peer comparison, biomechanics table, session progression |
| **Training** | AI-prescribed development plan | AI diagnosis, 3 drill cards, weekly schedule |

---

## Design System

### Color Tokens
```css
--bg: #F8F8F7;           /* warm off-white background */
--surface: #FFFFFF;       /* card/panel background */
--surface-alt: #F1F1EF;   /* secondary surface */
--border: #E4E4E2;        /* default border */
--border-strong: #D4D4D2; /* emphasized border */
--text-1: #1A1A19;        /* primary text */
--text-2: #6B6B6A;        /* secondary text */
--text-3: #9B9B9A;        /* tertiary/label text */
--accent: #0D7C66;        /* teal accent — primary action color */
--green: #16A34A;         /* positive/save status */
--amber: #D97706;         /* warning/developing status */
--red: #DC2626;           /* negative/danger status */
```

### Typography
- **Sans:** `'Inter', system-ui, -apple-system, sans-serif`
- **Mono:** `ui-monospace, SFMono-Regular, 'SF Mono', Menlo, monospace` — used for all data values
- **Labels:** `.58-.62rem`, `700 weight`, `uppercase`, `letter-spacing: .06-.08em`
- **Values:** `1.1-1.4rem`, `700-800 weight`, mono font

### Layout Rules
- **Zero rounded corners** — `border-radius: 0` everywhere
- **1px grid gaps** — panels separated by `gap: 1px; background: var(--border)` (hairline borders, not box shadows)
- **No card shadows** — flat, structural aesthetic
- **Max width:** `1360px`, centered

### Aesthetic Principles
- Inspired by **Linear**, **Notion**, **Figma** — not sports tech
- Light theme only (readable in bright training environments)
- Feels like enterprise SaaS, not a sports dashboard
- No glossy gradients, no rounded "card" UI, no bright primary colors

---

## Data Model

### Clip Object (JavaScript)
```javascript
{
  id: 'C-01',                    // clip identifier
  name: '1v1 Encounter',        // human-readable name
  time: '00:08 – 00:13',        // timestamp badge text
  dur: '08s – 13s · 5s duration', // duration text
  assessment: 'High-Quality Save', // assessment label
  assessmentClass: 'green',     // 'green' | 'amber' | 'red'
  text: '...',                   // AI analysis paragraph
  metrics: [                     // 4 contextual metrics per clip
    { label: 'Reaction Time', value: '0.28s' },
    { label: 'Close-down Speed', value: '6.2 m/s' },
    { label: 'Angle Reduction', value: '78%' },
    { label: 'Score', value: '5.0' }
  ],
  note: '...'                    // coach's note text
}
```

### Radar Chart Dimensions
6-axis: `Reflexes`, `Positioning`, `Aerial`, `1v1 Closing`, `Distribution`, `Communication`
- **Session dataset:** solid line, teal fill
- **Baseline dataset:** dashed line, gray fill

### Biomechanics Metrics
| Metric | Optimal Range | Status Options |
|---|---|---|
| Knee Flexion Angle | 135°-150° | Optimal / Developing |
| Hip Hinge Depth | 28-36cm | Optimal / Developing |
| Center of Gravity | 0.80-0.90m | Optimal / Developing |
| Lateral Launch Velocity | 3.0-4.0 m/s | Optimal / Developing |
| Dive Extension | 1.60-1.90m | Optimal / Developing |
| Set-to-Dive Delay | 100-160ms | Optimal / Developing |

### Goal View
- Coordinate system: `x%` (left-right), `y%` (top-bottom) within the goal frame
- Shot dot types: `.save` (green) or `.goal` (red)
- Labels: numbered `1`, `2`, `3`, etc.

---

## Extension Points

### Adding More Clips
1. Add a new object to the `clips[]` array in the `<script>` block
2. Add a corresponding `.film-thumb` element in the filmstrip HTML
3. The context panel updates automatically on click

### Adding New Metrics
- **Report tab metric row:** Add another `.mr-cell` div inside `.metric-row`
- **Context panel:** Add another object to the clip's `metrics[]` array
- **Biomechanics table:** Add another row to the `metrics[]` array in the biomechanics IIFE

### Adding New Drill Cards
- Add another `.drill-card` div inside `.drill-grid`
- Tags: add `<span>` elements inside `.dc-tags`
- Difficulty: `.dc-diff.hard` (red), `.dc-diff.med` (amber)

### Connecting Real Video
Replace the `.viewer-main` content with an actual `<video>` element:
```html
<video id="clipVideo" src="clip_01.mp4" controls></video>
```
Update the filmstrip click handler to swap `clipVideo.src`.

### Connecting to a Backend API
The current `clips[]` array is hardcoded. To connect to a real API:
```javascript
async function loadSession(sessionId) {
  const res = await fetch(`/api/sessions/${sessionId}`);
  const data = await res.json();
  // data.clips, data.report, data.drills
  renderSession(data);
}
```

---

## Competitive Context

This tool sits in a market with the following players:
- **Hudl** — data-deep but complex, GK-agnostic
- **Veo** — great automated video capture, no AI coaching
- **Stopper (gkstopper.com)** — GK-specific tracking, goal-face heatmaps, but no video, no AI, clip-art aesthetic
- **Coach Paint** — telestration overlays, no data intelligence
- **Nacsport** — manual tagging, dated UI

**Our differentiator:** Video + Data + AI Coaching Intelligence in one interface. No other tool connects clips to contextual metrics to prescribed training drills.

---

## File Manifest
| File | Description |
|---|---|
| `v3_goalie_report.html` | The deliverable — complete coaching workstation |
| `v1ai_analysis_report (1).md` | Original v1 proof-of-concept markdown report |
| `v2_goalie_report.html` | Rejected v2 attempt (dark theme, dashboard layout) |

---

## Quality Standards
- **Fortune 50 client quality** — every pixel matters
- **No AI-generated aesthetic** — must look bespoke and hand-crafted
- **Enterprise SaaS feel** — like something a professional coaching staff would use daily
- **Sharp edges only** — zero `border-radius` anywhere
- **Light theme** — non-negotiable for sideline/training readability
