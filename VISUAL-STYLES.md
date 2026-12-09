# Visual Styles

A growing catalog of visual treatments for web, motion, and creative frontend work. These are art-direction references and implementation guides, not prebuilt components.

## 01. Mixed Reality Dynamic Illustration（混合现实动态插画）

**Reference:** user-supplied screenshots from the “动态插画 practice｜五小天鹅” short-video post. The creator describes the work as a short frame-by-frame animation and presents it as a new visual expression.

### What is visible in the reference

- A real waterside photograph/video remains visible as the background.
- A vertical, paper-like watercolor panel appears over the footage and becomes the stage for the illustration.
- Swans are reduced to bold, simplified cut-paper silhouettes in saturated blue, green, and dark red.
- The panel uses warm ochre, amber, orange, and coral washes, with rough pigment edges and a textured paper surface.
- Thin yellow hand-drawn loops and strokes suggest ripples and connect the illustrated world to the real water.
- The sequence develops from a single illustrated swan to multiple swans, creating a small visual narrative.

### Art direction

1. Keep the live-action layer recognizable and relatively undisturbed.
2. Make the illustrated panel visibly distinct from the footage; its paper edge and texture are part of the aesthetic.
3. Favor expressive silhouettes and strong color blocking over detailed realism.
4. Use irregular watercolor fields, grain, pigment blooms, and imperfect edges rather than clean gradients.
5. Use hand-drawn water marks sparingly. They should support the movement and composition, not become decoration everywhere.
6. Let the animation unfold in short beats: panel reveal → first character → secondary characters → small environmental marks.

### Motion and compositing

- Separate the footage, paper panel, character artwork, and hand-drawn marks into independent layers.
- Animate each swan with a short frame-by-frame sequence or a small set of carefully designed key poses.
- If artwork needs to stay attached to a moving subject or location in the footage, use video/object tracking or manually authored keyframes. A static overlay is not tracking.
- Animate the panel reveal independently from the characters so the paper can appear before the illustration develops.
- Use restrained easing and optional subtle hand-drawn wobble. Avoid excessive jitter or overly smooth motion that removes the handmade quality.
- For a web implementation, use HTML/CSS/SVG for layered shapes and transforms; Canvas for procedural texture or many animated marks; use a video-compositing workflow when the deliverable is edited footage.

### Useful prompt vocabulary

`mixed-reality illustration`, `live-action and 2D overlay`, `watercolor paper texture`, `cut-paper silhouette`, `frame-by-frame animation`, `hand-drawn ripple marks`, `layered compositing`, `illustrated stage`, `organic pigment edges`, `visual storytelling`.

### Avoid

- Replacing the entire photograph with an illustration.
- Generic flat vector swans without paper/paint texture.
- Excessive decorative doodles that obscure the characters.
- Claiming real-time object tracking unless tracking is actually implemented and tested.
- Reproducing the reference composition or artwork exactly; borrow the visual principles and create original artwork.

---

*Reference note: this entry is based on the screenshots and the creator's visible caption supplied in the conversation. No source project files, animation frames, or technical breakdown from the original creator were provided.*
