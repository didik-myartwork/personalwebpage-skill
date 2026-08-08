# Portability Notes

The package is intentionally vendor-neutral. `SKILL.md` is the canonical instruction file; the `agents/openai.yaml` file is optional metadata for environments that support it and must not be required for the workflow.

## Generic activation

When a platform does not auto-discover this package, use a prompt equivalent to:

> Read `SKILL.md` and the references it links to. Use the Personal Web Page Generator workflow to create an editable dummy Astro personal website from my profile. Ask for missing intake fields, show the ten style choices plus Custom, keep all invented supporting content clearly fictional, and prepare it for GitHub-connected Cloudflare Pages deployment.

Then provide the target project path or paste the profile details.

## Agent-specific loading

- **Codex or another skill-aware agent:** place or copy the folder into that agent's supported skills directory, then invoke the skill by its configured name or load `SKILL.md` directly.
- **Claude or another rule-aware coding agent:** copy the package into the project's supported skills/rules location, or explicitly instruct the agent to read `SKILL.md` before editing. Keep the references folder beside it so relative links resolve.
- **Antigravity or another project agent:** attach the folder as project guidance or point the agent to `SKILL.md`; do not assume the presence of a Codex-specific command.
- **Plain chat model:** paste the contents of `SKILL.md` or attach the folder, then ask it to follow the workflow.

Platform loaders vary. The portable guarantee is the content contract and relative reference structure, not automatic discovery under every product's conventions.

When installing into a skill directory that requires the folder basename to match the skill name, rename the copied folder to `personal-web-page-generator`. The current workspace folder may keep its human-friendly name `Personal Web Page` while the internal skill name remains compliant.

## Portability constraints

- Keep paths relative inside skill instructions.
- Do not require MCP, plugins, secret keys, network access, or a specific UI framework.
- Detect the host project's existing stack before writing code.
- Use Astro as the default generated stack; portability refers to the agent and deployment instructions, not to silently switching the implementation framework.
- Prefer plain Markdown references and framework-neutral field names.
- Keep the user-visible experience independent of the agent brand.
- If a platform needs a wrapper file such as a project rule or agent manifest, make it a thin pointer back to this package rather than duplicating the workflow.
