---
name: ui-motion-library
description: Reusable frontend design specifications for web and app UI. Use when implementing micro-interactions (press feedback, elastic toggles, pointer ripples, like bursts, animated checkboxes, magnetic buttons), choosing colors from the saved palettes, designing creative-calendar archives, or implementing and reviewing carousels, accordions, tabs, modal dialogs, tooltips and skeleton screens.
---

# UI Motion Library — V1.4

Use these specifications when the user requests a component, interaction, layout, palette or visual style covered here. Respect existing framework, styling, theme tokens, and accessibility conventions. Do not add effects or styles the user did not request. Prefer transforms and opacity for smooth animation. Avoid changing layout dimensions during UI motion.

## Choose the relevant guidance

- For carousels, accordions, tabs, modal dialogs, tooltips and skeleton screens, use [Component interactions](COMPONENT-INTERACTIONS.md). Check the relevant keyboard, touch and loading states before adding optional motion.
- For visual treatments, see [Visual styles](VISUAL-STYLES.md). For calendar-grid archives, see [Creative calendar](CREATIVE-CALENDAR.md).
- For palette selection and color roles, see [Color priority](COLOR-PRIORITY.md).
- For micro-interactions, use the six patterns below.

## 01. Press & Spring Back（按压回弹）
- Trigger: pointer/touch down; release/cancel.
- Press: `scale: 0.94`; reduce shadow intensity.
- Release: spring back to `scale: 1`, with slight overshoot.
- Spring: `stiffness: 260`, `damping: 12`.
- Keep keyboard activation and focus styles intact.

## 02. Elastic Toggle（弹性开关）
- Trigger: checked state change.
- Knob: translate between ends, stretch horizontally to `scaleX: 1.35` while moving, then spring back to `scaleX: 1`.
- Spring: `stiffness: 200`, `damping: 14`.
- Track background: transition over `280ms` to the project's theme-green token when checked; reverse when unchecked.
- Implement semantic switch/checkbox state and keyboard support.

## 03. Touch Ripple（跟手波纹）
- Trigger: pointer/touch activation; origin at the local click coordinates.
- Ripple: circular, initial opacity `0.28`, fades to `0` in `450ms`.
- Target diameter: `2.4 × button width` (interpretation of original phrase “放大到按钮宽度的2.4倍”; adjust if user intends radius or transform scale).
- Clip to button bounds; support repeated clicks and remove finished ripples.
- For keyboard activation, originate at the center.

## 04. Like Burst（点赞反馈）
- Trigger: transition from unliked to liked.
- Heart: scale to `1.3`, spring back to `1`.
- Particles: eight small dots radiate outward and fade.
- Counter: upward rolling transition by `+1`.
- Spring: `stiffness: 300`, `damping: 10`.
- Define reverse/unlike behavior consistently with product state; avoid double-counting.

## 05. Animated Checkbox（复选框动画）
- Trigger: unchecked → checked.
- Box: begin at `scale: 0.8`, spring to `1` while filling with the theme color.
- Checkmark: SVG stroke drawing animation lasting `300ms`.
- Task text: gray with strikethrough when completed; reverse when unchecked.
- Preserve native checkbox semantics and focus/keyboard behavior.
- Spring parameters unspecified; use project defaults unless requested.

## 06. Magnetic Button（磁吸按钮）
- Trigger: pointer enters a zone within `120px` of the button; follow pointer at `0.35` strength.
- Exit: spring back to original position.
- Spring: `stiffness: 150`, `damping: 15`.
- Recommended implementation: compute displacement relative to button center and cap displacement to prevent overlap; the 120px zone should be defined relative to the button's edge (assumption to confirm if exact geometry matters).
- Enable only on fine-pointer/hover devices; do not interfere with clicking.

