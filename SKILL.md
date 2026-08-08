---
name: personal-web-page-generator
description: Generate editable dummy Astro personal websites and portfolio pages from a person's profile, profession, skills, audience, and preferred visual direction, with GitHub and Cloudflare Pages deployment guidance. Use when a user asks for a personal website, portfolio, profile page, personal brand landing page, CV-style site, or a fictional website concept for any profession; collect missing profile inputs, offer exactly 10 style directions plus a custom option, then implement or specify a responsive Astro front-end with clearly fictional placeholder content.
---

# Personal Web Page Generator

## Purpose

Create a convincing but editable **dummy** personal web page from a short user intake. Treat the page as a visual and content starting point, not as a source of real biographical claims. The workflow is agent-agnostic, while the generated implementation target is Astro and the default deployment target is Cloudflare Pages connected to GitHub.

## Core rules

- Keep the experience in the user's language unless they request another language.
- Use the user's supplied name, profession, and explicitly supplied facts when available. Invent only supporting dummy content that the user did not provide.
- Mark fictional supporting content as `Dummy`, `Sample`, or `Edit this` where confusion with real proof is possible.
- Never invent real client names, awards, certifications, testimonials, revenue, follower counts, press coverage, addresses, or contact details that could be mistaken as genuine.
- Use obviously fake editable contacts such as `hello@example.com` and `+62 812-0000-0000` unless the user explicitly supplies real contacts for insertion.
- Keep content, profile values, and theme tokens easy to edit. Prefer a local content object/config over scattering copy through UI components.
- Use Astro as the default implementation stack: Astro components, TypeScript, build-time Content Collections, and static output unless the user explicitly requires server-side behavior.
- Prefer local Markdown, MDX, YAML, or JSON content so GitHub can act as the versioned content layer and Cloudflare Pages can rebuild the site.
- Do not add a backend, database, authentication, analytics, external form submission, or third-party API for a dummy page unless the user separately requests it.
- Escape untrusted user text. Avoid raw HTML injection, unsafe `dangerouslySetInnerHTML`, and links that submit data to an unknown destination.
- Inspect the target project's existing framework, routes, component conventions, and design tokens before editing. Preserve existing application logic and data flows when working inside an existing project.

## Workflow

### 1. Determine the output mode

Choose the smallest mode that satisfies the request:

- **Implement** when a target web project or folder exists. Build the page in its existing stack and reuse its primitives.
- **Blueprint** when the user wants a concept, wireframe, content plan, or design direction without code.
- **Content-only** when the user asks for copy, section structure, or a profile data model without UI implementation.

If the target stack is unknown, inspect the folder first. If there is no project, use a self-contained front-end format already requested by the user; otherwise provide a framework-neutral page specification instead of guessing a build system.

For this skill, when implementation is requested and no conflicting project constraint exists, create an Astro project or Astro page. If the existing project is not Astro, do not silently migrate it: either create a separate Astro target when requested or explain the integration boundary before editing.

### 1a. Follow the Astro implementation standard

Read [references/astro-content-images.md](references/astro-content-images.md) when creating profile data, projects, articles, or image-based posts. Read [references/astro-cloudflare-pages.md](references/astro-cloudflare-pages.md) when deployment, GitHub CI/CD, preview URLs, custom domains, or Cloudflare runtime behavior is in scope.

- Use `src/pages/` for routes, `src/components/` for reusable UI, `src/layouts/` for shared document structure, and `src/content/` for structured content.
- Use Astro Content Collections with schemas for repeated content such as projects and posts. Keep profile/site settings in a typed data collection or content file.
- Use `astro:assets` for local images where Astro can process them. Require meaningful `alt` text, and use `alt=""` only for decorative images.
- Keep the static path as the default: `npm run build` must produce `dist/` for Cloudflare Pages.
- Add React, Svelte, client-side islands, Pages Functions, or the `@astrojs/cloudflare` adapter only when a concrete interaction or server-side requirement justifies the extra runtime.
- Do not claim that Astro itself provides an admin CMS. GitHub plus versioned content files is the default editing workflow; add a CMS only when a browser editor is explicitly needed.

### 2. Collect the profile intake

Ask the standard questions in [references/intake-questionnaire.md](references/intake-questionnaire.md). Ask missing questions in one compact batch rather than interrupting the work one field at a time. Accept short answers, bullets, or skipped fields.

If the user already supplied enough information, do not repeat the questionnaire. Normalize the answers into a private working profile with at least:

