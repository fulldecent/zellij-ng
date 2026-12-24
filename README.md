# Zellij NG

[![Lint](https://github.com/fulldecent/zellij-ng/actions/workflows/lint.yml/badge.svg)](https://github.com/fulldecent/zellij-ng/actions/workflows/lint.yml) [![Build, test, deploy](https://github.com/fulldecent/zellij-ng/actions/workflows/build-test-deploy.yml/badge.svg)](https://github.com/fulldecent/zellij-ng/actions/workflows/build-test-deploy.yml)

A catalog of the published Zellij plugins in this series, with a screenshot, a short introduction, and the public repository for each one. Most replace a stock Zellij plugin. Those entries also show the stock plugin in the same scenario, at the same width and height. Update check is a window for installed plugin versions. The site also publishes the style guide those plugins follow.

The site offers:

* A version table of our latest release and the Zellij plugin we started from
* Screenshots of the published bars and windows, with the stock plugin and the replacement one after the other
* Links to each public repository
* The style guide for buttons, ribbons, colors, capital letters, and popup titles

![Compact bar screenshot from the catalog](source/screenshots/zellij-compact-bar-ng.svg)

## Try it out

The site is published at <https://fulldecent.github.io/zellij-ng/>. Open it and read the page.

## Usage

Read the version table first. Our release is the latest GitHub release of that plugin. The upstream version is the Zellij tag of the stock plugin named in that repository. When Zellij ships a newer release than that upstream version, compare the stock plugin and collect the features we still want.

Then open a plugin section, look at the screenshot, and follow the repository link for install instructions. A replacement shows the stock plugin first, then the replacement, at the same width and height. The style guide is linked from the home page.

## Development

Thank you for taking an interest in improving this catalog.

_In production (GitHub Actions), the environment is set up by the workflows in [.github/workflows/](.github/workflows/)._

Use VS Code and the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), install a Docker host (on Mac, use [OrbStack](https://orbstack.dev/)) then run the VS Code command "Reopen in Container".

Or install the toolchain on the host:

1. Install Ruby and the gems for the GitHub Pages series. [rv](https://github.com/spinel-coop/rv) reads [.ruby-version](.ruby-version). That file holds the series, such as `3.3`. `rv` installs the latest patch of that series.

   ```sh
   brew install rv
   rv ruby install
   rv run bundle install
   ```

2. Install Node.js and Yarn. [fnm](https://github.com/Schniz/fnm) reads [.node-version](.node-version). The Yarn version is `packageManager` in [package.json](package.json).

   ```sh
   fnm install
   fnm use
   corepack enable
   yarn install
   ```

`yarn build:jekyll` and `yarn dev` run Jekyll through `rv run bundle exec`. A `bundle` taken from Homebrew uses a different Ruby than [.ruby-version](.ruby-version) and fails looking for `exe/bundle`.

Build the HTML:

```sh
yarn build
```

That writes the site into `build/`.

Serve it locally:

```sh
yarn dev
```

Open <http://127.0.0.1:4000>. The console prints the address when the port differs.

Editors change HTML under [source/](source/). The home page is [source/index.html](source/index.html). The style guide is [source/style-guide.html](source/style-guide.html). Screenshots live in [source/screenshots/](source/screenshots/). Style guide samples live in [source/samples/](source/samples/).

Open this folder in VS Code, allow "Reopen in Container", and install the recommended extensions. That installs formatting and linting for this repository.

### Testing

Every update we publish has to pass the test suite. GitHub runs that suite on each push to `main` and on pull requests. Run it locally before you send a pull request. Build the site first.

```sh
yarn test
```

This checks structured data, hyperlinks, and other page rules with [HTML-validate](https://html-validate.org/) and [Nice Checkers](https://github.com/fulldecent/html-validate-nice-checkers).

Correct formatting before you send proposed changes. A build is unnecessary for these two commands.

```sh
yarn lint
yarn format
```

You can pass paths:

```sh
yarn lint source/index.html README.md
yarn format source/index.html README.md
```

Prettier's cache lives in `cache/` and is written only by `--write`. A lint-only run, including CI, leaves the cache untouched. `.prettierignore` lists `*.md`, so Prettier skips Markdown and markdownlint formats it. When you pass paths, markdownlint receives only the `.md` paths. markdownlint-cli2 lints any path you hand it, so the script drops the rest.

### Releases

A push to the default branch publishes the site. The deploy job in [build-test-deploy.yml](.github/workflows/build-test-deploy.yml) uploads the `build/` artifact to GitHub Pages.

When a plugin publishes a new release, or when Zellij publishes a new release, update the version table and the screenshot for that plugin. When the stock plugin changes, update that stock screenshot too, at the same width and height as the replacement.

### Maintenance

The project administrator completes these maintenance tasks each month. If they are 3+ months late, please remind them or send your own issue/pull request.

1. Identify external Actions in [.github/workflows](./.github/workflows) scripts and look for available new versions. Review and then update to the new version if it is safe. GitHub-supported Actions (i.e. under the actions/ organization) may require only cursory review.
1. Update the Node.js pin, Yarn, and packages.

   ```sh
   curl -s https://nodejs.org/dist/index.json | jq -r '[.[] | select(.lts != false)][0].version' > .node-version
   yarn set version latest && yarn
   yarn upgrade-interactive
   ```

   [.devcontainer/devcontainer.json](.devcontainer/devcontainer.json) repeats the Node major and the Yarn version, because the dev container feature has no way to read `.node-version` or `packageManager`. Update those pins in the same change.

1. Update the Ruby pin to the series GitHub Pages is running. Newer GitHub-hosted runner images publish only the latest patch of each series, so [.ruby-version](.ruby-version) holds the series and [ruby/setup-ruby](https://github.com/ruby/setup-ruby#supported-platforms) installs the latest patch of that series on the runner. `Gemfile.lock` is gitignored, so this change is [.ruby-version](.ruby-version) and the Ruby minor in the dev container image.

   ```sh
   curl -s https://pages.github.com/versions.json | jq -r .ruby | cut -d. -f1,2 > .ruby-version
   rv ruby install
   rv run bundle install
   ```

1. Compare each plugin release and each upstream Zellij plugin version with the table on the site. Update the table, the introduction, the screenshot, and the stock screenshot when they drift.

## Project scope

We keep a public catalog of the Zellij plugins we have published, so a visitor can see each plugin and so we can see when upstream Zellij has moved. The site also publishes the style guide those plugins share.

This site lists published plugins only. Each entry has a screenshot, a short introduction, a public repository URL, our latest release, and the Zellij version of the stock plugin we started from. A plugin with no stock source records none in those two columns. A plugin that replaces a stock plugin also shows that stock plugin in the same scenario, at the same width and height.

A plugin that is not published stays off this site. Install steps stay in each plugin repository. The style guide is a page on this site. It is not a plugin entry.

## References

1. We use title case only for proper nouns, including the name of our project.
1. This project is built based on [best practices documented in github-pages-template](https://github.com/fulldecent/github-pages-template), release 1.9.1.
1. This project is built based on [best practices documented in project-template](https://github.com/fulldecent/project-template), release v1.4.1.
1. This project is released under the [MIT license](./LICENSE.md).
1. [EditorConfig](.editorconfig) and the top of [.gitignore](.gitignore) are taken from project-template release v1.4.1. The rules that follow are `/build`, `/cache`, and `/.yarn`, then [GitHubPages.gitignore](https://github.com/github/gitignore/blob/main/GitHubPages.gitignore) and [Node.gitignore](https://github.com/github/gitignore/blob/main/Node.gitignore). The Node paste repeats the `.env` lines.
1. Prettier runs through Yarn. [.prettierrc.js](.prettierrc.js) loads `@shopify/prettier-plugin-liquid` with `require.resolve`, which Yarn PnP resolves. Markdown uses [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) and [.markdownlint-cli2.yaml](.markdownlint-cli2.yaml), which extends `markdownlint/style/prettier` and limits `no-duplicate-heading` to siblings.
1. `.yarnrc.yml` sets `npmMinimalAgeGate` to 0 and `approvedGitRepositories` to `"**"`. [Yarn: Security](https://yarnpkg.com/features/security)
1. We use the github-pages gem. GitHub Pages [builds with the versions on pages.github.com](https://pages.github.com/versions/) and ignores `Gemfile.lock`, which is why that file is gitignored. [pages-gem issue 768](https://github.com/github/pages-gem/issues/768) [.ruby-version](.ruby-version) records the Pages Ruby series. Newer GitHub Actions runner images publish only the latest patch of each series, so CI and `rv` install that latest patch. [setup-ruby supported platforms](https://github.com/ruby/setup-ruby#supported-platforms)
1. For Mac, [OrbStack](https://orbstack.dev/) runs the dev container. [Colima](https://github.com/abiosoft/colima?tab=readme-ov-file#installation) is an open-source Docker host and is about 5x slower for this workload.
1. Each plugin README records the Zellij tag and commit of the stock plugin it follows. Those plugins follow Zellij 0.46.1, commit [af1cb35679f933382fd846325babe1a080508c5c](https://github.com/zellij-org/zellij/commit/af1cb35679f933382fd846325babe1a080508c5c). Update check has no stock Zellij plugin. Current Zellij is [0.46.1](https://github.com/zellij-org/zellij/releases/tag/v0.46.1).
