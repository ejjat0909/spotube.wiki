# Themes

A theme is a **package**, like a plugin: a `.zip` containing `theme.json` and optional assets. Themes are pure data (no scripting) and are installed from **Settings > Look & feel > Themes**.

## Built-in looks

- **Millennium:** the default look. One accent colour choice: Blue, Orange or Lime.
- **Modern:** a bundled shadcn-inspired theme, itself written in the theme format.

Light, Dark and System modes are chosen with the mode card on the Appearance page.

## Installing a theme

- Browse themes discovered on GitHub (repositories tagged `spotube` and `spotube-theme`, no forks, sorted by stars), or pick a release `.zip` yourself.
- Every install shows a confirmation dialog first. Installing the same id again is an Install, Update, Replace or Downgrade depending on the version.
- Themes that declare `updates` are checked automatically (the selected one at app start) and from the refresh button on the Appearance page.
- Problems in a theme are logged as `[theme] ...` and shown on the theme's card; they never crash the app.

## Package layout

```
my-theme.zip
├── theme.json        required, at the root
├── logo.png          optional (max 512 x 512)
├── LICENSE           optional, shown on the card
├── fonts/*.ttf|otf   optional
└── icons/*.png       optional
```

Required metadata: `id`, `name`, `version`, `author` and `schema` (the theme format version as semver). Optional: `description`, `repository`, `bugs`, `homepage`, `contact`, `license`, `logo`, `updates` (`{ "github": "https://github.com/owner/repo", "asset": "my-theme.zip" }`).

## How a theme styles the app

Two modes, both optional:

- **Global:** `tokens.color` (15 palette roles), `tokens.shape`, `tokens.type`, `tokens.app.background`, `tokens.app.panel`, `tokens.app.bevel`, `tokens.interaction`, `tokens.surface`, and `defaults`.
- **Per component:** `components.<name>` with `base`, `states`, `variants` and `rules`. The cascade is `defaults` then `base` then `states` then `variants` then `rules`; later wins. States: `default hovered focused pressed disabled selected error`.

Themes can also expose **parameters** (`{params.x}`) that users customise in the theme's details.

References such as `{tokens.color.accent}`, `{palette.accent}`, `{vars.x}` and `{ctx.env.dark}` let values depend on other values or on the app context.

## Schema and versioning

`theme.json` declares a semver `schema`. A theme with the same **major** loads; a newer **minor** loads with a warning and its newer parts ignored; another major is refused. The JSON Schema is `themes/schema/theme.schema.json` (also published at https://docs.spotube.org/schemas/theme/1.json).

## Security model

Theme packages are untrusted: they are read in memory with an allowlist and size caps, fonts and PNGs are validated structurally, links are restricted to `http(s)`, and nothing is written to disk or fetched from the network by the package itself. Installs always sit behind a confirmation step.

## Authoring

- Full format reference: [`themes/README.md`](https://github.com/ejjat0909/spotube/blob/master/themes/README.md).
- Tooling: `@team-spotube/theme-tool` (`pnpm create spotube-theme`) in the `team-spotube/themes` repository.
- Tests: `ThemeFolderValidationTest` (zero warnings, required metadata, every choice compiles in light and dark), `ThemeGalleryTest` (renders PNGs to `composeApp/build/theme-gallery/`), `ThemeEngineTest`, `ThemePackageSecurityTest`.

## For app developers

- A theme is compiled **once per selection**, never during composition (`ThemeRuntime`). Never call `compileTheme` from a composable.
- The app's own components are themed through `AppSlot`s (`core/ui/theming/engine/AppSlots*.kt`). Adding a slot means registering it, documenting it, regenerating the schema and bumping `THEME_SCHEMA_VERSION`.
- Visuals a theme needs must be exposed by the Millennium library (sibling repo) as nullable properties; never hardcode a visual in a Millennium composable.