`displayName`, `profession`, `specialty`, `skills`, `audience`, `location`, `shortBio`, `services`, `projects`, `contactPlaceholders`, `language`, and `styleChoice`.

Do not block on unanswered optional fields. Use neutral dummy placeholders and keep them visibly editable.

### 3. Offer the visual direction

Present the ten choices from [references/style-catalog.md](references/style-catalog.md) using their short labels and one-line descriptions. Always include:

`11. Custom — describe the mood, references, colors, typography, density, and things to avoid.`

Do not force the user to choose a style before continuing if they ask the agent to decide. Select the most credible direction for the profession and explain the choice briefly.

When the user selects a style, load its full specification from the catalog and translate it into page-level tokens: color roles, typography roles, spacing density, border/radius treatment, imagery treatment, component shapes, and motion behavior. For a custom style, extract those tokens from the user's description rather than falling back to a generic gradient.

Treat the catalog choice as a direction, not a finished template. The same style must produce different composition, typography behavior, section rhythm, and signature detail for a designer, lawyer, developer, writer, or other profession.

### 4. Map the profession to page content

Use [references/profession-blueprints.md](references/profession-blueprints.md) to choose sections and content patterns. Do not use the same portfolio layout for every profession. Keep the page centered on the person's value:

- A creative profile should foreground selected work and visual evidence.
- A lawyer, consultant, or specialist should foreground areas of practice, approach, credibility placeholders, and a consultation CTA.
- A developer or technical builder should foreground projects, capabilities, decisions, and links.
- An educator, coach, or writer should foreground ideas, learning outcomes, publications, or sessions.

Combine the profession blueprint with the chosen visual style. The style controls presentation; the profession controls information hierarchy.

### 4a. Enforce distinctive UI

Read [references/art-direction-and-originality.md](references/art-direction-and-originality.md) before implementing any Astro page. Produce a compact art-direction brief before writing components:

- one-line page thesis;
- audience and emotional register;
- typography behavior;
- dominant spatial rule;
- image/graphic treatment;
- one content-derived signature device;
- explicit anti-patterns for this profile.

Do not ship a page whose identity comes only from a color swap, font swap, gradient, icon pack, or rounded-card treatment. If the profession, audience, and personality change but the layout remains effectively identical, treat the result as failed and recompose it.

### 5. Produce the dummy page

Create a responsive, accessible page with a clear hierarchy. A common baseline is:

1. navigation or compact identity bar;
2. hero with name, role, short positioning statement, and primary CTA;
3. profession-specific proof or selected work;
4. services, capabilities, or areas of practice;
5. about, process, experience, or working principles;
6. optional writing, testimonials, or metrics section using explicit dummy labels;
7. contact CTA with editable placeholder details;
8. footer with placeholder social links.

Remove sections that do not support the profile. A shorter, coherent page is better than filling every slot.

For implementation, follow [references/output-contract.md](references/output-contract.md). Separate content from components, use semantic HTML, support keyboard focus, respect reduced motion, and make mobile layout intentional rather than merely shrinking desktop.

### 6. Verify and hand off

Before reporting completion:

- confirm the selected style is visible in the layout, typography, color system, and component treatment;
- confirm the profession is reflected in section order and copy;
- search for accidental real-looking claims and replace them with dummy labels or placeholders;
- verify every CTA has a safe, editable destination or is clearly marked as a placeholder;
- run the target project's available lint, typecheck, build, or test commands;
- for Astro output, run the available typecheck/content validation and `npm run build`; confirm the Cloudflare Pages build settings are `npm run build` and `dist` when deployment is in scope;
- perform rendered visual QA when the environment allows it, and distinguish static validation from actual browser verification;
- list the key files and the fields the user should edit first.

Never claim a live or authenticated visual test was performed if only static inspection was possible.

## Portability

Treat this `SKILL.md` and the linked references as the canonical, vendor-neutral package. Do not assume Codex-only tools, MCP servers, slash commands, or file paths. Platform-specific activation notes are in [references/portability.md](references/portability.md).

## Output quality bar

The result should feel like a plausible first design pass for the named person, not a generic landing-page template with a changed heading. It must be:

- profession-aware;
- visually coherent with one selected direction;
- clearly dummy and editable;
- responsive and accessible;
- safe to run without external services;
- easy for another agent or human to continue editing.
- recognizably authored from the user's input, with a visual signature that would not make equal sense for an unrelated profile.
