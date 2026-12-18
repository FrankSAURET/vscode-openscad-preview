# Project Guidelines

## Design Philosophy

Prefer **abstract, data-driven systems** over ad-hoc logic. Generic code should operate on structure and contracts, not check for specific cases. When a new feature requires special behavior in a shared system, extend the system's abstractions rather than adding a branch for that feature. The goal is code that can be expanded without being refactored.

Prefer **unambiguous organization**. It must be immediately obvious and indisputable where a piece of code or data belongs. Avoid grouping by arbitrary or subjective categories — when in doubt, use the most granular organization (one concept per file) so there is never room for interpretation.

Pursue the **simplest robust solution**. Less complexity means fewer mistakes and easier comprehension. But simplicity and abstraction are not at odds — a well-chosen abstraction is simpler than the sprawl of special cases it replaces. After forming a plan, iterate until you're confident it's the simplest solution that is still logical, readable, and sustainable.

## Code Quality

- **Fix types at their source.** No `any` or `as unknown` casts. If the types are wrong, correct them where they originate.
- **Extract reusable components proactively.** When introducing new UI patterns (buttons, fields, layouts), create a proper component in `atoms/` from the start — don't inline styles and markup that will inevitably need reuse. If it has its own visual identity, it's a component.

## GitHub Issues

- **Title:** Short, Title Case. Enough to identify the issue, not so much that the issues list becomes hard to parse. No prefixes or issue types in the title — use labels for that.
- **Description:** Free-form, but consider including: a problem statement, desired outcome, value to the end user, desired user experience, a concise implementation suggestion, and architectural considerations.
- **Assignee:** Assign to the repository owner.
- **Labels:** Apply existing labels where applicable.

## Publication — Trusted Publishing, AUCUN PAT (depuis le 02/12/2026)

Extension `electropol-fr.openscad-preview-fr`, pas encore publiée sous electropol-fr. Les PAT Marketplace et Open VSX sont **supprimés** : plus de publication depuis le poste. La seule voie : une étiquette `v<version>` déclenche [publier.yml](.github/workflows/publier.yml) (GitHub Actions, OIDC), qui publie sur le Marketplace PUIS sur Open VSX. Le flux d'origine [release.yml](.github/workflows/release.yml) ne publie plus (étapes PAT retirées) et ne se lance plus qu'à la main.

1. « On prépare la publication » : version calver du jour dans package.json et le lock, CHANGELOG daté, todo, `npm run types`, enregistrement + envoi sur `main`.
2. « Publie » : `npm run publier` (vérifie CHANGELOG, enregistrement envoyé, étiquette libre, puis pose et envoie `v<version>`). `npm run publier -- --dry-run` construit le `.vsix` sans rien poser ; sous Windows, le préfixer de `npm_config_script_shell=bash` (le script `package` utilise `NODE_ENV=production`, syntaxe POSIX).
3. **J'approuve moi-même** (Frank, 18/12/2026) : `gh run list --limit 1` pour l'id, puis `gh api -X POST repos/FrankSAURET/vscode-openscad-preview/actions/runs/<id>/pending_deployments -F "environment_ids[]=29293651439" -f state=approved -f comment="Publication <version>"` (environnement `marketplace`, auto-approbation permise, `gh` connecté en FrankSAURET). Puis je surveille (`gh run watch <id> --exit-status`) et je vérifie en ligne jusqu'à ce que la version soit visible : `curl https://open-vsx.org/api/electropol-fr/openscad-preview-fr/<version>` (200) et `npx @vscode/vsce show electropol-fr.openscad-preview-fr` (~15 min d'affichage). Je ne rends la main qu'à ce moment, avec le lien du travail. Si l'API refuse l'approbation : donner à Frank le lien *Review deployments*. Tout ceci **seulement sur ordre explicite de Frank** (règle globale `versions-publication.md`).
4. Échec avant toute publication → corriger, retirer l'étiquette (`git push origin :v<version>` + `git tag -d`) et la reposer. Open VSX seul en échec → « Re-run jobs » (`--skip-duplicate` saute le Marketplace).

- **`@vscode/vsce` ≥ 4.1.1** obligatoire : la 4.0.0 envoie l'échange OIDC sans `api-version` (400 de la Marketplace). Version figée exacte dans package.json (`ovsx` figée à 1.3.0, qui gère `--trusted-publishing`).
- Politiques Trusted Publishing à enregistrer côté sites (Marketplace, page éditeur electropol-fr, et open-vsx.org) : dépôt `FrankSAURET/vscode-openscad-preview`, flux `publier.yml`, environnement `marketplace`.
