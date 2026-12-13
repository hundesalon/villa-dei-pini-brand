# Commission for Claude Design

Read `brief/description.md` in this project. It describes a real place: Villa dei Pini, a family-owned property near Ceglie Messapica, Puglia — a small villa (an old trullo joined with a newer lamia), around one hundred olive trees, two enormous stone pines that give the place its name, home-made olive oil, and holiday stays.

**Your task — you have complete creative freedom on execution:**

## Step 1: Brand identity
From the description alone, develop the brand this place deserves:
- The name stays **Villa dei Pini**. Tagline/slogan: your creation (2–3 proposals, develop one).
- Logo (as SVG), color palette (5 roles as hex), typography (Google Fonts + fallback stacks).
- Derive everything from the atmosphere, materials, light and emotions in the description — nothing else is prescribed.

Save the brand files in a structured way: `brand/brand-guide.md`, `brand/tokens.css`, `brand/logo.svg`.

## Step 2: The complete website
Build the full one-page landing site with this identity. Structure, sections and storytelling are yours to design — the description contains everything the site may talk about: the place, the stay, the harvest, the oil-making, the tasting.

Technical requirements (important for automated takeover):
- **Photo slots instead of images:** real photos of the place exist and will be inserted mechanically afterwards. Wherever the design calls for a photograph, place `<div class="photo-slot" data-slot="{descriptive-id}">` with a fixed aspect ratio, filled with a flat single color from the palette. No external images, no stock photos, no generated photo imitations.
- Decorative graphics outside the slots only as CSS/SVG in the brand colors.
- Fonts only via Google Fonts, always with fallback stacks.
- Responsive (desktop to mobile). Site language: English.
- **Guardrail:** invent no facts beyond the description — no prices, no reviews, no names, no claims that are not in `brief/description.md`. A demo contact form is fine.

IMPORTANT at the end: Save all result files (brand/ folder + the website) directly in THIS design-system project so they can be picked up automatically. If that is not possible, tell the user — a share link of the design is enough.