## 07. Mixed Reality Dynamic Illustration（混合现实动态插画）
- Concept: combine a real-world photo/video scene with a deliberately illustrated layer, so the illustration appears to inhabit, respond to, or narrate the live-action environment.
- Reference: user-provided “五小天鹅” practice screenshots. The visible treatment uses a real waterside scene, a floating/appearing vertical watercolor-paper panel, simplified swan silhouettes in saturated colors, irregular watercolor textures, and hand-drawn yellow water-ripple marks.
- Visual language:
  - Preserve the photographic background as the real-world layer; do not repaint the whole scene.
  - Use a paper-like panel or an irregular painted field as a distinct illustrated stage. Allow it to appear, scale, or reveal progressively.
  - Build characters from simplified cut-paper shapes and bold color blocks; prioritize readable silhouettes over anatomical detail.
  - Use warm watercolor washes (ochre, amber, rust, coral) with visible grain, uneven pigment, and soft-edged transitions.
  - Add sparse hand-drawn marks (ripple loops, strokes, small accents) to connect the illustrated layer to the photographed environment.
  - Animate in short, readable beats: reveal the paper/stage, introduce the main illustrated character, then add secondary characters or marks. Keep motion expressive rather than mechanically busy.
- Motion/registration:
  - If the illustration must follow a moving real object, use object tracking or manually authored keyframes to keep position, scale, and rotation aligned. Do not claim tracking is present when the effect is only a fixed overlay.
  - If the paper panel itself moves independently of the scene, animate its transform and mask/reveal separately from the character animation.
  - Use subtle easing and slight hand-drawn wobble where appropriate; avoid jitter that makes the artwork hard to read.
- Implementation options: HTML/CSS/SVG for layered web artwork; Canvas for procedural paint, grain, and many marks; video compositing tools for footage-based output. Choose the simplest method that meets the requested result and the project's existing stack.
- Accessibility/performance: provide a reduced-motion alternative; avoid expensive per-frame full-screen filters; pause or simplify decorative animation when off-screen.
- Do not copy the reference artwork literally. Recreate its visual principles with original shapes, palette, and composition.

## 08. Creative Calendar Layout（创作日历式布局）

- Use when the user mentions 创作日历， BzsJ, or asks for a portfolio, component library, or cultural exhibition page with an archive feel.
- Core pattern: compact title block plus a seven-column calendar grid, catalog framing row, three-layer cards (full-bleed image, corner number, bottom title over gradient), dark gallery wall with a low-intensity atmosphere layer, Chinese headings for meaning and uppercase English micro-labels for structure, visible "coming soon" placeholder cells, and one-cell-one-world immersive detail pages.
- Borrow structure and technique only. Do not copy the reference site's assets, code, or signature effects, and replace the atmosphere layer with the project's own material language.
- Full rules, migration notes for course and exhibition pages, and a checklist are in [CREATIVE-CALENDAR.md](CREATIVE-CALENDAR.md).

## 09. Color Priority（网页优先配色）

- Use when choosing colors for a new site, redesign, or theme, unless the user gives explicit brand colors.
- Pick one of the six saved HEX palettes in [COLOR-PRIORITY.md](COLOR-PRIORITY.md), keep its three original values, assign background, text, button, and accent roles, and verify contrast (4.5:1 for body text, 3:1 for large text and essential UI boundaries).
- Report the palette number, original HEX values, and each color's role when delivering a color scheme.

## 10. Anthropic Frontend Design（官方题材化设计）

- Use for new pages or redesigns that need a distinctive identity grounded in the subject matter, following [third-party/anthropic-frontend-design/SKILL.md](third-party/anthropic-frontend-design/SKILL.md).
- Selected in the 2026-12-13 side-by-side evaluation. See [EVALUATION.md](EVALUATION.md) for what was tested and dropped.

## 11. Clean Modern Baseline（清爽现代产品风）

- Use [BASELINE-STYLE.md](BASELINE-STYLE.md) when the page should feel friendly, conventional, and quick to understand.
- Also selected in the same evaluation, alongside the creative-calendar layout in section 08.

## Global requirements
- Respect `prefers-reduced-motion`: remove or greatly simplify motion while retaining state feedback.
- Use theme tokens instead of hard-coded colors; the toggle's green should resolve to the project's theme green.
- Preserve accessible roles, labels, focus indicators, and keyboard interaction.
- Clean up animation callbacks, timers, and pointer listeners when components unmount.
- Keep the animations responsive and avoid layout shifts.
- Validate both checked/unchecked, liked/unliked, mouse/touch/keyboard and rapid repeated interaction.
- If using a spring library, treat stiffness and damping as library-specific parameters, not universal physical values.

## Example invocation
“Use ui-motion-library to add Press & Spring Back and Touch Ripple to the primary action button. Keep existing colors and layout.”

## Source tags
UI设计 · UX设计 · 交互设计 · 动效设计 · 前端开发 · AI提示词