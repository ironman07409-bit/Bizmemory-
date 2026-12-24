BizMemory architecture & design
Design movement
Soft editorial workspace: a calm, tactile, paper-and-ink-inspired dashboard that makes business record keeping feel personal rather than bureaucratic.

Core principles
Make memory capture feel lightweight and rewarding.
Use warm neutrals with a confident evergreen accent.
Prefer readable, human copy over operational jargon.
Keep the dashboard scannable: one strong next action, then context.
Color philosophy
Warm parchment backgrounds ground the product in the feeling of a notebook, while evergreen signals trust and continuity. Marigold and coral are used sparingly as memory-category highlights, not as competing primary colors.

Layout paradigm
A fixed, narrow left rail anchors the owner’s workflow; the main content is a generous editorial canvas with a featured daily prompt, one insight strip, and a timeline column paired with a helpful side panel.

Signature elements
A small “memory spark” mark built from a rounded square and offset dot.
Tinted memory cards with a vertical category rail.
Handwritten-feeling microcopy used only for prompts and empty-state moments.
Interaction philosophy
Every interaction should lower the effort to remember. Quick Capture opens in place, filters update the timeline immediately, and sample records make the app feel alive before the owner adds their first real record.

Animation
Use short, low-distance fades and rises on cards; avoid bouncing or noisy motion. Capture feedback uses a brief green confirmation toast and keeps the new item visible at the top of the timeline.

Typography system
Use a sturdy sans serif for UI and a serif display face for editorial headings. H1 is large but compact; body copy stays at 15–16px with relaxed line height. Labels are uppercase with letter spacing.

Brand essence
A quiet memory vault for the people and moments behind a local business. Personality: warm, dependable, observant.

Brand voice
Headlines sound specific and encouraging: “Keep the good stuff close.” CTAs are simple and active: “Save a memory.”

Wordmark & logo
A compact spark-in-a-square symbol paired with the BizMemory wordmark; the dot represents a moment worth keeping.

Signature brand color
Evergreen #1D5C4B.

Technical architecture
React + Vite frontend using local state for the interactive prototype. The initialized Express/tRPC/Drizzle stack remains available for wiring persistent records into the managed database next; the current UI is intentionally populated with realistic sample records so the workflow is immediately demonstrable.
