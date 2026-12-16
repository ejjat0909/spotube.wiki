# Contributing

Thanks for helping! The full guide is [CONTRIBUTION.md](https://github.com/ejjat0909/spotube/blob/master/CONTRIBUTION.md); this page is the short version. Everyone taking part is bound by the [Code of Conduct](https://github.com/ejjat0909/spotube/blob/master/CODE_OF_CONDUCT.md).

## Asking and reporting

- **Question?** Read the README and search existing issues first, then open a Discussion with the question label.
- **Bug?** Use the latest version, check whether it is already reported, then open an issue with: stack trace, OS/platform/version (x86 or ARM), the plugin involved, and whether it reproduces on older versions.
- **Security issue?** Never post it publicly; send it privately by email as the contribution guide describes.
- **Idea?** Open an issue describing the problem it solves.

When you contribute you confirm that you wrote the content, have the right to it, and that it may be provided under the project license (AGPL-3.0-or-later).

## Code contributions

1. Set up the build: [Building from Source](Building-from-Source).
2. Read the conventions in [Architecture](Architecture). The ones that matter most:
   - ViewModels own state and logic; composables only render and forward events.
   - **Every user-facing string** goes into `composeResources/values/strings.xml` and is read with `stringResource`.
   - Use `HttpClientFactory` and `GitHubClient`, never raw clients.
   - Keep `gradle/libs.versions.toml` the single source of dependency versions.
3. Add tests with your change and run `./gradlew :composeApp:check` (plus `:composeApp:jvmTest`).
4. Use conventional commit messages: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`, `perf:`, `ci:`.
5. Open a pull request against `master` with a clear summary and test plan.

## Translations

Add or update `strings.xml` under `composeApp/src/commonMain/composeResources/values-<locale>/`. The base file is `values/strings.xml`.

## Plugins and themes

- Plugins: [Plugins](Plugins). Themes: [Themes](Themes) (official collection in `team-spotube/themes`).

## Fork notes

This fork tracks `team-spotube/spotube` (remote `upstream`). Keep upstream-compatible changes small and rebase or merge from `upstream/master` regularly.
