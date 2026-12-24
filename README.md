# Publira Community Health Files

Welcome to the `.github` repository for **Publira**.

This repository serves as a centralized hub for default community health files, templates, and configurations used across all open-source projects within the Publira organization.

By maintaining these files here, we ensure a consistent and welcoming experience for contributors, maintainers, and users across our entire ecosystem.

## What's in here?

- **[Organization Profile](profile/README.md):** The public landing page displayed at `https://github.com/publira`.
- **[Pull Request Template](pull_request_template.md):** The default pull request template for every Publira repository without one of its own.
- **[Security Policy](SECURITY.md):** How to report a vulnerability privately in any Publira repository, and what happens after a report arrives.
- **[Renovate Preset](renovate.json5):** The shared [Renovate](https://docs.renovatebot.com/) configuration. A repository extends it with `github>publira/.github//renovate.json5`, and keeps only its own rules in its `.github/renovate.json5`. Renovate reads the same file as this repository's own configuration.
- **[Agent Skills](skills/):** Shared skills that any repository can install with the [`skills` CLI](https://github.com/vercel-labs/skills). They name no organization or repository, so they also work outside Publira. [`create-pr`](skills/create-pr/SKILL.md) opens pull requests the way every Publira repository requires: it reads the repository's `AGENTS.md` policy, stages by explicit path, commits with English Conventional Commits and the `Assisted-by` trailer, verifies before pushing, rebases onto the default branch, labels the review size where the repository declares `.chachamaru/review-size.yml`, fills the applicable pull request template, and builds a stack with `gh stack` when that policy splits the change into layers. Install it in a repository with:

  ```sh
  npx skills add https://github.com/publira/.github --skill create-pr
  ```

  The same command replaces a repository-specific `create-pr` skill, provided that the repository's own rules (labels, extra template sections, which changes are split into stacked layers, verification order) are stated in its `AGENTS.md`, which the shared skill reads.

## Development

Open the repository in a [Dev Container](https://containers.dev/) (VS Code or GitHub Codespaces), or use Node.js and pnpm at the versions pinned in `package.json`.

```sh
pnpm install
pnpm check # format and lint
pnpm fix   # apply fixes
```

`pnpm install` also installs a [lefthook](https://github.com/evilmartians/lefthook) pre-commit hook that formats the staged JavaScript, TypeScript, CSS, JSON, Markdown, and YAML files with oxfmt. It does not lint them; `pnpm check` and CI do. A `commit-msg` hook checks the commit message against [`@publira/commitlint-config`](https://github.com/publira/commitlint-config/tree/main/packages/commitlint-config#readme).

## Explore Our Ecosystem

To learn more about the tools we build for digital publishing, e-books, and webcomics, please visit our [Organization Profile](https://github.com/publira).

## License

[Apache License 2.0](LICENSE)
