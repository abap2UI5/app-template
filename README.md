# abap2UI5 app template

Starter repository for building [abap2UI5](https://github.com/abap2UI5/abap2UI5)
apps — UI5 applications written purely in ABAP. Comes with the validation
gates and AI-assistant setup preconfigured, so a new app project starts with
everything the abap2UI5 ecosystem has learned about developing with (and by)
AI agents.

## What you get

- **`src/zcl_app_001`** — a working starter app (input, bound table, event)
  following the canonical template of `AGENTS.md`, with an ABAP Unit test
  include (`.clas.testclasses.abap`) that drives it through a test double for
  `z2ui5_if_client` — first start, `SAVE` event, navigated roundtrip — the
  shape every app test can take
- **abaplint** — syntax/style checks with the abap2UI5 framework resolved as
  a dependency, no SAP system needed
- **[abap2UI5-linter](https://github.com/abap2UI5/linter)** — checks every
  built view statically (unknown/deprecated/too-new controls and members,
  binding mistakes, builder-tree defects, chain layout) and renders it
  headless with a real `XMLView.create`
- **CI** (`.github/workflows/check.yml`) running both gates on every push/PR —
  abaplint from this repo's `package-lock.json`, the view checks through the
  linter's own GitHub Action (`abap2UI5/linter`, SHA-pinned), which brings the
  UI5 runtime and the browser the render gate needs
- **`AGENTS.md`** — what an AI assistant reads first, kept to a page and a
  half: the repository, the gates, and the essentials of building an app, cut
  out of the framework's guide. Plus a `.claude/settings.json` permission
  allowlist so autonomous sessions run the gates without prompts
- **`.claude/skills/`** — the framework's four agent skills (`build-an-app`,
  `view-chain-layout`, `abap-check`, `ui5-check`), mirrored here so an agent
  in your project loads the catalogue of what a green CI does not catch
  without a framework checkout — each a short `SKILL.md` with its long
  sections as files under `references/`, read one at a time. The complete
  app-building guide is one of them:
  `.claude/skills/build-an-app/references/building-apps.md`
- **`npm run doctor`** — an offline check of the machine and the repository:
  Node, both gates, a Chromium the render gate can launch, the pins, every
  `.clas.xml` sidecar, the lint config — one line per check with the remedy
- **`npm run add-addon -- <repo>`** — an app that calls a class of an
  [addon](https://abap2ui5-addons.github.io/) (ui-toolkit, abap-cloud-gui,
  lock-manager, …) needs the lint gate to know the addon: this registers it,
  and everything it depends on, in `abaplint.jsonc`
- **`.mcp.json`, `.devcontainer/`, `.vscode/extensions.json`** — the abap2UI5
  MCP server registered for Claude Code, a dev container with everything
  installed on create, and the editor's extension recommendations

## Starting a project

Four ways, one result — all of them execute `template.json`, so a project
started any way is the same project:

1. **Use this template** on GitHub, then make it yours:
   `node scripts/rename.mjs --class zcl_my_app --package "My App" --repo my-app`
   (below).
2. **`npm create abap2ui5-app@latest my-app -- --class zcl_my_app`** — no
   GitHub account needed. The [`create-abap2ui5-app`](create/) package fetches
   the template's files from `main`, applies the same substitutions and writes
   the directory; `--package`, `--repo` and `--from <local checkout>` as with
   `rename.mjs`.
3. **VS Code: "New Project from Template"** in the
   [abap2UI5 extension](https://github.com/abap2UI5/vscode-extension).
4. **An MCP-capable agent**: the
   [mcp-server](https://github.com/abap2UI5/mcp-server)'s `scaffold_app` tool.

**Already have an abap2UI5 project?** Most do — and the agent setup is worth
as much there. Run, in that project's directory:

```bash
npm create abap2ui5-app@latest -- --agent-setup
```

It adds `AGENTS.md`, `docs/project.md`, `CLAUDE.md`, `.claude/` (the skills and the permission
allowlist), `.mcp.json`, the two gates' configs, the `npm run check*` scripts
and `check.yml` — never touching your classes, never overwriting a file you
have (it skips it and says so), only adding to your `package.json` and
`.gitignore`, and pointing the gates at your `.abapgit.xml`'s
`STARTING_FOLDER`. The file set and the reason for each are in
[`create/README.md`](create/README.md#adding-the-agent-setup-to-an-existing-project).

## Quick start

1. Start a project one of the four ways above (**Use this template** on
   GitHub is the first).
2. Install the [abap2UI5 framework](https://github.com/abap2UI5/abap2UI5) in
   your system via [abapGit](https://abapgit.org/), then install this repo
   the same way. The starter app needs framework **1.152.0 or newer** — that
   is the release the local gates lint against, pinned in `abaplint.jsonc`.
3. Create an ICF endpoint for the framework's HTTP handler (see the
   [documentation](https://abap2ui5.github.io/docs/)) and open
   `<endpoint>?app_start=zcl_app_001`.
4. Make it yours (below), then build your app following `AGENTS.md`.

## Make it yours

After **Use this template** the repository is still called `app-template`: the
name is in `.abapgit.xml`, the ABAP package still says *abap2UI5 app*, and the
app is still `ZCL_APP_001`. One command changes all of it:

```bash
node scripts/rename.mjs --class zcl_my_app --package "My App" --repo my-app
```

Add `--dry` to see what it would touch first. It rewrites the class in the
ABAP **and** the `CLSNAME` in its `.clas.xml` — renaming only one of the two
gives you an object abapGit imports under one name and ABAP activates under
another, which is the mistake this exists to prevent. (`xml_consistency` in
`abaplint.jsonc` catches it either way.)

What it renames is written down in `template.json`, not in the script: the
[`create-abap2ui5-app`](create/) package, the
[MCP server](https://github.com/abap2UI5/mcp-server) and the
[VS Code extension](https://github.com/abap2UI5/vscode-extension) hand out this
same template, and they read the same file — so a project started any of the
four ways is the same project.

Three decisions the script deliberately leaves to you:

- **Your namespace.** `abaplint.jsonc` requires `^ZCL_` or `^ZCX_`, which is
  the customer namespace every system has. If you develop in a registered
  namespace (`/ACME/`) or behind a company prefix (`ZAB_`), change
  `object_naming` there first — you make this choice once and live with it for
  years.
- **The LICENSE**, which still reads *Copyright (c) 2026 abap2UI5*. It is MIT,
  so you may keep it, change the holder, or replace it entirely. It is your
  project now.
- **The ABAP package.** `src/package.devc.xml` creates one package. Whether
  that is `$TMP` or a transportable package is decided when abapGit first
  pulls the repository into your system, not here.

Two more things every abap2UI5 repository can do, by hand, when your system
needs them:

- **NetWeaver 7.02.** `node scripts/check-702.mjs` downports a copy of `src/`
  with `abaplint --fix` against the framework's downported release
  (`.github/abaplint/abap_702.jsonc`) and lints it at v702 - 0 issues means
  your app installs there next to abap2UI5's `-702` release. To deliver it,
  run `npx abaplint --fix .github/abaplint/abap_702.jsonc` on a copy, never
  on the tree you commit.
- **A renamed abap2UI5.** When the framework is installed renamed - a
  customer name such as `ZMYUI5` or a namespace such as `/CA2UI5/`, its
  `build-rename` workflow - your app has to follow it:
  `node .github/scripts/rename.mjs --name /CA2UI5/ --out build/renamed`
  writes `src/` renamed into `build/renamed` - every `z2ui5_` reference
  follows the framework, and your own `zcl_`/`zcx_`/`zif_` objects move into
  the same namespace (`/ca2ui5/cl_app_001`; `package.json`
  `config.renameOwn`). abap2UI5 is renamed along to check the result, and
  every new name has to fit its object type (a class 30 characters). Not to
  be confused with `scripts/rename.mjs` above, which personalises the
  template.

## Validate locally

Both gates are npm devDependencies, so CI and your machine run the same
versions:

```bash
npm ci                          # once - installs abaplint and the linter
npx playwright install chromium # once - only for the render gate

npm run check                   # both gates, expect 0 issues
npm run check:abap              # abaplint only
npm run check:abap2ui5:fast     # linter without the render gate (no browser)
npm run watch                   # the same, again on every save - Ctrl+C ends it
npm run watch:render            # the watch with the render gate on, one warm browser across the runs
npm run test:unit               # the ABAP Unit tests, run in the transpiled backend without a system
npm run fix                     # apply the linter's mechanical corrections
npm run check:pin               # the framework release named in one place only
npm run add-addon -- ui-toolkit # register an addon (and what it needs) with the lint gate
npm run doctor                  # when something above fails: what is missing, and the command that fixes it
```

`doctor` is offline and takes a second. It checks Node against `.nvmrc`, that
`npm ci` installed both gates on one minor line, that Playwright's Chromium is
where the render gate will look (`npx playwright install chromium` otherwise),
the framework pin (through `check-pin`), the linter Action pin in `check.yml`
against the devDependency, every `.clas.xml` sidecar (BOM, LF, `CLSNAME`,
`WITH_UNIT_TESTS` for a class with tests), `abap2ui5lint.jsonc`, an addon
class the app names that `abaplint.jsonc` does not resolve, and — never
failing — whether VS Code has the abap2UI5 extension, whether the pinned
framework satisfies the linter's compatibility record, when it ships one, and
whether the installed linter has `--watch`.

`watch` is the loop for Eclipse ADT users who pull with abapGit into this
checkout: save in ADT, pull, read the report — the linter re-runs on every
change under `src/` (VS Code users have the extension's live check instead).
The `--watch` flag arrived with `@abap2ui5/linter` 0.7.0; on an older linter
both `watch` scripts print its `unknown option '--watch'` — `doctor` says
whether the installed linter has it.

`check:pin` is the small gate around the one pin nothing else can move: the
framework release in `abaplint.jsonc` is a tag inside an abaplint dependency,
which Dependabot cannot read, and the same number is repeated in this README
and in `AGENTS.md`. It fails when the three disagree, and tells you (without
failing) when a newer framework release is out.

### Addons

The [addons](https://abap2ui5-addons.github.io/) — finished popups, saved
table layouts, selection screens, locks — are repositories of their own, and
`abaplint.jsonc` resolves the framework alone. So the first call to
the ui-toolkit's `z2ui5_cl_utk_pop_confirm` ends in *Class
z2ui5_cl_utk_pop_confirm not found*, and `npm run doctor` says why:

```bash
npm run add-addon -- abap-cloud-gui  # registers ui-toolkit, then abap-cloud-gui
npm run add-addon -- --list          # the addons, what each is for and needs
```

`add-addon` writes one `dependencies` entry per addon (dependencies of the
addon first, comments and formatting of the file untouched, the 7.02 config
`.github/abaplint/abap_702.jsonc` kept in step) and prints the abapGit install
order — on a system every addon is a separate install next to abap2UI5. An
addon that carries a release tag equal to the pinned framework release is
pinned to it; one that does not follows its default branch, and the output
says **NOT pinned** — abaplint's `"branch"` goes to `git clone -b`, which
takes a branch or a tag and never a commit. The facts come from
`scripts/addons.json`, a snapshot of the catalogue's
[`addons.json`](https://abap2ui5-addons.github.io/addons.json) that the
template refreshes daily (`node scripts/sync-addons.mjs`, template-only).

Settings (paths, UI5 floor, distribution, rule severities, fail level) live in
`abap2ui5lint.jsonc`; every rule id is documented at
[abap2ui5.github.io/linter](https://abap2ui5.github.io/linter/).

Prefer no project install? `npx @abap2ui5/linter src --no-render` runs the
static half straight from npm.

## Testing an app

`src/zcl_app_001.clas.testclasses.abap` is an ABAP Unit test for the starter
app and the pattern for your own: a local `ltd_client` with
`INTERFACES z2ui5_if_client PARTIALLY IMPLEMENTED` whose attributes decide
what `check_on_init( )` / `check_on_navigated( )` / `check_on_event( )` /
`get_event( )` answer and which records the `view_display( )` XML and the
`message_toast_display( )` texts, and implements the four methods the view
code calls (the transpiled runtime generates no stubs for a `PARTIALLY
IMPLEMENTED` interface, a system does). Run it on the system (ADT
`Ctrl+Shift+F10`) - or without one: `npm run test:unit` and the `unit` job in
`check.yml` run it in the transpiled abap2UI5 backend, through the
[mcp-server](https://github.com/abap2UI5/mcp-server)'s `abap2ui5-unit`
(framework at the pinned release, backend downloaded or built once and
cached). Locally abaplint compiles it against the framework and the linter
skips test includes, so `npm run check` stays the gate it is.

## Iterate without an SAP system

- **[VS Code extension](https://github.com/abap2UI5/vscode-extension)**
  ([Marketplace](https://marketplace.visualstudio.com/items?itemName=abap2ui5.abap2ui5),
  [Open VSX](https://open-vsx.org/extension/abap2ui5/abap2ui5)) — F9 launches
  a class in an embedded preview against a real system; the linter's findings
  arrive as editor diagnostics with quick fixes while you type, plus
  completion for the UI5 API and the class's own binding paths, a template
  gallery for new apps, and the reconstructed XML view beside the code.
  `.vscode/extensions.json` recommends it, and the dev container installs it.
- **[mcp-server](https://github.com/abap2UI5/mcp-server)** — MCP server giving AI
  agents the full loop: deploy the class, build the transpiled Node backend,
  run the app headless and look at a screenshot. `.mcp.json` registers it for
  Claude Code; the VS Code extension registers it for Copilot.
- **Dev container** — open the repository in a container (`.devcontainer/`)
  and `npm ci`, Playwright's Chromium and the three extensions are there.

## Build with AI

A project made from this template is ready for an AI agent as it stands,
with nothing to install for it:

- **`AGENTS.md`** — the briefing, read by any agent that follows the
  AGENTS.md convention (`CLAUDE.md` points Claude Code at it): about 11 KB,
  where it used to be 75 KB with the whole guide inlined. It says which file
  to read for what
- **`.claude/skills/`** — the framework's four skills, loaded by Claude Code
  on demand, with the full guide as a reference of `build-an-app`
- **`.mcp.json`** — the abap2UI5 MCP server, registered for Claude Code

Working on abap2UI5 apps outside a project made from this template? The
framework repository also publishes a Claude Code plugin:

```text
/plugin marketplace add abap2UI5/abap2UI5
/plugin install abap2ui5@abap2ui5
```

## Learn more

- [AGENTS.md](AGENTS.md) — the briefing, and
  [the complete app-building guide](.claude/skills/build-an-app/references/building-apps.md)
  (also for humans); [docs/project.md](docs/project.md) — this repository's
  files and gates in detail
- [Documentation](https://abap2ui5.github.io/docs/) — the rendered docs site
- [Samples](https://github.com/abap2UI5/samples) — curated example apps
  (bindings, events, popups, navigation)
- [samples-controls](https://github.com/abap2UI5/samples-controls) — the
  official UI5 demo kit rebuilt 1:1 as gate-verified abap2UI5 apps
- [samples-stack](https://github.com/abap2UI5/samples-stack) — abap2UI5
  alongside what your system already runs: OData, Smart Controls, RAP (with and
  without draft), business events, stateful sessions and locks, AMC/APC
  WebSockets, the MIME repository, the Fiori Launchpad. Reach for it when your
  app needs data or a stack the plain framework makes no assumption about
