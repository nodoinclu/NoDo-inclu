# NoDo. Inclu Design Guidelines

## Design Approach
**Reference-Based: Scandinavian Minimalism with Japanese Influence**
Drawing from established wellness and healthcare platforms (Headspace, Calm, BetterHelp) combined with Scandinavian design principles (IKEA, Muuto) and Japanese minimalism (Muji). The design emphasizes gentle connection, warmth, and accessibility while maintaining professional credibility for a sensitive topic.

## Core Design Principles
1. **Gentle Accessibility**: Remove all barriers to understanding and engagement
2. **Warm Empathy**: Visual design should feel like a supportive companion, not clinical
3. **Calm Clarity**: Information hierarchy that reduces anxiety and builds trust
4. **Inclusive Connection**: Visual metaphors of threads, light, and connection throughout

## Color Palette

**Primary Colors (Light Mode)**
- Background: 40 8% 96% (warm cream/beige)
- Primary: 200 75% 55% (sky blue - trust, calm)
- Accent: 25 85% 65% (pale orange - warmth, hope)
- Text Primary: 220 15% 25% (soft charcoal)
- Text Secondary: 220 10% 50% (muted gray)

**Primary Colors (Dark Mode)**
- Background: 220 15% 12% (deep navy-charcoal)
- Primary: 200 60% 60% (lighter sky blue)
- Accent: 25 70% 70% (softer orange)
- Text Primary: 40 20% 95% (warm white)
- Text Secondary: 40 10% 70% (warm gray)

**Semantic Colors**
- Success (Results positive pattern): 160 50% 50% (soft mint green)
- Warning (Attention areas): 35 80% 60% (gentle amber)
- Neutral (No concerns): 200 30% 65% (calm blue-gray)

## Typography

**Font Families**
- Headings: 'Inter' or 'Plus Jakarta Sans' (clean, modern, warm)
- Body: 'Inter' or 'Source Sans Pro' (highly readable, friendly)
- Accents/Labels: 'DM Sans' (geometric, minimal)

**Type Scale**
- Hero Heading: text-5xl md:text-6xl lg:text-7xl, font-light tracking-tight
- Section Heading: text-3xl md:text-4xl, font-normal
- Card Heading: text-xl md:text-2xl, font-medium
- Body Large: text-lg, font-normal, leading-relaxed
- Body: text-base, leading-relaxed
- Small/Labels: text-sm, tracking-wide uppercase (sparingly)

## Layout System

**Spacing Primitives**: Use Tailwind units of 4, 6, 8, 12, 16, 20, 24 consistently
- Component padding: p-6 to p-8
- Section spacing: py-16 md:py-24 lg:py-32
- Container gaps: gap-6 to gap-12
- Element spacing: space-y-4 to space-y-8

**Container Strategy**
- Full-width sections with max-w-7xl inner containers
- Content-focused areas: max-w-4xl for readability
- Form/checklist areas: max-w-3xl for focus

**Grid Patterns**
- Resource cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Feature sections: grid-cols-1 lg:grid-cols-2 (alternating image-text)
- Checklist results: single column with nested multi-column data displays

## Component Library

**Navigation**
- Minimal horizontal nav with logo left, key actions right
- Transparent background with subtle backdrop-blur on scroll
- Primary CTA button in accent color (orange)
- Mobile: slide-out drawer with soft animation

**Hero Section**
- Soft gradient background (cream to sky blue, subtle 10-20 degree angle)
- Large, light typography with generous line-height
- Abstract illustration: glowing connecting threads or circular harmony motif
- Single clear CTA button with secondary ghost button
- Height: min-h-[85vh] for impact without forcing viewport

**Screening Checklist Components**
- Question cards with soft shadows and rounded corners (rounded-2xl)
- Radio buttons/checkboxes styled as soft filled circles with gentle transitions
- Progress indicator: soft gradient bar with current step highlighted
- Section headers with gentle divider lines (1px, low opacity)

**Results Visualization**
- Radial or horizontal bar charts with soft gradients
- Color-coded tendency areas using semantic palette
- Gentle animations on reveal (fade-up, no aggressive motion)
- "Connection threads" visual motif linking related developmental areas
- Prominent "This is not a diagnosis" disclaimer in calm, supportive language

**Resource Cards**
- Subtle lift on hover (translate-y-[-4px] transition)
- Soft shadows (shadow-lg with low opacity)
- Article thumbnail area with gradient overlay for text readability
- Tag system using soft pill shapes with pastel backgrounds

**Support/Referral Section**
- Map or location cards with soft markers
- Contact cards with icons, using warm color accents sparingly
- "Next Steps" guidance in conversational, reassuring tone

**Footer**
- Multi-column layout on desktop, stacked on mobile
- Soft top border, background slightly darker than main
- Newsletter signup with inline form (if applicable later)
- Social proof elements: "Trusted by educators" with subtle iconography

## Visual Elements

**Imagery**
- Hero: Abstract illustration of connecting threads/circles of light (warm pastels)
- Feature sections: Minimal line illustrations of parent-child, teacher-child interactions
- About section: Soft-lit photography with warm color grading
- Avoid stock photos; prefer custom illustrations maintaining brand aesthetic

**Iconography**
- Use Heroicons (rounded style) for UI consistency
- Custom icons: simple line-based designs in brand colors
- "Connection" motif: dots connected by curved lines as recurring visual element

**Shadows & Depth**
- Soft, diffused shadows (no harsh drop-shadows)
- Layer elevation: shadow-sm for cards, shadow-lg for modals/overlays
- Glow effects on key interactive elements using box-shadow with brand colors

**Animations**
- Minimal, purposeful motion
- Fade-in on scroll for content sections (duration-500)
- Gentle hover states with scale(1.02) or opacity changes
- Loading states: soft pulsing gradients, never harsh spinners

## Responsive Behavior
- Mobile-first with touch-friendly targets (min 44px)
- Checklist: single column on mobile, comfortable spacing between questions
- Navigation: hamburger menu with slide-out drawer
- Results: stack visualization components vertically on mobile
- Typography scales down gracefully (use responsive text utilities)

## Accessibility
- Maintain WCAG AA contrast ratios (enhanced for sensitive content)
- Consistent dark mode with input fields properly styled
- Clear focus states with visible outline (ring-2 ring-primary)
- Support keyboard navigation throughout checklist flow
- Screen reader friendly labels on all interactive elements