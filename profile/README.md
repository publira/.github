# Publira

Publira is open-source software for selling and distributing comics under a publisher's own brand. One install serves one or more publishers. Each publisher gets a public site on its own domain and a console for its staff:

- **Staff** publish series and episodes made of page images from the console, and set how each episode is sold.
- **Readers** browse the catalog, buy episodes, and read them page by page on the site, or in a mobile app for iOS and Android built for the publisher.
- **Operators** run an install on ordinary infrastructure with Docker Compose, on Kubernetes, or on Amazon ECS, so it is not tied to one cloud provider.

The platform, and the libraries and tools that grew out of it, are developed here in the open under the Apache License 2.0.

- [www.publira.dev](https://www.publira.dev/) introduces the platform and shows its screens.
- [The documentation](https://www.publira.dev/docs/) is for the operator who deploys an install and the staff who run a site from its console.
- [publira/publira](https://github.com/publira/publira) holds the source and the [releases](https://github.com/publira/publira/releases).

## The platform

### [publira](https://github.com/publira/publira)

The publishing platform itself: the reader-facing site, the console for a publisher's staff, an optional console for the operator of the install, the server behind them, and the mobile app. Each release publishes container images and a Docker Compose install. Publira is still before 1.0, so read [what a release may change](https://www.publira.dev/docs/deployments/releases) before you run one for readers.

## Applications

Tools you can use in a browser, without writing code.

### [EPUB Web](https://github.com/publira/epub-web)

Builds and takes apart comic files. Try it at [epub.publira.dev](https://epub.publira.dev/), or run the container image `ghcr.io/publira/epub-web` yourself.

- **Build** a fixed-layout EPUB from images, from ZIP or CBZ archives, or from a folder. The same pages can be written as a CBZ comic archive instead.
- **Extract** the images of an existing EPUB as a ZIP or CBZ file, after inspecting the EPUB for reader compatibility.

## Libraries

Packages you can add to your own project. None of them needs the platform. A repository and the package it publishes do not always share a name, so both are listed.

| Repository | Install | What it is |
| --- | --- | --- |
| [comic-viewer](https://github.com/publira/comic-viewer) | `@publira/comic-viewer` from npm | A headless React comic viewer: single and double-page spreads, right-to-left and left-to-right reading, virtualized pages, and a plugin API for the page data pipeline. The UI stays yours. [comic-viewer.publira.dev](https://comic-viewer.publira.dev/) links to two demos. |
| [epub](https://github.com/publira/epub) | `github.com/publira/epub`, a Go module | Decodes, encodes, and validates EPUB files through `io.ReaderAt` and `io.Writer`, without a filesystem. It can check a publication against EBPAJ, KADOKAWA, and Kindle profiles. EPUB Web is built on it. |
| [next-cache-handlers](https://github.com/publira/next-cache-handlers) | `@publira/next-cache-handlers` from npm | Redis-backed `cacheHandler` and `cacheHandlers` for Next.js, so every instance of a self-hosted deployment shares one server cache. Works with Valkey too. |
| [intl](https://github.com/publira/intl) | `@publira/intl` from npm | Typed message catalogs in Unicode MessageFormat 2 for JavaScript, React, and the Next.js App Router. |
| [messageformat-dart](https://github.com/publira/messageformat-dart) | `messageformat` and `messageformat_datetime` from pub.dev | Unicode MessageFormat 2.0 in pure Dart, for Flutter apps, servers, and command-line tools. The date and time functions are a separate package. |

## For contributors

What the repositories above share. You meet these when you open a pull request.

| Repository | What it holds |
| --- | --- |
| [design-tokens](https://github.com/publira/design-tokens) | `@publira/design-tokens`, the colors and font stacks of Publira's web projects as Tailwind CSS v4 theme variables. |
| [commitlint-config](https://github.com/publira/commitlint-config) | `@publira/commitlint-config`, the commit message rules: Conventional Commits, and an `Assisted-by` trailer on commits an AI agent helped with. |
| [base-images](https://github.com/publira/base-images) | `ghcr.io/publira/base-images/publira-dev`, the image the repositories' Dev Containers start from. |
| [agents](https://github.com/publira/agents) | [Chachamaru](https://chachamaru.publira.dev/), the bot that labels pull requests, reviews their AI disclosures, and keeps dependencies and issues maintained. |
| [website](https://github.com/publira/website) | The source of [www.publira.dev](https://www.publira.dev/). The documentation it serves is written in `publira/publira`. |
| [.github](https://github.com/publira/.github) | This profile, the default pull request template and security policy, and the shared Renovate preset. |

Each repository's README says how to build and test it, and its `AGENTS.md` states the conventions a change there follows. Report a vulnerability privately, as the [security policy](https://github.com/publira/.github/blob/main/SECURITY.md) describes, and never in a public issue.
