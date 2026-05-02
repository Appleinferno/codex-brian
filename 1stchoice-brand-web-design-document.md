# 1st Choice Junk Removal Brand Web Design Document

Last audited: April 22, 2026  
Primary site reviewed: `https://1stchoicejunkremovalnc.com/`  
Audit basis: homepage HTML + Elementor-generated CSS only (no JavaScript design logic used)

## 1) Platform And Theme Context
- The live site is built with WordPress + Elementor Pro and currently loads `hello-elementor` theme styles.
- Your request references Astra; this document keeps the same visual language and is safe to apply in Elementor Custom HTML with either Hello Elementor or Astra.
- Global visual tokens come from Elementor Kit CSS (`post-8.css`) and page/template CSS (`post-112.css`, `post-1574.css`, `post-1590.css`).

## 2) Brand Personality (From Live Site)
- Tone: local, trustworthy, hardworking, practical.
- Message style: direct and service-first with frequent action verbs.
- Visual mood: clean utility + approachable residential service brand.
- Imagery direction: real crew, trucks, trailers, before/after cleanup context, local environment.

## 3) Core Design Tokens

### Colors (Elementor Global Colors)
- Primary text dark: `#1D1A16`
- Secondary dark: `#2F272A`
- White text/base: `#FFFFFF`
- Transparent white overlay accent: `#FFFFFF2B`
- Primary brand green: `#0CBA6C`
- Mint hover/accent: `#CFF2E2`
- Light gray border/divider: `#D5D8DA`
- Soft panel gray: `#F1EFEF`
- Warm accent orange: `#FFAD4F`
- Warm neutral: `#BEA990`

### Typography
- Font declaration for custom HTML blocks: `font-family: inherit`
- Current live site resolved family: `Poppins` (loaded by Elementor/theme stack at audit time)
- Rule: do not hardcode `Poppins` in custom block CSS unless you intentionally want to override theme typography
- Body weight baseline: `400`
- Heading weight baseline: `600`
- Menu/eyebrow style: uppercase + letter spacing (`1.5px` to `2px`)

Desktop type scale:
- H1: `72px`, `600`, line-height `1`, letter-spacing `-2px`
- H2: `48px`, `600`, line-height `1.1`
- H3: `36px`, `600`, line-height `1.2`
- H4: `24px`, `600`, line-height `1.3`
- H5: `18px`, `600`, line-height `1.4`
- H6/Eyebrow: `16px`, `400`, uppercase, line-height `1.5`, letter-spacing `1.5px`
- Body: `16px`, line-height `1.5`
- Small/meta: `14px` and `13px` variants

Responsive type shifts:
- Tablet (`<=1024px`): H1 `48`, H2 `36`, body `15`
- Mobile (`<=767px`): H1 `38`, H2 `28`, body `14`

### Layout, Spacing, Shape
- Max content width: `1280px`
- Tablet container cap: `1024px`
- Mobile container cap: `767px`
- Common section spacing: `5em`, `7em`, `10em` vertical rhythm bands
- Common card padding: `2em` or `3em`
- Common corner radius: `5px`
- Common shadow: `0 0 30px rgba(0,0,0,0.1)`

## 4) Signature UI Patterns To Match
- Dual-tone horizontal sections using hard split gradient (`dark 50% / light 50%`).
- Strong green CTA buttons with white text.
- Soft-gray cards/panels with 5px radius and subtle shadow.
- White card overlays pulled up into dark sections (negative margin visual overlap).
- Uppercase micro-headings and nav links with letter spacing.
- Icon lists and utility details (phone/email/location) with green icon accents.
- Dark section backgrounds with white body text and green highlights.

## 5) Elementor + Astra Safe Implementation Rules
- Wrap each custom block in a unique class namespace like `.fcj-*` to prevent theme collisions.
- Keep section containers centered with `max-width:1280px; margin:0 auto;`.
- Use `em`-based vertical spacing to stay consistent with existing Elementor sections.
- Keep all corners at `5px` unless intentionally squared.
- Prefer token-based colors rather than ad-hoc new hex values.
- For Astra pages, keep container behavior aligned to boxed sections and avoid overriding global typography site-wide.
- Keep typography inheritance-first: new custom wrappers should use `font-family: inherit` so Astra/Elementor theme fonts and local font loading remain source-of-truth.

## 6) Custom HTML CSS Starter Kit (Basic CSS, No JS)

