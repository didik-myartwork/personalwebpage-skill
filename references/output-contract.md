# Output Contract

Use this contract to keep results consistent across Codex, Claude, Antigravity, and other agents.

## Required result

For an implemented website, use Astro unless the user explicitly provides another existing stack and asks to preserve it. The generated page should be compatible with static Cloudflare Pages deployment by default.

Produce one of these:

### Implemented page

- a working route or page in the target project;
- Astro route/component structure when creating a new implementation;
- an art-direction brief with a page thesis, emotional register, spatial rule, image treatment, signature device, and anti-patterns;
- a local content/config object containing the profile and dummy fields;
- reusable sections/components appropriate to the existing stack;
- responsive styling with the chosen theme tokens;
- safe placeholder links and contact actions;
- a short handoff listing edit points and verification performed.

For a new Astro implementation, prefer this boundary:

```text
src/
├── content.config.ts
├── content/
│   ├── profile/
│   ├── projects/
│   └── posts/
├── components/
├── layouts/
├── pages/
└── styles/
```

Use `public/` only for files that should pass through without Astro asset processing. Keep source images in `src/assets/` or beside their content entry when they should be imported and processed during the build.

### Page blueprint

- normalized profile summary;
- chosen visual direction and token summary;
- section order with profession-specific rationale;
- sample dummy copy for each section;
- editable field list and implementation notes.

### Content-only result

- section structure;
- final dummy copy;
- placeholder contact and link fields;
- notes marking which fields are fictional and need replacement.

## Suggested content model

Keep data separate from rendering. Adapt the syntax to the target framework.

```ts
type PersonalPageContent = {
  identity: {
    name: string;
    role: string;
    specialty: string;
    location: string;
    availability?: string;
  };
  hero: {
    eyebrow?: string;
    headline: string;
    summary: string;
    primaryCta: { label: string; href: string };
    secondaryCta?: { label: string; href: string };
  };
  services: Array<{ title: string; description: string; isDummy: boolean }>;
  projects: Array<{
    title: string;
    type: string;
    summary: string;
    tags: string[];
    href: string;
    isDummy: boolean;
  }>;
  about: { heading: string; body: string; isDummy: boolean };
  contact: {
    email: string;
    whatsapp: string;
    socialLinks: Array<{ label: string; href: string }>;
    isDummy: boolean;
  };
  dummyNotice: string;
};
```

## Design acceptance criteria

- The style is identifiable without relying on a written explanation.
- The profession changes the page hierarchy, not only the hero title.
- The user's profession, audience, personality, and references produce visible differences in composition and interaction.
- The page contains at least one content-derived signature device that would not make equal sense for an unrelated profile.
- The design does not depend on a generic centered hero, three equal feature cards, arbitrary gradient, glassmorphism, floating pills, or endless rounded cards unless the purpose contract specifically justifies it.
- Removing the color palette still leaves a recognizable structural point of view.
- Swapping only the name and profession must not make the page feel reusable without meaningful recomposition.
- The first screen explains who the person is, what they do, and what the visitor can do next.
- Placeholder content is easy to find and replace.
- No fictional metric or testimonial is presented as verified fact.
- All text maintains readable contrast and does not depend on color alone.
- Keyboard focus is visible and interactive elements have meaningful labels.
- Layout works at narrow mobile widths and wide desktop widths.
- Motion is optional and reduced-motion behavior is respected.
- The build does not require credentials, a database, or an external API.
- An Astro static build completes successfully and writes `dist/`.
- Cloudflare Pages deployment settings use the repository's package-manager build command and `dist` as the output directory.

## Verification report format

Use this compact handoff format after implementation:

```text
Created: <route and key files>
Profile: <profession and audience>
Theme: <catalog number/name or custom summary>
Dummy fields to edit: <short list>
Static checks: <commands and result>
Rendered QA: <performed / not performed / blocked, with reason>
```
