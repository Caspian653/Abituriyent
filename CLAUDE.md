# Abituryent site recreation — design notes

Recreating Caspian653/Abituryent (repo ref: `replit-agent`) — an online university
entrance mock-exam platform (multilingual: AZ/EN/RU). Build as Design Component(s).

## Actual design tokens (from client/src/index.css — SOURCE OF TRUTH; the
## design_guidelines.md navy/cyan text is OUTDATED, the app uses a warm coral theme)

Font: **Poppins** (Google Fonts), also Inter loaded. Radius: 0.8rem.

### Dark mode (DEFAULT)
- background: hsl(20 14% 4%)  (near-black warm)
- foreground: hsl(45 25% 91%)
- card: hsl(20 14% 8%),  card-border: hsl(220 36% 13%)
- primary (CTA/accent): hsl(9 75% 61%)  — warm coral/tomato
- primary-foreground: #fff
- secondary: hsl(30 15% 52%)
- muted: hsl(20 14% 15%), muted-foreground: hsl(45 15% 46%)
- border: hsl(20 14% 15%)

### Light mode
- background: hsl(0 0% 94%), foreground: hsl(0 0% 10%)
- card: hsl(0 0% 98.8%), primary: hsl(342 85% 52.5%) (pink/magenta)

### Charts: chart-1 #33a1e8(blue), chart-2 green, chart-3 amber, chart-4 green, chart-5 pink

Style: premium glassmorphism, backdrop-blur cards, soft layered shadows, rounded-xl,
subtle glow on interactive elements, Framer-Motion-style entrance animations.

## Repo structure of interest
- client/src/pages/  (15 files) — landing, exam, results/analytics, dashboards
- client/src/components/ (56 files)
- Many reference screenshots in attached_assets/*.png

## TODO / scope
- STILL NEED: read client/src/pages/ (landing/home first) + key components for exact layout.
- Confirm with user: full app vs just landing page. Assume landing page first.