```css
/* 1st Choice custom HTML style kit (Elementor/Astra-safe) */
.fcj-scope {
  --fcj-primary: #1D1A16;
  --fcj-secondary: #2F272A;
  --fcj-white: #FFFFFF;
  --fcj-white-glass: #FFFFFF2B;
  --fcj-green: #0CBA6C;
  --fcj-mint: #CFF2E2;
  --fcj-gray-100: #F1EFEF;
  --fcj-gray-300: #D5D8DA;
  --fcj-orange: #FFAD4F;
  --fcj-radius: 5px;
  --fcj-shadow: 0 0 30px rgba(0,0,0,0.1);
  --fcj-container: 1280px;
  color: var(--fcj-primary);
  font-family: inherit;
  font-size: 16px;
  line-height: 1.5;
}

.fcj-scope button,
.fcj-scope input,
.fcj-scope select,
.fcj-scope textarea {
  font: inherit;
}

.fcj-container {
  max-width: var(--fcj-container);
  margin: 0 auto;
  padding: 0 1rem;
}

.fcj-section {
  padding: 5em 0;
}

.fcj-section--dark {
  background: var(--fcj-secondary);
  color: var(--fcj-white);
}

.fcj-section--split {
  background: linear-gradient(90deg, var(--fcj-secondary) 50%, var(--fcj-white) 0%);
}

.fcj-eyebrow {
  color: var(--fcj-green);
  font-size: 16px;
  font-weight: 400;
  letter-spacing: 1.5px;
  line-height: 1.5;
  text-transform: uppercase;
  margin: 0 0 0.75rem;
}

.fcj-h1,
.fcj-h2,
.fcj-h3 {
  color: var(--fcj-secondary);
  font-weight: 600;
  margin: 0 0 1rem;
}

.fcj-h1 {
  font-size: 72px;
  line-height: 1;
  letter-spacing: -2px;
}

.fcj-h2 {
  font-size: 48px;
  line-height: 1.1;
}

.fcj-h3 {
  font-size: 36px;
  line-height: 1.2;
}

.fcj-btn {
  display: inline-block;
  background: var(--fcj-green);
  color: var(--fcj-white);
  border: 0;
  border-radius: var(--fcj-radius);
  font-weight: 500;
  text-decoration: none;
  padding: 0.9em 1.6em;
  transition: background-color 0.2s ease;
}

.fcj-btn:hover,
.fcj-btn:focus {
  background: var(--fcj-mint);
  color: var(--fcj-white);
}

.fcj-card {
  background: var(--fcj-gray-100);
  border-radius: var(--fcj-radius);
  box-shadow: var(--fcj-shadow);
  padding: 2em;
}

.fcj-card--white {
  background: var(--fcj-white);
}

.fcj-service-card {
  border-radius: var(--fcj-radius);
  overflow: hidden;
  box-shadow: var(--fcj-shadow);
}

.fcj-service-card__body {
  background: var(--fcj-gray-100);
  padding: 2em;
}

.fcj-service-card__title {
  margin: 0 0 0.75rem;
  color: var(--fcj-green);
  font-size: 24px;
  font-weight: 600;
  line-height: 1.3;
}

.fcj-service-card__text {
  margin: 0 0 1rem;
}

.fcj-stat-chip {
  display: inline-block;
  background: var(--fcj-white);
  border-radius: var(--fcj-radius);
  padding: 2em 3em;
  box-shadow: var(--fcj-shadow);
}

.fcj-stat-chip__num {
  color: var(--fcj-green);
  font-size: 72px;
  font-weight: 600;
  line-height: 1;
  letter-spacing: -2px;
  margin: 0;
}

.fcj-stat-chip__label {
  margin: 0.5rem 0 0;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.fcj-icon-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.fcj-icon-list li {
  margin: 0 0 0.5rem;
}

.fcj-icon-list li:last-child {
  margin-bottom: 0;
}

.fcj-form input,
.fcj-form textarea {
  width: 100%;
  color: var(--fcj-secondary);
  background: var(--fcj-gray-100);
  border: 1px solid var(--fcj-gray-100);
  border-radius: var(--fcj-radius);
  padding: 0.85em 1em;
  font: inherit;
}

.fcj-form input:focus,
.fcj-form textarea:focus {
  background: var(--fcj-white);
  outline: none;
}

.fcj-footer {
  background: var(--fcj-mint);
  border-top: 1px solid var(--fcj-gray-300);
  padding: 3em 0 0;
}

.fcj-footer__band {
  padding: 1em 0;
}

@media (max-width: 1024px) {
  .fcj-scope {
    font-size: 15px;
  }

  .fcj-h1 {
    font-size: 48px;
  }

  .fcj-h2 {
    font-size: 36px;
  }

  .fcj-h3 {
    font-size: 24px;
  }
}

@media (max-width: 767px) {
  .fcj-scope {
    font-size: 14px;
  }

  .fcj-section {
    padding: 2em 0;
  }

  .fcj-h1 {
    font-size: 38px;
  }

  .fcj-h2 {
    font-size: 28px;
  }

  .fcj-h3 {
    font-size: 24px;
  }

  .fcj-stat-chip {
    padding: 1.25em 1.5em;
  }
}
```

## 7) Recommended Content Block Templates
- Hero block: eyebrow, large headline, short paragraph, green CTA button.
- Service card grid: 2-4 cards per row desktop, single-column on mobile.
- Split testimonial block: dark left panel + white right quote cards.
- Trust strip: insured/BBB/local/family-owned bullet badges.
- Contact CTA band: large phone number, hours, single primary button.

## 8) Content Writing Style Guide (To Match Existing Pages)
- Keep sentences short and direct.
- Lead with practical outcomes: speed, cleanliness, reliability, upfront pricing.
- Use local references naturally: Hickory, Catawba County, NC.
- Repeat high-intent CTAs: “Get a Free Quote”, “Call or Text”, “Contact Us”.
- Keep jargon low; maintain homeowner- and property-manager-friendly language.

## 9) QA Checklist Before Publishing New Custom Sections
- Colors limited to token palette above.
- Typography is inherited from the active theme (`font-family: inherit`), with no accidental hardcoded font-family overrides in custom blocks.
- Buttons use green primary and mint hover.
- Radius stays at 5px across cards, buttons, forms.
- Desktop/tablet/mobile typography follows scale.
- Section widths and spacing align to 1280/1024/767 breakpoints.
- Contrast remains readable in dark sections and overlays.
- No JavaScript dependency required for core styling.
