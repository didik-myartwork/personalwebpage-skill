# Astro + Cloudflare Pages Deployment

Use this reference when the user asks for deployment, GitHub CI/CD, preview URLs, custom domains, or Cloudflare runtime integration.

## Default target: static Astro site

For a personal page, portfolio, or dummy site, keep Astro static unless the user explicitly needs server-side rendering, authenticated admin routes, request-time data, or Cloudflare bindings. This keeps the output simple and lets content files be rebuilt by GitHub-driven deployment.

Official references:

- [Cloudflare: Deploy an Astro site](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/)
- [Cloudflare: Git integration](https://developers.cloudflare.com/pages/configuration/git-integration/)
- [Cloudflare: GitHub integration](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/)
- [Cloudflare: Preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/)
- [Astro: Deploy to Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)

## Recommended project setup

Create a new project with Astro and Cloudflare's official scaffolding when starting from an empty directory. Follow the current command and prompts in the official Cloudflare guide rather than hard-coding a package-manager-specific variant in generated output.

For the standard static path:

- keep Astro's static output;
- use the repository's package-manager build script, normally `npm run build`;
- write the build output to `dist`;
- keep the production branch as `main` unless the user specifies another branch;
- pin the Node.js/package-manager environment in the repository when reproducibility matters;
- do not add Wrangler deployment commands when Cloudflare Git integration is already the selected deployment mechanism.

## Cloudflare Pages dashboard settings

When connecting the GitHub repository through Workers & Pages → Create application → Pages → Import an existing Git repository, configure:

| Setting | Default |
|---|---|
| Production branch | `main` |
| Build command | `npm run build` or the repository's equivalent |
| Build output directory | `dist` |
| Root directory | repository root, or the Astro package directory in a monorepo |

Cloudflare Pages can automatically deploy pushes, create preview deployments for branches, and create updated preview URLs for pull requests from the repository. Preview deployments are public by default; use Cloudflare Access when previews contain content that should not be public.

Limit the Cloudflare GitHub App to only the repositories that should be deployed. Do not grant broad organization access when a single repository is enough.

## CI/CD workflow

Use two layers when the project matters:

1. **GitHub Actions:** run formatting, lint, typecheck/content validation, and `npm run build` on Pull Requests.
2. **Cloudflare Pages Git integration:** create the preview deployment and deploy `main` after merge.

Do not claim CI/CD is complete until the repository build command succeeds locally or in CI and the Cloudflare Pages project uses the same build command and output directory.

## SSR or Cloudflare runtime exception

Only add the `@astrojs/cloudflare` adapter and server output when a real runtime requirement exists. Examples include request-time personalization, API endpoints, Pages Functions, or Cloudflare bindings such as R2, KV, D1, and Durable Objects. Follow the current [Cloudflare Astro guide](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/) for the adapter and runtime configuration.

Do not add SSR merely to make a static personal page feel more advanced. SSR changes the runtime, testing surface, image behavior, and deployment assumptions.

## Deployment handoff

Report these values after setup:

```text
Framework: Astro
Repository: <GitHub owner/repository>
Production branch: main
Build command: npm run build
Output directory: dist
Preview deployments: enabled / disabled
Custom domain: configured / pending
Runtime mode: static / SSR with Cloudflare adapter
```

Always distinguish a successful local build from a confirmed Cloudflare deployment. A local build is not proof that GitHub integration, environment variables, DNS, or the live custom domain are working.
