# Art Direction and Originality

Use this reference to prevent generic AI-generated UI and to translate profile input into a page with a specific point of view.

## Art-direction brief

Before implementing, write a short internal brief:

```text
Page thesis: <what this page should make the visitor feel or understand>
Audience: <who arrives and why>
Emotional register: <authoritative, intimate, experimental, contemplative, etc.>
Typography behavior: <how type creates voice and hierarchy>
Spatial rule: <editorial columns, framed canvas, poster field, flowing journey, etc.>
Image/graphic treatment: <evidence, atmosphere, character, explanation, or navigation>
Signature device: <one motif, transition, composition, or interaction derived from the profile>
Anti-patterns: <specific generic patterns to avoid for this profile>
```

The brief must connect to the actual user. A developer might use repository-like metadata as a restrained navigation layer; a lawyer might use numbered practice notes and a measured consultation path; a designer might use project captions, crop logic, and a visual index; a writer might use chapter rhythm and typographic pacing. These are examples of reasoning, not presets.

## Derive, do not decorate

Translate the intake through this chain:

```text
profession + audience + purpose + personality + references
        ↓
content hierarchy + narrative spine
        ↓
typography behavior + spatial rule + image treatment
        ↓
signature device + component vocabulary
```

Every visible choice should support the page's purpose. If a visual detail could be copied unchanged into an unrelated profession, question whether it is carrying enough meaning.

## Anti-AI-slop defaults

Do not use these as automatic starting points:

- centered SaaS hero with a gradient blob;
- three identical feature cards under the hero;
- endless rounded cards inside one centered container;
- arbitrary purple/blue gradient, glass blur, or floating pills;
- generic bento grid with invented metrics;
- icon grid standing in for actual expertise;
- stock image chosen only because the layout has an empty rectangle;
- uniform section spacing and identical card rhythm from top to bottom;
- decorative marquee, cursor, parallax, or scroll reveal with no narrative function;
- a dark developer theme for every technical person;
- a corporate navy theme for every lawyer or consultant;
- a portfolio gallery for every creative profession.

Use a supposedly trendy pattern only when the user's purpose and content make it meaningful. Explain the reason in the art-direction brief.

## Signature device requirements

Choose at least one signature device from the content, not from a trend list:

- a typographic index derived from project numbering, legal clauses, chapters, or process stages;
- a composition based on the person's medium, material, geography, or working method;
- a deliberate image crop or caption system that expresses the profession's judgment;
- a navigational metaphor that reflects the audience's journey;
- a restrained interaction that explains a real transformation or relationship;
- a visual rhythm that mirrors the person's voice: concise, reflective, precise, playful, or investigative.

Do not turn a sensitive cultural, geographic, or personal reference into a superficial ornament. If the reference is unclear, ask or choose a neutral treatment.

## Composition and narrative gates

- Choose one dominant narrative archetype: identity → proof → invitation, point of view → selected work → process → contact, or another justified sequence.
- Vary pacing between introduction, evidence, explanation, and action. Do not place every section in the same card grid.
- Let content determine section length. Sparse content needs authored composition, not oversized empty hero space; dense content needs hierarchy, not tiny type.
- Keep one primary action. Secondary links should support the visitor's next question.
- Preserve a static reading path. Essential content must not depend on hover, animation, or JavaScript.

## Visual review questions

Before handoff, ask:

1. If the palette became grayscale, would the composition still feel intentional?
2. Could the same page be used for another profession by changing only the name? If yes, recompose it.
3. Can the signature device be traced to the user's work, audience, or stated references?
4. Does each section earn its place in the narrative?
5. Are decorative details helping meaning, or merely signaling that an AI made a polished template?

If the answers are weak, revise the art direction before polishing components.
