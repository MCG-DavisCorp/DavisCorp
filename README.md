# DavisCorp

# Design brief: Dark Tech
# SNM Studio — design notes
 
Engineered and exact. Dark layered surfaces, thin borders, and a single luminous accent that marks what matters.
## Direction
Organic warm: a Cagayan de Oro ceramics studio rendered like an open sketchbook. Oat paper carries the pages; dark clay ink keeps copy legible; terracotta marks the main action and selected glaze; pale sage creates a soft alternate ground. A deep forest band changes the subject once per page. The Dark Tech reference contributes only deliberate contrast and a precise, quiet rhythm; it does not override the warm palette.
 
## Type and rhythm
Fraunces headings paired with Nunito Sans body, both loaded in one Google Fonts import. Sentence-case headings, fluid display scale, wide breathing room, and alternating paper/sage surfaces. Pictures use arches and generous rounded forms. No fixed dark mode.
 
## Tokens
`src/theme.css` owns the palette, type, scale, spacing, radii and soft shadow. Components use token utilities; no local colour or font stacks. Buttons are pill-shaped and touch-sized. Focus is visible and motion stays short and respectful of reduced-motion preferences.
 
Every colour, face, radius, shadow and spacing value lives in `src/theme.css`.
Components use the semantic classes it produces (`bg-background`,
`text-muted-foreground`, `bg-primary`, `font-display`, `rounded-lg`,
`shadow-card`, `px-gutter`, `py-section`, `max-w-content`) and never write a
colour or a font stack of their own.
## Brand mark
SNM monogram with a single falling glaze line inside a circle. Icons use Lucide stroke width 2. Motion feedback uses the site's subtle kit level; baseline transitions are about 180–240ms.
 
## Palette
 
Near-black ground with slightly lifted cards (`card`) separated by 1px `border-border` lines. Signal lime (`primary`) for the main action and key numbers only; everything else is greyscale.
 
## Type
 
Sora for headings, IBM Plex Sans for body, JetBrains Mono (`font-mono`) for labels, metrics, code and small uppercase kickers.
 
## Layout
 
Bento grids of bordered cards, code or terminal panels, and dense but aligned feature lists. Keep lots of dark negative space around the hero.
 
## Imagery
 
Product UI screenshots in device-free frames, diagrams drawn with thin lines, subtle grid or dot backgrounds. No stock photography.
 
## Motion
 
Crisp 150 ms transitions; a restrained glow or line-draw on the hero at most.
 
## Voice
 
Technical and concrete: numbers, specifics, verbs. No hype words.
Specific, friendly and unhurried. Prices,
