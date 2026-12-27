# Changelog

## 2.1.0

### Minor Changes

- [#359](https://github.com/linked-fw/cli/pull/359) [`b5aaa3d`](https://github.com/linked-fw/cli/commit/b5aaa3d1c8d5e3fc6dbb7188528f8fdfb0e26894) Thanks [@flyon](https://github.com/flyon)! - A new ontology package's `src/package.ts` takes only what an ontology package uses from `linkedPackage(...)`: `registerOntologies` (its generated modules import it) and `packageName`; no `linkedShape`, `linkedUtil`, `getPackageShape`, `registerPackageExport` or `packageExports`. Its scaffold also has a `README.md` naming the package, its data file and how its modules are generated.

- [#359](https://github.com/linked-fw/cli/pull/359) [`b5aaa3d`](https://github.com/linked-fw/cli/commit/b5aaa3d1c8d5e3fc6dbb7188528f8fdfb0e26894) Thanks [@flyon](https://github.com/flyon)! - A new ontology package's template carries the ontology's metadata. `buildPackageFiles(name, 'ontology', {ontology, author})` and `linked create-package`, `create-ont-package` and `create-ontology` (`--title`, `--description`, `--prefix`, `--creator`, `--maintainer`, `--status`) write it into `src/data/<name>.ttl`: `dcterms:title` (default: the name in words), `dcterms:description`, `vann:preferredNamespacePrefix` (default: the name; also the generated modules' `suggestedPrefix`), `dcterms:creator`, `schema:maintainer` (default: the creator) and `adms:status` (default: `core:Draft`). On a terminal the title, description and prefix no flag gave are asked; `--yes` (`-y`) asks nothing and uses flags and defaults only.

  `create-package`, `create-ont-package` and `create-asset-package` take `--author-name`, `--author-email` and `--author-url` for `package.json` `author` (default `url`: the ontology's creator). `description` defaults to the ontology's. What is not given stays empty for you to fill in. The data file's unused `dc:` prefix is gone, and `.npmignore` ends in a newline.

- [#359](https://github.com/linked-fw/cli/pull/359) [`b5aaa3d`](https://github.com/linked-fw/cli/commit/b5aaa3d1c8d5e3fc6dbb7188528f8fdfb0e26894) Thanks [@flyon](https://github.com/flyon)! - A package kind `tooling`, for a build or dev tool with no shapes, ontology or components. `linked build` (and the editor-hook `build-package`) builds it like a `library`, but it is not a linked package: `isLinkedPackageJson` is now true only for `ontology`, `assets` and `library`, so boot loading, the dev resolver, Vite's dependency exclusion, `discoverInstalledLinkedPackages` and any host that imports or lists linked packages leave it out. `isLinkedPackageKind(kind)` is the same test for a caller that holds the kind, and `isBuiltByLinkedBuild(json)` answers "does `linked build` build this". The CLI's own `package.json` now declares `"kind": "tooling"`.

- [#359](https://github.com/linked-fw/cli/pull/359) [`b5aaa3d`](https://github.com/linked-fw/cli/commit/b5aaa3d1c8d5e3fc6dbb7188528f8fdfb0e26894) Thanks [@flyon](https://github.com/flyon)! - The start commands of `linked worktree add` and `linked branch start --worktree` set the app's projects root only when the app declares its env var, and every worktree (a step or an agent, not only a master's preview) now gets its own:

  - New `worktree` settings in `linked.app.json`: `{"worktree": {"projectsRootVar": "MY_PROJECTS_ROOT", "testPortVar": "MY_TEST_PORT"}}` (env var names; the schema `https://linked.cm/schema/app/1.json` has the key).
  - When `projectsRootVar` is declared and the `.env` sets that var, the printed start command sets it to the worktree's own directory: the `.env`'s relative value under the worktree, or the last segment of an absolute value under it. `worktree add` prints it too, so an agent's checkouts never land in the main checkout's.
  - A master's preview message names the test-run port as `<testPortVar>=<port + 1>` when declared, else `port <port + 1>`.
  - No env var name of a particular app is built in any more: an app that relied on the old built-in name declares it as `projectsRootVar` and `testPortVar`.

  New exports from the worktree command module: `worktreeSettings`, `worktreeProjectsRoot`; `startEnv` drops its `preview` argument. New type `AppWorktreeSettings`.

## 2.0.1

### Patch Changes

- [#353](https://github.com/linked-fw/cli/pull/353) [`88d8a45`](https://github.com/linked-fw/cli/commit/88d8a45385673b74b4000f38a7cb5e9acf828610) Thanks [@flyon](https://github.com/flyon)! - `linked build`'s dependency check counts a package listed in `linked.unpublishedPackages` as listed: a package whose source imports another package that is on no registry (an asset package using a sibling's shape) builds instead of failing with "imported but not listed in package.json".

## 2.0.0

### Major Changes

- [#349](https://github.com/linked-fw/cli/pull/349) [`b9a65cb`](https://github.com/linked-fw/cli/commit/b9a65cb718fd0f36b8c9bf4d2ba9f9ad8b258948) Thanks [@flyon](https://github.com/flyon)! - `linked.app.json` holds every setting of an app; `linked.config.js` is no longer read.

  **Breaking.**

  - An app with a `linked.config.js` (or `lincd.config.js`) is refused when its server starts (`linked start`, `linked serve-app`, a compiled server) and when it is built (`linked build-app`); the error shows the JSON to move its settings into. Move them into `linked.app.json` and delete the file.
  - Schema version 1 gains `cssMode` (`tailwind` | `postcss`), `syncShapesOnBoot`, `datasetCloneScript`, `publish` (`staticAssets`, `releasePrefix`) and `server` (`rpcExposure`, `rawQueries`, `apiOnly`, `cachePaths`, `cacheTimeout`). Each is checked; an unknown key, also inside `server` or `publish`, is refused. `linked prefixes` keeps them when it adds prefixes.
  - `LINKED_RPC_EXPOSURE`, when set, wins over `server.rpcExposure`; a value other than `warn` or `enforce` is refused at start.
  - `defineConfig` (`@_linked/cli/defineConfig` and the package entry) is removed: nothing reads a settings module any more.
  - Types: `ModuleConfig`, `AdjustedModuleConfig` (the old webpack build's) and `LinkedServerConfig.multiCore` are removed; `LinkedConfig` is the configuration the cli gives `LinkedServer` (`cssMode`, `syncShapesOnBoot`, `server`), and loses `datasetCloneScript`. New: `AppServerSettings`, `CssMode`, `RpcExposureMode`, `RawQueriesMode`. `server.loadAppComponent` and `server.loadRoutes` are set by the cli only.
  - `resolveLinkedConfigPath` and `LINKED_CONFIG_FILES` (`@_linked/cli/commands/start`) are removed; `readDatasetCloneScript` is synchronous.

  **Fixed.** `linked generate-ontology` replaces a side-effect import of a `src/ontologies/<name>.register.js` that no longer exists (a register module deleted by hand) with the import of the ontology index, as it does for the register modules it removes itself.

- [#349](https://github.com/linked-fw/cli/pull/349) [`497bb30`](https://github.com/linked-fw/cli/commit/497bb305cd1947eb9c5fcf7795ce5ca070adaba4) Thanks [@flyon](https://github.com/flyon)! - One ontology index per package, and an app's own prefix map in `linked.app.json`.

  **Ontology modules (breaking).** `linked generate-ontology` writes, per package:

  - `src/ontologies/<module>.ts` for each generated ontology: only its terms, each `export const Term = {id: '<namespace>Term'};` (the value `createNameSpace(namespace)('Term')` returns). It imports nothing; use `createNameSpace` from `@_linked/core/utils/NameSpace` where code needs a namespace function.
  - `src/ontologies/index.ts`: imports every ontology module of the package (those with `"generated": false` too) and registers them all with one `registerOntologies([{name, namespace, terms, data, suggestedPrefix}], import.meta.url)` call. `registerOntologies` comes from the package's `src/package.ts` (`linkedPackage(...)`), so it needs the `@_linked/core` major that provides it.
  - The package entry (`src/index.ts[x]`) imports `./ontologies/index.js`; side-effect imports of a removed `<module>.register.js` become an import of the index.
  - `<module>.data.ts` and `<module>.register.ts` are no longer generated: the command removes the ones it wrote before. Their exports (`ns`, `dataFiles`, `loadData`, `_ontologyResource`) are gone; import `createNameSpace` from core instead of `ns`.
  - `linked build`'s ontology check also fails when the entry does not import the index or such a file is left. Run `linked generate-ontology` and commit the result.
  - A module written by hand (`"generated": false`) no longer registers itself: the index does.
  - `create-package --kind ontology` and `create-ontology` write this layout; the package template's `src/package.ts` exports `registerOntologies` instead of `linkedOntology`.
  - The build's shape check expects a package's ontologies to register through `ontologies/index.js` (or `src/ontologies/index.ts` before it is built).
  - `@_linked/cli/utils/ontologyModules`: `generateOntologyModules(specs, handWritten?)` returns every module of a package (terms modules and `src/ontologies/index.ts`); new `generateOntologyIndexModule`; `generateOntologyDataModule` and `generateOntologyRegisterModule` are removed; `OntologyModuleSpec.ontology` is removed. `generatePackageOntologies` returns `{ontologies, files, edits, remove}`.

  **`linked.app.json` (new).** An app's declarative settings at its root: `{"$schema": "https://linked.cm/schema/app/1.json", "schemaVersion": 1, "prefixes": {"<prefix>": "<namespace>"}}`. The schema ships as `schema/app/1.json`; an unknown `schemaVersion` or key is refused; a prefix is `^[A-Za-z][A-Za-z0-9_]*$`.

  - `linked prefixes` adds a prefix for every installed ontology whose namespace the map lacks: its suggested prefix (from its vann data), or `<prefix>_2`, `_3`, … when taken. It never changes or removes an entry, and creates the file when the app has none. `linked generate-ontology` runs it for the app the package belongs to (same git repository).
  - The map is loaded into core (`Prefix.load`) at server start (`linked start` and a compiled server) and in the browser bundle (the `linked:app-prefixes` Vite plugin of `createViteConfig`; the client entry imports it first). An app with no `linked.app.json` loads nothing; a core without `Prefix.load` is warned about and left as it is.
  - `linked create-app` writes `linked.app.json` and fills it after the install; the React Native template's API service has one.

### Minor Changes

- [#349](https://github.com/linked-fw/cli/pull/349) [`2b915b0`](https://github.com/linked-fw/cli/commit/2b915b03ffdebf668064bcdd042981173594ba96) Thanks [@flyon](https://github.com/flyon)! - `linked worktree add --dataset <name>` and `linked branch start <m> --worktree --dataset <name>` now print how to fill the new dataset from the app's own clone script instead of fixed script paths:

  - The app adds an npm script `clone-dataset` to its root `package.json` that copies its data into the dataset named by its one argument. The hint is then `Clone the data into <name> first (from <root>): npm run clone-dataset -- <name>`.
  - To use another script name, set `datasetCloneScript` in `linked.config.js`: `defineConfig({datasetCloneScript: 'data:clone'})` (new optional `LinkedConfig` key).
  - Without the script (or when `datasetCloneScript` names a script `package.json` lacks), a warning says the dataset starts empty unless it is cloned by hand, and how to add the script.

  New exports from the worktree command module: `datasetCloneHint`, `datasetCloneMessages`, `readDatasetCloneScript`, `DEFAULT_DATASET_CLONE_SCRIPT`, `appPort`; `DEFAULT_APP_PORT` (4040) from the start command.

  Wording: `worktree add` without `--port` names the app's own port (its `.env` `PORT`, else 4040) as the main checkout's, and `branch land` says "Restart the app on …". See `docs/integration-branches-and-worktrees.md`, "Cloning a dataset".

- [#349](https://github.com/linked-fw/cli/pull/349) [`190a044`](https://github.com/linked-fw/cli/commit/190a044add3a30fff42f756e97a8b11f830f81a8) Thanks [@flyon](https://github.com/flyon)! - A `linkedOntologies` entry names its module and may keep its modules written by hand.

  - `"module"` (optional, the same pattern as a name, default the name) is the modules' file name in `src/ontologies/`: a generated ontology's files are `<module>.ts`, `<module>.data.ts` and `<module>.register.ts`, imported as `<package>/ontologies/<module>`. The registration still uses the name: `linkedOntology(terms, ns, '<name>', …)`. Two entries with one module are refused.
  - `"generated": false` (default `true`) declares an ontology whose modules hold more than the generator writes. `linked generate-ontology` writes nothing for it and `linked build` skips its staleness check, but its data must carry the same vann triples, and the build refuses it without them:

    ```json
    "linkedOntologies": {
      "core": {"namespace": "https://example.org/core/", "module": "linked-core", "generated": false}
    }
    ```

  - New pure module `@_linked/cli/utils/ontologyConfig`: `readOntologyConfigs(pkgJson)` returns `{name, namespace, module, generated, data}` per ontology, sorted by name. `OntologyConfig`, `ONTOLOGIES_KEY`, `ONTOLOGY_NAMESPACE` and `readOntologyConfigs` move there from `@_linked/cli/utils/generateOntology`.
  - `OntologyModuleSpec.module` (optional) names the generated files.

- [#349](https://github.com/linked-fw/cli/pull/349) [`a79ed98`](https://github.com/linked-fw/cli/commit/a79ed987c30956825bc4ee1907e7441635431d7c) Thanks [@flyon](https://github.com/flyon)! - Ontologies are keyed by their name within the package, and their suggested prefix is data.

  - `package.json` `"linkedOntologies"` is keyed by the ontology's **name** (lowercase letters and digits, single `-` or `_` between them). The name names the modules (`src/ontologies/<name>.ts`, `.data.ts`, `.register.ts`) and is the third argument of the generated `linkedOntology(terms, ns, '<name>', loadData, dataFiles)`. It is no longer a prefix.
  - `linked generate-ontology` reads the suggested prefix from the `vann:preferredNamespacePrefix` of the ontology's `owl:Ontology` node and writes `Prefix.add('<that prefix>', '<namespace>')` in `<name>.data.ts`.
  - **A package without vann data now fails its build** (and `linked generate-ontology`): every ontology's `owl:Ontology` node must carry exactly one `vann:preferredNamespacePrefix` and one `vann:preferredNamespaceUri` equal to its configured `namespace`. The message names the package, the ontology and its files, and shows the triples to add. To fix it, add to one of the ontology's data files (for a published vocabulary shipped unedited, a `src/data/<name>-added.ttl` listed in its `data`):

    ```turtle
    @prefix owl: <http://www.w3.org/2002/07/owl#> .
    @prefix vann: <http://purl.org/vocab/vann/> .

    <http://example.org/ont/> a owl:Ontology ;
        vann:preferredNamespacePrefix "ex" ;
        vann:preferredNamespaceUri "http://example.org/ont/" .
    ```

    Write the prefix the package registers today, so its Turtle output does not change, then run `linked generate-ontology`.

  - `create-package --kind ontology` and `create-ontology <name>` write both triples (the name as the prefix).
  - API of `@_linked/cli/utils/ontologyModules` and `ontologyTerms`: `OntologyModuleSpec.prefix` is replaced by `name` and `suggestedPrefix`; `ONTOLOGY_PREFIX` by `ONTOLOGY_NAME` (lowercase only) and `SUGGESTED_PREFIX`; `OntologyConfig.prefix` by `name`; `OntologyNameCollisionError.prefix` by `ontologyName`. `ontologyTermsFromQuads` also returns `preferredPrefixes` and `preferredNamespaces`; new `ontologySuggestedPrefix(result, namespace)` and `OntologyVannError`.

### Patch Changes

- [#349](https://github.com/linked-fw/cli/pull/349) [`d1514ce`](https://github.com/linked-fw/cli/commit/d1514ceecdd03429a07866ea8fea40e268c6d0c1) Thanks [@flyon](https://github.com/flyon)! - Comments and the architecture notes name `linked.app.json`, not the removed `linked.config.js`.

- [#349](https://github.com/linked-fw/cli/pull/349) [`48c3c6d`](https://github.com/linked-fw/cli/commit/48c3c6d22817dc8a771a38a0d4910d08d8208d41) Thanks [@flyon](https://github.com/flyon)! - Removes a stale commented-out TODO about `linked.config.json` from `debugInfo`.

- [#349](https://github.com/linked-fw/cli/pull/349) [`fc6432c`](https://github.com/linked-fw/cli/commit/fc6432cecaa21e4e3e1e68598f3ff3713bc04c2f) Thanks [@flyon](https://github.com/flyon)! - Comments and docs describe the host app generically.

- [#349](https://github.com/linked-fw/cli/pull/349) [`c810539`](https://github.com/linked-fw/cli/commit/c8105391684a8d31eac6e0778beef5a8c22cfbf4) Thanks [@flyon](https://github.com/flyon)! - One dependency order for release PRs, `checkout` and `branch land`, with the build tool ordered as `linked build-all` orders it: the build tool's own dependencies, then the build tool (`@_linked/cli`), then everything else. The packages that devDepend on the build tool while it depends on one of them (`@_linked/core`) formed a cycle, which fell back to name order and could put a package before the build tool. `branch land` therefore built such a package with the old build tool. When the build tool fails to build in `branch land`, the packages after it are not built (and so not pushed).

- [#349](https://github.com/linked-fw/cli/pull/349) [`53d0398`](https://github.com/linked-fw/cli/commit/53d03984af6e617a1684f52119dce87eb3cb4228) Thanks [@flyon](https://github.com/flyon)! - `linkedOntologies` namespaces and the namespaces of `linked.app.json` prefixes refuse the characters that cannot appear in a SPARQL or Turtle IRI (`<`, `>`, `"`, `{`, `}`, `|`, `^`, backtick, backslash, whitespace and control characters). `NAMESPACE_IRI` is exported from `utils/ontologyConfig`.

## 1.61.0

### Minor Changes

- [#337](https://github.com/linked-fw/cli/pull/337) [`0482482`](https://github.com/linked-fw/cli/commit/048248211b78d6a943af8190d964d24866b679a8) Thanks [@flyon](https://github.com/flyon)! - An app's `linked.unpublishedPackages` entry can name the package branch the app branch uses:
  `{"repo": "…", "branch": "rene/topic"}`. The key must be a valid git branch name other than
  `main` (anything else is refused, exit 6, naming the entry); only the app's own list counts, and a
  key in a package's list is ignored with a warning. `linked checkout` reads the keys as pins (an
  explicit `--pin` wins; `pinFrom: "key" | "flag"` in `--json`), `linked localize --listed` clones a
  keyed package on its branch, and `linked branch merge` lands a keyed package branch before the
  packages on the app branch and strips every key from the app's `package.json`: inside the app's
  merge commit with `--mode push`, in one commit `Use <into> of <pkgs>` on the branch with `--mode
update`, which refuses a keyed branch the target does not contain yet. `MergeResult.strippedKeys`
  and `MergeRepo.via` report it.

- [#337](https://github.com/linked-fw/cli/pull/337) [`5652c7b`](https://github.com/linked-fw/cli/commit/5652c7ba70da5fd7744fc5898dc8b2bc5e6e6cbc) Thanks [@flyon](https://github.com/flyon)! - `linked build-app --compile-only` compiles and checks an app as a build does (environment, Vite client bundle, backend with its checks and data copies) and stops there: it resolves no file store, needs no store `accessURL`, takes no release revision (a dirty tree is fine) and writes no release manifest. It refuses `--target`, `--publish`, `--revision` and `--allow-dirty`. Also exported as `compileViteApp`.

- [#337](https://github.com/linked-fw/cli/pull/337) [`a380f7d`](https://github.com/linked-fw/cli/commit/a380f7de5bded86061d9a5cd402bb4220214facd) Thanks [@flyon](https://github.com/flyon)! - `linked build` writes a package's component index to `lib/esm/data/components.ttl` (step **Writing components.ttl**, right after `Writing shapes.ttl`): the linked components exported from `src/components/index.ts`, generated by the package's `@_linked/react` (`utils/componentIndex`). No `components/index`, no file; `--skip-shape-check` skips it too.

- [#337](https://github.com/linked-fw/cli/pull/337) [`d792e03`](https://github.com/linked-fw/cli/commit/d792e034b9b75c7362de76b1921ba5ae4b8011f8) Thanks [@flyon](https://github.com/flyon)! - Masters, part one: `branch start --worktree` chooses and records its preview port inside a
  machine-wide lock against a port registry under `~/.linked` (`LINKED_HOME` overrides it), so two
  masters started at once in one app or two never take one port, and `worktree remove <m>` releases
  it; `worktree relink --all` relinks every worktree of the app; `branch list` shows integration
  branches and masters; `branch add-package <m> <packages...>` adds a framework package to a running
  master. New in `integration/repo-lock`: `withRepoLockAsync`, `linkedHome`, `withMachineLockAsync`.

### Patch Changes

- [#337](https://github.com/linked-fw/cli/pull/337) [`89e972f`](https://github.com/linked-fw/cli/commit/89e972f2dc101b08081f240a90deea066c890d1a) Thanks [@flyon](https://github.com/flyon)! - `linked checkout` ignores `branch` keys on the app's default branch (with a message per key), and `linked branch merge` refuses a key naming the merged branch when no checkout of that package is on it.

- [#337](https://github.com/linked-fw/cli/pull/337) [`a38fa01`](https://github.com/linked-fw/cli/commit/a38fa01eb08cf2b80affdc4b868828e5e0092b04) Thanks [@flyon](https://github.com/flyon)! - The react-native template's `nativeDefaults` test stubs its store with `readQuery`, the one read method of `@_linked/core`'s `IDataset` (it replaced `selectQuery` and `askQuery`). The template's `@_linked/core` pin must move to the core minor that has `readQuery` with this release.

## 1.60.0

### Minor Changes

- [#334](https://github.com/linked-fw/cli/pull/334) [`26b4123`](https://github.com/linked-fw/cli/commit/26b4123539b0f9c314a2550f441c840ef523a8e4) Thanks [@flyon](https://github.com/flyon)! - Masters: `linked branch start <m> --worktree [--with <pkgs>] [--port] [--dataset] [--dir]` makes an integration branch in a link-farm worktree of its own (each repo from the branch its checkout is on; no checkout is switched), records `branch.<m>.linked-worktree`, `-port` (first free of 4510…4590) and `-dataset`, and prints a preview command with `SITE_ROOT` and `CN_PROJECTS_ROOT` for it. `linked worktree add <agent> --from <m>` makes a step on `<m>--<agent>` whose farm links straight into the install with the master's packages under its own (the marker's `parent`, which `relink` honours). `linked branch land <m>` merges each moved target into `<m>` (stopping for a re-test, or at a conflict left in the master's worktree), fast-forwards the owner's checkouts in dependency order with the app last, builds the landed packages and pushes. `worktree list` groups masters and steps; `worktree remove` takes `<m>--<agent>` (or `--from <m>`) and `<m>`. Built `packages/*` workspace members of a worktree now link to the worktree's copy for tsc and Node, and every worktree start command sets `SITE_ROOT` when the `.env` does. `branch start` without `--worktree` is unchanged (`--target` still required).

## 1.59.0

### Minor Changes

- [#333](https://github.com/linked-fw/cli/pull/333) [`767ae16`](https://github.com/linked-fw/cli/commit/767ae16d5e2f7eccd5388717187a8c1328a72dfb) Thanks [@flyon](https://github.com/flyon)! - `linked checkout` takes `--pin <npm>=<branch>` (repeatable: a package follows its pin, detached at `origin/<branch>` while another worktree holds the branch, and fast-forwards on a re-run) and `--pins-only` (no same-name rule: a package without a pin sits at `origin/<default>`); in either mode a clean worktree moves when its pin changes. `linked branch fork <branch> <pkg> --worktree <dir> [--from <ref>]` makes the branch in a worktree of its own from the package's base clone, outside every app checkout (pruning a deleted one, fast-forwarding a stale one, and taking the branch from a clean app checkout that holds it), and `linked branch push <branch> --worktree <dir>` pushes that one worktree. Without the new flags nothing changes.

### Patch Changes

- [#333](https://github.com/linked-fw/cli/pull/333) [`6f5065c`](https://github.com/linked-fw/cli/commit/6f5065cff79d8d78744155919b5f3160321c81b3) Thanks [@flyon](https://github.com/flyon)! - `linked checkout --pin`: a pin to a branch other than the run's own is always checked out detached at `origin/<pin>` (it is written in its own worktree), so no app checkout holds it; `linked branch fork --worktree` no longer detaches another checkout's worktree, and refuses a `--from` that starts with `-`.

## 1.58.0

### Minor Changes

- [#331](https://github.com/linked-fw/cli/pull/331) [`0886398`](https://github.com/linked-fw/cli/commit/08863988081f047573a620bdb8596c3b3f859df2) Thanks [@flyon](https://github.com/flyon)! - `linked branch push <branch> [--dir <app>] [--json]`: in an app checkout, push `<branch>` in the
  app and every `packages-local/` checkout on it (what origin lacks, `-u` when new; a diverged
  branch is refused, never forced), so `linked branch merge` finds nothing unpushed. The token comes
  only from `LINKED_GIT_TOKEN`, as for every remote call.

- [#331](https://github.com/linked-fw/cli/pull/331) [`17df49b`](https://github.com/linked-fw/cli/commit/17df49b538d859fc15721a361becfa4ce96069fb) Thanks [@flyon](https://github.com/flyon)! - `linked checkout <branch> --add <repo>` (repeatable) checks out a package that no `linked.unpublishedPackages` list names into the app checkout's `packages-local/`, by the same branch rule and under its base clone's lock, its npm name read from its `package.json`. The result marks it `added: true`; it never makes the install run and is never built, so the app's `package.json` and lock stay as committed. `linked branch fork`, `push` and `merge` treat it as any checkout in `packages-local/`; a later run without `--add` reports it `unlisted`.

- [#331](https://github.com/linked-fw/cli/pull/331) [`ef5d7a6`](https://github.com/linked-fw/cli/commit/ef5d7a6dd8ab5ee5d3f95466bc5b4fdcb2d61101) Thanks [@flyon](https://github.com/flyon)! - `linked checkout <branch>`: a branch checkout of an app and the packages it lists in `linked.unpublishedPackages` (transitively), as git worktrees of bare base clones in a projects root, with one install and a `--json` result. `linked branch fork` creates and pushes a project branch in a package checkout; `linked branch merge --into <default>` lands the repos on a branch in dependency order (`--mode push`, or `--mode update` for protected default branches); `linked worktree remove --branch` removes a checkout once it has landed. `linked localize --listed` clones the listed packages in a developer's app. `unpublishedPackages(json)` reads the list (`@_linked/cli/installed-packages`); `dependencyOrder` follows its edges. Private repos: the token comes only from `LINKED_GIT_TOKEN`, used through `GIT_ASKPASS` with credential helpers and git hooks off, never written to a URL or a git config, and kept from installs and builds.

- [#331](https://github.com/linked-fw/cli/pull/331) [`e6e8651`](https://github.com/linked-fw/cli/commit/e6e8651d78f046f70bb32273199f99eae60aee9b) Thanks [@flyon](https://github.com/flyon)! - What a `package.json` is comes from `"linked": {"kind": "app" | "ontology" | "assets" | "library"}` alone, through one helper, `linkedKind(json)` (exported from `@_linked/cli/installed-packages`, with `LinkedKind` and `LINKED_KINDS`). A linked package is any kind but `app`. `linkedPackage: true` and `linkedApp: true` are no longer read: `linked build`, `build-all`, `build-package`, Vite's dependency exclusion, the client dependency includes, the shape hierarchy check (no longer by the `@_linked/` scope either), `create-package`'s app lookup and localize's workspace root all go by the kind. `create-package` / `buildPackageFiles` write `linked.kind` (`ontology` or `assets`, merged into the template's `linked` object), the react-native template writes `assets` and `app`, and `create-app` turns the template's `linkedApp: true` into `linked.kind: "app"`. This package's own `package.json` says `"kind": "library"`.

- [#331](https://github.com/linked-fw/cli/pull/331) [`87ec4f5`](https://github.com/linked-fw/cli/commit/87ec4f56c1cafad58a945039a5d9ce5b87995918) Thanks [@flyon](https://github.com/flyon)! - `linked worktree add` makes the worktree's `node_modules` a link farm into the main checkout's install instead of one symlink, with each `--with` package linked to the worktree's checkout, so `tsc` and Node (backend, tsx, Vitest, Jest) load the worktree's copies as Vite already did. New `linked worktree relink [agent]` rebuilds the farm after an `npm install` in the main checkout or a package worktree added by hand, and moves a worktree with a symlinked `node_modules` to the farm; `doctor resolve` prints when one is needed. The git hooks, `localize`/`delocalize` and the Vite cache dir treat the farm as a shared install. `linked build` inside a worktree passes `--preserveSymlinks` to `tsc` (no TS2742 for hoisted transitive types) and sets the execute bit on `bin` files.

### Patch Changes

- [#331](https://github.com/linked-fw/cli/pull/331) [`260c242`](https://github.com/linked-fw/cli/commit/260c242d087365feb773028f7a2798e8c5289473) Thanks [@flyon](https://github.com/flyon)! - One lock per base clone: `linked checkout`, `linked branch fork`, `linked branch push`, `linked branch merge` and `linked worktree remove --branch` take a shared base clone's lock (`linked.lock` in it) around their git work on that repo, one repo at a time, so two app checkouts that list the same package no longer fail on git's ref or index locks. A waiter is refused (exit 6) after 120 s with the holder named; a lock left by a process that is gone is taken over. A new base clone is cloned beside its place and renamed into it.

- [#331](https://github.com/linked-fw/cli/pull/331) [`0e228d8`](https://github.com/linked-fw/cli/commit/0e228d82f0049a3e9a72d9e9f4282cc8c6ef1fcb) Thanks [@flyon](https://github.com/flyon)! - `linked build` loads when the install resolves a CommonJS `minimatch` (3.x, as a fresh scaffold may hoist): the cli reads it through a namespace import instead of a named one. The build's shape hierarchy check loads a linked dependency's ontology register modules from `src/` when its `lib/` has none, so a dependency not built yet no longer causes a false `extends-without-subclass`.

- [#331](https://github.com/linked-fw/cli/pull/331) [`1f09b22`](https://github.com/linked-fw/cli/commit/1f09b229019c91b07b060a4ae3852afbf05768a9) Thanks [@flyon](https://github.com/flyon)! - A `package.json` without `linked.kind` is read by the retired flags (`linkedPackage: true` is a `library`, `linkedApp: true` an `app`), so packages published before `linked.kind` still count as linked until they are republished.

## 1.57.5

### Patch Changes

- [#326](https://github.com/linked-fw/cli/pull/326) [`1fed2b6`](https://github.com/linked-fw/cli/commit/1fed2b685d4ee7ab48587e6606afbed896b16e65) Thanks [@flyon](https://github.com/flyon)! - A directory counts as a workspace root only when one of its `workspaces` globs matches a package that exists. An app that lists `packages-local/*` with no checkout of its own, run inside a parent workspace, no longer stops the `node_modules` walk: the dev resolver, `linked start`'s HMR watch list and `linked doctor resolve` find the parent's localized `@_linked/*` checkouts instead of letting Node load a second copy of `@_linked/core`.

## 1.57.4

### Patch Changes

- [#324](https://github.com/linked-fw/cli/pull/324) [`4a0d31c`](https://github.com/linked-fw/cli/commit/4a0d31c4f5e05e1d53d06dc84c21b1cc395b95bb) Thanks [@flyon](https://github.com/flyon)! - The react-native template pins `@_linked/core` 2.43.0 and drops its `rejectComputedImports` Babel plugin. Core's `loadOntologyFiles` now has a `react-native` export condition that gives Metro a stub without `import()`, so Hermes compiles the bundle with the stock Babel config plus `stripJsonImportAttributes`.

## 1.57.3

### Patch Changes

- [#322](https://github.com/linked-fw/cli/pull/322) [`5935503`](https://github.com/linked-fw/cli/commit/59355035c39cf42961f029739c296b5438158230) Thanks [@flyon](https://github.com/flyon)! - react-native template: pin the current `@_linked/*` releases (core 2.42.1, schema 1.9.1, server 3.12.1, react 2.0.4, cli 1.57.2), so its typecheck and iOS export pass again. The example shape's property is `name` (`schema.name`), and a Babel plugin turns an `import()` of a computed specifier into a rejected promise, which Hermes can compile.

## 1.57.2

### Patch Changes

- [#320](https://github.com/linked-fw/cli/pull/320) [`ff520f5`](https://github.com/linked-fw/cli/commit/ff520f51fa7734917622e75634b3bc5eb2e80959) Thanks [@flyon](https://github.com/flyon)! - License: MIT (data under its original license)

## 1.57.1

### Patch Changes

- [#318](https://github.com/linked-fw/cli/pull/318) [`0b54721`](https://github.com/linked-fw/cli/commit/0b54721eb83bd577c8a13fb3b4d2fd45f4a09a22) Thanks [@flyon](https://github.com/flyon)! - - **`_ontologyResource` is the ontology's own IRI.** The generated data module takes it from the
  subject the data types `owl:Ontology`: the namespace, else the namespace without its trailing
  `#` or `/`, else the only declaration the namespace starts with; otherwise the namespace, as
  before. `@_linked/owl`
  and `@_linked/dcat` get `http://www.w3.org/2002/07/owl` and `http://www.w3.org/ns/dcat`
  instead of `…/owl#` and `…/dcat#`; their committed modules need regenerating.
  - **The ontology scaffold is the generator's output.** `create-package --kind ontology` and
    `create-ontology` write `src/ontologies/<slug>.ts`, `.data.ts` and `.register.ts` through the
    same generator as `linked generate-ontology`, and add `"linkedOntologies": {"<slug>":
{"namespace": …}}` to `package.json`, so the first `linked build` checks them against the
    Turtle. The hand-written `example-ontology.ts` template with its aggregated object and `_self`
    is gone. An existing `linkedOntologies` entry is kept, and a slug that is not a valid Turtle
    prefix or a namespace that is not an IRI is refused before anything is written. The package
    template's ranges are `@_linked/core` ^2.41.0 and `@_linked/cli` ^1.57.0.
  - **A terms module without terms is still a module** (`export {};`), so the register module's
    `import * as terms` compiles (it failed with TS2306 for a new, empty ontology).
  - The shape template's example names the namespace import
    (`import * as schema from '@_linked/schema/ontologies/schema'`).

## 1.57.0

### Minor Changes

- [#316](https://github.com/linked-fw/cli/pull/316) [`6fd4a0d`](https://github.com/linked-fw/cli/commit/6fd4a0db7b69c98519651d333cf0f1e70efebbd5) Thanks [@flyon](https://github.com/flyon)! - Add `linked generate-ontology`, which writes a package's ontology accessor modules from its Turtle: for each prefix in `package.json` `"linkedOntologies"`, `src/ontologies/<prefix>.ts` (one pure `export const Term = ns('Term')` per subject in the namespace, with a JSDoc line), `<prefix>.data.ts` (`ns`, `dataFiles`, `loadData`, `_ontologyResource`, `Prefix.add`) and `<prefix>.register.ts`. `linked build` fails when a committed module is stale. The generator is importable as `@_linked/cli/utils/ontologyModules` (pure) and `@_linked/cli/utils/ontologyTerms`. The dev SSR shim no longer re-exports itself when Vitest inlines `@_linked/cli/*`, so a cli helper imported in an app's Vitest run is defined.

## 1.56.0

### Minor Changes

- [#314](https://github.com/linked-fw/cli/pull/314) [`1533d41`](https://github.com/linked-fw/cli/commit/1533d41637215904dcaec6b699d5a9f4d22aa0e7) Thanks [@flyon](https://github.com/flyon)! - `linked build` writes the package's shapes as Turtle to `lib/esm/data/shapes.ttl` (build step
  **Writing shapes.ttl**), with `packageShapesTurtle(<package name>)` from the
  `@_linked/core/shapes/shapesToTurtle` the package resolves, so the file is byte-identical to what
  an app's server generates in process for its shape graph. A package that registers no shapes gets
  no file, and a file left by an earlier build is removed. A package built against a core without
  `shapes/shapesToTurtle` (before the shape-graph release) gets a warning and no file.
  `--skip-shape-check` skips this step too, with a warning. Whenever no new file is written (no
  shapes, skipped, or a failed generation), a file left by an earlier build is removed.

  Breaking: none. Packages released with this cli ship `lib/esm/data/shapes.ttl` in their tarball.

## 1.55.0

### Minor Changes

- [#311](https://github.com/linked-fw/cli/pull/311) [`59fa184`](https://github.com/linked-fw/cli/commit/59fa1841f0497309e9c8e6a58369f1851c171ae0) Thanks [@flyon](https://github.com/flyon)! - The CLI and the `defaults/package` template depend on `@_linked/core` `^2.38.0` (named graphs and
  the graph registry). The e2e's default `FUSEKI_IMAGE` is `ghcr.io/linked-fw/fuseki:6.2.0-2`, the
  image that builds its class hierarchy from the graph registry.

  Breaking changes:

  - `@_linked/core` 2.38 requires `ghcr.io/linked-fw/fuseki:6.2.0-2`, or a store that builds its
    hierarchy from the graph registry: on `6.2.0-1` classes declared in package graphs do not infer.
  - Packages created from `defaults/package` start on `@_linked/core` `^2.38.0`.

## 1.54.0

### Minor Changes

- [#309](https://github.com/linked-fw/cli/pull/309) [`8115794`](https://github.com/linked-fw/cli/commit/811579468a2d3c0b68bea8946fae7f3113c82b68) Thanks [@flyon](https://github.com/flyon)! - `linked build` checks the package's shapes against the class hierarchy after compiling: it loads the built package's `package.js`, `shapes/index.js` and ontology data, registers the ontology data of the package and its linked dependencies through `@_linked/core/ontology/registerInstalled`, and runs `@_linked/core/shapes/checkShapeHierarchy`. Every finding is printed and an `error` (an `extends` its data does not back, a subclass whose shape does not extend its superclass's shape, a borrowed target class, an undefined term in a mirrored namespace) fails the build. `--skip-shape-check "<reason>"` skips the check and prints the reason. A package without shapes or without a `@_linked/core` dependency is not checked; a core without `shapes/checkShapeHierarchy` or `ontology/registerInstalled` warns and skips.

  The build's dependency check no longer drops the last missing dependency from its warning when `react` is not among them.

- [#309](https://github.com/linked-fw/cli/pull/309) [`11a1362`](https://github.com/linked-fw/cli/commit/11a1362a0adb7ab113e46afbaaf3a3066e66bc59) Thanks [@flyon](https://github.com/flyon)! - `linked build` ships a package's Turtle ontology data: `src/**/*.ttl` is copied into `lib/esm/` (and `lib/cjs/` when CommonJS is published) at the same relative path, so `src/data/x.ttl` becomes `lib/esm/data/x.ttl`. `linked build-app` copies the app's own `src/**/*.ttl` into `lib/` beside the compiled backend, and fails the build when that copy fails.

  New ontology packages are scaffolded in Turtle (`create-package --kind ontology`, `create-ontology`, `buildPackageFiles`): `src/data/<name>.ttl` replaces the `.json` and `.json.d.ts` files, `loadData` calls `@_linked/core/ontology/loadOntologyFiles(import.meta.url, ['../data/<name>.ttl'])`, and the register module passes `['../data/<name>.ttl']` to `linkedOntology`. The scaffold needs a `@_linked/core` that exports `ontology/loadOntologyFiles`.

### Patch Changes

- [#309](https://github.com/linked-fw/cli/pull/309) [`58fd31e`](https://github.com/linked-fw/cli/commit/58fd31eed0b621bf96ba9a3471b37f58715652e9) Thanks [@flyon](https://github.com/flyon)! - The build's dependency check no longer reports a package's own name (imported from its tests, for example) as a missing dependency.

## 1.53.0

### Minor Changes

- [#307](https://github.com/linked-fw/cli/pull/307) [`d769c01`](https://github.com/linked-fw/cli/commit/d769c0125144b600174cb1168961236cccbfb4c7) Thanks [@flyon](https://github.com/flyon)! - `linked branch status` and `linked branch start` manage one integration branch across an app and its `packages-local/` checkouts. `status` shows per repo the branch, its target, dirty, ahead/behind the target and the integration branch, and flags a repo on neither as `off-branch`. `start <name> --target <b> [packages...]` switches the app root and the named checkouts, creating the branch from the target where needed, and records the target. It refuses, switching nothing, on a dirty tree, a target missing where the branch has to be created, a name equal to the target or containing `--`, or a branch another worktree has checked out; a switch that fails partway puts the repos already switched back (a created branch that moved or was forked from since is kept, and its sha printed).

- [#307](https://github.com/linked-fw/cli/pull/307) [`a78c520`](https://github.com/linked-fw/cli/commit/a78c52024e952a46260e32ecfd00d15dae4b313f) Thanks [@flyon](https://github.com/flyon)! - `linked doctor resolve [--json]` shows where Vite and Node resolve each `@_linked` package. A package Vite takes from another directory than Node is flagged `overlay`, or `two-copies` when Node also loads it during `linked start` (`@_linked/cli` and the `@_linked/*` packages the app's `vite.config` imports); it exits 1 on `two-copies`.

- [#307](https://github.com/linked-fw/cli/pull/307) [`e2ed539`](https://github.com/linked-fw/cli/commit/e2ed5394371c4eec8dc7a88ada7d13379df8c615) Thanks [@flyon](https://github.com/flyon)! - `linked release plan [--json]` shows, per repo on the integration branch in dependency order (the app last), the commits, reports (with their `## PR` section) and changesets the target lacks, the release PRs (head `<integration>--*`) in stack order with their state, and the next action. It warns when a changesets repo adds no changeset (merging would not publish) and when `origin/<target>` has commits the local target lacks; it compares against the local targets and never fetches.

- [#307](https://github.com/linked-fw/cli/pull/307) [`ee341a8`](https://github.com/linked-fw/cli/commit/ee341a85629f0099e7f2e55dc0fc26dee0c232f5) Thanks [@flyon](https://github.com/flyon)! - `@_linked/cli/integration/repos`: the repo model behind `linked branch`, `linked worktree` and `linked release` — an app's checkouts (`listRepos`), the target recorded per integration branch (`getTarget`, `setTarget`, git config `branch.<name>.linked-target`), `aheadBehind`, `integrationOf` and `agentBranch` (`<integration>--<agent>`).

- [#307](https://github.com/linked-fw/cli/pull/307) [`6bd82cd`](https://github.com/linked-fw/cli/commit/6bd82cd8807e429bf85c80a5bb8de052206694ba) Thanks [@flyon](https://github.com/flyon)! - `linked worktree add|list|remove`: an agent's worktree of the app on `<base>--<agent>`, with a nested worktree of each package it changes, sharing the main checkout's install.

  - `add <agent> [--with pkgs] [--app-detached] [--port] [--dataset] [--dir]` symlinks `node_modules` (also each package's nested one) and the gitignored `.env*` files (to their real path, never private keys), switches a `--with` checkout that is not on the base onto it, and prints the start command with paths quoted. Every precondition is checked before anything changes (including the agent name, and `--with` for `--app-detached`); a later failure undoes what the run created, never removes a directory it did not create, and keeps a base branch another agent moved or forked from.
  - `list [--all] [--json]` shows the agent worktrees and whether each branch has landed; `--all` adds every other worktree.
  - `remove <agent> [--force] [--delete-unlanded] [--dir]` finds the worktree by its agent branch (a detached one by its package worktrees) and refuses while a branch has not landed or a worktree has changes. `--force` removes it anyway and keeps unlanded branches, printing their sha; `--delete-unlanded` deletes them. When `git worktree remove` fails, the worktree's links are put back.

### Patch Changes

- [#307](https://github.com/linked-fw/cli/pull/307) [`ee000d5`](https://github.com/linked-fw/cli/commit/ee000d5125e4ca327f23c20e39e7cc7720913b43) Thanks [@flyon](https://github.com/flyon)! - The git hooks no longer run `npm install` in a worktree whose `node_modules` is a symlink: it would rewrite the main checkout's install.

- [#307](https://github.com/linked-fw/cli/pull/307) [`9674682`](https://github.com/linked-fw/cli/commit/967468276246289d1306908e0c8fb7198664b7d5) Thanks [@flyon](https://github.com/flyon)! - The dev server no longer loads a second copy of `@_linked/cli`. Vite's SSR runner never bundles it, even when the CLI is a source workspace: its imports go to Node, which resolves them to the `lib/` files the running CLI already loaded.

- [#307](https://github.com/linked-fw/cli/pull/307) [`a0c86ce`](https://github.com/linked-fw/cli/commit/a0c86ce01c72ed26a4b902e62e3e34f6d90b18f0) Thanks [@flyon](https://github.com/flyon)! - `linked localize` and `linked delocalize` refuse (exit 6) in a worktree whose `node_modules` is a symlink, where their install would rewrite the main checkout's, and name the checkout to run them in; `--list` still works there. `linked doctor` is no longer reported as a rename of `app-doctor`.

- [#307](https://github.com/linked-fw/cli/pull/307) [`a285454`](https://github.com/linked-fw/cli/commit/a285454854a5cb09813ff03e7cfc654c609c4d02) Thanks [@flyon](https://github.com/flyon)! - `linked start` works from a git worktree whose `node_modules` is a symlink: Vite gets its own cache dir (`.vite-cache/` in the app root) instead of re-optimizing the main checkout's, and the drift check no longer reports every localized package as gone.

## 1.52.2

### Patch Changes

- [#305](https://github.com/linked-fw/cli/pull/305) [`60afe3b`](https://github.com/linked-fw/cli/commit/60afe3bd0970fed870289665771247307ab21432) Thanks [@flyon](https://github.com/flyon)! - `linked start` no longer lets Vite restart its dev server when `.env` (or another env file, or `vite.config.*`) changes. The restart closed the SSR module runner the backend was loaded by, so every later `import()` in it failed with "Vite module runner has been closed." — `POST /admin/sync-shapes` among them — until the app was restarted. A change to those files now takes effect at the next `linked start`; a restart that happens regardless logs that the process must be restarted.

## 1.52.1

### Patch Changes

- [#302](https://github.com/linked-fw/cli/pull/302) [`21e1f81`](https://github.com/linked-fw/cli/commit/21e1f8118e488012020d834daa449ba41c750300) Thanks [@flyon](https://github.com/flyon)! - `linked start`: the `o<enter>` hint and action open the URL the server listens on (`PORT`), not the configured default port.

## 1.52.0

### Minor Changes

- [#297](https://github.com/linked-fw/cli/pull/297) [`686a571`](https://github.com/linked-fw/cli/commit/686a57155bb7c7681208835918eea946ef822548) Thanks [@flyon](https://github.com/flyon)! - `build-app` and `publish-app` load only the app's `linked.backend.files.{ts,js}` to find the `appAssets` store when the app has one, so a build no longer builds the dataset stores or needs the data server or Fuseki. An app without the file loads the whole storage file as before. The app template ships the file (app-template#34).

## 1.51.2

### Patch Changes

- [#295](https://github.com/linked-fw/cli/pull/295) [`9892459`](https://github.com/linked-fw/cli/commit/98924590667ad680ef660813f35f7ea45ee9d1bc) Thanks [@flyon](https://github.com/flyon)! - React Native template: the example screen can add, edit and delete a Person again. `services/api` now attaches the web app-template's example access rule to its `appData` store (`withAccess`, `services/api/src/exampleAccess.ts`): anonymous reads of `Person` in every environment, anonymous writes of `Person` only under `NODE_ENV=development`, and a session for everything else. A new integration test starts a second API with `NODE_ENV=production` and checks that it refuses anonymous create, update and delete with 401.

## 1.51.1

### Patch Changes

- [#291](https://github.com/linked-fw/cli/pull/291) [`00c229f`](https://github.com/linked-fw/cli/commit/00c229fa736d33d531eb6b14cf285b970a85ca7f) Thanks [@flyon](https://github.com/flyon)! - Dev: relative imports inside an installed linked package that ships `src/` (e.g. `@_linked/shape-ui`) now resolve through the CLI, so the browser loads each of its modules once. Before, Vite gave a `.tsx` module `?v=<hash>` when a `.ts` file imported it and none when a `.tsx` file did, which loaded shape-ui's `hostContext.tsx` (and its React context) twice.

## 1.51.0

### Minor Changes

- [#288](https://github.com/linked-fw/cli/pull/288) [`325b0bc`](https://github.com/linked-fw/cli/commit/325b0bc102db058926dd6b975a4aa29e744294df) Thanks [@flyon](https://github.com/flyon)! - Dev SSR bundles every `@_linked` package but core and the CLI in a standalone app. `linked start` in an app without workspaces now sets `ssr.noExternal` to `/^@_linked\/(?!(core|cli)$)/` (exported as `STANDALONE_SSR_BUNDLED`), so Vite's SSR runner evaluates each framework package once. Before, only `server`, `server-utils` and `react` were bundled, and an external package (`schema`, `primitives`, `auth`, `fuseki`) importing one of them loaded a second Node copy: a fresh template app had 8 to 13 files flagged by the dual-copy guard, now none. Workspace mode and release builds keep their lists. An app needs `@_linked/core` 2.34.0 or later, whose `loadStores` imports stores through `linked start`'s loader; with an older core a store named in the datasets file (such as `FusekiStore`) is loaded by Node next to the runner's copy, and the guard reports it.

## 1.50.0

### Minor Changes

- [#286](https://github.com/linked-fw/cli/pull/286) [`4d73f06`](https://github.com/linked-fw/cli/commit/4d73f0686b2d08f081bbdb387dc128627f8f9099) Thanks [@flyon](https://github.com/flyon)! - `linked start` warns when Node loads a file of a `@_linked/*` package the Vite SSR runner bundles, which leaves the app with two copies of that module (classes fail `instanceof`, module state exists twice). It prints one status line per boot (`[linked] dual-copy guard: on`, or `off` with the reason) and one `[linked] TWO COPIES: Node loaded <package>/<file> (imported as "<specifier>" from <importer>) …` line per file, once per process. Files in `node_modules` and in localized checkouts or workspaces (matched by their `package.json` name) both count; `@_linked/cli` is never reported. It only warns. `LINKED_DUAL_COPY_GUARD=0` turns it off; on a Node without `module.registerHooks` (before 22.15 / 23.5) it is off and says so.

## 1.49.0

### Minor Changes

- [#284](https://github.com/linked-fw/cli/pull/284) [`943c2f5`](https://github.com/linked-fw/cli/commit/943c2f5c65b427f2c1ffe46ea863ab9acb867392) Thanks [@flyon](https://github.com/flyon)! - `linked start` installs a module loader for core's `loadStores` (`globalThis[Symbol.for('@_linked/core:importModule')]`). A store named in `linked.backend.datasets.json` whose package the Vite SSR runner bundles (`@_linked/server/shapes/quadstores/RemoteDataset`) is loaded through `vite.ssrLoadModule`; any other (`@_linked/fuseki/shapes/FusekiStore`) through Node, at the file Vite's SSR resolver returns. Each store then comes from the same copy of its package as the app's own import, so `instanceof RemoteDataset` and `instanceof RemoteDatasetUnreachableError` hold in dev. A core that does not read the loader ignores it.

## 1.48.2

### Patch Changes

- [#280](https://github.com/linked-fw/cli/pull/280) [`18ce419`](https://github.com/linked-fw/cli/commit/18ce41955a404475ff1326934426c021757a1a86) Thanks [@flyon](https://github.com/flyon)! - `create-app --template react-native`: the template moves to `@_linked/server` 3.0.0. `apps/mobile` sends its queries through `RemoteDataset` (`@_linked/server/shapes/quadstores/RemoteDataset`, the renamed `BackendAPIStore`) in its no-`url` form, so the API URL is still resolved once in `src/shell/env.ts` and reaches the API through `SITE_ROOT`. `services/api` pins the same server release and `@_linked/s3` 1.6.3, which no longer depends on `@_linked/server` 2, so the install has one server copy.

## 1.48.1

### Patch Changes

- [#277](https://github.com/linked-fw/cli/pull/277) [`d9ade60`](https://github.com/linked-fw/cli/commit/d9ade60c694f5a842216ffde985854dec5623900) Thanks [@flyon](https://github.com/flyon)! - The linked package sort no longer counts devDependencies, so `@_linked/core` (which has the cli as a devDependency) and `@_linked/cli` are no longer read as a cycle, and "Could not sort lincd packages, circular dependencies?" is no longer printed for them.

## 1.48.0

### Minor Changes

- [#275](https://github.com/linked-fw/cli/pull/275) [`32b2b70`](https://github.com/linked-fw/cli/commit/32b2b70ce5c693b68da0c0ebd7e82daeb5319e3f) Thanks [@flyon](https://github.com/flyon)! - New `buildPackageFiles(packageName, kind, {uriBase?, baseUri?, dependencies?})` in `@_linked/cli/utils/packageFiles`: the files `linked create-package --kind ontology|assets` produces, as package-relative path → content, without writing, prompting or installing. Dotfiles come under their real names (`.gitignore`, `.npmignore`), `baseUri` is declared as a literal in `src/package.ts`, and `dependencies` are merged into the template's `package.json`. `create-package` now writes exactly what it returns, so its output is unchanged.

## 1.47.3

### Patch Changes

- [#272](https://github.com/linked-fw/cli/pull/272) [`a00de99`](https://github.com/linked-fw/cli/commit/a00de99d20d6f96042a9c375e4146862eeb3d31c) Thanks [@flyon](https://github.com/flyon)! - `createViteConfig` now keeps the app's installed linked packages out of Vite's dependency pre-bundler in every dev mode, not only in standalone apps. An app with source workspaces (its own `packages/*-ont`) still installs the framework from npm; pre-bundling it duplicated `@_linked/core` per chunk and renamed shape classes (`Person` → `Person3`), so the server rejected every query with "Cannot resolve shape". The optimizer also runs esbuild with `keepNames: true` as a second guard.

## 1.47.2

### Patch Changes

- [#270](https://github.com/linked-fw/cli/pull/270) [`18eadff`](https://github.com/linked-fw/cli/commit/18eadff4a8126cf71758a34cddd6f003f87aab35) Thanks [@flyon](https://github.com/flyon)! - `linked localize` now builds each new checkout with its own `npm run build` when its package.json has a `build` script, and builds nothing otherwise. Localizing an app no longer fails with "is a linkedApp, not a linkedPackage": an app's `build` script runs `linked build-app`.

## 1.47.1

### Patch Changes

- [#268](https://github.com/linked-fw/cli/pull/268) [`f4db679`](https://github.com/linked-fw/cli/commit/f4db679591afc51ba5f4a8313d37580c18ee62d9) Thanks [@flyon](https://github.com/flyon)! - `linked localize`, `--list` and `delocalize` no longer warn about a leftover `local-packages.json`. The file was never read by the workspace-based localize; delete it if one is still around. `docs/localize.md` drops its one-time migration section.

## 1.47.0

### Minor Changes

- [#265](https://github.com/linked-fw/cli/pull/265) [`2185964`](https://github.com/linked-fw/cli/commit/2185964a8ddbe910812ff0b1bf6dbae76ec82e47) Thanks [@flyon](https://github.com/flyon)! - `linked localize` now builds on npm workspaces. A checkout in `packages-local/` is a workspace
  member through the app's `"packages-local/*"` glob, so npm links it and dedupes everything below
  it; nothing is installed inside a checkout, pruned or symlinked by hand any more. A lock-at-rest
  hook keeps the committed `package-lock.json` clean while checkouts are linked, git hooks stop a
  leaked lockfile from being committed, and a drift report says when the linked tree is not what
  the app declares. The full guide is `docs/localize.md`.

  **To adopt it**

  1. Update `@_linked/cli`.
  2. Run `npx linked localize <pkg>` once. Its first run sets the app up and prints what changed:
     `"packages-local/*"` in `workspaces`, `postinstall` and `dependencies` scripts that run the
     lock-at-rest hook, `packages-local/` and `.packages-local.parked/` in `.gitignore`, and the
     matching `package-lock.json`. Commit exactly those three files (`package.json`,
     `package-lock.json`, `.gitignore`); `git status` shows nothing else. An app that already has the
     earlier unguarded hook command is upgraded in place.
  3. Remove `linked localize --ensure` from `pre*` scripts and `--relink` from `postinstall` (the
     set-up replaces it).
  4. Migrating checkouts made by the old localize: delete `local-packages.json` and each checkout's
     own `node_modules`, then take them all in with one `npx linked localize <names…> --adopt`. See
     "Migrating from the old localize" in `docs/localize.md`.

  The hook scripts run through a guard that does nothing where the cli is not installed, so
  `npm ci --omit=dev` (Docker, production) is unaffected. `npm ci` itself refuses while checkouts are
  present; use `npm install` then.

  **Commands and flags**

  - **Changed:** `linked delocalize [names…]` (no names: every checkout) now parks checkouts in
    `.packages-local.parked/` and reinstalls the registry copies itself;
    `linked localize <name>` or the new `linked localize --parked` takes them back. `--purge`
    deletes instead, and refuses unless the work is saved elsewhere: uncommitted changes, commits no
    remote has (on any branch or a detached `HEAD`), a stash, a checkout without `.git` or any
    failing git call all refuse; `--force` overrides.
  - **New:** `--subdir` clones a monorepo whole into `packages-local/.repos/` and links the package
    inside it.
  - **New:** `linked localize --list --check` prints only the drift and exits 1 when there is any,
    for CI.
  - **Removed:** `--reinstall`, `--no-prune` and `localize --force`, with pruning and the Vite dedupe
    localize used to derive. `--dir` accepts only `packages-local` (exit 2 otherwise).
  - **Deprecated:** `--relink` and `--ensure` do nothing and exit 0, so existing scripts keep
    installing. Remove them.
  - `local-packages.json` is no longer read; the record is the directories in `packages-local/`.
  - Every command acts on the app root: the nearest directory whose `package.json` has `workspaces`,
    climbing further only through ancestors whose globs match it. They work from inside a member, and
    a git worktree nested in the app stays its own app.

  **Exit codes.** 1: `--list --check` found drift. 2: bad command line. 6: any guard refusal,
  including a refused `--purge` (was 5) and an `overrides` key naming a localized package (npm
  refuses those with `EOVERRIDE`; localize names the key and changes nothing). 7: `npm install` at
  the app root failed. 3 (unusable record file) and 8 (manifests changed during the run) are retired
  and not reused.

  **Git hooks.** localize writes `pre-commit` (refuses a staged `package.json` or
  `package-lock.json` that lists a checkout, and refuses when git cannot show what is staged) and
  `post-merge`/`post-checkout` (`npm install` when the dependency manifests changed; nothing in a
  work tree without checkouts). They work for an app below the git top level and in linked
  worktrees (which share them; localize says so). Under `core.hooksPath` (husky) nothing is written:
  localize prints the one line to add to each hook, which refuses wherever in the file it sits. A
  hook file you wrote is left alone. A clone that has checkouts but no hooks gets a one-line notice
  from lock-at-rest naming the command that writes them.

  **Lock-at-rest.** After every install it restores the committed (or deliberately staged)
  `package-lock.json`. While `package.json` differs from `HEAD` it leaves the lockfile alone and
  warns that it must not be committed: change dependencies with `linked delocalize` first.

  **Drift.** Reported by `--list`, by lock-at-rest after an install that changed the tree, and
  before `start`, `script`, `call` and `build-all`: a range a checkout misses, a second copy of a
  localized package, a nested copy of `@_linked/core`, `@_linked/react` or `@_linked/server-utils`,
  and a checkout npm installed that is gone. It only reports, except under `--list --check`.

  **`build-all`** builds the cli's own dependencies (a localized `@_linked/core`) first, then the
  cli alone, then the rest; a localized cli builds with its own `npm run build`.

  **Windows (written for it, not yet run there).** `npm`, `npx` and `.bin` shims start through one
  helper (`node npm-cli.js` when npm started the cli, else the `.cmd` through `cmd.exe` with every
  argument quoted), in the commands and in the `post-merge`/`post-checkout` hook. `--subdir` links
  are junctions; files are imported by `file:` URL; POSIX-only shell use (`cd <dir> &&` chains,
  `/dev/tty`, single-quoted strings, `chmod` in the cli's own build) is gone; edited
  `package.json`, `.gitignore`, `.npmrc` and source files keep CRLF. README "Windows" lists what is
  left.

  **Removed deep imports** (reachable before through the `@_linked/cli/*` subpath exports; no known
  consumer):

  - `vite-config`: `localizedDedupe`;
  - `utils/createPackageLocation`: `ensureRelinkPostinstall`, `ensureRelinkHooks`, `RELINK_COMMAND`;
  - `installed-packages`: `readInstalledPkgSync`;
  - `lifecycle`: `BuildToolOrder.buildToolFirst` (the type now has `pre` and `start`);
  - `commands/localize`: `pruneOptions`;
  - `localize/index`: `relink`, `pruneProvided`, `shouldPrune`, `providedPackages`, `ensure`,
    `reinstall`, `checkOneCopy`, `readManifest`, `writeManifest`, `manifestPath`,
    `MANIFEST_FILENAME`, `SCHEMA_VERSION`, `DEFAULT_DIR`, `EXIT_BAD_FILE`, `EXIT_MANIFEST_DIRTY`, and
    the types `Manifest`, `ManifestEntry`, `PruneOptions`, `PruneScope`, `Provided`, `ProvidedSkip`
    (`satisfies` stays, now drift's range check);
  - `localize/localize`: `forEachName`, `installLinkAndRecord`, `guardForeignLink`, `declaredRange`,
    `assertManifestsUntouched`, and the types `OneName`, `OneResult`;
  - `localize/fsops`: `linkTarget`, `writeLink`, `scanLinks`, `MANIFEST_FILES`,
    `snapshotManifests`, `diffManifests`, `isGitCheckout`;
  - `localize/errors`: `EXIT_BAD_FILE`, `EXIT_MANIFEST_DIRTY`;
  - whole modules: `localized-dedupe`, `utils/relinkHooks`, `localize/prune`, `localize/ensure`,
    `localize/relink`, `localize/provided`, `localize/manifest`, `localize/one-copy-hook`.

## 1.46.2

### Patch Changes

- [#262](https://github.com/linked-fw/cli/pull/262) [`e6b2a18`](https://github.com/linked-fw/cli/commit/e6b2a18506dc3fceaa8381bff21fdd5774bf6fee) Thanks [@flyon](https://github.com/flyon)! - `linked localize`'s prune no longer removes a checkout's own copy of a package that ships its own types while the checkout also holds an `@types/` stub for it. With the copy gone, TypeScript resolved the package to that stub instead of the app's copy — measured as `@_linked/cli`'s own build failing with `TS2724 '"minimatch"' has no exported member named 'minimatch'` once the app's `minimatch` moved into the checkout's range while the checkout kept `@types/minimatch@3` (depcheck → multimatch). The copy is kept and reported (`linked localize --list` names the stub), and a checkout an earlier prune left in that state counts as missing the package, so `--relink` reinstalls it.

## 1.46.1

### Patch Changes

- [#260](https://github.com/linked-fw/cli/pull/260) [`011395a`](https://github.com/linked-fw/cli/commit/011395a668641ea9fa41d80802eca1b156fe114f) Thanks [@flyon](https://github.com/flyon)! - `linked build-all` now builds `@_linked/cli` first and alone when it is one of the packages to build (a localized checkout). Every other package's build runs `linked build` from that checkout's `lib/`, so building it in parallel with them pulled `lib/` out from under their builds (`ENOENT …/lib/esm/installed-packages.js`) and left their dependents unbuilt, and anything built before it used a stale cli. If the cli fails to build, `build-all` now stops with a clear message instead of building the rest with a broken cli. `--from` a later package skips the cli as before; `--from @_linked/cli` builds it and then everything; `--sync` is unaffected.

- [#260](https://github.com/linked-fw/cli/pull/260) [`8e2e54a`](https://github.com/linked-fw/cli/commit/8e2e54ab03319c74d4382944eeeca048c272d242) Thanks [@flyon](https://github.com/flyon)! - `linked build-all`'s end-of-run summary now shows, under each package that failed to build, a short excerpt of why: the lines of its output that look like errors (`error TS…` with file and line, `Error: …` with its first stack frame, `npm ERR!` lines that say something), without npm's lifecycle boilerplate, de-duplicated, truncated and capped at 8 lines, falling back to the last lines of output when nothing looks like an error. The full output is still printed inline when the failure happens; the excerpt makes the cause visible at the end without scrolling back through the interleaved parallel builds.

## 1.46.0

### Minor Changes

- [#250](https://github.com/linked-fw/cli/pull/250) [`293c265`](https://github.com/linked-fw/cli/commit/293c265b166a99ca5ebf3ed6d5cc966cd35ca4e0) Thanks [@flyon](https://github.com/flyon)! - `linked create-app --template react-native` now scaffolds an app on `@_linked/react` 2 and the framework releases built on it: `@_linked/react` 2.0.1 (was 1.6.4), `@_linked/schema` 1.5.0 (was 1.4.0), `@_linked/core` 2.28.1 (was 2.26.0; React 2 needs `^2.27.0`), `@_linked/server` 2.24.8, `@_linked/server-utils` 1.12.3, `@_linked/fuseki` 3.4.2, `@_linked/s3` 1.6.2 and `@_linked/cli` 1.45.6. The pins stay exact. `npm ls @_linked/react --all` in a new app shows only 2.0.1; before, `@_linked/primitives` 1.8.0 (through `@_linked/schema`) installed a second copy, 2.0.1, next to the app's 1.6.4.

  A new app also has one React again. `@_linked/server` 2.24.5 and later take `react` and `react-dom` as peers, and npm resolved the peers of hoisted packages to the newest React (19.3.0) at the root, nesting the app's 19.2.3 under `apps/mobile`, so `npm run check:react` failed and `@_linked/react` loaded a different React from the app. The root `package.json` now pins `react` 19.2.3, `services/api` pins `react` next to its `react-dom`, and `apps/mobile` pins `react-dom` 19.2.3 (without it, `npm install` failed with `ERESOLVE`: `react-dom@19.3.0` wants `react@^19.3.0`).

  With React 2, mounted components refetch after a mutation and identical queries share one request. The template's `nativeDefaults` test gives its loading and error cases a subject each, because the error case otherwise joined the loading case's request, which never settles. Existing apps are not changed.

  Minor rather than patch: the CLI's commands do not change, but a newly generated app runs on a new major of `@_linked/react`, with its reactive refetching.

## 1.45.6

### Patch Changes

- [#245](https://github.com/linked-fw/cli/pull/245) [`85edc51`](https://github.com/linked-fw/cli/commit/85edc51e0a47b23d5c785ff4e2a16b2018b0ae4a) Thanks [@flyon](https://github.com/flyon)! - `linked build-all` keeps building after a failure. A package whose build fails no longer stops the run when other packages depend on it: its dependents (direct and transitive) are skipped and reported as "not built because <package> failed", every package that does not depend on it is still built, and the run ends with one summary listing what was built, what failed and what was not built, then exits 1. A run where everything builds still exits 0. A dependency cycle that leaves packages unbuilt now also exits 1.

- [#245](https://github.com/linked-fw/cli/pull/245) [`a7a6a29`](https://github.com/linked-fw/cli/commit/a7a6a291dda37f66659265e72b42334e25a72937) Thanks [@flyon](https://github.com/flyon)! - `linked create-package` now scaffolds `"build": "linked build"`, so a new package builds with the CLI's own pipeline (ESM compile, asset copy, import specifier rewrite and shape checks) instead of a hand-written `tsc` and copy chain. The template drops the `build-esm` and `copy-to-lib` scripts and the `rimraf` and `copyfiles` devDependencies, and requires `@_linked/cli` `^1.45.0`. Existing packages are not changed.

## 1.45.5

### Patch Changes

- [#243](https://github.com/linked-fw/cli/pull/243) [`8b31574`](https://github.com/linked-fw/cli/commit/8b315745bd10a8ff6be43103756fd12e664ff59a) Thanks [@flyon](https://github.com/flyon)! - A localized checkout's install (`linked localize`, `--relink`, `--reinstall`) now passes `--include=dev`. It runs from the app's npm lifecycle hooks, which inherit the outer command's config as `npm_config_*`, so `npm install --omit=dev` at the app root used to make the checkout skip its devDependencies and stop building.

## 1.45.4

### Patch Changes

- [#239](https://github.com/linked-fw/cli/pull/239) [`09e7fc7`](https://github.com/linked-fw/cli/commit/09e7fc73b5812d38a9803670abca9aa08860b324) Thanks [@flyon](https://github.com/flyon)! - `linked build-all` reports a failing package and exits non-zero. Previously, when a package's own `build` script exited non-zero, `build-all` counted the package as built, printed it under "Successfully built" and exited 0. It now prints the package's build output, lists it under "Failed to build" and exits 1, including when the failed package has no dependents or is the last one left.

## 1.45.3

### Patch Changes

- [#132](https://github.com/linked-fw/cli/pull/132) [`283e7ad`](https://github.com/linked-fw/cli/commit/283e7adfaa9f10bbf6c1d4ca90a9b708542c576b) Thanks [@abdipramana](https://github.com/abdipramana)! - Preserve validated release object paths exactly when publishing app artifacts, preventing file-store sanitization from breaking the URLs embedded in production bundles.

## 1.45.2

### Patch Changes

- [#214](https://github.com/linked-fw/cli/pull/214) [`684cd26`](https://github.com/linked-fw/cli/commit/684cd26d626e63b42bd1b4b5aff0f35955cdc47e) Thanks [@carlenmy](https://github.com/carlenmy)! - The Node CSS loader now names package stylesheets in the mode the app actually runs in. It runs on Node's module-hooks thread, which copies `process.env` when `launch.js` registers it, before the CLI loads the app's `.env`. So a `NODE_ENV=development` that came only from `.env` (or `.env-cmdrc.json`) never reached it, and externalised packages such as `@_linked/primitives` were server-rendered with production class names while the dev client used dev names, which caused a hydration mismatch. `launch.js` now resolves the mode before registering the hooks (shell, then `.env`, then the `.env-cmdrc.json` profile, then `development` for `linked start`) and passes it to the loader through `register(url, {data})`. Production naming is unchanged.

## 1.45.1

### Patch Changes

- [#236](https://github.com/linked-fw/cli/pull/236) [`275c719`](https://github.com/linked-fw/cli/commit/275c719dc32985146299971803396f4755a8cf8c) Thanks [@flyon](https://github.com/flyon)! - `linked localize` no longer leaves a `package-lock.json` diff in the checkouts it reinstalls. Every install it runs inside a checkout (localize, `--adopt`, `--relink`'s reinstall, `--reinstall`) is now `npm install --no-save`: it installs what the checkout's committed lockfile says and writes neither its `package.json` nor its `package-lock.json`. A plain `npm install` rewrote the lockfile in the dialect of whichever npm was first on PATH — Node 22's bundled npm 10.9.9 dropped every `"libc"` field an npm 12 lockfile records — and synced any lockfile header a release had bumped. To change a checkout's dependencies, run `npm install <dep>` inside it on purpose.

## 1.45.0

### Minor Changes

- [#234](https://github.com/linked-fw/cli/pull/234) [`8e9ee5a`](https://github.com/linked-fw/cli/commit/8e9ee5a6e9e8c20fd9245932a42a40d405bff15e) Thanks [@flyon](https://github.com/flyon)! - `linked create-package` scaffolds an ontology package, an asset package or both; a new app is not a package.

  - **Two kinds of package.** An ontology package `<name>-ont` holds exactly one ontology (`src/ontologies/<name>.ts` and its register sibling) and no shapes, components or backend. Its ontology slug is `<name>`, without `-ont`, so its terms mint `https://linked.cm/ont/<name>/{Term}` (or `<uri_base>{Term}` when a namespace is given). An asset package `<name>-assets` holds shapes, components and a backend (`src/shapes`, `src/backend.ts`, the barrels) and no ontology. Both are ordinary linked packages (`linkedPackage: true`).
  - **`linked create-ont-package <name>`** and **`linked create-asset-package <name>`** create one kind each. **`linked create-package <name>`** asks which on a terminal; `--kind ontology|assets|both` answers it, and `both` creates the pair. Without a terminal and without `--kind` it exits 1 and names the flag, as `--location` does. `--kind both` refuses `--remote`: one repository cannot hold two packages. `--location`, `--remote` and `--push` work for all three commands, and `--skip-install` writes the files only.
  - **With `--kind both --location packages` the asset package depends on the ontology package:** a regular `dependencies` entry `"<name>-ont": "^<its version>"`, as the host app's project scaffold writes, which npm workspaces link locally. With `packages-local` or outside an app it gets no such entry (`npm install` would fail with E404 on the unpublished `-ont` package); one line says to run `npm install <name>-ont` once it is published. A package created on its own gets no such entry.
  - **The suffix is never doubled:** `create-ont-package foo-ont` creates `foo-ont`, and `@acme/foo` becomes `@acme/foo-ont`.
  - **`linked create-app` no longer rewrites `src/package.ts`.** A new app is a `linkedApp`, not a linked package: its root registers no package, so `create-app` stamps `package.json`, the env files and the process names and leaves `src/` alone.
  - **Every created package has `"linkedPackage": true`.**
  - **A package created inside an app is minted under the app's root:** `linkedPackage(name, {baseUri})`, and an ontology package's namespace is `{baseUri}ont/<name>/`. The root comes from `--base-uri <uri>`, else `LINKED_BASE_URI` in the shell, else the app's `.env.local`, else its `.env`. A malformed root is refused before anything is written. With no root the package declares none and mints under `https://linked.cm/`, the normal default; that is no warning, one informational line says so: `Shapes and terms in <package> mint under https://linked.cm/. They resolve once the package is published (npx linked publish, coming soon).`
  - **`create-shape`, `create-component`, `create-set-component` and `create-ontology` refuse where there is no `src/package.ts`** (a new app root has none) with `run this inside a package (packages/<name>)`, instead of writing a file whose `../package.js` import cannot resolve. An app with its own root `src/package.ts` is served as before.
  - **The `create-shape` template compiles:** it imported `NamedNode` from `@_linked/core`, which core does not export (TS2305). It is the getter-only shape form now.
  - The templates moved with the kinds: `defaults/package/` is the asset package, whose manifest, tsconfigs, dotfiles and `src/package.ts` every kind shares, and `defaults/package-ontology/` holds the example ontology. The template files a host app reads from `defaults/package/` (`package.json`, the tsconfigs, `src/shapes/index.ts`, `src/backend.ts`) are where they were.
  - `create-component` and `create-set-component` resolve their templates from the built CLI again (they looked one directory too high).

- [#234](https://github.com/linked-fw/cli/pull/234) [`362f890`](https://github.com/linked-fw/cli/commit/362f890941c973d257bcbd1218f0b78ffcf3ea23) Thanks [@flyon](https://github.com/flyon)! - Apps now get a `dependencies` relink hook next to `postinstall`, so `npm update`, `npm install <pkg>`, `npm uninstall` and `npm dedupe` keep localized links. npm runs a root `postinstall` only on a bare `npm install` / `npm ci`, but runs a root `dependencies` script after any command that changes `node_modules`. `linked create-package` sets up both scripts, and `linked localize` / `--adopt` add whichever is missing when they record a package (an existing script is kept and the command appended with `&&`; a script that already relinks, including the old `linked-localize --relink` spelling, is left alone).

## 1.44.1

### Patch Changes

- [#232](https://github.com/linked-fw/cli/pull/232) [`494a99c`](https://github.com/linked-fw/cli/commit/494a99c6fc0f1b6a2d5b3d2f9a2a01506b8f6793) Thanks [@flyon](https://github.com/flyon)! - `@types/node` is no longer installed into consumers. It was declared as a runtime dependency (`^20.12.7`), which forced a second, older copy of the Node typings into every project that installed the CLI — even ones that already declare a newer `@types/node`. It is now a development dependency of the CLI only (`^24.0.0`, matching the Node 24 runtime).

  Nothing the CLI scaffolds relies on it: the app, package and React Native templates each declare their own `@types/node`. If your project's `tsconfig.json` lists `"types": ["node"]` (or imports the CLI's Node-facing helpers such as `vite-config`, whose declarations use `NodeJS.ProcessEnv`) and does not declare `@types/node` itself, add it to your own `devDependencies`.

## 1.44.0

### Minor Changes

- [#228](https://github.com/linked-fw/cli/pull/228) [`9ce571f`](https://github.com/linked-fw/cli/commit/9ce571f92dcd48eed31af064f2fcff706fc66a93) Thanks [@flyon](https://github.com/flyon)! - `linked localize`: the one-copy check is cheap again, and pruning no longer breaks a checkout's own build.

  - **The run-time check (before `linked start`, `script`, `call`, `build-all`, and `linked localize --ensure`) is fast when copies are kept.** It now makes the same per-copy decision as pruning, without removing anything, and only prunes when that decision removes something. Candidates are looked up directly, and the ranges other installed packages ask are read from npm's hidden lockfile (`node_modules/.package-lock.json`) instead of walking each tree. Measured on an app with 21 localized checkouts and 54 kept copies: 6.6 s → about 40–50 ms. Its one line of output now goes to stderr.
  - **A copy is kept when removing it would change what its own dependencies resolve to.** If any of its `dependencies`, `peerDependencies` or `optionalDependencies` (or the `@types/` package TypeScript takes for one) resolves, from the copy's place in the checkout, to a different version than from the app's copy, the copy stays. Previously a checkout that kept React 18 for its own range could lose a renderer library to the app's copy, which then saw React 19's types, and the checkout's own `tsc` failed. If a checkout is in that state, `linked localize --reinstall <package>` restores it.
  - **Candidates are per checkout.** In checkout A, a candidate is a localized sibling, `react`/`react-dom`, or one of A's own runtime dependencies that the app provides. A devDependency of A is never removed just because another checkout depends on the same package at runtime.
  - **One command converges.** A prune repeats (at most 5 passes) until nothing more can go, so a second `--ensure` has nothing left to do.
  - **`--no-prune` is remembered.** Localizing or adopting with `--no-prune` records `"prune": false` on that entry in `local-packages.json` (an optional field, still schema version 1). From then on `--relink`, `--reinstall` and the run-time check leave that checkout's `node_modules` alone. Localizing it again without the flag turns pruning back on. `--ensure --no-prune` does nothing.
  - **`--ensure` takes no package names.** Given names, it exits 2 instead of silently ignoring them. Use `--reinstall <package>` for one checkout.
  - **Kept copies are summarised, one line per checkout** (`kept N own copies the app's cannot replace: react@18.3.1 (app 19.2.0), …`), instead of one warning per copy. `linked localize --list` now gives each kept copy's reason, shows `prune: off` for a `"prune": false` checkout, and counts kept copies in its summary.
  - The client dependency scan never lists `react-native` (added to its default deny list): a web build never loads it, and esbuild cannot parse its Flow source.

## 1.43.1

### Patch Changes

- [#225](https://github.com/linked-fw/cli/pull/225) [`1b8e157`](https://github.com/linked-fw/cli/commit/1b8e157a3d28e232f7fe4df4db6ac6a248f41f44) Thanks [@flyon](https://github.com/flyon)! - Packages created with `create-package` now publish only the files consumers need: the template's `package.json` has `"files": ["lib", "CHANGELOG.md"]`, so their tarballs no longer include `.github/`, `.changeset/`, tests or tsconfig files.

## 1.43.0

### Minor Changes

- [#224](https://github.com/linked-fw/cli/pull/224) [`51d38d1`](https://github.com/linked-fw/cli/commit/51d38d1392afd212e6c5b656d343a8f581cc42bf) Thanks [@flyon](https://github.com/flyon)! - `linked setup-publish` now also sets up what every linked-cm package needed by hand:

  - an `.npmrc` with `allow-remote=all` (npm 12 otherwise fails `npm install` with EALLOWREMOTE on bundled tarballs), plus `legacy-peer-deps=true` in linked-cm, whose CI installs that way. Keys the repo already sets are kept.
  - a `renovate.json` stub extending `<org>/renovate-config`, unless the repo already has a Renovate config.
  - `@changesets/cli` ^3 and `@changesets/changelog-github` ^1, the versions the fleet runs.

  The lockfile step now keeps the existing lockfile's resolutions and resolves under the repo's `.npmrc`, instead of re-resolving from scratch with `--legacy-peer-deps` everywhere.

## 1.42.0

### Minor Changes

- [#222](https://github.com/linked-fw/cli/pull/222) [`4f7ce0c`](https://github.com/linked-fw/cli/commit/4f7ce0ca420d585eb1e286281c122638362de2ae) Thanks [@flyon](https://github.com/flyon)! - Localize is now part of the cli. `linked localize` and `linked delocalize` no longer load the separate `@_linked/localize` package, which is no longer a dependency and will be deprecated in favour of `linked localize`; its `linked-localize` binary is not replaced. The guide is in `docs/localize.md`.

  New:

  - `linked localize --ensure` removes every localized checkout's own copy of a package the app provides and exits 0. It never runs npm and prints nothing when there is nothing to remove — for an app's npm `pre*` scripts.
  - `linked localize --reinstall <pkg>` runs `npm install` inside that package's checkout and then prunes it. Use it instead of a hand-run `npm install` in a checkout.
  - A run-time one-copy check before `linked start`, `linked script`, `linked call` and `linked build-all`: stat-only, it removes a checkout's own copy of what the app provides with one line of output.
  - `linked localize --list` shows directories in `packages-local/` that `local-packages.json` does not record, as `UNRECORDED` (they do not fail `--check`).

  One rule now says what the app provides: the localized packages, plus their runtime dependencies (`dependencies`, `peerDependencies`, `optionalDependencies`) that the app has at a version satisfying every localized range, plus `react` and `react-dom`. Pruning, the run-time check and Vite's `resolve.dedupe` all use it.

  Behaviour change: pruning now also removes a checkout's own copy of tooling or other runtime dependencies the app provides in range (for example `vite` or `typescript` declared in `dependencies`); the checkout resolves the app's copy instead. devDependencies are no longer candidates.

## 1.41.1

### Patch Changes

- [#220](https://github.com/linked-fw/cli/pull/220) [`e695372`](https://github.com/linked-fw/cli/commit/e695372eba7d3635643789fd5aff0ff05884ded1) Thanks [@flyon](https://github.com/flyon)! - Remove the unused `postcss`, `postcss-url` and `@tailwindcss/postcss` dependencies. Tailwind is compiled by `@tailwindcss/vite` (still a dependency), and Vite brings its own `postcss`.

## 1.41.0

### Minor Changes

- [#218](https://github.com/linked-fw/cli/pull/218) [`b8cdfbd`](https://github.com/linked-fw/cli/commit/b8cdfbd6b3312b81f1c913fbf12d7c7c4e50e1d2) Thanks [@flyon](https://github.com/flyon)! - `linked setup-publish` now writes `require-tests: true` into `pr.yml` when package.json has a `test` script, matching how every linked-cm package repo is set up. A package without one (a fresh `create-package` scaffold) still gets `false`, with a warning to flip it once a suite exists. Previously the stub always said `false`, so a package's tests could disappear without CI noticing.

## 1.40.1

### Patch Changes

- [#216](https://github.com/linked-fw/cli/pull/216) [`2f9a3b5`](https://github.com/linked-fw/cli/commit/2f9a3b5e668e638d94384f6996ba4336d28b60d8) Thanks [@flyon](https://github.com/flyon)! - Remove unused dependencies: express, open, postcss-import, postcss-nested, postcss-preset-env

## 1.40.0

### Minor Changes

- [#211](https://github.com/linked-fw/cli/pull/211) [`c268b22`](https://github.com/linked-fw/cli/commit/c268b22efc68384470e90dc391729dcf5911d185) Thanks [@flyon](https://github.com/flyon)! - `linked localize` now leaves one copy of each framework package. A checkout's install leaves its own `@_linked/core` (pinned by the checkout's lockfile, often older than the app's) and a registry copy of any localized sibling in its `node_modules`, and plain Node and `tsx` loaded those: measured with three localized linked packages, three cores in one process, and a localized package that never saw its localized sibling. `@_linked/localize` 0.3.0 removes a checkout's copies of what the app provides after every install and on every `--relink`; this CLI requires it and tells it what the app provides: the linked packages it has installed (by their `linkedPackage` flag, not their scope), `react` and `react-dom`. A copy is removed only when the app's version satisfies the checkout's range (a localized sibling always counts); otherwise it is kept, with a warning. Measured afterwards: one core in Node, `tsx` and Vite SSR, and every checkout still builds — `npx linked build` in a checkout runs the app's `linked` — and passes its tests. `--no-prune` turns it off.

### Patch Changes

- [#211](https://github.com/linked-fw/cli/pull/211) [`01d3dc0`](https://github.com/linked-fw/cli/commit/01d3dc02b68245b79e1bb2855e96f969d5942026) Thanks [@flyon](https://github.com/flyon)! - The dev resolver registers every localized package as source, including one that another localized package depends on. The dependency walk used to key "visited" on the package name and go depth-first, so reaching a checkout's own `node_modules` copy of a sibling (a lib-only registry install) first hid the app's localized checkout of that sibling: Vite served it from `lib/`, and the depending checkout's imports went to its nested copy. The walk is now breadth-first and keyed on the installed directory.

- [#211](https://github.com/linked-fw/cli/pull/211) [`c268b22`](https://github.com/linked-fw/cli/commit/c268b22efc68384470e90dc391729dcf5911d185) Thanks [@flyon](https://github.com/flyon)! - `createViteConfig` dedupes what localization can duplicate, in every mode: every localized package (from `local-packages.json`), every runtime dependency a localized checkout declares that the app has at a version satisfying that checkout's range, and `react`/`react-dom`. Before, it deduped only `@_linked/server-utils` and `@_linked/react`, and only in a standalone app, so an app with a localized package had Vite resolve `@_linked/core` from that checkout's own `node_modules`: its dev SSR backend loaded one core per copy (three, measured). A dependency whose range the app does not satisfy is left out and reported in the dev log, and so is a name a registry install nests its own copy of, because a dedupe hands every importer the app's copy without checking versions. A standalone app's `optimizeDeps.exclude` now picks linked packages by their `linkedPackage` flag rather than the `@_linked/` scope, and the legacy `lincd: true` flag is no longer read anywhere.

## 1.39.0

### Minor Changes

- [#199](https://github.com/linked-fw/cli/pull/199) [`dfdb1c5`](https://github.com/linked-fw/cli/commit/dfdb1c50547bab428540db149afb4b106c9f0c5c) Thanks [@flyon](https://github.com/flyon)! - `create-package` chooses where a package lives inside an app: `packages/` (part of the app's repository: a workspace member, added to its dependencies and installed at the app root) or `packages-local/` (its own git repository, under `linked localize`'s name for it, with `git init`, a first commit, an optional `--remote` and `--push`, then installed, built, linked and recorded by `linked localize --adopt`). Choose with `--location`, `--remote` and `--push`; with none of them you are asked, on a terminal only. An existing target folder is refused. Outside an app nothing changes.

  `linked localize --adopt` links a checkout already in `packages-local/` without cloning it, and `build-all` builds packages recorded in `local-packages.json` even when the app does not declare them yet. Needs `@_linked/localize` 0.2.0.

## 1.38.0

### Minor Changes

- [#202](https://github.com/linked-fw/cli/pull/202) [`a05333d`](https://github.com/linked-fw/cli/commit/a05333d7e3bc6b69878e07608eb5165d49437635) Thanks [@flyon](https://github.com/flyon)! - `create-package` and `create-ontology` scaffold new ontologies at `https://linked.cm/ont/{slug}/` instead of the legacy `http://lincd.org/ont/{name}/`, matching the first-party packages. The slug is derived the way core derives a package's publicSlug: the npm scope is dropped and the rest kebab-cased, so `linked create-package @_linked/foo` now gets `https://linked.cm/ont/foo/` (it used to get `http://lincd.org/ont/@_linked/foo/`). An explicit `uri_base` argument still wins, which is how a private package gets its workspace-scoped root (`https://{workspaceSlug}.example.org/ont/{slug}/`); a `uri_base` that already ends in `/` or `#` is no longer given a second `/`.

## 1.37.0

### Minor Changes

- [#200](https://github.com/linked-fw/cli/pull/200) [`807c593`](https://github.com/linked-fw/cli/commit/807c593526d6a5028a4f5cf7d9469065aa195ea1) Thanks [@flyon](https://github.com/flyon)! - An unknown command is now an error instead of an argument to `build`.

  `build` is still the default when no command is given (`linked`, `linked --silent`), but
  `linked doctor`, `linked yarn` or a typo no longer run a build with that word as its target.
  They print `Unknown command "<x>".`, a suggestion when one is close (`doctor` → `app-doctor`,
  `yarn` → removed, use npm, or the nearest command by edit distance) and
  `Run "linked help" for the list.`, and exit 1.

## 1.36.0

### Minor Changes

- [#196](https://github.com/linked-fw/cli/pull/196) [`dc311f2`](https://github.com/linked-fw/cli/commit/dc311f202784e93cf9357ec51e0c4497fa9cb521) Thanks [@flyon](https://github.com/flyon)! - **Renamed:** `linked doctor` is now `linked app-doctor` (no alias). It checks how an app uses
  linked packages, so run outside an app (no `vite.config.{ts,js,mjs}`) it now says so and exits 1,
  instead of reporting "0 warnings" for a directory it never checked.

  **Removed:** the `linked yarn` command and the `safeYarn` export — the workspace is npm-only.

## 1.35.0

### Minor Changes

- [#192](https://github.com/linked-fw/cli/pull/192) [`c7ff707`](https://github.com/linked-fw/cli/commit/c7ff707ff60567e87fd3310fc55512ac514a84f2) Thanks [@flyon](https://github.com/flyon)! - The dev resolver (`linked:resolve-workspace-ts`, also used by apps' Vitest) no longer needs a `development` -> `src` export condition to load a source workspace from `src`. When a subpath's name matches no file under `src` — a renamed export such as `@_linked/translation/key-sync/node` (`src/key-sync-node.ts`) or a directory export such as `@_linked/documents/conformance` — it reads the workspace's own `exports` (`import`/`default`), maps the `lib/esm/...` target back to `src` (probing `.tsx`/`.ts`) and uses it only if that source file exists. Specifiers the name-based lookup already resolved are unchanged.

### Patch Changes

- [#192](https://github.com/linked-fw/cli/pull/192) [`8088b59`](https://github.com/linked-fw/cli/commit/8088b59c3744bfc0f0dcabe0751e401b894501b5) Thanks [@flyon](https://github.com/flyon)! - `create-package` now scaffolds an ESM-only, lib-only package: `"type": "module"`, `main` and every `exports` entry point at `lib/esm`, no `require` condition, no CJS build, no `tsconfig-cjs.json` and no `tsconfig-to-dual-package`. A CJS build of a package that imports `@_linked/core` could never load, because core is ESM-only.

## 1.34.0

### Minor Changes

- [#190](https://github.com/linked-fw/cli/pull/190) [`1ad56c2`](https://github.com/linked-fw/cli/commit/1ad56c2f1f7dcda5b6d752344c259d771e5f4c14) Thanks [@flyon](https://github.com/flyon)! - Scaffold new packages with the fleet-standard, emit-neutral tsconfig shape.

  `defaults/package/tsconfig.json` now pins `rootDir: "./src"` and drops the no-op
  `downlevelIteration`, and `tsconfig-esm.json` uses `moduleResolution: "bundler"`
  instead of `"node"`. All three options are removed or no longer inferred in
  TypeScript 7 (TS5011, TS5102, TS5108), so a package scaffolded today was born
  needing the same fix that has just been applied across every `@_linked/*` repo.

  The change is emit-neutral: without `rootDir` TypeScript infers it, and the
  inferred value is already `./src`; `downlevelIteration` is a no-op at every
  target used here (>= es2015).

  `RUN_TEMPLATE_FULL=1` now asserts the shape — `rootDir` pinned in the base only,
  no `downlevelIteration` or `moduleResolution: node` in any of the three configs,
  both derived configs extending the base, and no extra `src/` level in the emit —
  so the template cannot drift back.

## 1.33.2

### Patch Changes

- [#188](https://github.com/linked-fw/cli/pull/188) [`b160ea2`](https://github.com/linked-fw/cli/commit/b160ea2f1571bfba6708fc653dbc96d53503c235) Thanks [@flyon](https://github.com/flyon)! - Server-rendered components from packages now get the CSS-module class names the client's stylesheet defines.

  In a production build the client (Vite) named CSS-module classes by a hash of the processed CSS, while the Node CSS loader that `serve-app` uses for packages in `node_modules` (e.g. every `@_linked/primitives` component) hashed the class with the file's absolute URL. The two never agreed, so every element the server rendered from a package carried a class no stylesheet defined — for example the loading spinner and `Typography` were unstyled on first load, and stayed unstyled after hydration because React does not patch class names.

  Both now use one `generateScopedNameProduction`: `_<class>_<hash>`, hashing the owning package's name, the file's path inside it (without `src/`, `lib/esm/` or `lib/cjs/`) and the class, so the name does not depend on the install location or build flavour. The Node loader also finds every class a stylesheet defines (it used to miss a class directly followed by `{`, `.`, `,` or `>`, and truncated hyphenated ones), and uses the development names only when `NODE_ENV` is `development`, matching `startServer`.

## 1.33.1

### Patch Changes

- [#186](https://github.com/linked-fw/cli/pull/186) [`b0357c1`](https://github.com/linked-fw/cli/commit/b0357c14f4db5eabf55899e4503dde8f413616f8) Thanks [@flyon](https://github.com/flyon)! - `import('@_linked/cli')` works in Node again. The root entry re-exported its modules with extensionless specifiers (`./tailwind.config`, `./utils`, …), which Node's ESM resolver does not complete, so importing the package failed with `ERR_MODULE_NOT_FOUND`. The source now names the `.js` files, and a unit test rejects extensionless relative imports anywhere in `src`.

## 1.33.0

### Minor Changes

- [#184](https://github.com/linked-fw/cli/pull/184) [`259c812`](https://github.com/linked-fw/cli/commit/259c812966942a029a113a9f3dfcfd6c628696db) Thanks [@flyon](https://github.com/flyon)! - Dev server: the HMR port and the optimizer's include list now configure themselves, and
  `linked doctor` checks what they cannot fix.

  - **The HMR port is chosen automatically.** The port derived from the dev port
    (`24678 + (PORT - 4040)`) is still the default, but when another process already holds it —
    a second checkout of the same app, or an unrelated dev server — `createViteConfig` now takes the
    next free port and logs it, instead of leaving the second app without HMR. Vite serves the
    configured port to the browser, so the client follows. `LINKED_HMR_PORT` sets the port
    explicitly and replaces app-specific overrides.
  - **`optimizeDeps.include` is generated for linked packages' client dependencies.** Linked
    packages are excluded from Vite's optimizer so the browser loads one copy of each, which also
    means Vite never crawls their imports: a CommonJS dependency then fails in the browser, and any
    other one triggers a re-optimise and reload mid-session. Apps listed those dependencies by hand,
    including npm-nested ones (`'@_linked/primitives > vaul'`). In dev they are now read from the
    excluded packages' import graph: files importing Node builtins or server-only packages (and
    files importing those) are server code and are skipped, and a dependency the app root resolves
    to a different copy gets the nested form. The entries are added to the app's own list, never
    replace it; `clientDepIncludes: {deny}` / `false`, or `LINKED_CLIENT_DEP_INCLUDES=0`, opt out,
    and `DEBUG=linked` prints what was added. Results for installed packages are cached in
    `node_modules/.cache/linked/`.
  - **`linked doctor`** loads the app's dev config and warns about `optimizeDeps.include` entries
    that do not resolve (naming the nested form when that is the problem), and about linked
    packages whose dependencies' React peer range excludes the app's React — the reason npm nests
    them — with the dependency to bump. It also lists hand-written entries that are now generated.
    Exits 1 on a warning.

## 1.32.0

### Minor Changes

- [#181](https://github.com/linked-fw/cli/pull/181) [`adb992a`](https://github.com/linked-fw/cli/commit/adb992aad55399ff8daee4888cff97c01302e7fc) Thanks [@flyon](https://github.com/flyon)! - `linked build` now enforces the shape-registration standard: every package registers its whole
  shape set through `src/shapes/index.ts`, and apps load it with `import '<pkg>/shapes/index'`.

  Two new build steps, after "Checking shape references":

  - **Checking shapes/index** loads `lib/esm/shapes/index.js` on its own in a fresh process and fails
    when it misses any of the package's shapes that its shape modules register when each is loaded
    alone (the per-module loads are shared with the shape-references check, not repeated). It also
    fails when the package has shapes but no `shapes/index`, or when the index throws on load. The
    error lists the missing shapes and the exact `import './X.js';` lines to add. A package without
    shapes passes.
  - **Checking sideEffects** fails when `package.json` `sideEffects` is `false`, or is a list that
    does not match every `lib/esm/shapes/**/*.js`: a bundler drops a side-effect-only import of a
    module declared side-effect-free, so the index would register nothing in production. The error
    names the uncovered modules and what to write instead (omit the field, or
    `["lib/esm/shapes/index.js", "lib/esm/shapes/*.js"]`).

  `linked create-shape` now writes to the `src/shapes/index.ts` next to the source folder it created
  the shape in, rather than the one under the current directory. The package template's
  `shapes/index.ts` states the side-effect-imports-only rule, and the React Native template's shapes
  package gains a `src/shapes/index.ts` that its entry imports.

  The shape-references check no longer tolerates `@_linked/core`'s `PropertyShape.in -> List`: core
  now registers `List` wherever `PropertyShape` is registered, so the known-unresolved list is empty
  and that reference fails the build like any other.

## 1.31.0

### Minor Changes

- [#157](https://github.com/linked-fw/cli/pull/157) [`5197e61`](https://github.com/linked-fw/cli/commit/5197e61dc3226ba89402adf34b9ca445631424be) Thanks [@flyon](https://github.com/flyon)! - `create-package` now produces a package that is correct the moment it exists.

  Three defects, fixed together because fixing one alone turns a silent defect into a hard
  build failure:

  - **The ontology register sibling was never wired up.** The template's `src/index.ts`
    imported the terms module rather than `<name>.register.js`, and `createPackage` omitted
    `example-ontology.register.ts` from both its substitution list and its rename list. A new
    package therefore kept a stray `example-ontology.register.ts` full of unsubstituted
    `${...}` placeholders, and nothing imported either register file — so `linkedOntology()`
    never ran and the ontology was never registered. `createOntology` now adds the register
    import to the index too.
  - **The template still shipped an entry-graph compile** (`files: [types.ts, index.ts]`,
    `include: [backend.ts]`). It now uses the whole-folder shape the fleet converged on:
    `files: ["./src/index.ts"]`, `include: ["./src/**/*.ts", "./src/backend.ts"]`, with tests
    excluded. This had to follow the fix above: a whole-folder compile would otherwise reach
    the unsubstituted placeholder and fail.
  - **A new package had no `.gitignore`**, so `lib/` and `node_modules/` were committable from
    minute one. The template now ships `gitignore.template` (`lib`, `node_modules`,
    `*.tsbuildinfo`), renamed by the existing dotfile pass.

  - **`"types"` produced a double mapping.** The template declared
    `"types": "lib/esm/index.d.ts"` alongside `typesVersions: {"*":{"*":["lib/esm/*"]}}`,
    which TypeScript applies to the `types` field too — so it asked for
    `lib/esm/lib/esm/index.d.ts` and `node10` resolution failed outright. Restored to
    `"types": "index.d.ts"`, the convention the shipped packages already use, with a `//types`
    note in the file saying why it is correct as written.

  Also fixes the `data.defauilt` typo in the example ontology's ESM JSON import, which made
  `loadData()` resolve to `undefined` under ESM.

  A new gated suite, `tests/template/package.full.test.ts` (`npm run test:template`),
  scaffolds with the built CLI, installs, builds, and asserts each of these as a property
  rather than a claim.

## 1.30.1

### Patch Changes

- [#177](https://github.com/linked-fw/cli/pull/177) [`833c2e6`](https://github.com/linked-fw/cli/commit/833c2e6c3c5716ff9ae092f7644aae499ce216af) Thanks [@flyon](https://github.com/flyon)! - `build-app` now checks every file of the compiled backend for a compiled-in copy of a package, not only `backend.js`, `App.js` and `routes.js`. Each relative import in `lib/` is resolved and the module it reaches is traced back through its sourcemap to the source it was compiled from; if that source's real path is inside a workspace package, `packages-local/`, or an installed `@_linked/*` package, the build fails. This catches a copy reached from deep inside a feature folder, and a localized checkout whose real path has no `node_modules` in it. The build also fails if `lib/packages/`, `lib/packages-local/` or `lib/node_modules/` exists (unless the app has a `src/` directory of that name). The error names the importing file and the import, and points at the package's public export.

## 1.30.0

### Minor Changes

- [#175](https://github.com/linked-fw/cli/pull/175) [`816f961`](https://github.com/linked-fw/cli/commit/816f961709b03ea05341f1a2f62713f721f0e20a) Thanks [@flyon](https://github.com/flyon)! - `linked build` now checks that loading a shape module registers every shape its properties point at.

  A property that names its value shape by `[package, name]` (`shape: ['@_linked/schema', 'ImageObject']`)
  does not load that shape, and consumers deep-import single shape modules. So a package could ship a
  module whose query `workspace.image.contentUrl` threw `Shape class not found for …/ImageObject` in a
  production bundle where nothing else happened to load ImageObject — which is how the host app came to
  show "No organizations found". `@_linked/sioc` also named shapes under its old package name
  (`lincd-sioc`), which could never resolve.

  The new step, **Checking shape references**, runs after the ESM output is final. It loads every module
  under `lib/esm/shapes/` (and any other module that declares a `@linkedShape`) in a `node` process of
  its own, with nothing imported first, and then **fails the build** for:

  - a module that throws when loaded on its own (e.g. `Cannot access 'X' before initialization`);
  - a property of one of the package's shapes whose value shape is not registered — naming the
    property, the missing shape's IRI and the modules that showed it, and whether the target package's
    entry registers it (a missing import), does not (a wrong name), or the IRI belongs to no dependency
    (an old package name).

  `*.class.js` modules are skipped: they are the class half of a split shape module and are checked
  through the public module that re-exports them. Asset imports (`.css`, images, fonts) load as stubs.
  `@_linked/core`'s `PropertyShape.in → List` is a known, tracked gap and warns instead of failing.

## 1.29.0

### Minor Changes

- [#173](https://github.com/linked-fw/cli/pull/173) [`830b7b9`](https://github.com/linked-fw/cli/commit/830b7b9fea6f1704bb91e135397a2e9011a28289) Thanks [@flyon](https://github.com/flyon)! - Add `linked localize` and `linked delocalize`, for developing an npm dependency
  from a git checkout.

  `linked localize <package…>` clones the package's repository (resolved from the
  registry's `repository` field), installs inside the checkout, builds it and
  symlinks it into `node_modules` — without touching `package.json` or
  `package-lock.json`. `--list`/`--check` report what is localized and whether it
  really is, `--relink` recreates the recorded symlinks and is what a
  `postinstall` should run, and `delocalize` undoes it.

  The work is done by the new dependency-free `@_linked/localize`, which
  deliberately has no opinion about how a checkout is built. That is the only
  thing this CLI adds: it supplies `linked build` as the build command
  (overridable with `--build`, disabled with `--build ""`).

  Packages are named exactly as npm names them; there is no short-name expansion
  and no org probing.

## 1.28.2

### Patch Changes

- [#162](https://github.com/linked-fw/cli/pull/162) [`e965600`](https://github.com/linked-fw/cli/commit/e9656005679f137b023d811fc057409071109d27) Thanks [@flyon](https://github.com/flyon)! - `createViteConfig` now keeps compiled decorated classes named as written. Vite re-prints any published module that mentions `process.env` or `import.meta.env` (client build) or `process.env.NODE_ENV` (dev client) with esbuild, which renamed tsc's `let Foo = class Foo` to `class Foo2` — and an unnamed shape's IRI is its class name. A new `linked:pin-compiled-class-names` plugin pins each such class's name right after its declaration, before its decorators run.

- [#170](https://github.com/linked-fw/cli/pull/170) [`7a9e465`](https://github.com/linked-fw/cli/commit/7a9e465d498ff01247967d586b17e81c29536e08) Thanks [@flyon](https://github.com/flyon)! - `createViteConfig` now bundles `@_linked/server` in the dev SSR runner (`ssr.noExternal`), in workspace and standalone mode alike. `linked start` loads `LinkedServer` through `vite.ssrLoadModule`, so Vite already evaluated that entry and every file it reaches by relative import, while bare `@_linked/server/...` imports from the app and its storage config went to Node. The package was split across two loaders, and which one evaluated a given file depended on import order: in the host app, `package.js` and `ontologies/lincd-server.js` evaluated once in each, and `shapes/filestores/LocalFileStore.js` too once the package's `backend` loaded. Vite is now the only loader for it. The new `SSR_ENTRY_PACKAGES` export names the packages this applies to.

## 1.28.1

### Patch Changes

- [#161](https://github.com/linked-fw/cli/pull/161) [`a43b13a`](https://github.com/linked-fw/cli/commit/a43b13ae1d965309f1d783e8570537b4524bdbb1) Thanks [@flyon](https://github.com/flyon)! - A release backend build no longer compiles a private copy of `@_linked/server-utils` and `@_linked/react` into `lib/`. That copy made every provider the app exports fail `LinkedServer`'s `instanceof ShapeProvider` check, so all but one were dropped ("exports two generic backend providers"). `build-app` now also fails if an installed `@_linked/*` package ends up inlined.

## 1.28.0

### Minor Changes

- [#158](https://github.com/linked-fw/cli/pull/158) [`e821daf`](https://github.com/linked-fw/cli/commit/e821dafc4865dfc4db3404eeb20619fe1ad8fcd1) Thanks [@flyon](https://github.com/flyon)! - `linked build` gains a "Checking shape names" step that warns about compiled shapes without `@linkedShape({name})` whose module also reads `process.env` or `import.meta.env` — the ones a consumer's bundler can rename.

- [#158](https://github.com/linked-fw/cli/pull/158) [`ee391de`](https://github.com/linked-fw/cli/commit/ee391dea3b53ed0ae6e19d667397b1fc4433d05b) Thanks [@flyon](https://github.com/flyon)! - `createViteConfig` now applies its `process.env.*` defines (`NODE_ENV`, `SITE_ROOT`, `APP_NAME`, and anything passed as its `define` option) to the **client environment only** (`environments.client.define`), no longer to the top-level `define` that the SSR environment inherits.

  A top-level define reached the server in two harmful ways. Vite's define pass runs `esbuild.transform` without `keepNames` over every SSR module containing a key, which renamed tsc-emitted decorated classes — `@_linked/server`'s `LinkedServer` and `LincdAPI` registered as `LinkedServer2` / `LincdAPI2` in dev, so their shape IRIs no longer matched. And in a release backend build it inlined the build machine's `SITE_ROOT` instead of reading the deployment's.

  Behaviour change: server-side code loaded through Vite now reads `process.env.SITE_ROOT`, `APP_NAME` and `NODE_ENV` at runtime in dev as well, so those must be set in the server's environment (they already had to be for any externalised package). Apps that add their own top-level `define` in `vite.config` should move it to `environments.client.define`.

### Patch Changes

- [#158](https://github.com/linked-fw/cli/pull/158) [`1a8fe90`](https://github.com/linked-fw/cli/commit/1a8fe90a5f4b974dbae00425f976b77f880f0efa) Thanks [@flyon](https://github.com/flyon)! - The package template's tsconfig (and the CLI's own) now sets `inlineSources`, so published source maps carry their sources instead of pointing at an unshipped `src/`.

## 1.27.0

### Minor Changes

- [#154](https://github.com/linked-fw/cli/pull/154) [`4a1d419`](https://github.com/linked-fw/cli/commit/4a1d419decdd3c4247b0e0c723f94897838dbd67) Thanks [@flyon](https://github.com/flyon)! - `build-all`: find every local package, and never skip one silently

  `build-all` discovered only packages declaring `linkedPackage: true`, only inside the
  `workspaces` globs, and printed nothing about anything it passed over. Measured against
  the host app, that meant `Found 3 total LINCD packages in use by this app` and `exit 0` for a
  workspace of six tracked members plus 25 localized checkouts — with `@_linked/maps`, a shipped
  dependency that had simply never been given the flag, dropped from a green build in silence.

  Three changes:

  - **Discovery is by capability, not by declaration.** `build-all` invokes each package's own
    `build` script, so any package with one is now built, flag or no flag. The flag still governs
    `linked build` and the dev resolver, and is unchanged there.
  - **`packages-local/` is scanned** alongside the workspace globs. That directory is deliberately
    in no glob (`semantu localize` keeps npm from learning about the checkouts), so a walk of
    `workspaces` alone could never see it.
  - **Every package found but not built is named, with the reason** — no build script, is a linked
    app, outside the repository, or not in this app's dependency tree. This alone would have
    surfaced `@_linked/maps`.

  New exports from `@_linked/cli`: `discoverLocalPackages()`, which returns every local package
  with the facts callers filter on (`source`, `isLinkedPackage`, `isApp`, `hasBuildScript`), and
  `planBuildAll()`, which returns what would be built and what would be skipped with reasons.
  `getLincdPackages()` keeps its narrow meaning — flagged packages, workspace globs only — so the
  dev resolver and the runtime are unaffected; it now also honours the legacy `lincd: true`
  spelling of the flag, matching `linked build-package`.

  Also: user-facing output saying "LINCD packages" or suggesting `lincd build-all --from=` now says
  "linked" and `linked build-all --from=`.

## 1.26.0

### Minor Changes

- [#152](https://github.com/linked-fw/cli/pull/152) [`212ebfd`](https://github.com/linked-fw/cli/commit/212ebfd6e59afdddadfaeb1c74db6084818a3ce4) Thanks [@flyon](https://github.com/flyon)! - Remove webpack. Vite is now the only frontend build and dev server this CLI has.

  **Behaviour change.** Released as a minor by the maintainer's decision -- the org does not cut majors at present, and no consumer was on the removed path. `linked build-app` no longer falls back to webpack when an app has no
  `vite.config.{ts,js,mjs}` — it now fails with a message naming the missing file and the config to
  add. `linked start --legacy` is gone (the flag started a dev server that `@_linked/server` stopped
  mounting webpack-dev-middleware for, so it already served no frontend).

  Removed from the public API: `generateWebpackConfig`, `DeclarationPlugin`, `externaliseModules`,
  the `LinkedWebpackConfig` type and `LinkedConfig.webpack`. `buildApp` and `buildFrontend` are gone
  from `@_linked/cli/cli-methods`; the equivalent is `buildViteApp` from
  `@_linked/cli/commands/build-app` (or the `linked build-app` command). `assertReleaseFlagsUnused`
  is replaced by `assertViteApp`. The internal webpack loaders and plugins
  (`plugins/check-imports`, `plugins/watch-run`, `plugins/declaration-plugin`,
  `plugins/externalise-modules`, `config-webpack`, `config-webpack-app`) are deleted, along with
  every dependency that existed only to serve them: `webpack`, `webpack-bundle-analyzer`,
  `webpack-license-plugin`, `webpack-manifest-plugin`, `terser-webpack-plugin`,
  `copy-webpack-plugin`, `tsconfig-paths-webpack-plugin`, `@pmmmwh/react-refresh-webpack-plugin`,
  `babel-loader`, `css-loader`, `postcss-loader`, `mini-css-extract-plugin`, `source-map-loader`,
  `ts-loader`, `react-refresh`, `react-refresh-typescript`, `@babel/register`,
  `@babel/preset-react`, `@babel/plugin-proposal-decorators` and `@babel/plugin-transform-runtime`.
  (`@babel/core`, `@babel/preset-env` and `@babel/preset-typescript` stay, moved to
  devDependencies — they serve this package's own Jest transform via `babel-jest`.)

  **What a webpack app must do:** add a `vite.config.ts` to the app root —

  ```ts
  import {createViteConfig} from '@_linked/cli/vite-config';

  export default createViteConfig({port: 4040, cssMode: 'tailwind'});
  ```

  — and drop any `webpack`, `cacheWebpack` or `analyse` keys from `linked.config.js`, which are no
  longer read. There is no migration path that keeps webpack; pin `@_linked/cli@^1` if you need one
  while you move.

  `major`, because the removals above are all reachable from the package's published entry points
  and from documented command behaviour. This is the first major for this package; the alternative
  (a deprecation cycle) would mean shipping webpack for another release train to serve consumers
  none of which were found.

## 1.25.2

### Patch Changes

- [#149](https://github.com/linked-fw/cli/pull/149) [`cec1a1c`](https://github.com/linked-fw/cli/commit/cec1a1c6fce0a77d466d9f39f0c07564da712cff) Thanks [@flyon](https://github.com/flyon)! - `linked yarn` no longer reads a multi-repo manifest from the cwd. The tool that
  produced nested sibling repos under `packages/` is retired, so there are no
  nested yarn.lock files to back up: the command is now a plain, arg-preserving
  passthrough to yarn.

## 1.25.1

### Patch Changes

- [#147](https://github.com/linked-fw/cli/pull/147) [`b131099`](https://github.com/linked-fw/cli/commit/b131099cb509a53b1e04bb2a2ae1dc8b7bd6dbd2) Thanks [@flyon](https://github.com/flyon)! - `discoverWorkspaces` now realpaths a linked dependency's root before registering it, not only
  before recursing into its own dependencies. The root came from the `node_modules/<name>` symlink
  while Vite's resolver realpaths every id it produces, so a package installed as a symlink to a
  checkout outside the workspace (a `packages-local/<pkg>` localized checkout) was served under two
  ids — `/node_modules/<name>/src/…` and `/<real path>/src/…`. Two module ids mean two module
  instances: React context and Linked registration state split, surfacing as errors like
  `useAuth must be used within a ProvideAuth component`.

- [#147](https://github.com/linked-fw/cli/pull/147) [`ebb7ed1`](https://github.com/linked-fw/cli/commit/ebb7ed164c74fa9aa43a4d84c676689ee9c9b19f) Thanks [@flyon](https://github.com/flyon)! - `linked start` now watches linked dependencies that are installed as source, not only packages
  matched by the app's `workspaces` globs. The HMR watch set feeds `onSourceChange`, the
  dispose-and-re-index cycle that replaces a package's registered backend providers; built from
  `workspaces` alone it could not contain a checkout outside the workspace (a `packages-local/<pkg>`
  localized checkout, in no glob), so a saved backend edit there was reloaded by Vite and then had no
  effect — the provider instance registered at boot was never replaced.

  The watch set and the Vite resolver table now share one discovery rule
  (`discoverLinkedSourceDependencies`), so they cannot disagree about what is source. Only working
  copies are watched: a published package that ships `src/` in its tarball stays inside
  `node_modules`, which Vite's watcher ignores, so it is resolved from source as before but not
  counted at boot.

## 1.25.0

### Minor Changes

- [#144](https://github.com/linked-fw/cli/pull/144) [`82e2052`](https://github.com/linked-fw/cli/commit/82e2052c394b2c5b9abf47270f7211e6c907bb11) Thanks [@flyon](https://github.com/flyon)! - Honour negated `workspaces` patterns, the way npm does

  `package.json` `workspaces` entries may be negated (`"!packages/core"`) to
  exclude a directory from the workspace. npm honours those; three walkers in this
  CLI did not, and each hand-rolled the same walk:

  - `discoverWorkspaces` (the Vite source resolver, `vite-config.ts`)
  - `getLincdPackages` / `checkWorkspaces` (`lifecycle.ts`)
  - `discoverWorkspacePackages` (the dev HMR watcher, `commands/start.ts`)

  A negation was simply inert, so `packages/*` still matched every directory. In a
  monorepo whose `packages/` holds untracked sibling checkouts — excluded from the
  workspace precisely so the package manager ignores them — dev resolved those
  packages to `packages/<name>/src` instead of the installed copy. Those checkouts
  have no dependencies installed, so the dev server failed to boot on a missing
  transitive dependency, and unit tests failed to resolve imports.

  All three now share one helper, `src/workspace-globs.ts`, which reproduces npm's
  semantics (a direct port of `@npmcli/map-workspaces`): `!` prefixes (an even
  number is not a negation), a leading `./` or `/` stripped, a later exact pattern
  re-including what an earlier negation excluded, and a `/**` negation covering the
  directory itself. Exact, non-glob entries are subject to negations too. Positive
  patterns are still expanded by directory listing, so only a trailing `/*` is
  honoured there — unchanged.

  Discovery results change for any app whose `workspaces` field contains
  negations; apps without them are unaffected.

## 1.24.0

### Minor Changes

- [#142](https://github.com/linked-fw/cli/pull/142) [`8a3734e`](https://github.com/linked-fw/cli/commit/8a3734e00eb8dcc0bea6ec502e7acaddbef927bd) Thanks [@flyon](https://github.com/flyon)! - Require `@_linked/core@^2.22.8` (was `^2.21.0`), and pin it in the lockfile.

  The declared range was wide enough that the resolved core depended on whatever the
  consumer — or this repo's own CI, via `package-lock.json` — happened to install. Core
  decides how a shape's IRI is minted, so a stale core made this package emit legacy
  `data.lincd.org` IRIs instead of the `linked.cm` scheme. Which IRIs a published
  package produces should not be a function of the installer's dependency tree.

  Minor rather than patch: this raises the minimum core a consumer must resolve, so it
  changes what gets installed rather than only what this package does internally.

## 1.23.0

### Minor Changes

- [#138](https://github.com/linked-fw/cli/pull/138) [`c196a37`](https://github.com/linked-fw/cli/commit/c196a3703fa75a44a09c692657530c4ebd9a1d56) Thanks [@flyon](https://github.com/flyon)! - `setup-publish` now points each caller stub at the shared workflows in **the repo's own org**
  (`<owner>/.github/.github/workflows/*.yml@v1`) instead of always `linked-fw/.github`. Each org
  keeps its own copy of the reusable workflows, so community repos in `linked-cm` no longer reach
  cross-org for their CI — and their gates can diverge from the first-party ones without affecting
  `@_linked` packages.

  The npm secret is now always `NPM_AUTH_TOKEN`. The `NPM_AUTH_TOKEN_CM` name dated from before
  first-party and community repos were split into two GitHub orgs, when one org had to hold both
  scopes' tokens at once; now each org holds its own token under the same name. `--scope` is
  deprecated and ignored, accepted only so stale scripts still set a repo up rather than aborting on
  an unknown option.

## 1.22.7

### Patch Changes

- [#137](https://github.com/linked-fw/cli/pull/137) [`f5b1886`](https://github.com/linked-fw/cli/commit/f5b18861531cc7803f0522778b174037e3059854) Thanks [@flyon](https://github.com/flyon)! - Fix `linked build` failing in the workspace with `TS5055: Cannot write file
'lib/esm/interfaces.d.ts' because it would overwrite input file`.

  `cli-methods.ts` loaded `LinkedServer` through a string-literal dynamic import, so TypeScript
  resolved it and pulled `@_linked/server`'s emitted `.d.ts` into this package's own program. That
  file imports `@_linked/cli/interfaces`, which — through the workspace symlink — resolves back to
  this package's `lib/esm/interfaces.d.ts`, an output of the build in progress. Only the workspace
  hit this; from a registry install the two packages are separate copies, so CI never saw it.

  The specifier now lives in a variable, which stops TypeScript resolving it and reflects what the
  import actually is: an optional runtime load. `@_linked/server` cannot become a dependency here —
  the CLI runs apps with no backend, and `@_linked/server` already depends on `@_linked/cli`. A
  failure to load now reports what is missing instead of an unhandled module error.

## 1.22.6

### Patch Changes

- [#134](https://github.com/linked-fw/cli/pull/134) [`b51d0b5`](https://github.com/linked-fw/cli/commit/b51d0b5b8efe3e4103ffa93e9e1e60c5fc68d29c) Thanks [@flyon](https://github.com/flyon)! - `create-ontology` no longer scaffolds a module that imports itself.

  The generated ontology carried `import * as _this from './<prefix>.js'` and passed it
  to `linkedOntology()`. That works under `tsc`, which preserves the self-reference, and
  breaks under a bundler: Rollup treats it as a circular import and elides it, so the
  binding is `undefined` at runtime and the consuming app dies at boot with
  `_this is not defined` — a message pointing at neither the ontology nor the package.

  Registration now lands in a sibling module, `<prefix>.register.ts`, where the same
  import is ordinary:

  ```ts
  import * as terms from './my-vocab.js';
  import {linkedOntology} from '../package.js';
  import {loadData, ns} from './my-vocab.js';

  linkedOntology(terms, ns, 'my-vocab', loadData, '../data/my-vocab.json');
  ```

  Existing ontologies keep working under `tsc` and should be migrated the same way before
  they are bundled.

## 1.22.5

### Patch Changes

- [#131](https://github.com/linked-fw/cli/pull/131) [`cb4c479`](https://github.com/linked-fw/cli/commit/cb4c4792f83fee581f5588e926255764d2baaaf3) Thanks [@flyon](https://github.com/flyon)! - Drop ten declared-but-unreferenced dependencies.

  None of them appears anywhere in `src/`, `tests/`, `defaults/`, any config file, or
  any npm script — only in their own `dependencies` entry:

  `@babel/cli`, `chokidar`, `cssnano`, `license-info-webpack-plugin`, `node-hook`,
  `postcss-font-magician`, `postcss-modules`, `postcss-reporter`, `terminal-kit`,
  `webpack-typings-for-css`.

  **`webpack-typings-for-css` is the notable one.** It was the only thing in the tree
  depending on `path` — the _browser shim_ for Node's `path` module, which has no
  business in a CLI and shadows the builtin for anything that resolves it by bare
  specifier. That entry is gone from the lockfile with it.

  The webpack dependencies that are still _used_ are untouched. The webpack build path
  is live — `cli-methods.ts` dynamically imports `config-webpack-app.js`, `index.ts`
  imports `generateWebpackConfig`, and `build-app` still reports "this app still builds
  with webpack" — so `webpack` itself and its loaders/plugins stay.

  `copyfiles` also looked unreferenced by source but is used by the `copy-to-lib`
  script, so it stays too. (It is arguably a devDependency rather than a dependency,
  but that is a separate question.)

## 1.22.4

### Patch Changes

- [#129](https://github.com/linked-fw/cli/pull/129) [`3edcf6a`](https://github.com/linked-fw/cli/commit/3edcf6acf15f12913e3ab4aaf2a97417070f3356) Thanks [@flyon](https://github.com/flyon)! - Drop ten declared-but-unreferenced dependencies.

  None of them appears anywhere in `src/`, `tests/`, `defaults/`, any config file, or
  any npm script — only in their own `dependencies` entry:

  `@babel/cli`, `chokidar`, `cssnano`, `license-info-webpack-plugin`, `node-hook`,
  `postcss-font-magician`, `postcss-modules`, `postcss-reporter`, `terminal-kit`,
  `webpack-typings-for-css`.

  **`webpack-typings-for-css` is the notable one.** It was the only thing in the tree
  depending on `path` — the _browser shim_ for Node's `path` module, which has no
  business in a CLI and shadows the builtin for anything that resolves it by bare
  specifier. That entry is gone from the lockfile with it.

  The webpack dependencies that are still _used_ are untouched. The webpack build path
  is live — `cli-methods.ts` dynamically imports `config-webpack-app.js`, `index.ts`
  imports `generateWebpackConfig`, and `build-app` still reports "this app still builds
  with webpack" — so `webpack` itself and its loaders/plugins stay.

  `copyfiles` also looked unreferenced by source but is used by the `copy-to-lib`
  script, so it stays too. (It is arguably a devDependency rather than a dependency,
  but that is a separate question.)

## 1.22.3

### Patch Changes

- [#127](https://github.com/linked-fw/cli/pull/127) [`179f954`](https://github.com/linked-fw/cli/commit/179f9548e299b9a0ac42f7f17e5a695af2b49669) Thanks [@flyon](https://github.com/flyon)! - Keep class names through minification.

  A shape's IRI is built from its class name —
  `getNodeShapeUri(packageName, constructor.name)` — so a minifier that renames
  the class changes the shape's identity. In a production build the client asked
  the server for `https://linked.cm/shape/server/za` while the server had
  registered `.../BackendAPIStore`, so every `Server.call` on that shape 501'd,
  and registration reported `Shape undefined does not extend base class`.

  `esbuild.keepNames` fixes the mangling. Note it does not fix a _collision_: a
  shape class and its `targetClass` ontology term deliberately share a name, and
  when both land in one chunk the class still gets a numeric suffix. Identity not
  derived from `constructor.name` is the durable answer.

## 1.22.2

### Patch Changes

- [#125](https://github.com/linked-fw/cli/pull/125) [`14f215f`](https://github.com/linked-fw/cli/commit/14f215f0c9d88ae03f29a3f169e8e0e731baa065) Thanks [@flyon](https://github.com/flyon)! - Document both `manualChunks` cycles and the invariant behind them — see
  `docs/reports/003-manual-chunk-cycles.md`.

## 1.22.1

### Patch Changes

- [#123](https://github.com/linked-fw/cli/pull/123) [`fe88c7d`](https://github.com/linked-fw/cli/commit/fe88c7d52d8aeb1c2d742b0fdf8f0dcc028ee6ba) Thanks [@flyon](https://github.com/flyon)! - The TypeScript loader resolves a relative `./x.js` onto `./x.ts`.

  This is the NodeNext convention — TypeScript requires the `.js` spelling in
  source that emits ESM and rewrites nothing — so a module written that way could
  previously only be loaded from a built `lib/`, never from source. The loader
  now falls back to the TypeScript file when the `.js` does not exist on disk,
  matching what `tsc` itself does.

  It matters most for a self-referential ontology namespace import
  (`import * as _this from './vocab.js'`), which is exactly the shape the
  framework's own ontology files use.

## 1.22.0

### Minor Changes

- [#121](https://github.com/linked-fw/cli/pull/121) [`a719ff5`](https://github.com/linked-fw/cli/commit/a719ff5718df8beb8b7f762ee8a3d876dbdc7599) Thanks [@flyon](https://github.com/flyon)! - Stop building CommonJS for packages that do not publish it.

  `linked build` ran a second full `tsc` pass, copied assets into `lib/cjs` and
  wrote a dual-package marker for every package — including the many that are
  `"type": "module"` with an import-only `exports` map, where nothing could ever
  resolve that output.

  Whether to build CJS is now read from the manifest: a package opts in by
  pointing `main` at a CJS build or declaring a `require` condition in `exports`.
  Packages that publish CJS are unaffected; the rest build faster and stop
  shipping a `lib/cjs` no consumer can reach.

  `packagePublishesCjs` is exported from `@_linked/cli/package-manifest` for
  tooling that needs the same answer.

## 1.21.5

### Patch Changes

- [#115](https://github.com/linked-fw/cli/pull/115) [`7c8315b`](https://github.com/linked-fw/cli/commit/7c8315bb38aecfeece419be6e77e424de1d5fab7) Thanks [@flyon](https://github.com/flyon)! - Keep registry-installed framework packages in the `linked` chunk.

  `manualChunks` grouped `@_linked/*` into `linked` only when the module resolved
  to a workspace path. An app can hold both at once — a published
  `@_linked/server` in `node_modules` alongside a workspace `@_linked/core` — and
  the published copy fell through to the catch-all `vendor` chunk. The two then
  imported each other, and Rollup's chosen order left a binding in its temporal
  dead zone: `Cannot access 'Wo' before initialization`, thrown before the app
  rendered anything.

  `node_modules/@_linked/*` and `node_modules/lincd-*` now join the workspace
  copies in `linked`.

## 1.21.4

### Patch Changes

- [#118](https://github.com/linked-fw/cli/pull/118) [`e9050cf`](https://github.com/linked-fw/cli/commit/e9050cf77f63c6b98d2cf657aeb5cfd1ee81c2c4) Thanks [@flyon](https://github.com/flyon)! - Compile the whole `src` folder, and let a bare import resolve under Node10.

  The build only emitted what an entry transitively reached, so any module
  nothing imported was never built — and never type-checked, so it rotted
  quietly. `include` now covers `src/**/*` with tests excluded explicitly.

  `typesVersions` maps every specifier through `lib/esm/*`, so a `types` value
  that already carried that prefix had it applied twice and no consumer on
  classic Node10 resolution could `import` the package by its bare name.

## 1.21.3

### Patch Changes

- [#116](https://github.com/linked-fw/cli/pull/116) [`0377581`](https://github.com/linked-fw/cli/commit/0377581afa4e97070a70f7cc263f2baf6d5e4a9d) Thanks [@flyon](https://github.com/flyon)! - Drop `optimize-css-assets-webpack-plugin`, so `npm install` and `npm ci` work without `--legacy-peer-deps`.

  The package declares `webpack ^5`, but this plugin's last release peers on
  `webpack ^4`. npm cannot satisfy both, so a plain install failed outright:

  ```
  npm error ERESOLVE could not resolve
  npm error While resolving: optimize-css-assets-webpack-plugin@6.0.1
  npm error Found: webpack@5.108.4
  npm error Could not resolve dependency: peer webpack@"^4.0.0"
  ```

  The workaround was `--legacy-peer-deps`, which silences every peer check in the
  tree, not just this one — and it left `npm ci` broken, so a clean
  lockfile-driven install never worked at all.

  Nothing imports the plugin: it appears only in `devDependencies`, with no
  reference anywhere in `src/`. It is also deprecated upstream in favour of
  `css-minimizer-webpack-plugin`, which is not needed here either, since the
  webpack config does not minify CSS through it.

  Removing it is the whole fix. `npm install` and `npm ci` both succeed with no
  flags, 28 fewer packages are installed, and the audit total drops from 20 to 19.

## 1.21.2

### Patch Changes

- [#113](https://github.com/linked-fw/cli/pull/113) [`476689a`](https://github.com/linked-fw/cli/commit/476689a2cce89639389b19daea2a240d929eacfd) Thanks [@flyon](https://github.com/flyon)! - Drop four declared-but-unused dependencies: `child-process-promise`, `css-parse`, `postcss-comment` and `postcss-strip-inline-comments`.

  None of them is referenced anywhere outside `package.json`. The only trace of
  any is a commented-out `// import parseCSS from 'css-parse';` at the top of
  `src/loaders/css-loader.mts`.

  They are worth removing rather than leaving because this package is a runtime
  dependency of `@_linked/server`, not just a build tool: `lib/esm/cli.js`
  statically imports `cli-methods.js`, so the whole dependency graph is loaded in
  the serving process. Carrying advisories for code nothing calls is pure cost to
  every consumer.

  Together they account for 7 advisories — `cross-spawn` (ReDoS) via
  `child-process-promise`, six `postcss` 5/6 advisories via the two postcss
  wrappers, and `decode-uri-component` via `css-parse` → `css` →
  `source-map-resolve`. None of the removed packages is the _current_ postcss:
  the real one is 8.5.28 and is unaffected.

  Typecheck clean, `test:unit` 303/303, build clean, and the audit total drops
  from 27 to 20 in this repo.

## 1.21.1

### Patch Changes

- [#109](https://github.com/linked-fw/cli/pull/109) [`2c6918c`](https://github.com/linked-fw/cli/commit/2c6918c0fefe08c65290b7cd28f7ab0b5b31aa4f) Thanks [@flyon](https://github.com/flyon)! - Stop `buildFrontend` calling the deprecated `LinkedFileStorage.getDefaultDataset`, and publish CDN assets under the names they were built with.

  The legacy `public/` upload path was the last caller of a `Dataset`-era alias in
  this package. Core forwards it to `getDefaultStore` today, but the aliases are
  removed in core's next major, so this was a dated build break. The swap is
  behaviour-free: `getDefaultStore` returns the same value, `undefined` included,
  so the truthiness guard reads the same.

  The same path published every file with a bare two-argument `saveFile`, leaving
  `preventDuplicates` unspecified. It now passes `false` explicitly, because a CDN
  publish is the one case where the key _is_ the address: `main-hwqwrAvA.css` has
  to land as `main-hwqwrAvA.css` or the name compiled into the HTML does not
  resolve, and republishing an unchanged build has to overwrite in place rather
  than leave a second copy behind under a different key.

## 1.21.0

### Minor Changes

- [#106](https://github.com/linked-fw/cli/pull/106) [`587b764`](https://github.com/linked-fw/cli/commit/587b7641cd90c853147bd42f9b13c8792b3b2a1f) Thanks [@flyon](https://github.com/flyon)! - Compile the app backend with Vite instead of bare `tsc`.

  `linked start` already loads `src/backend.ts`, `src/App.tsx` and
  `src/routes.tsx` through `vite.ssrLoadModule`, so production was resolving the
  same source a different way. `tsc` could not follow the workspace resolver or
  an extensionless relative import, it inferred `rootDir` from whatever happened
  to be in the program (so `lib/backend.js` could land in `lib/src/`), and being
  a typechecker first it failed the build on any type error anywhere in the app —
  including in files the backend never loads. Emitting and typechecking are
  separate concerns.

  Workspace packages are named in `ssr.external`. Vite will not externalize them
  on its own: a workspace symlink realpaths out of `node_modules`, and Vite
  refuses to externalize anything that does not look like it lives there, so they
  were all compiled into `lib/` — giving the app a second copy of
  `@_linked/core` and splitting `LinkedStorage`'s routing state from the one the
  storage config configures. A post-build check now fails the build if any
  workspace package ends up inlined, rather than leaving it to surface as a
  storage-routing error at boot.

  Note the consequence: a release build resolves workspace packages through their
  published exports, so **their `lib/` must be built and current**. A stale one
  fails the build with a message saying so.

## 1.20.0

### Minor Changes

- [#105](https://github.com/linked-fw/cli/pull/105) [`5263cc3`](https://github.com/linked-fw/cli/commit/5263cc3c5c596499507df7581205f1a92523fa35) Thanks [@flyon](https://github.com/flyon)! - Read `.env` before `.env-cmdrc.json`, and warn that the profile file is deprecated.

  The order was the other way round, which made migrating awkward: an app that
  added a flat `.env` next to its existing profile file saw none of it, silently.
  Now `.env` wins, so adding it _is_ the migration — the profile file can be
  deleted whenever convenient.

  `.env-cmdrc.json` is still read when it is the only file present, so no app
  breaks. It now warns that it, and the `--env` flag that exists only to serve
  it, are going away: a flat `.env` plus whatever the deployment injects into the
  environment replaces both. An app holding both files is told explicitly that
  the profile file and any `--env` name passed with it are being ignored.

## 1.19.2

### Patch Changes

- [#107](https://github.com/linked-fw/cli/pull/107) [`b031903`](https://github.com/linked-fw/cli/commit/b031903536ed0cdcee4fe46c485a78673e40f526) Thanks [@flyon](https://github.com/flyon)! - `build` now sets the executable bit on its bin output.

  `package.json` declares `"bin": {"linked": "lib/esm/launch.js"}`. A package
  manager sets that file's executable bit at install time; an in-place rebuild does
  not, and `lib/` is gitignored so git preserves no mode either. So after a local
  rebuild, anything spawning `linked` fails with `EACCES` on a file that plainly
  exists — a confusing failure, and one that has bitten the integration harness.

  `npm run build` now ends with `chmod +x lib/esm/launch.js`.

## 1.19.1

### Patch Changes

- [#102](https://github.com/linked-fw/cli/pull/102) [`f3f2ea9`](https://github.com/linked-fw/cli/commit/f3f2ea918a357b683b1f9005d533776471d1d7ab) Thanks [@flyon](https://github.com/flyon)! - Keep `react-router` and `@remix-run/router` in the `react-vendor` chunk.

  `react-router-dom` was grouped with React but `react-router`, which it
  re-exports, was left in the catch-all `vendor` chunk. That made the two chunks
  import each other — `vendor` also runs `React.createContext(...)` at module
  scope — and Rollup resolved the cycle by running `vendor` first, so every
  production build threw `Cannot read properties of undefined (reading
'createContext')` before the app rendered a single frame.

  The chunk routing is now exported as `chunkForModuleId` and covered by unit
  tests, since getting it wrong produces a bundle that builds cleanly and only
  fails in the browser.

## 1.19.0

### Minor Changes

- [#100](https://github.com/linked-fw/cli/pull/100) [`8ef0fd7`](https://github.com/linked-fw/cli/commit/8ef0fd7f810dfff26b95f5390565661b8c38c7ac) Thanks [@flyon](https://github.com/flyon)! - ## App release pipeline on the file-store API

  A manifest-driven build/publish/serve flow for Linked apps, replacing the old recursive upload of
  everything under `public/`.

  ### New commands

  ```bash
  linked build-app --env <env> --target web        # build + write public/bundles/linked-release.json
  linked build-app --env <env> --publish           # ...and upload it in the same run
  linked build-app --env <env> --target capacitor  # local, non-publishable manifest; never uploads
  linked build-app --revision <sha>                # identify the release outside a git checkout
  linked build-app --allow-dirty                   # build uncommitted work as <sha>-dirty
  linked publish-app --env <env>                   # dry run by default; pass --yes to upload
  linked publish-app --manifest <path>             # publish a manifest from another path
  linked serve-app --env <env>                     # compiled runtime, no Vite/HMR
  ```

  `build-app` never uploads on its own — it writes a release manifest, and `publish-app` uploads
  exactly the files that manifest lists.

  ### Publishing destination

  Uploads go through `LinkedFileStorage.getStore(FileStorePurposes.appAssets)`. An app that dedicates a
  bundle store configures `setStore(FileStorePurposes.appAssets, store)`; an app with a single store
  configures only `setDefaultStore(store)` and publishing reaches it through the purpose fallback, with
  no extra configuration and no error.

  ### Behaviour
  - Object keys are `releases/<appVersion>-<revision>/<path>`, so releases no longer overwrite each
    other. `publish.releasePrefix` in `linked.config.js` changes the base. A manifest may only upload
    to its own prefix: each `objectKey` is recomputed from the prefix and source path before any
    write, so an edited or foreign manifest cannot overwrite a different release, and source paths
    that leave the app root (`../`, absolute, or through a symlink) are refused.
  - The client bundle is built with `base = <accessURL>/<releasePrefix>/public/bundles/`, so the URLs
    it emits for its own chunks and assets resolve under the release prefix on a plain static store
    with no server rewrite. The value is recorded as `destination.baseURL`; the unused `publicRoot`
    field is gone. The store is therefore resolved before Vite runs, and a release is built for one
    store.
  - The release revision comes from a clean `git rev-parse HEAD`. A dirty tree is refused (two builds
    of the same uncommitted work would share a prefix and overwrite each other); `--allow-dirty`
    builds as `<sha>-dirty`. `--revision <sha>`, `LINKED_RELEASE_REVISION` and `GITHUB_SHA` work
    outside a Git checkout.
  - Cache policy follows a file's origin, not its name: files in the Vite manifest are hashed by
    construction and get `public, max-age=31536000, immutable`; declared static assets and the
    release manifest get `public, max-age=60, must-revalidate`. The old filename heuristic gave
    `og-image-1200x630.png` and `sw-v20260101.js` a year of immutable caching.
  - `publish.staticAssets` globs are checked per match, not only per pattern, so brace expansion
    (`public/{,../}secret/**`) and symlinks can no longer pull in files from outside `public/`.
  - `APP_ENV` selects the Capacitor target only when it is literally `capacitor`. Any other value
    (`production`, `staging`, …) builds web instead of silently producing an empty, non-publishable
    manifest.
  - Files are re-hashed locally against the manifest before upload. The post-upload check uses the
    optional `IFileStore.statFile`; a store that lacks it, or reports no `sha256`, is warned about once
    and skipped rather than failing. `etag` is never treated as a content hash.
  - The manifest records the store's `accessURL` and publishing refuses a store that no longer matches.
  - Objects are written with `preventDuplicates: false` and a store that reports a different location
    than the key it was given fails the publish, rather than scattering renamed files.
  - A failure partway through an upload names the file, the object key, the store and how many objects
    were already uploaded, and says that re-running resumes the release.
  - Standalone `publish-app` is a dry run unless `--yes`; only publishable `target: 'web'` manifests
    upload; the manifest is read before a store is resolved, so a Capacitor manifest fails with a
    manifest error rather than a storage error; nothing is ever deleted remotely; credentials are
    redacted from publisher errors.
  - `build-app`, `publish-app` and `serve-app` print a single error and exit 1 instead of surfacing an
    unhandled rejection, and `--target`/`--publish`/`--revision`/`--allow-dirty` are rejected on the
    legacy webpack path instead of being ignored.

  ### New exports

  From `@_linked/cli`: `buildViteApp`, `hasViteConfig`, `publishApp`, `serveCompiledApp`,
  `validateCompiledAppArtifacts`, `createReleaseManifest`, `serializeReleaseManifest`,
  `writeReleaseManifest`, `buildReleasePrefix`, `releaseObjectKey`, `getCacheControl`,
  `planReleasePublish`, `publishRelease`, `loadReleaseManifest`, `resolveAppAssetsStore`,
  `normalizeAccessURL`, `resolveBuildTarget`, `resolveDeclaredStaticAssets`, `resolveReleaseIdentity`,
  `resolveSourceRevision`, `releaseBaseURL`, `VITE_OUTPUT_DIR`, the path helpers, and the release
  types.

  Apps must build with `build.outDir: 'public/bundles'` and `build.manifest: true` (both already set
  by `createViteConfig`) and must not set `base` themselves; see the README.

  Requires `@_linked/core` 2.20.1 for the purpose-named file stores and `IFileStore.statFile`.

## 1.18.0

### Minor Changes

- [#98](https://github.com/linked-fw/cli/pull/98) [`0d2c4c0`](https://github.com/linked-fw/cli/commit/0d2c4c04f7354af8add4a31c2780597b61d27098) Thanks [@flyon](https://github.com/flyon)! - `setup-publish` scaffolds the consolidated pipeline: two thin caller stubs (`pr.yml`, `publish.yml`) for the shared reusable workflows in `linked-fw/.github` instead of three standalone workflows, and `--configure-github` applies the uniform branch-protection profile (required check `checks / Build & Test`, non-strict, admins enforced). `publishConfig.provenance` is no longer stripped now that publishing is OIDC-first, and `--dual-branch` is a deprecated no-op.

## 1.17.0

### Minor Changes

- [#94](https://github.com/linked-fw/cli/pull/94) [`b4140fd`](https://github.com/linked-fw/cli/commit/b4140fdb7ed0face4978d5436e0cee2876eb1d09) Thanks [@flyon](https://github.com/flyon)! - npm is now the CLI's default package manager; yarn is detected, not assumed.

  A new `detectPackageManager()` walks up from the directory being acted on and
  only reports `yarn` when the tree actually is a yarn project (`yarn.lock`,
  `.yarnrc.yml`, a vendored `.yarn/releases/`). The nearest marker wins, so an npm
  package checked out inside a yarn workspace is treated as npm. Everything else
  is npm. Existing yarn monorepos keep working; `linked yarn` (safe-yarn) is
  unchanged.

  What changed per command:

  - `linked build-workspace` runs each package's build with `npm run build`
    instead of always `yarn build` (still `yarn build` inside a yarn workspace).
  - `linked build <path>` (the editor hook) invokes the `linked` binary via
    `npx --no-install` instead of always `yarn exec` (yarn, including a vendored
    release, is still used inside a yarn workspace).
  - `linked create-package` installs with npm unless the new package lands inside
    an existing yarn project. `planPackageSetup()` gained an
    `insideYarnProject` argument; having yarn on `PATH` no longer selects it. The
    closing hint now names the package manager that was actually used.
  - `linked publish` uses `npm version … --no-git-tag-version && npm publish`
    outside a yarn project (Berry's `yarn version` / `yarn npm publish` is kept
    inside one).
  - The backend TS compile step uses `npx --no-install tsc` outside a yarn
    project.
  - Capacitor setup installs with npm and writes `npx cap …` / `npm run …`
    scripts instead of `yarn cap …`.
  - The `create-package` template (`defaults/package/package.json`) builds with
    `npm run …` and bare local bins, so a scaffolded package no longer needs yarn.

  Also: the CLI's own `build`, `dev`, `test` and `format` scripts no longer shell
  out to `yarn`, so `npm run build` works without yarn installed (previously it
  failed under Yarn Berry with "the nearest package directory doesn't seem to be
  part of the project", and needed a Yarn 1 shim). Stale yarn mentions in the
  README, help text and comments now say npm.

### Patch Changes

- [#94](https://github.com/linked-fw/cli/pull/94) [`2ec3601`](https://github.com/linked-fw/cli/commit/2ec3601cd473ffbcbd6bfd5fdf4031c28efb48ab) Thanks [@flyon](https://github.com/flyon)! - Declare npm as the package manager for this repo and mark `package-lock.json` as a generated file.

## 1.16.0

### Minor Changes

- [#93](https://github.com/linked-fw/cli/pull/93) [`4b944dc`](https://github.com/linked-fw/cli/commit/4b944dc5a0a37b7858cb8f34d078879965f8b648) Thanks [@flyon](https://github.com/flyon)! - `create-app` now scaffolds web apps with npm.

  The web template used to install with yarn (and prompted for a package manager
  when both were on PATH); it now always runs `npm install`, matching the
  react-native template, and the next-steps message prints `npm start`. The empty
  `yarn.lock` that create-app wrote to pin down Yarn's project-root search is no
  longer created, so a new app has a single npm lockfile.

  create-app also strips every yarn project file from the clone (the legacy
  `yarnrc.yml.template` it used to rename into `.yarnrc.yml`, plus `.yarnrc.yml`,
  `.yarn/` and any `yarn.lock` the template still carries), so a scaffolded app is
  an npm project end to end.

## 1.15.3

### Patch Changes

- [#73](https://github.com/linked-cm/cli/pull/73) [`92e8f6b`](https://github.com/linked-cm/cli/commit/92e8f6ba07b80f3a72adae9238bd855fc94869b6) Thanks [@abdipramana](https://github.com/abdipramana)! - `linked start --vite`: widen development config discovery so apps that predate
  the current filenames still start.

  - The app's linked config is now looked up as `linked.config.js` **or** the
    legacy `lincd.config.js` (current name wins when both exist). Apps that never
    renamed the file silently lost their whole `server` block — `cachePaths`,
    `apiOnly` and the rest of LinkedServer's options — because only the new name
    was read. The lookup is exposed as `resolveLinkedConfigPath()`.
  - SSR page discovery also skips `*.d.ts` files in `src/pages/` (alongside the
    existing `.test` / `.spec` skip). Type declarations have no runtime module,
    so preloading them into the SSR graph only produced errors.
  - The backend storage config is discovered under several legacy filenames
    (`backend-storage-config.*`, `scripts/backend-storage-config.*`,
    `scripts/storage-config.js`) in addition to `linked.backend.storage.*`.

## 1.15.2

### Patch Changes

- [#71](https://github.com/linked-cm/cli/pull/71) [`b3e482b`](https://github.com/linked-cm/cli/commit/b3e482bdd55a43fb5fe9a11ab58d06e6bea66f5d) Thanks [@carlenmy](https://github.com/carlenmy)! - `createViteConfig`: give each app a unique HMR websocket port, derived from its
  dev port (`PORT` env override, else `opts.port`), instead of Vite's shared
  default `24678`.

  Every app built on `createViteConfig` defaulted to `24678` for HMR, so running
  two of them at once (parallel worktrees / multiple `@_linked` apps on one
  machine) collided — `WebSocket server error: Port 24678 is already in use`, and
  HMR silently broke for the loser. The port is now `24678 + (devPort - 4040)`, so
  apps that already use distinct dev ports get distinct HMR ports for free.

  The derivation lives in the new exported `hmrPortFor()` helper and is defensive
  about its input: a `PORT` that is not a whole port number (`PORT=abc`, a
  negative or out-of-range value) falls back to the `4040` default rather than
  producing `NaN`, and the derived port is clamped into `1024`–`65535`. Apps can
  still override via `server.hmr` in their own merged config.

## 1.15.1

### Patch Changes

- [#72](https://github.com/linked-cm/cli/pull/72) [`3bab3ab`](https://github.com/linked-cm/cli/commit/3bab3ab287ad72dff74c21f15d93a6229702b0e6) Thanks [@flyon](https://github.com/flyon)! - Backend provider HMR reloads are now debounced and serialised.

  `vite.watcher.on('change')` called `server.onSourceChange(pkg)` once per changed
  file with no debounce and no queue. Since `onSourceChange` disposes a package's
  providers and re-registers their Express routes, it mutates the shared router
  stack — and a multi-file save, a format-on-save, or a branch switch ran several
  of those dispose/re-register cycles concurrently against that same stack with
  nothing ordering them.

  Changed packages are now collected over a 150 ms window and their reload cycles
  run one at a time on a promise chain. Reload failures are still logged per
  package and no longer abort the cycles queued behind them.

  No API change; dev-server behaviour only.

## 1.15.0

### Minor Changes

- [#86](https://github.com/linked-cm/cli/pull/86) [`1f8908f`](https://github.com/linked-cm/cli/commit/1f8908fa276a5b65ed3ffe1c1e3bc23417ef9043) Thanks [@flyon](https://github.com/flyon)! - Always rewrite emitted ESM import specifiers

  `linked build` appends `.js` (or `/index.js`) to relative specifiers in `lib/esm` for every package, with no
  opt-in. The rewrite covers the emitted `.d.ts` declarations as well as the `.js`, so consumers on TypeScript
  `node16`/`nodenext` resolution get valid declarations. For a package that already writes `.js` specifiers the
  rewrite is a no-op.

  It runs at the end of the build, after the assets and hand-written declarations have been copied into `lib` and
  after stale output has been removed, so every specifier is resolved against the files the package actually ships.
  Asset imports such as `./styles.scss` resolve and are left as written, copied `.d.ts` files are rewritten too, and
  a leftover `x.js` can no longer make `./x` point at a file the cleanup then deletes.

  Also in this release:

  - The `missing_extension` rule is gone from the import check, in the build gate and in `linked check-imports`.
    Extensionless relative imports in source no longer fail the build; the rewrite warns about any relative
    specifier it cannot resolve, and Vite, Metro and `tsc` catch the rest. `outside_package` and the
    internal-import rule remain hard errors for every package.
  - The rule that stops a package reaching into another Linked package's internals now actually fires. It matched
    only import paths containing the literal string `lincd`, so after the rename to the `@_linked/*` scope it was a
    no-op for every current package: `@_linked/core/lib/esm/utils/Shape` passed. It now matches `@_linked/<pkg>/...`
    as well as `lincd`-prefixed package names, on a `/src/` or `/lib/` path segment, and is called
    `isInternalLinkedImport`. This can fail builds that previously passed — which is the point: such an import
    breaks when the other package changes its build layout and bypasses its exports map. Import the public subpath
    instead. Relative specifiers are exempt, so a local `./lib/helpers` is still fine.
  - Both import rules now see every form that names a module — `export ... from`, `import()` in value and type
    position, and `import x = require()` — not just `import ... from`.
  - `linked check-imports` prints the report and exits 1 when an import is invalid, instead of exiting 0.
  - `linked build` reports failures accurately: a step that fails names itself instead of a bare "Build failed",
    and a failed build always exits non-zero, including under `--silent` and when building updated packages.
  - `isImportOutsideOfPackage` normalises the path before judging it, so `./a..b` is no longer flagged and
    `../a/../b` is counted as the one level it actually climbs.
  - A relative specifier with a trailing slash (`./file/`) names a directory, so it resolves to `./file/index.js`
    and never to a sibling `./file.js`.

  A package without a `tsconfig-esm.json` has no ESM build, so the rewrite step is skipped rather than failing. When
  `tsconfig-esm.json` is present but `lib/esm` was not emitted, the build fails.

## 1.14.1

### Patch Changes

- [#83](https://github.com/linked-cm/cli/pull/83) [`566cb44`](https://github.com/linked-cm/cli/commit/566cb44f8728f25e852987ed4426063df9575492) Thanks [@flyon](https://github.com/flyon)! - React Native template: the integration test setup now tells apart "Docker is not installed", "Docker Compose is unavailable" and "Compose Fuseki is not running" (unit-tested in the scaffold); the integration Jest config comment says "Integration tests". README: document that `linked build` exits 1 whenever the build does not succeed (including in a `linkedApp` or a package without `linkedPackage: true`), and 0 with warnings. Reworded a stale migration comment in `linked start`.

## 1.14.0

### Minor Changes

- [#81](https://github.com/linked-cm/cli/pull/81) [`d1c0729`](https://github.com/linked-cm/cli/commit/d1c07296a9470ed3c995ce83a9ade22c0632395c) Thanks [@flyon](https://github.com/flyon)! - `create-app --template react-native` now scaffolds the Linked backend next to the app.

  - `services/api`: an API-only Linked backend (`linked start --api-only`) on `@_linked/server`, with Fuseki through `linked.backend.datasets.json`, a local file store (or `S3FileStore` when the S3 variables are set), a Fuseki reachability check and `node --test` unit tests.
  - A root `docker-compose.yml` for Fuseki (`secoresearch/fuseki:5.5.0`, host port `FUSEKI_PORT`), root scripts `fuseki:up`, `fuseki:down`, `api`, `check:react`, `lint`, `typecheck`, `test` and `test:integration`, a root ESLint flat config (with a rule that keeps `apps/mobile` on `@_linked/server` subpath imports) and a "Before every PR" checklist in the README (the template ships no CI workflow).
  - Pins `@_linked/server` 2.3.0, `@_linked/server-utils` 1.2.0 and `@_linked/cli` 1.13.0.
  - `apps/mobile/babel.config.js` registers a Babel plugin that strips JSON import attributes (`import('x.json', { with: { type: 'json' } })`), so Metro bundles Linked ontology packages.
  - `resolveApiUrl` ignores a non-string `extra.apiUrl`: the dev-client manifest delivers `null` as `{}`, which crashed the app with "LincdServerProxy requires a root URL".
  - `apps/mobile` imports `@_linked/react/native` (1.5.0) instead of its own render defaults, resolves the API URL in `app.config.ts` and `src/shell/env.ts`, and sends queries to the API through `BackendAPIStore`. The root `overrides` entry is gone.
  - An example add/edit/delete screen (`PersonOverview`, `PersonPreview`), ported from the web app-template to React Native with `@_linked/schema`'s `Person`, with a Jest integration test against the running API and Fuseki.
  - The shapes package sets `"linked": {"extensionlessImports": true}`, so `linked build` emits Node-loadable `lib/esm`.
  - With `linked.extensionlessImports`, `linked build` fails when `lib/esm` was not emitted (no `tsconfig-esm.json`), finishes "with warnings" listing every relative specifier it could not resolve, and handles `'.'`, `'..'` and `'./dir/'`. `linked build` now exits non-zero when the build fails.
  - README: documents `linked start --api-only` / `server.apiOnly`, the `extensionlessImports` flag, and the react-native template as it is now.
  - Integration tests only reset a Fuseki that is this repo's Compose `fuseki` on localhost (`docker compose port fuseki 3030`) with a `-test` dataset. They read `services/api/.env` (the shell wins), pass every `FUSEKI_*` variable to the API explicitly, blank the S3 variables (removing `AWS_REGION`, which `@_linked/s3` rejects when empty), and kill the API's process group on timeout, early exit, SIGINT, SIGTERM and exit. `INTEGRATION_API_BIN` and `INTEGRATION_API_TIMEOUT_MS` exist for testing that cleanup.
  - Load order is enforced by imports: `storage.ts` imports `env.ts`, and the example linked components import `storage.ts`. The default API port is shared from `apps/mobile/src/shell/apiPort.json`.
  - `wait-for-fuseki.mjs` honours `WAIT_FOR_FUSEKI_TIMEOUT_MS`. New tests: `storage.test.ts` (load order) and `waitForFuseki.test.mjs`. Local uploads go to `services/api/data/uploads/`, which is gitignored.
  - `linked call` (a direct `callBackendMethod`) now prints the error and exits 1 when the method is unmatched or fails, instead of an unhandled rejection.
  - The Fuseki dataset names (`<prefix>-dev`, `<prefix>-test`) are stamped from the app prefix.
  - Shipped dotfiles are restored at any depth, and `env.example.template` becomes `.env.example`.

## 1.13.0

### Minor Changes

- [#79](https://github.com/linked-cm/cli/pull/79) [`fd27a8d`](https://github.com/linked-cm/cli/commit/fd27a8d827b591c2d6db6bd2a7db1aa1de94b71d) Thanks [@flyon](https://github.com/flyon)! - Add `linked start --api-only` for a Linked backend without a web frontend.

  - No `vite.config.*` is required: without one, Vite runs with the `createViteConfig()` defaults inline, so TypeScript, decorators and extensionless imports in source-only shape packages still work.
  - No `src/App.tsx` or `src/routes.tsx` is loaded. The CLI sets `server.apiOnly` on the LinkedServer config instead of the page rendering hooks, so `/call/...` and `/api/...` routes are served and page requests get a 404 (needs a `@_linked/server` release that honours `server.apiOnly`).
  - The mode is explicit and never inferred from missing files. `server.apiOnly: true` in `linked.config.js` turns it on too.
  - `LinkedServerConfig` gains the `apiOnly` field.

  Add `"linked": {"extensionlessImports": true}` to a package's `package.json` for packages whose source uses extensionless relative imports (for example, shapes shared with React Native, where Metro does not map `.js` specifiers to `.ts` source).

  - `linked build` skips the "Checking imports" step for that package and logs that it did.
  - After compiling ESM, it appends `.js` (or `/index.js` for a directory) to extensionless `./` and `../` specifiers of static imports, exports and `import()` calls in `lib/esm/**/*.js`, so the output loads under Node. Specifiers it cannot resolve are left unchanged with a warning. `.d.ts` files are not rewritten.
  - Packages without the field build exactly as before.

  Fix linked-package discovery in `linked start` for apps inside an npm/yarn workspaces monorepo: dependencies are now resolved the way Node resolves them, walking up parent `node_modules` directories to the workspace root. A linked package hoisted to the root `node_modules` is found, so the app no longer falls into standalone mode (which dropped the `development` export condition).

  In workspace mode, `linked start` now bundles only the discovered source workspaces through Vite SSR (`ssr.noExternal`). Published framework packages installed in `node_modules` (such as `@_linked/core`) stay external and load through Node. Before, every `@_linked/*` package was force-bundled, so Vite ran its own `@_linked/core` while a store loaded by core's `loadStores` through a native `import()` (for example `@_linked/fuseki/shapes/FusekiStore`) pulled in a second, Node-loaded core. That split the shape registry ("Cannot resolve an rdf:type for shape"). An installed package that depends (directly or transitively, through `dependencies` or `peerDependencies`) on a discovered workspace is bundled too. For example, when `@_linked/core` is itself a source workspace, a published `@_linked/fuseki` goes through Vite and uses the same core. Only the dependency closure of the app and its workspaces is scanned.

## 1.12.0

### Minor Changes

- [#77](https://github.com/linked-cm/cli/pull/77) [`38cf9a7`](https://github.com/linked-cm/cli/commit/38cf9a77dbeab632e617846a51d75c41a6f6edda) Thanks [@flyon](https://github.com/flyon)! - Add `linked create-app <name> --template react-native`, which scaffolds a Linked React Native monorepo.

  The template ships in the CLI as `defaults/app-react-native` and needs no git clone. It generates an npm
  workspaces monorepo:

  - `apps/mobile`: an Expo SDK 57 / React Native 0.86 / React 19.2 app, with its Metro and Jest configuration
    already set up for `@_linked/*`, and render defaults that replace `@_linked/react`'s `<svg>` loader and error
    elements. Tests cover shape registration and those defaults.
  - `packages/<prefix>-shapes`: a Linked shapes package, consumed as TypeScript source.
  - `services/api`: a backend stub.

  The app's identity is stamped into named places only: the shapes package name, the monorepo name, and
  `app.json` `name`, `slug` and the reverse-domain `ios.bundleIdentifier`. The `${…}` substitution the web template
  uses is not applied, so template literals in the sources stay intact. Dependencies install with npm. `ios/` is
  generated by `expo run:ios` and is not committed. `--template web` stays the default and is unchanged.

  Before writing anything, the React Native path checks that `--app-prefix` matches `^[a-z][a-z0-9-]*$` (it becomes
  a directory, an npm package name, a bundle-ID label and part of a Jest pattern) and refuses a target folder that
  exists and is not empty. A failed `npm install` keeps the files but fails the command, and `create-app` exits
  non-zero whenever it fails. The template pins `expo-dev-client` and `@react-native/jest-preset` explicitly, so it
  does not depend on npm auto-installing peers.

  Also fixes `linked create-package` when the CLI is installed from npm. npm honoured the template's nested
  `.npmignore` when packing the CLI, so `defaults/package/src` was missing from the published tarball and new
  packages had no `src/`. Yarn-packed builds were unaffected. The template now ships the file as
  `npmignore.template`, and `create-package` renames it back. `.gitignore` files in templates get the same
  treatment.

### Patch Changes

- [#77](https://github.com/linked-cm/cli/pull/77) [`32791fd`](https://github.com/linked-cm/cli/commit/32791fd80b3c2b8849a35dfa4483785b601cc8b2) Thanks [@flyon](https://github.com/flyon)! - Publish only what the CLI needs at runtime: a `files` allowlist (`lib`, `defaults`, README, CHANGELOG, LICENSE) keeps test fixtures, Playwright `test-results/` and `package-lock.json` out of the tarball.

  Fix `linked create-package` failing at its final step. With Yarn 2+ the new package was installed with Plug'n'Play (no `node_modules`), so `npm exec linked build` could not find the binary. Scaffolded packages now get `nodeLinker: node-modules` under Yarn 2+, the initial build runs through the CLI that is already executing, and a failed install or build sets a non-zero exit code.

## 1.11.2

### Patch Changes

- [#74](https://github.com/linked-cm/cli/pull/74) [`b6969b1`](https://github.com/linked-cm/cli/commit/b6969b174a7e0c571a318aff7b69c601d97f3e41) Thanks [@flyon](https://github.com/flyon)! - Make `linked create-package` produce a package that builds.

  Four things stopped it, none of which the scaffolded output survived:

  - The final step ran `npm exec lincd build`. `lincd` is the **old** CLI's binary, and its
    compiled output imports `lincd/lib/esm/utils/LinkedFileStorage.js`, which the current
    workspace does not ship. The result was `Could not install dependencies` and no build.
    It now runs `linked build`.
  - The template's `src/package.ts` destructured `linkedComponent` from `linkedPackage()`.
    That is not part of core's `LinkedPackageObject` — component binding lives in
    `@_linked/react` — so every new package failed to compile on its own boilerplate.
  - The ontology template imported `NamedNode` from bare `@_linked/core`. The symbol no
    longer exists there, and the bare specifier cannot resolve under the template's
    `moduleResolution: "node"` anyway. It now uses `NodeReferenceValue`, matching how the
    framework's own ontologies are written.
  - `src/index.ts` had `import './types'` with no extension, which the CLI's own import check
    rejects.

  Verified by scaffolding a package and building it: ESM, CJS, dual-package output, import
  check and dependency check all pass with no edits.

## 1.11.1

### Patch Changes

- [#68](https://github.com/linked-cm/cli/pull/68) [`441372f`](https://github.com/linked-cm/cli/commit/441372f82706abb7b89d08d5b3b4348df04c5554) Thanks [@flyon](https://github.com/flyon)! - `linked create-app` now stamps the chosen app identity into the scaffolded app. The app template ships without `${var}` scaffold placeholders (so a raw clone boots on defaults), so create-app writes the real per-app values after cloning: `.env`/`.env.example` (`APP_NAME`, `APP_PREFIX`), `package.json` `name`/`displayName`, the runtime `linkedPackage(...)` id in `src/package.ts`, and the pm2 / VS Code launch names. Both the `--app-name` flag and the interactive prompt now produce an app that carries the chosen name (previously every scaffolded app inherited the template defaults).

## 1.11.0

### Minor Changes

- [#66](https://github.com/linked-cm/cli/pull/66) [`e11d012`](https://github.com/linked-cm/cli/commit/e11d012d05b61e13ae6ebe7e2ca5b6d59df47bee) Thanks [@flyon](https://github.com/flyon)! - Native `.env` support, app-name for the client bundle, and standalone SSR single-instance fixes.

  - **`.env` loading** — `ensureEnvironmentLoaded` now loads the app environment from a flat `.env` via Node's native `process.loadEnvFile` (no `env-cmd` dependency) when no `.env-cmdrc.json` is present. `.env-cmdrc.json` still takes priority when it exists (profile-based, honours `--env a,b`), so existing apps are unaffected. When neither file exists the cli no longer hard-exits — it relies on the ambient environment (e.g. env injected by a host at spawn time). The original shell environment is still re-applied last, so it wins over file values.
  - **`process.env.APP_NAME`** is now inlined into the client bundle (like `SITE_ROOT`/`NODE_ENV`), so components can render the app display name; defaults to `'Linked App'` when unset.
  - **Standalone SSR** now dedupes and bundles the React-context holders (`@_linked/server-utils`, `@_linked/react`) into a single instance, fixing a null `AppContext` during SSR in ejected/standalone apps.

## 1.10.0

### Minor Changes

- [#64](https://github.com/linked-cm/cli/pull/64) [`b16a090`](https://github.com/linked-cm/cli/commit/b16a0902943ff361e31d15d7779922cc5fca811f) Thanks [@flyon](https://github.com/flyon)! - - Standalone apps: framework packages (`@_linked/*` / `lincd-*`) are excluded from Vite's dep-optimizer so the browser loads one copy of each — fixes class-name duplication (`Person`→`Person2`) that broke cross-runtime shape lookup and the app's write path.
  - The client build now defines `process.env.SITE_ROOT` / `NODE_ENV` (webpack `EnvironmentPlugin` parity); apps add their own public env vars via `define` in their `vite.config.ts`.
  - A single `FRAMEWORK_PKG_PATTERNS` constant now drives every single-instance lever (`optimizeDeps.exclude`, `ssr.noExternal`).

## 1.9.1

### Patch Changes

- [#62](https://github.com/linked-cm/cli/pull/62) [`61be66a`](https://github.com/linked-cm/cli/commit/61be66a63d915e80fb0b2c1d12820a23dfbff17a) Thanks [@flyon](https://github.com/flyon)! - Workspace-member clones (e.g. per-branch `apps/<app>/<branch>` checkouts with symlinked `@_linked/*` sources) now boot under `linked start`: their linked deps are excluded from Vite's dep optimizer so the workspace source resolver handles them, instead of esbuild failing to pre-bundle symlinked package subpaths (`No known conditions for ./shapes/SHACL`).

## 1.9.0

### Minor Changes

- [#59](https://github.com/linked-cm/cli/pull/59) [`98dbb5a`](https://github.com/linked-cm/cli/commit/98dbb5a7767aed3ee1da62009c096eeb76b2c377) Thanks [@flyon](https://github.com/flyon)! - ESM-only. Dropped the CommonJS build; ships ES modules only (`type: module`, no `require` export condition, no `lib/cjs`). Fixed the root `types` field. CJS consumers on Node 22+ can `require()` it (sync ESM) or use dynamic `import()`.

- [#59](https://github.com/linked-cm/cli/pull/59) [`647417b`](https://github.com/linked-cm/cli/commit/647417bdcfbd5603daeb02ffd9ddc94f702a960e) Thanks [@flyon](https://github.com/flyon)! - Standalone dev + template git-clone scaffolding:

  - **Standalone dev resolution** — `createViteConfig` now detects when an app is NOT inside a workspace (lib-only npm install of `@_linked/*`) and resolves those deps via `import → lib/esm` (conditions `['module','node']`) instead of the `development → src` export they don't ship. Fixes "Failed to load `@_linked/server/shapes/LinkedServer`" on a clean install. Monorepo/workspace dev is unchanged.
  - **`create-app` clones the template repo** — new apps are scaffolded by `git clone`-ing `linked-cm/app-template` (single source of truth, same repo the host app's server-side project creation uses) instead of copying a bundled defaults tree. The bundled `defaults/app-with-backend` is removed.
  - Removed the orphaned tsx `register`/`register-css-only` loaders (+ `tsx` dep); apps run plain `linked start` (Vite handles TS transform).

## 1.8.2

### Patch Changes

- [#57](https://github.com/linked-cm/cli/pull/57) [`e8385bd`](https://github.com/linked-cm/cli/commit/e8385bd4d4287afd85fbb86d6d4d20b1ea7152a7) Thanks [@flyon](https://github.com/flyon)! - CLI sub-template imports updated to use `@_linked/core` instead of legacy
  `lincd/...`:

  - `defaults/shape.ts` — `Shape` + `NamedNode` from `@_linked/core`
  - `defaults/package/src/package.ts` — `linkedPackage` from `@_linked/core/utils/Package` (clean 1:1 swap; `@_linked/core` exports it identically)
  - `defaults/package/src/ontologies/example-ontology.ts` — `NamedNode` + `createNameSpace` from `@_linked/core` (unused `lincd-jsonld` import dropped)

  **Important caveat — TODO comments inline in the template files explain**:
  the `package.ts` template is a clean working swap. The `shape.ts` and
  `ontologies/example-ontology.ts` templates' generated output **will fail
  to compile** because `@_linked/core` doesn't export `NamedNode` or
  `Literal` as runtime classes — the new framework architecture moved past
  direct node construction. Templates need a rewrite to emit the modern
  getter-only `@_linked/*` shape pattern (see `@_linked/schema/shapes/Person.ts`).
  The import-path change is a deliberate signal-of-intent that lands
  incomplete; the actual template rewrite is tracked as downstream
  Shape-Builder / Ontology-Manager review work.

  Users of `linked create shape Foo` and `linked create package Bar`: if you
  hit "Cannot find name NamedNode" or "Cannot find name Literal" errors
  in scaffolded files, you've hit the documented gap. The fix path is the
  template rewrite, not reverting to legacy lincd.

## 1.8.1

### Patch Changes

- [#54](https://github.com/linked-cm/cli/pull/54) [`5d475c7`](https://github.com/linked-cm/cli/commit/5d475c718a5435ebf8d9ce0db358ebcb84a91642) Thanks [@flyon](https://github.com/flyon)! - `setup-publish` now generates publish workflows that author the changesets "Version Packages"
  PR (and, for dual-branch, the post-release sync) via an org **GitHub App token**
  (`actions/create-github-app-token`, org secrets `RELEASE_APP_ID` / `RELEASE_APP_PRIVATE_KEY`)
  instead of the default `GITHUB_TOKEN` — so those PRs' checks run without a manual "Approve and
  run" gate. The dual-branch template's version-only `sync-version-to-dev` job is replaced by a full
  **back-merge `main -> dev`** (carrying the version bump, CHANGELOG, and changeset deletions, so dev
  never re-releases consumed changesets). `--configure-github` also enables "Allow auto-merge" so the
  back-merge PR self-merges once checks pass.

## 1.8.0

### Minor Changes

- [#52](https://github.com/linked-cm/cli/pull/52) [`3b5d645`](https://github.com/linked-cm/cli/commit/3b5d645ac6f10851bc3aee055a9f312186fbf606) Thanks [@flyon](https://github.com/flyon)! - Four scaffolding/runtime fixes from first external-user feedback:
  - **Template `src/package.ts` now imports from `@_linked/react/package`** instead of `@_linked/core/utils/Package`. Core's `LinkedPackageObject` doesn't expose `linkedComponent` / `linkedSetComponent` (they're React-only) — the old import caused `tsc` to error on a fresh scaffold the moment a user added their first shape. Requires `@_linked/react@>=1.3.1` (which fixed the recursion in `linkedPackage`).
  - **`linked` CLI swapped `tsx` for a custom esbuild-based ESM loader** for TS/TSX user code. tsx hardcodes esbuild's default decorator emit (TC39 standard) and ignores `experimentalDecorators` in the user's tsconfig — silently breaking `@literalProperty` / `@objectProperty` / `@linkedShape` everywhere, since `@_linked/core` ships legacy-signature `(target, propertyKey, descriptor)` decorators. The new loader at `lib/esm/loaders/ts-loader.mjs` reads the user's `tsconfig.json`, force-enables `experimentalDecorators: true` in the esbuild `tsconfigRaw`, preserves import-attribute (`with { type: 'json' }`) syntax, and backfills extension-less relative imports. Net effect: legacy decorator emit just works, no esbuild-bundle workaround needed for scripts.
  - **`create-app` now writes an empty `yarn.lock` in the new app**. Without it, Yarn climbs ancestor dirs looking for a project root and may decide an ancestor's stray `yarn.lock` is "the project" — aborting install with "the nearest package directory doesn't seem to be part of the project declared in <ancestor>".
  - **Template `linked.backend.storage.ts` and `src/linked.frontend.storage.ts` use `with { type: 'json' }`** for the JSON dataset config imports, replacing the deprecated `assert { type: 'json' }` syntax (which Node 22+ rejects).

## 1.7.0

### Minor Changes

- [#50](https://github.com/linked-cm/cli/pull/50) [`182b907`](https://github.com/linked-cm/cli/commit/182b9075d806121b0324bf9c2c956ace549e50e2) Thanks [@flyon](https://github.com/flyon)! - `create-app` now picks between npm and yarn deliberately instead of silently preferring yarn:
  - If only one of `npm` / `yarn` is on `PATH`, that one is used.
  - If both are installed AND the user is running interactively, `create-app` asks `Package manager [npm/yarn] (default: yarn):`. Empty answer keeps the old default (yarn). Typing `npm` or `yarn` overrides.
  - If both are installed but flags (`--app-name` / `--app-prefix` / `--app-domain`) were passed, no prompt — yarn wins, matching the previous non-interactive default.
  - The chosen package manager flows through the install step AND the final "next command" hint, so the copy-paste line at the end is always `cd my-app && npm start` or `cd my-app && yarn start` matching what was actually installed (instead of always showing `npm start` with a yarn comment).

  Why this matters: scaffolding with yarn but then running `npm start` (without re-running `npm install`) used to leave critical packages unresolved at webpack-compile time. Picking one PM and reusing it removes that footgun.

## 1.6.4

### Patch Changes

- [#48](https://github.com/linked-cm/cli/pull/48) [`dce9cb5`](https://github.com/linked-cm/cli/commit/dce9cb5e669b40f131494bbf5ed5c6990bb02cb3) Thanks [@flyon](https://github.com/flyon)! - Template `tsconfig.json` switched from `moduleResolution: "node"` to `moduleResolution: "bundler"`. The classic Node resolver doesn't honor the `exports` field in package.json, and `@_linked/react` (and friends) declare types only inside `exports[".".types]`, not as a top-level `types` field. The result was a fresh scaffold compiling cleanly with yarn install but exploding under webpack/ts-loader:

  ```
  TS2307: Cannot find module '@_linked/react' or its corresponding type declarations.
    There are types at '.../node_modules/@_linked/react/lib/esm/index.d.ts', but
    this result could not be resolved under your current 'moduleResolution' setting.
    Consider updating to 'node16', 'nodenext', or 'bundler'.
  ```

  `bundler` is the right choice for a webpack-bundled app — it honors `exports`, doesn't require `.js` extensions on relative imports, and doesn't enforce full ESM strictness.

## 1.6.3

### Patch Changes

- [#46](https://github.com/linked-cm/cli/pull/46) [`c1aa8d4`](https://github.com/linked-cm/cli/commit/c1aa8d49306a26513eb4826ab5ed9cbb98bc01d1) Thanks [@flyon](https://github.com/flyon)! - Two install-time fixes:
  - **Template `eslint-plugin-react-hooks` bumped to `latest`** (from `^4.6.0`). The old range maxed out at eslint 8, but `eslint: "latest"` resolves to 10, so a fresh `npm install` after `create-app` blew up with `ERESOLVE could not resolve peer eslint`. Yarn was permissive enough to silently accept the mismatch, which is how it slipped past create-app's install step.
  - **Install spinner no longer swallows warnings.** Even on a 0-exit install, stderr (peer-dep warnings, deprecations, ERESOLVE warns) is now printed under the green checkmark. Silent installs hide real problems that bite users the moment they touch the lockfile.

## 1.6.2

### Patch Changes

- [#44](https://github.com/linked-cm/cli/pull/44) [`e366008`](https://github.com/linked-cm/cli/commit/e366008075ddee7774a30ae4d99d4acf30582b90) Thanks [@flyon](https://github.com/flyon)! - `linked start` no longer aborts standalone (non-workspace) apps. `getLincdPackages()` used to print "Could not find package workspaces" and call `process.exit()` when no `workspaces` field was present in the nearest `package.json`. That broke `npm start` for every `npx @_linked/cli create-app …` scaffold, since the resulting app is a single-package repo with no workspaces.

  It now returns `[]` in that case — there simply are no local workspace packages to scan, which is the correct answer for a standalone app. Monorepo behavior is unchanged.

## 1.6.1

### Patch Changes

- [#42](https://github.com/linked-cm/cli/pull/42) [`81ac274`](https://github.com/linked-cm/cli/commit/81ac2740d9d98b1755a27c54174e6225a45da158) Thanks [@flyon](https://github.com/flyon)! - Stripped `@_linked/auth` from the default scaffold. It was wired in (`<ProvideAuth>` in `App.tsx`, `RequireAuth` import in `routes.tsx`) but no signin provider was configured, so it did nothing — while still dragging the entire legacy `lincd-*` chain (`foaf`, `lincd-input`, `lincd-mui-base`, `lincd-rdfs`, `lincd-sioc`) into the dep tree and crashing on startup with `Error: Multiple versions of LINCD are loaded` (both `lincd@1.0.3` and `@_linked/core` claim the same `globalThis.lincd` key).

  To add sign-in back: `yarn add @_linked/auth`, wrap `<AppRoutes/>` in `<ProvideAuth>`, import `RequireAuth`, set `requireAuth: true` on the route you want protected. Inline comments in `App.tsx` and `routes.tsx` show where.

## 1.6.0

### Minor Changes

- [#40](https://github.com/linked-cm/cli/pull/40) [`582ad13`](https://github.com/linked-cm/cli/commit/582ad13dc947d59b51df499dc223260f602c1b09) Thanks [@flyon](https://github.com/flyon)! - Simplified the package to ship a single bin (`linked`). The legacy `lincd`, `lincd-cli`, and `lnk` aliases are gone.

  With only one bin, npx can resolve it without `-p`:

  ```sh
  npx @_linked/cli@latest create-app my-app
  ```

  If you previously used `lincd` or `lincd-cli` from `@_linked/cli` (the deprecation shim), switch to `linked`. The `lnk` short alias was undocumented and has been removed alongside.

## 1.5.2

### Patch Changes

- [#38](https://github.com/linked-cm/cli/pull/38) [`d56f6ab`](https://github.com/linked-cm/cli/commit/d56f6ab8c006e7204216ba8a0781f5cd23f98334) Thanks [@flyon](https://github.com/flyon)! - Template polish + create-app UX:
  - **Cleaner install output.** The verbose `Replacing variables in files …` log is gone. `yarn install` / `npm install` output is now hidden behind an `ora` spinner during scaffolding — on failure, the captured stdout/stderr is dumped so you still see what went wrong.
  - **Page1 tabs render only after mount.** Radix's `useId()` auto-IDs drift between `<StaticRouter>` (server) and `<BrowserRouter>` (client) trees, producing an `aria-controls did not match` React hydration warning. The showcase now defers `Tabs.Root` to after hydration so the warning is gone. The header still renders during SSR so the page isn't blank on first paint.
  - **Inactive tab panels stay hidden.** Added a `.TabPanel[hidden], .TabPanel[data-state='inactive'] { display: none; }` rule so the grid layout no longer overrides Radix's `[hidden]` attribute and leaks empty grid containers below the active tab.
  - **Bumped template fuseki dep to `^2.0.1`** which has `[FusekiStore] SPARQL …` per-query logs gated behind `DEBUG_FUSEKI=1`.

## 1.5.1

### Patch Changes

- [#36](https://github.com/linked-cm/cli/pull/36) [`fc37baa`](https://github.com/linked-cm/cli/commit/fc37baa54874d64349622b56b05d14f691bafb1c) Thanks [@flyon](https://github.com/flyon)! - The components-showcase page (`/page1`) is now a public route by default — the template doesn't wire up an authentication provider out of the box, so `requireAuth` would just hide the page behind a redirect to a non-functional signin. The `requireAuth: true` line is now commented out with a note pointing readers to `@_linked/auth` when they want to add it.

  Top-of-file comment in `Page1.tsx` updated to match.

## 1.5.0

### Minor Changes

- [#34](https://github.com/linked-cm/cli/pull/34) [`4138d8f`](https://github.com/linked-cm/cli/commit/4138d8fbbee6c5def8538d2297bedd5c0ed3e4e7) Thanks [@flyon](https://github.com/flyon)! - Template visual upgrade: animated background + primitives showcase.

  **Animated background.** `App.module.css` now renders a fixed-position layer underneath all content with three soft radial-gradient blobs that drift and gently pulse on a 22s loop. Brand-colored via `--color-primary-300` / `--color-secondary-300` / `--color-tertiary-200`, so the look re-tints automatically when an app overrides theme tokens. Honors `prefers-reduced-motion: reduce`.

  **Protected page** (`/page1`) reworked into a `@_linked/primitives` showcase, organized into `Tabs` (Forms / Display / Buttons). Exercises `Button` (variants, colors, sizes), `Input`, `Switch`, `Checkbox`, `RadioGroup`, `Slider`, `Progress`, `Avatar`, `Label`, `Separator` — useful both as a visual smoke-test of the active theme and as starter code showing how to reach for each primitive.

  `@_linked/primitives` added as a template dep (`^1.0.6`).

## 1.4.5

### Patch Changes

- [#32](https://github.com/linked-cm/cli/pull/32) [`2f0b4d3`](https://github.com/linked-cm/cli/commit/2f0b4d349b98eea9271fad9028a2ddae824bcd29) Thanks [@flyon](https://github.com/flyon)! - Template's `@_linked/auth` dep range bumped from `~1.0` (which pinned to the broken 1.0.x empty-tarball releases) to `^1.1.0` (which has the actual `lib/`). Same for `@_linked/server-utils` (`^1.0.5` → `^1.0.6`) and `@_linked/schema` (`^1.0` → `^1.0.6` — both versions were empty before 1.0.6).

  Also fixes `PersonPreview.tsx` template: `Person.update(...).for(source)` and `Person.delete(source)` now pass `{ id: source.id }` with an early-return guard, since `source.id` is optional on the shape type.

## 1.4.4

### Patch Changes

- [#30](https://github.com/linked-cm/cli/pull/30) [`420c735`](https://github.com/linked-cm/cli/commit/420c7350741e5e2c1b7b76ecbaa4608a9b7ae4f0) Thanks [@flyon](https://github.com/flyon)! - `defaults/package/package.json` (the `linked create-package` template) now uses the explicit per-step build pipeline instead of `yarn linked build`. The wrapper script was silently swallowing TS compile errors and shipping empty tarballs — the exact same bug that affected every existing `@_linked/*` package built with it.

  New packages created via `linked create-package` now ship with a build script that fails loudly on real errors and produces complete `lib/esm/` + `lib/cjs/` output.

## 1.4.3

### Patch Changes

- [#28](https://github.com/linked-cm/cli/pull/28) [`1d2338c`](https://github.com/linked-cm/cli/commit/1d2338c09a38e44caec2aa69a72b3feda7d098bf) Thanks [@flyon](https://github.com/flyon)! - `.npmignore` was excluding the starter template's `defaults/app-with-backend/src/` (and `scripts/`) because the `src` pattern matched **anywhere** in the tree, overriding the `!defaults/**/*` re-include. The published tarball was missing all the template's TypeScript source files, so `linked create-app` was producing apps without `src/`.

  Anchor the cli's own-source ignore rules to the package root (`/src`, `/*.ts`, `/tsconfig.json`) and add an explicit `!defaults/**` re-include after.

## 1.4.2

### Patch Changes

- [#26](https://github.com/linked-cm/cli/pull/26) [`6e018c1`](https://github.com/linked-cm/cli/commit/6e018c11dedee787f818c01139b2ca53e184921e) Thanks [@flyon](https://github.com/flyon)! - Template now requires `@_linked/fuseki ^2.0` — that's the version which ships the `FusekiStore` config-object constructor that the new storage layout expects.

## 1.4.1

### Patch Changes

- [#24](https://github.com/linked-cm/cli/pull/24) [`c5d1321`](https://github.com/linked-cm/cli/commit/c5d13216bde74e591111a281253afcaf43c8bfb9) Thanks [@flyon](https://github.com/flyon)! - Template (`app-with-backend`) dep bumps so a fresh scaffold installs versions that match the APIs the template uses:
  - `@_linked/core: ^2.6` (needs `parseDatasetsConfig` + `loadStores`)
  - `@_linked/server: ^2.0` (needs the new `BackendAPIStore` config-object constructor + the dataset-terminology renames)
  - `@_linked/server-utils: ^1.0.5` (1.0.4 shipped an empty tarball)
  - `@_linked/react: ^1.3` (needs the loader/errorElement resolution chain + `_refresh` on `linkedSetComponent`)
  - `@_linked/cli: ^1.4` (template uses the loader bin)

  Also: `theme.css` top-comment no longer references the colours as brand colours — they're just the default palette; users override `--color-primary-*` / `--color-secondary-*` to brand. README workspace-note generalized to "another repo's `packages/`" instead of a specific path.

## 1.4.0

### Minor Changes

- [#23](https://github.com/linked-cm/cli/pull/23) [`a00168d`](https://github.com/linked-cm/cli/commit/a00168d0e55a3f7f8164df1ea90e8fe52aefd5d4) Thanks [@flyon](https://github.com/flyon)! - Rename `LincdConfig` / `LincdWebpackConfig` / `LincdServerConfig` → `LinkedConfig` / `LinkedWebpackConfig` / `LinkedServerConfig`. Function `getLincdConfig` → `getLinkedConfig`. Legacy package.json flags `lincd: true` and `lincdApp: true` are no longer read — migrate to `linkedPackage: true` / `linkedApp: true`. Built loader registration is unaffected.

  Plus: CLI command help text refresh (`LINCD app` → `Linked app`, etc.). Config file name `lincd.config.{js,json}` → `linked.config.{js,json}` (hard cut, no fallback) — was previously rolled out separately.

- [#23](https://github.com/linked-cm/cli/pull/23) [`a00168d`](https://github.com/linked-cm/cli/commit/a00168d0e55a3f7f8164df1ea90e8fe52aefd5d4) Thanks [@flyon](https://github.com/flyon)! - Starter template: a branded CSS theme + `@_linked/react` integration in the example components.

  **Brand defaults.** The `app-with-backend` template now ships with a default palette (`--color-primary-*` mapped to a teal-blue ramp, `--color-secondary-*` to mint green) as a default-branded baseline. Apps override `@theme { --color-primary-500: ... }` to swap brand.

  **Semantic-token shell.** `App.module.css`, `DefaultLayout.module.css`, `Header.module.css` rewritten using `@_linked/css` semantic tokens (`--bg-page`, `--bg-card`, `--color-primary-*`) instead of hardcoded hex. Module CSS files using `--spacing(N)` import `@_linked/css/package.css` per the documented pattern.

  **Person CRUD demo uses `@_linked/react`.** `PersonOverview` is now built with `linkedSetComponent`, and `PersonPreview` with `linkedComponent` — replacing the previous `useEffect` + `useState` query patterns. The wrappers handle loading state via the framework's `.ld-loader` and inject `_refresh` so the form (sibling) and rows (children) can trigger re-fetch. Optimistic UI on inline edit via `_refresh({givenName, familyName})`.

  **Pages polish.** `Home`, `Signin`, `Page1`, `PageNotFound` get card layouts using semantic tokens — consistent across routes.

  **`@_linked/react` is now a direct dep** in the scaffolded app's `package.json` so the bindings can be imported. Companion changes ship in `@_linked/react` (loader / errorElement API, `_refresh` on set, factory overloads) and `@_linked/css` (`.ld-loader` / `.ld-error` defaults + `--color-error-*` ramp).

  **Storage layout.** Template now ships `linked.backend.storage.ts` + `linked.backend.datasets.json` and a mirror `src/linked.frontend.storage.ts` + `src/linked.frontend.datasets.json`. Backend uses `loadStores` (async, dynamic-import). Frontend hardcodes the per-alias store mapping for webpack-friendly bundling.

  **npm + yarn compatibility.** `create-app` works with either package manager. Lockfile-based detection determines which to invoke for install.

  No breaking changes. Existing scaffolded apps that don't pull in the template updates keep working.

### Patch Changes

- [`67f01ab`](https://github.com/linked-cm/cli/commit/67f01abcbed04625175a5c82e584f09fee41cdea) - Remove `preflight.css` — moved to `@_linked/css`.

  `preflight.css` is a CSS asset; it belongs in the CSS package alongside `theme-defaults.css` and `utilities.css`. Consumers should update imports from `@_linked/cli/preflight.css` to `@_linked/css/preflight.css`.

  The exports entry `"./preflight.css": "./preflight.css"` is also removed from `package.json`.

- [`2b40588`](https://github.com/linked-cm/cli/commit/2b405880cbb21992c5005cb048f910df79c32145) - Relax `typescript` dep from `^5.7.3` to `^5.4.0` so consumers that pin a lower 5.x version (e.g. the host app at 5.4.5) don't end up with a nested `typescript@5.9.x` install in `packages/cli/node_modules/`. The nested 5.9.x was incompatible with `react-refresh-typescript@2.0.12`'s AST walk — crashed frontend builds with `TypeError: Cannot read properties of undefined (reading 'declarations')` inside `VariableStatement.declarationList.declarations` traversal.

## 1.3.3

### Patch Changes

- [`8179c96`](https://github.com/linked-cm/cli/commit/8179c9627757be6c67de44e22b6ae7b08e83bcc1) - Remove webpack loader `./plugins/check-imports` from the package barrel (`src/index.ts`). The loader is CJS (uses `require()`) and was crashing ESM consumers at import time with "require is not defined in ES module scope". Webpack loads this file directly by path via `config-webpack.ts`, so no public export is needed. Also fix two relative imports in `tailwind.config.ts` and `utils.ts` that were missing `.js` extensions.

- [#19](https://github.com/linked-cm/cli/pull/19) [`eb1224e`](https://github.com/linked-cm/cli/commit/eb1224ea65ae65d7f534923b286d5daa0cdc151d) Thanks [@flyon](https://github.com/flyon)! - Remove `prepack: yarn build && pinst --disable` and `postpack: pinst --enable` scripts. These were conflicting with the CI publish flow (ENEEDAUTH on the actual `npm publish` call). Build now happens only in the dedicated CI "Build" step. Also remove `postinstall: husky install` (not needed for published installs).

## 1.3.2

### Patch Changes

- [#19](https://github.com/linked-cm/cli/pull/19) [`2111d11`](https://github.com/linked-cm/cli/commit/2111d113039c95304458e72c29dc2a58ca97ba16) Thanks [@flyon](https://github.com/flyon)! - Remove `prepack: yarn build && pinst --disable` and `postpack: pinst --enable` scripts. These were conflicting with the CI publish flow (ENEEDAUTH on the actual `npm publish` call). Build now happens only in the dedicated CI "Build" step. Also remove `postinstall: husky install` (not needed for published installs).

## 1.3.0

### Minor Changes

- [#17](https://github.com/linked-cm/cli/pull/17) [`3c81281`](https://github.com/linked-cm/cli/commit/3c81281ce9ef4b16c08f341923f6920b9b9c7f6b) Thanks [@flyon](https://github.com/flyon)! - Phase 0.3 accumulated changes:
  - **New `linked setup-publish` command**: scaffolds a changesets-based publish workflow in any package repo. Supports single-branch (default) and `--dual-branch` (main + dev with `@next` prereleases). Patches package.json (publishConfig + changesets devDeps), generates package-lock.json in an isolated tmpdir, writes `.github/workflows/{ci,publish,changeset-check}.yml`, and optionally configures GitHub branch protection via `--configure-github` (uses `gh` CLI).
  - **`linked build-workspace` now invokes each package's own `yarn build` script** instead of the internal buildPackage pipeline. Lets @\_linked/core use pure tsc, pure-CSS packages use no-ops, and lincd-style packages use `yarn linked build`.
  - **`linked yarn` (safeYarn) gains `LINKED_YARN_DRY_RUN` env** for testing arg forwarding without executing.
  - **Import checker is warn-only** (was fatal): emits yellow warnings listing missing `.js` extensions but doesn't abort the build.
  - **compilePackageESM/CJS** skip gracefully when tsconfig-{esm,cjs}.json is absent (pure-CSS packages).
  - **Dual-package step** uses `npx tsconfig-to-dual-package` so the binary resolves from nearest node_modules.
  - **runOnPackagesGroupedByDependencies**: tolerate packages without `dependencies` field.
  - **Package template modernized**: uses `yarn linked build` pattern (matches foundational packages), Gruntfile removed.
  - **App template**: adds `mrgit-template.json`, `yarn setup` script, `linkedApp: true` flag, `mrgit` devDep.
  - **`linkedPackage: true` / `linkedApp: true`** flags added to cli-methods readers (alongside legacy `lincd` / `lincdApp` for transition period).
  - **Bug fix**: lingering `lincd-server/*` imports in LincdServer.tsx migrated to `@_linked/server/*`.

All notable changes to `@_linked/cli` (formerly `lincd-cli`) are documented here.

This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [1.2.11] - 2026-04-22

### Changed

- **Renamed package**: `lincd-cli` → `@_linked/cli`. Repo moved from `semantu/lincd-cli` → `linked-cm/cli`.
- **Primary binary** is now `linked` (with `lnk` as a short alias).
- **Flag in package.json** is now `linkedPackage: true` (packages) / `linkedApp: true` (apps). The legacy flags `lincd: true` / `lincdApp: true` are still read for a transition period.
- **Package template** (`defaults/package/`) no longer ships a `Gruntfile.js`. New packages use `rimraf + tsc + tsconfig-to-dual-package` for dual ESM/CJS output.
- **App template** (`defaults/app-with-backend/`) now includes `mrgit-template.json`, a `yarn setup` script, and `mrgit` as a devDep. Run `yarn setup` after `linked create-app` to optionally clone sibling `@_linked/*` repos for local development.

### Added

- `linked build-workspace` — builds all linked packages in the current workspace in dependency order. Supports `-u` (updated only) and `--use-git` (git-based change detection). Migrated from `@semantu/cli`.
- `linked build-package <filepath>` — given a file path, walks up to the nearest `package.json` and rebuilds that package. Designed for editor save hooks. Migrated from `@semantu/cli`.
- `linked yarn <args>` — safe-yarn wrapper that preserves nested repo yarn.lock files during root-level yarn commands (for mrgit workflows). Migrated from `@semantu/cli`.

### Deprecated

- The `lincd` binary is retained as a deprecated alias that prints a warning to stderr on invocation. It will be removed in a future major release; migrate scripts to `linked`.
- `generateGruntConfig` export has been removed; it had no active callers. If you still reference it, migrate your package build to `tsc + tsconfig-to-dual-package` (see the package template).

### Removed

- Grunt bin entry (`grunt`) removed from package.json bins.
- Internal `config-grunt.cts` and `getGruntConfig` helper removed.
- Grunt-related devDependencies (`grunt`, `grunt-cli`, `grunt-*`, `@lodder/grunt-postcss`, `load-grunt-tasks`) removed.

### Migration notes

- Update `package.json` deps: `lincd-cli` → `@_linked/cli`.
- Update `package.json` flag: `lincd: true` → `linkedPackage: true` (and `lincdApp: true` → `linkedApp: true` for apps). Legacy flags still read for now.
- Update scripts: `yarn lincd <cmd>` → `yarn linked <cmd>`. The legacy alias still works but emits a deprecation warning.
- Update import paths: `lincd-cli/<module>` → `@_linked/cli/<module>`.
