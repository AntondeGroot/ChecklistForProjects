# ChecklistForProjects

- **[Android apps (Capacitor / web-in-a-webview)](ANDROID.md)** — its own list, because the phone
  failures are a different kind: local time and the midnight rollover, local vs push notifications,
  the JDK and `cap sync` traps, scoped storage, and the webview's own UX gotchas. Kept separate
  since none of it applies until you ship to a device.

---

## Angular / TypeScript

### Strict compilation

- [ ] `"strict": true` in `tsconfig.json`
- [ ] `"noUnusedLocals": true` and `"noUnusedParameters": true` in `tsconfig.json`
- [ ] Consider `"noUncheckedIndexedAccess": true` — high-value, but expect churn in array-heavy code. Two Angular-specific traps:
  - **`tsc --noEmit` does NOT catch template index-access** — only `ng build` (strictTemplates) compiles templates. Measure and fix via a build, not a type-check, or you'll miss half the violations (`state.map[key].x`, `row.cells[0].color`, etc. in `.html`).
  - **You can't scope it off for specs.** The unit-test builder compiles the production components' _templates_ under `tsconfig.spec.json`, so turning the flag off there makes your template guards (`?? 0`, `?.x`) fire `NG8102` ("unnecessary nullish coalescing"). It's all-or-nothing across app + specs — budget for `!`-asserting fixture access in tests too (they index controlled data, so `!` is idiomatic there). Actual churn is often far smaller than feared.
- [ ] `"strictTemplates": true` and `"extendedDiagnostics": { "defaultCategory": "error" }` in `angularCompilerOptions`
- [ ] Use standalone components
- [ ] Avoid `any`; use `unknown` if the type is genuinely unknown
- [ ] Enable strict form typing (`FormGroup<{...}>` instead of untyped `FormGroup`)
- [ ] Add `src/test-setup.ts` to `include` in `tsconfig.spec.json`

### ESLint

- [ ] `ng add @angular-eslint/schematics`
- [ ] Enable type-aware linting: `parserOptions: { projectService: true, tsconfigRootDir: __dirname }`
- [ ] Treat all warnings as errors: `ng lint -- --max-warnings=0`
- [ ] Rules to enable:
  - `no-console`
  - `@typescript-eslint/no-explicit-any`
  - `@typescript-eslint/no-unused-vars`
  - `@typescript-eslint/prefer-readonly`
  - `@typescript-eslint/no-floating-promises`
  - `@typescript-eslint/no-deprecated: 'error'`
  - `eqeqeq`
- [ ] Enforce barrel imports for generated code via `no-restricted-imports`
- [ ] Add `eslint-plugin-sonarjs` and extend `sonarjs.configs.recommended` (enables `cognitive-complexity`; the TS analog to PMD's design rules). In flat config it self-registers — don't also add `plugins: { sonarjs }`. The recommended set has **no autofixers** for most rules (`--fix` does nothing), so the first run is all manual triage. Like PMD, some recommended rules are noise and want a decision (the sonarjs analog of the PMD exclusion table):
  - `sonarjs/todo-tag` — **turn off.** It errors on every `TODO`, which directly fights the ratchet philosophy used throughout this checklist (pinned-debt overrides and boundary exemptions all point at a `TODO`). This one bites the moment you add your first ratchet marker.
  - `sonarjs/pseudo-random` — off when there's no security-sensitive randomness (game dice, animation jitter). It's a crypto rule.
  - `sonarjs/cognitive-complexity` — set it explicitly to `['error', 15]` (the recommended default, written out so the limit is visible and matches PMD's `CognitiveComplexity` on the server). On a brownfield repo, ratchet it per-file like the size caps (`['error', <current>]` with a `TODO`) rather than refactoring a big untested method up front.
  - Per-site suppress (keep the rule on) for legitimate cases: `no-angular-bypass-sanitization` (rendering your own static i18n HTML), `post-message` (an embed handshake to a host whose origin is unknown until it replies), `super-linear-regex` (a regex over trusted, small input like your own CSS in a test), `function-return-type` (a helper that legitimately returns a union — e.g. a value coerced to its declared type).
  - `sonarjs/prefer-specific-assertions` — high-value but noisy in specs (`expect(x.length).toBe(n)` → `expect(x).toHaveLength(n)`); fix them (a `perl -pe` sweep works) rather than disabling — better failure messages.
- [ ] God-object / size caps — stop a class growing one harmless method at a time. `cognitive-complexity` only guards individual _methods_; these guard the file/function/class as a whole:
  - `max-lines: ['error', { max: 200, skipBlankLines: true, skipComments: true }]`
  - `max-lines-per-function: ['error', { max: 25, skipBlankLines: true, skipComments: true }]`
  - These match the Java side (Checkstyle `FileLength` 200, `MethodLength` 25; see [Static analysis](#static-analysis)), so one bar applies to the whole project.
  - `max-classes-per-file: ['error', 1]`
  - Exempt specs (legitimately long: fixtures, provider setup) with a `files: ['**/*.spec.ts']` override turning the size caps off.
  - **Adopt as a ratchet, not a big-bang.** Files that already exceed the cap get a per-file override pinned at their _current_ counted size (run lint once to read the reported number — it differs from `wc -l` because of `skipBlankLines`/`skipComments`). That's a frozen ceiling: they can only shrink, never grow. Add a `TODO` to lower the number as the file is slimmed, and delete the override once it drops under the global cap. Pinning keeps CI green while making the debt explicit and non-growing; a hard global cap on a brownfield repo just leaves the build red and blocks unrelated work.
  - Note the weakness: line-counting can't tell a god object from a long enum/data file (`photo.ts` of pure interfaces is fine at 400+). The layer-boundary rule below is the structural complement.
- [ ] Architectural layer boundaries — `eslint-plugin-boundaries`, the TS analog to ArchUnit (see the Java section). Attacks the _cause_ of god objects rather than the symptom: a UI component that can `inject()` a store/repository directly will accrete data-layer logic until it's a god object. Tag folders as layers (`component` / `service` / `store` / `domain`) in `settings['boundaries/elements']`, then `boundaries/dependencies` (since v6; `element-types` in v5) with `default: 'disallow'` and allow only the legal edges — crucially **forbid `component → store`**, forcing that logic into a service. Adopt as `'warn'` first (the first run is the real coupling map of the app), triage, then promote to `'error'`. Put a `domain` pattern above the broad `component` catch-all so pure utils/types aren't misclassified and wrongly denied store access. **Gotchas that will waste an afternoon if you skip them:**
  - **⚠️ The one that actually blocks you: add a TypeScript import resolver.** boundaries resolves every import _to a file_ before classifying it, using the same resolver as `eslint-plugin-import`. The default node resolver can't follow extensionless TS paths (`./storage/review/review-store`), so every dependency resolves to nothing → "unknown" → `element-types` silently skips it. Result: **the rule passes on a codebase full of violations** (the worst failure mode — a green gate that checks nothing). Fix: `npm i -D eslint-import-resolver-typescript` and add to the boundaries config's `settings`: `'import/resolver': { typescript: { project: 'tsconfig.json' } }`. This was _the_ blocker — patterns were a red herring.
  - **Use v7.4.4 or later — v5, v6 and early v7 carry a critical CVE.** They depend on a `handlebars` older than 4.7.10, which has **critical** `npm audit` advisories (JavaScript injection via AST type confusion); v7.4.4 ships the patched 4.7.10 — so `npm i -D eslint-plugin-boundaries@^7.4.4`. v6 **renamed the rule** `boundaries/element-types` → `boundaries/dependencies` and uses **object-based selectors**: `from: 'component', allow: ['service']` becomes `from: { type: 'component' }, allow: [{ to: { type: 'service' } }]`. A tiny helper keeps it readable: `const to = (...types) => types.map((type) => ({ to: { type } }))`, then `allow: to('service', 'domain')`. (v6 still _runs_ a v5 `element-types` config with deprecation warnings, so the migration is mechanical — rename the rule, wrap the selectors. `settings['boundaries/elements']` is unchanged.) v7 also renamed the rule's option list from `rules` to `policies`; `rules` still works as a deprecated alias.
  - **Element `pattern`s with `mode: 'full'` match the path relative to cwd** — i.e. `src/app/storage/**/*` works (so do `**/`-prefixed globs). Patterns are _not_ the usual cause of "nothing classifies" — the resolver is. Confirm with `boundaries/no-unknown-files: 'error'`, which flags any _file_ that fails to classify (vs `no-unknown`, which is about _dependencies_).
  - **`boundaries/no-unknown` also flags external packages** (`rxjs`, `@angular/*`, etc.), drowning the signal. Set it `'off'` (or scope it) and read `element-types`/`dependencies` for the real violations.
  - **Type-only imports get flagged too,** and they're most of the first-run list: shared _types_ co-located with a component or store (a `Tag` in the DB-schema file, a view-model interface in a component, persisted/API contract types like `FrameSignature`/`PhotoAsset`). Best fix is **relocate the type to `domain`**. If there are too many to relocate up front, a pragmatic shippable compromise is to allow `domain → store/service` (domain may reference contract types that still live there) while keeping `component → store` forbidden — the load-bearing rule — with a TODO to relocate and tighten later.
  - **Except dev-only/tooling screens and test fixtures** via `ignores` (e.g. a `?debug` diagnostic panel that legitimately reaches into stores, `*.fixture.ts`) rather than contorting the rules around them.
  - **Sanity-check before trusting it — non-negotiable:** inject an import you _know_ crosses a layer (a component that imports a store), confirm the rule errors, then revert. A green gate means nothing until you've watched it go red. If a known violation doesn't fire, classification/resolution is broken — don't conclude the codebase is clean. If the plugin keeps fighting you, the triage's _value_ (the bucketed findings) is also obtainable with a direct `grep` for cross-layer imports while you sort the gate out separately.
  - **For an OpenAPI-generated client, split the generated code into two layers**: `generated-api` (the injectable `*Service` classes — the repository/store analog) and `generated-model` (the DTO _types_). Components import DTO types _everywhere_ and legitimately so, so a single `generated` element with `component → generated` forbidden flags every type import and is unusable. The load-bearing rule is **`component → generated-api` forbidden, `component → generated-model` allowed** — data access goes through an app service, types are free. Order the `generated-api` pattern before the `generated-model` catch-all (first match wins). Ratchet existing `component → generated-api` sites with an inline `// eslint-disable-next-line boundaries/dependencies` + `TODO` (which is why `sonarjs/todo-tag` must be off).

### Stylelint

ESLint does not read your stylesheets — nothing lints CSS/SCSS until you add Stylelint. Worth it for exactly the class of bug that is invisible in review and only shows up on a device (see [CSS and touch input](#css-and-touch-input)).

- [ ] `npm i -D stylelint stylelint-config-standard-scss postcss-scss`, add a `lint:styles` script (`stylelint "src/**/*.scss"`), and run it in CI **and** in the pre-commit hook next to `eslint`/`prettier`. Stylelint exits non-zero on any error, so no `--max-warnings` flag is needed as long as you keep the default `error` severity.
- [ ] **Ratchet `stylelint-config-standard-scss` in — do not switch it on in one go.** On an existing codebase the standard config lands with hundreds of violations at once (a mid-sized Angular app: ~600), which turns the new gate red on arrival and blocks unrelated work. Measure first (`npx stylelint "src/**/*.scss"` against a throwaway config that extends it), then either:
  - run `--fix` once and review the diff — the bulk of it is mechanical (`rgba()` → `rgb()`, modern color notation, `0.6` → `60%`, empty lines before at-rules) — and disable what's left, or
  - extend the config with the noisy rules switched `off` and a `TODO` per rule, re-enabling them one at a time.
  - The one that is **not** auto-fixable and usually wants disabling outright: `selector-class-pattern`, which enforces kebab-case and therefore rejects every BEM `block__element--modifier` class.
- [ ] **Stylelint has no formatting rules any more** (they were removed in v15), so it does not fight Prettier — keep Prettier as the only formatter. The standard config's `*-empty-line-before` rules are the one grey area, since Prettier does not manage blank lines; turn them off if they disagree with your house style.
- [ ] **Stylelint 16+ is ESM.** Name the config `stylelint.config.mjs` (or use `"type": "module"`), and write any local plugin as ESM too — `import stylelint from 'stylelint'; export default stylelint.createPlugin(...)`. A CommonJS plugin will not load.
- [ ] Set `customSyntax: 'postcss-scss'` when linting `.scss`. `stylelint-config-standard-scss` already does this; a bare config (one custom rule, nothing extended) must set it itself, or every `//` comment and nested rule is a parse error.
- [ ] **A project-specific rule is ~40 lines as a local plugin,** and that is the right tool when no built-in rule can see the context you care about. `selector-disallowed-list` matches selector text only — it cannot tell a guarded rule from an unguarded one, so anything about _where_ a selector sits (inside which `@media`, under which parent) needs `root.walkRules` plus a walk up `node.parent`. Give it a real message explaining the failure, and sanity-check it against a throwaway stylesheet with both a violating and a passing case before trusting it.

### Formatting

- [ ] Add Prettier + `.prettierrc`
- [ ] CI check: `prettier --check .`
- [ ] **Set `"quoteProps": "consistent"`.** The default, `as-needed`, strips quotes from every key that doesn't strictly need them — so a map keyed by hyphenated strings comes out half-quoted (`up: '↑'` beside `'up-left': '↖'`), which reads as an accident in the source rather than what it is: a syntax rule about identifiers. `consistent` quotes every key in an object as soon as one of them has to be, and leaves objects that need no quotes alone. Cheap to adopt late — it only touches objects that already contain a quoted key.
- [ ] **Angular templates need `"parser": "angular"`, or control-flow blocks never get indented.** Prettier picks its parser from the file extension, and `.html` gets the plain `html` parser, which has no idea `@if (…) {` opened anything — it is text, so everything inside the block stays flat against the block itself, and two sibling blocks are glued together as `} @if (…) {`. Nothing warns: `prettier --check` passes, because that flat shape *is* what the html parser considers formatted. It shows up only as templates that read as though nobody had run a formatter over them. Override by path rather than switching globally, so `src/index.html` and any plain HTML keep the standard parser:
  ```json
  "overrides": [{ "files": "src/app/**/*.html", "options": { "parser": "angular" } }]
  ```
  - **Adopt it early.** The first run reflows every template at once — ~570 lines across ten files in one small app — which is a large whitespace-only diff to land on top of feature work, and it conflicts with anything else in flight.
  - **Run the component tests, not just `--check`.** The angular parser lays each control-flow block on its own line, and in a whitespace-sensitive spot those newlines are *content*: a template deliberately written on one line to avoid emitting spaces gets reflowed, and every text node inside it gains a leading and trailing space. `<pre>`, `<textarea>` and any `@if`/`@for` sitting between inline elements are the places to check. Prettier cannot know which is which, so the fix is to say so — `<!-- prettier-ignore -->` on the node, and a comment saying why, or the next person reformats it back.
  - **Prettier will not fix comment interiors.** Continuation lines inside a multi-line `<!-- … -->` are verbatim to it, so when the opening `<!--` shifts right they stay where they were and end up hanging under the wrong column. Re-align them in the same pass (to the opener plus the width of `<!-- `), because the next formatter run cannot, and a reviewer will read the result as sloppy rather than as a tool's limit.

### CSS and touch input

- [ ] **Scope every `:hover` effect to `@media (hover: hover) and (pointer: fine)`.** A touch device has no pointer that can *leave* an element, so after a tap the browser keeps `:hover` applied to whatever was tapped until you tap something else — "sticky hover". A hover style that only tints or brightens is a cosmetic annoyance; one that **moves** the element (`transform: translateY(...)`, `scale(...)`) reads as *state*, and users report it as a bug: tap a card/row/tile to select it, tap again to deselect, and it stays half-lifted because the hover transform is still applying. Wrapping the rule costs nothing on desktop and removes the artefact entirely on touch:
  ```scss
  // Hover lift — pointer devices only; on touch a tap would leave the element parked up here.
  @media (hover: hover) and (pointer: fine) {
    .card:hover {
      transform: translateY(-8px);
    }
  }
  ```
  - **Worst on anything that also has a `.selected`/`.active` class.** The leftover hover transform is a second, weaker version of the selected look, so the element never returns to its resting position and the UI shows a selection that isn't real. If a component has both a hover style and a selected style, it needs the guard.
  - **Audit the whole stylesheet, not just the obvious control** — `grep -rn ":hover" src`. The same stickiness hits ancestors (a toolbar that tints when a button inside it is tapped), and pseudo-element hovers such as `::-webkit-slider-thumb`, which stays enlarged after a drag.
  - **Leave `:active` alone.** It clears on `touchend` and is the correct press feedback on mobile; only `:hover` is sticky.
  - Hybrid devices (a touchscreen laptop with a mouse) report `hover: hover` + `pointer: fine` for their primary pointer, so they keep the full desktop treatment. Use `any-hover`/`any-pointer` only if you deliberately want a hover style on a device that *also* has a coarse pointer.
  - **Gate it so it can't creep back in.** No built-in Stylelint rule can express this — `selector-disallowed-list` sees the selector text but not the `@media` it sits in — so it takes a small local plugin: walk every rule whose selector contains `:hover`, walk up `node.parent`, and report unless an ancestor `@media` matches `/\bhover\s*:\s*hover\b/`. See [Stylelint](#stylelint).
- [ ] **Nothing a player has to see or tap is smaller than 44 × 44 CSS pixels.** Older players use these apps, and on a phone anything smaller is hard to read and easy to miss with a thumb. 44 px is the WCAG 2.5.5 touch-target size; apply it to buttons and icons, and also to things that are only *looked at*, like the tiles of a game board.
  - **An icon can stay smaller than its hit area.** Draw it at e.g. 40 px and give it an invisible 44 × 44 hit area (padding, or an inset `::before`) so the layout doesn't grow.
  - **When content no longer fits a phone, scroll or follow, don't shrink.** A game board that must keep 44 px tiles may be bigger than the screen: let it scroll, or add a camera that follows the player, rather than scaling below the minimum to fit.
  - **Scaled pixel art rounds up, not down.** A crisp scale covers a whole number of device pixels per art pixel, so the smallest crisp scale at or above 44 px is the floor (e.g. 16 px art becomes 48 px), never the largest one below it.

### Animation

- [ ] **Never read layout inside a `requestAnimationFrame` loop.** `clientWidth`, `offsetHeight`, `getBoundingClientRect()` and `getComputedStyle()` make the browser lay out the page *right now* if anything changed since the last frame — a "forced layout". In a frame where the app has just rendered new data, that is the whole page, inside your animation's frame. Measure once and keep the value up to date with a `ResizeObserver`; the loop only reads the stored number.
  ```ts
  // Kept up to date off the frame loop: reading clientWidth per frame would force a layout.
  private size = { width: 0, height: 0 };
  // in the constructor (an effect, so it is torn down with the component):
  const observer = new ResizeObserver(([entry]) => (this.size = entry.contentRect));
  observer.observe(canvas);
  ```
- [ ] **Start a time-based animation on the first frame that draws it, not when its data arrives.** An animation that places things by the clock ("how far along at time *t*") jumps forward by however long the first frame takes. And the first frame after a server push is the heaviest one: the app is rendering the new state at the same moment. Note the start when the animation is queued, and at its first `requestAnimationFrame` callback move the start time to that frame's timestamp. Motion that runs together — a moving piece and its trail — must be held back by the same rule, so they stay aligned; every `requestAnimationFrame` callback of one frame gets the same timestamp, which makes that easy.
- [ ] **Measure before blaming threads.** A web worker can't touch the DOM, so it rarely fixes UI stutter. Record it instead:
  - In the page, a `requestAnimationFrame` loop that logs frame gaps.
  - A `PerformanceObserver` on `long-animation-frame`: its entries name the scripts that ran in a slow frame, and how much of each was `forcedStyleAndLayoutDuration`.
  - Run it in Playwright with the CPU slowed to resemble a phone (`Emulation.setCPUThrottlingRate` over CDP, ×4–×6), and against a **production** build: Angular's development mode runs change detection twice and drops frames that production never does.
- [ ] **Move animated elements with `transform`, not `left`/`top`.** `transform` is composited without a new layout; `left`/`top` lay out the page again every frame. Only worth changing when a measurement shows layout in the frame.

### Testing

- [ ] Minimum coverage thresholds (in Vitest / Jest config):
  ```
  branches: 90%, functions: 90%, lines: 90%, statements: 90%
  ```
  - Angular's `@angular/build:unit-test` builder takes coverage options **natively in `angular.json`** (`coverage`, `coverageThresholds`, `coverageExclude`, `coverageReporters`) — no separate vitest config needed. Leave `coverage` off by default (fast local `ng test`) and pass `--coverage` only in CI. Exclude generated code, `main.ts`, `environments/`, and `**/*.spec.ts`, or the numbers are noise.
  - **Ratchet coverage too.** If the repo isn't at 90% yet, a hard 0.90 gate turns CI red on merge. Measure current, set the threshold just below it with a `TODO` to climb — a frozen floor that can only rise. (Same for JaCoCo `<minimum>` on the Java side.)
- [ ] Mock `HTMLMediaElement.play()` in `src/test-setup.ts` to silence jsdom "Not implemented" errors
- [ ] Register it in `angular.json` under `test.options.setupFiles`
- [ ] **`import.meta.url` resolves elsewhere under V8 coverage instrumentation.** A test that reads a source/CSS file via `dirname(fileURLToPath(import.meta.url))` passes normally but fails _only when `--coverage` is on_ (the module URL points at an instrumented location, so relative reads break). Anchor to the project root instead — `join(process.cwd(), 'src/app')` — which is stable in both modes. This surfaces the first time you wire coverage into CI.
- [ ] **Don't depend on `requestAnimationFrame` timing in unit tests.** rAF-driven animation code can stall under load — e.g. a Husky `pre-push` running build + test together — and never resolve, giving intermittent 5 s timeouts that pass in isolation. Make zero-duration animations short-circuit (jump straight to the end, skip rAF); that's both correct behaviour and deterministic tests.

### i18n

- [ ] Cache-bust translation JSON files: append `?v=${Date.now()}` in `HttpLoaderFactory.getTranslation()`
- [ ] **Turn off the browser's own translation once the app has its own languages.** Chrome and others offer to translate the whole page, and that includes what users typed: in one game, a player's name showed up translated. Set it in `index.html`:
  ```html
  <html lang="en" translate="no">
    <head>
      <meta name="google" content="notranslate" />
  ```
  - **If the app has only one language, don't block the whole page:** some users need that translation to read it. Put `translate="no"` on just the elements that show names and other user input.
  - Do this in every app a user passes through. A name can be translated in the lobby even when the game itself blocks it.

### Security

- [ ] `npm audit` (and fail CI on critical/high findings). npm can't skip a single advisory, so wrap it in a small script (`npm run audit:deps`) with a reviewed ignore list: each entry has a reason and a TODO to remove it once a fix exists. Try `npm update <package>` first; the fix is often already within the allowed range.
- [ ] Install the Renovate GitHub app for dependency updates, with a `renovate.json` that extends `config:recommended`.
- [ ] **Group lockstep packages.** Without grouping, a framework bump (Angular, Spring) becomes a dozen PRs, one per package, and they each **fail CI individually** because the packages are peer-versioned (e.g. `@angular/core` ahead of `@angular/common` won't install). One PR per group keeps them coherent so CI passes. `config:recommended` already groups known monorepos such as Angular and Spring Boot; for other packages that must move together, add a `packageRules` entry with `matchPackageNames` and a `groupName`. Majors get their own PR by default, so each one gets reviewed.
- [ ] **Automerge minor/patch updates** with a `packageRules` entry: `"matchUpdateTypes": ["minor", "patch"], "matchCurrentVersion": "!/^0/", "automerge": true`. The `matchCurrentVersion` part skips `0.x` packages, where a minor bump may break things. Renovate uses GitHub's own auto-merge, so enable **Settings → General → Allow auto-merge**, and configure **branch protection with required status checks**: the merge only completes once required checks pass, so without a required check nothing gates it (and grouping is what lets those checks pass in the first place).
- [ ] **Add yourself as reviewer on Renovate PRs: `"reviewers": ["AntondeGroot"]` in `renovate.json`.** Renovate opens its PRs as a bot, so they don't show up on [github.com/pulls](https://github.com/pulls) and you only see them by visiting each repo. As a requested reviewer, every Renovate PR from every repo appears under **Review requests** there. Renovate leaves out reviewers on PRs it plans to automerge, so also set `"assignAutomerge": true` if you use automerge and still want to see those PRs.
- [ ] Never use `[innerHTML]` with unsanitized input; use Angular's `DomSanitizer` if binding HTML is unavoidable
- [ ] Add CSP headers
- [ ] Ensure HTTPS is enforced end-to-end — verify no proxy or load balancer silently strips the `X-Forwarded-Proto` header and downgrades to HTTP

---

## Java / Spring / Maven

### Strict compilation

- [ ] `-Xlint:all -Xlint:-processing -Werror` in `maven-compiler-plugin`
- [ ] `@java.io.Serial private static final long serialVersionUID = 1L;` on every exception class

### Static analysis

- [ ] Checkstyle
  - [ ] `FileLength` max 200 and `MethodLength` max 25 with `countEmpty=false` — the same bar as the client's
        `max-lines` and `max-lines-per-function`. Exempt tests in `checkstyle-suppressions.xml`
        (`<suppress files="[/\\]test[/\\]" checks="FileLength|MethodLength"/>`), like the client's spec override.
- [ ] SpotBugs
- [ ] PMD
  - [ ] `category/java/design.xml/CognitiveComplexity` at 15 per method, the same bar as `sonarjs/cognitive-complexity`.
        **Off by one:** PMD reports at `reportLevel` _and above_, so allowing 15 means `reportLevel` **16**
        (its message then reads "complexity of 16, current threshold is 16"). Probe it with a 15- and a 16-branch method.
  - [ ] `category/java/design.xml/GodClass` — flags classes with high total complexity (WMC ≥ 47), heavy use of
        other classes' data (ATFD > 5) and methods that share little state (TCC < 1/3).
  - Pull these two in by reference rather than enabling the whole `design` category, which is mostly noise
    (see the Design rows in the exclusion table below).
- [ ] Error Prone
- [ ] NullAway
- [ ] ArchUnit for architecture rules — one `ArchitectureTest` class, but **tick the rules individually**; a
      layering-only rule set reads like full coverage while saying nothing about cycles (see
      [ArchUnit](#archunit) for the caveats behind each):
  - [ ] **Package cycles** — `slices().matching("com.example.(*)..").should().beFreeOfCycles()`. The one
        most often absent: direction rules (`noClasses()...should().dependOnClassesThat()`) only constrain the
        pairs you thought to name, so two _sibling_ feature packages calling each other pass every one of them
        and still deadlock the design. On an existing codebase wrap it in `FreezingArchRule`.
  - [ ] **No dependency back onto the application root** — the companion rule to the cycle rule, because
        `slices()` cannot see root-level classes at all.
  - [ ] **Layer direction** — domain/logic/util must not depend on the web layer (nor on persistence, if
        that split exists).
  - [ ] **A leaf package that depends on nothing** — usually `util`; without this it silently becomes a
        second god package.
  - [ ] **Annotation placement** — `@RestController`/`@Service` classes reside in the web package and
        nowhere else, so the layer rules cannot be sidestepped by putting a controller in `domain`.
  - [ ] **Naming conventions** — e.g. classes annotated `@RestController` have names ending in `Controller`.
  - [ ] **`GeneralCodingRules`** — the free ones ArchUnit ships: `NO_CLASSES_SHOULD_ACCESS_STANDARD_STREAMS`,
        `NO_CLASSES_SHOULD_THROW_GENERIC_EXCEPTIONS`, `NO_CLASSES_SHOULD_USE_JAVA_UTIL_LOGGING`,
        `NO_CLASSES_SHOULD_USE_FIELD_INJECTION`.
- [ ] Spotless Maven Plugin for formatting

#### PMD configuration notes

**Java version compatibility**

- PMD lags behind the Java release cycle. Set `<targetJdk>` explicitly to the latest PMD-supported LTS version (e.g. `21`) when your compiler targets a newer preview or non-LTS version. PMD will still find all the same issues; it just will not parse language-version-specific syntax it does not know yet.

**Exclude debug/tooling packages from analysis**

- Internal packages used only for development tooling (e.g. a `testapp` package with a manual test harness) tend to violate rules that are valid in production code. Exclude them via `<excludes><exclude>**/testapp/**</exclude></excludes>` so they do not pollute the report.

**Rules to exclude globally** (add `<exclude name="..."/>` in the appropriate category block of your ruleset XML)

| Rule                                            | Category       | Why exclude                                                                                                                                                                                                                                                                 |
| ----------------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AvoidFieldNameMatchingMethodName`              | Error Prone    | Fires on the record-like accessor pattern (`field foo` + method `foo()`) that many codebases use for mutable value objects. If the pattern is consistent and intentional, the warning is noise.                                                                             |
| `AvoidInstantiatingObjectsInLoops`              | Performance    | Unavoidable in factory and builder code that constructs domain objects from configuration. Refactoring away the `new` inside the loop would either duplicate code or introduce unnecessary indirection.                                                                     |
| `AvoidLiteralsInIfCondition`                    | Error Prone    | Domain-specific algorithms often use small numeric literals (minimum counts, thresholds, distances) that have no meaningful name outside their immediate context. Forcing named constants adds ceremony without clarity.                                                    |
| `AvoidBranchingStatementAsLastInLoop`           | Error Prone    | The "return the first match" loop pattern (`for { … return found; }`) is idiomatic Java for search helpers. PMD flags the `return` as a branching statement at the end of the loop body, but the intent is clear and the alternative (a local variable + break) is noisier. |
| `OneDeclarationPerLine`                         | Best Practices | Compact multi-variable declarations (`int i = 0, j = 0`) are common for tightly related loop counters and parallel accumulators. The rule is a style preference; enforce it through Checkstyle or Spotless if you want it.                                                  |
| `UseVarargs`                                    | Best Practices | When a method genuinely accepts a fixed-shape array (not a variadic call site), changing the signature to varargs changes the calling contract and can introduce ambiguity. Suppress or exclude when arrays are passed intentionally.                                       |
| `GuardLogStatement`                             | Best Practices | SLF4J's parameterized logging (`log.debug("val={}", x)`) is a no-op when the level is disabled; an `isDebugEnabled()` guard is redundant and adds noise.                                                                                                                    |
| `LooseCoupling`                                 | Best Practices | Spring APIs (`RestClient`, `ResponseEntity`, `HttpHeaders`) use concrete types by design; no meaningful interface exists to substitute.                                                                                                                                     |
| `UnitTestShouldIncludeAssert`                   | Best Practices | MockMvc's `andExpect()` chains are assertions; PMD does not recognise them and incorrectly flags the test as having no assertions.                                                                                                                                          |
| `UnitTestContainsTooManyAsserts`                | Best Practices | Multiple `andExpect()` calls on a single MockMvc request are idiomatic; splitting them into separate tests would multiply boilerplate without improving signal.                                                                                                             |
| `AtLeastOneConstructor`                         | Code Style     | Spring beans and `@ConfigurationProperties` classes rely on the implicit no-arg constructor; an explicit one adds noise with no value.                                                                                                                                      |
| `LocalVariableCouldBeFinal`                     | Code Style     | Marking every local variable `final` generates widespread noise without meaningful safety gain in a NullAway-checked codebase.                                                                                                                                              |
| `MethodArgumentCouldBeFinal`                    | Code Style     | Same rationale as `LocalVariableCouldBeFinal`.                                                                                                                                                                                                                              |
| `OnlyOneReturn`                                 | Code Style     | The guard-clause early-return pattern (`if (x == null) return …`) is idiomatic and more readable than a single-return with nested conditionals.                                                                                                                             |
| `ShortVariable`                                 | Code Style     | `e` is the universal catch-block variable; PMD's minimum-length rule has no carve-out for this convention.                                                                                                                                                                  |
| `TooManyStaticImports`                          | Code Style     | Static imports for JUnit 5, Mockito, and MockMvc matchers are standard practice in test classes and aid readability.                                                                                                                                                        |
| `LinguisticNaming`                              | Code Style     | `setUp` and `tearDown` are JUnit 4/5 conventions; PMD incorrectly classifies them as setters because of the `set` prefix.                                                                                                                                                   |
| `ClassWithOnlyPrivateConstructorsShouldBeFinal` | Design         | `@SpringBootApplication` classes must not be `final` — Spring creates a CGLIB subclass. This rule also fires on utility classes that are intentionally non-extendable via a private constructor.                                                                            |
| `DataClass`                                     | Design         | `@ConfigurationProperties` is intentionally a data holder; the rule fires by design on DTOs and config beans.                                                                                                                                                               |
| `LawOfDemeter`                                  | Design         | Spring's fluent builders (`RestClient`, `UriComponentsBuilder`) and MockMvc's DSL chain calls across multiple objects by design.                                                                                                                                            |
| `UseObjectForClearerAPI`                        | Design         | Service methods that require several tightly coupled parameters (e.g. `accessToken`, `catalogId`, `assetId`, `size`) have those parameters out of necessity; a wrapper class would be over-engineering for a small, focused API.                                            |
| `AvoidCatchingGenericException`                 | Design         | A broad `catch (Exception e)` at the `@RestControllerAdvice` boundary is the correct pattern for translating unexpected errors into HTTP 500 responses.                                                                                                                     |
| `SingularField`                                 | Design         | Test-class fields (`mockMvc`, shared `tokenData`) are used across multiple `@Test` methods via `@BeforeEach`; PMD incorrectly suggests moving them to local variables.                                                                                                      |
| `TooManyMethods`                                | Design         | Test classes intentionally have many small, focused `@Test` methods; splitting the class adds navigation overhead without improving test quality.                                                                                                                           |
| `AvoidDuplicateLiterals`                        | Error Prone    | Package-name and endpoint-path strings in ArchUnit rules and integration tests are clearer as inline literals than as extracted constants in small, focused test classes.                                                                                                   |

**Rules to suppress per site** (use `@SuppressWarnings("PMD.<RuleName>")` on the smallest enclosing element)

| Rule                                  | When to suppress                                                                                                                                                                                                                                             |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `LooseCoupling`                       | When the concrete collection type carries a meaningful contract (e.g. `ConcurrentHashMap` guarantees thread safety; switching the declared type to `Map` would hide that guarantee and allow accidental substitution with a non-thread-safe implementation). |
| `ReturnEmptyCollectionRatherThanNull` | When `null` and an empty collection have distinct semantics — e.g. `null` means "this field does not apply" and an empty collection means "the field applies but has no entries". Returning empty in that case would silently change the API contract.       |
| `NullAssignment`                      | When `null` is used as a local sentinel in a compact chain of if-else branches and the scope is narrow enough that an `Optional` wrapper would add more ceremony than clarity.                                                                               |
| `CompareObjectsWithEquals`            | When object identity (`!=`) is intentionally compared — e.g. checking whether a mutation algorithm produced a new object rather than returned the original. Value equality would not detect that distinction.                                                |
| `SystemPrintln`                       | In standalone training, benchmarking, or development utilities whose primary output channel is stdout by design. Replace with a logger in application code.                                                                                                  |

### Spring Boot caveats

These adjustments are needed when using Spring Boot with strict static analysis. Each item was discovered in practice; ignoring it will cause a build failure that is not obviously Spring-related.

#### NullAway

- `@ConfigurationProperties` fields are initialized by Spring's property binding, not by a constructor or field initializer. NullAway cannot see this and reports uninitialized `@NonNull` fields. Suppress with `@SuppressWarnings("NullAway.Init")` on the class.
- Use `jakarta.annotation.Nullable` for `@Nullable` — consistent with the Jakarta namespace used throughout Spring Boot 3.x. Do not mix with `org.jspecify` or `org.springframework.lang` annotations in the same module.
- **Grow `AnnotatedPackages` one package at a time as a ratchet, but the end-state is the _root_ package (`AnnotatedPackages=com.example`), not a curated per-package list.** NullAway treats code in _unannotated_ packages optimistically: it assumes their method returns are `@NonNull` and lets you pass anything to their params. So an explicit allowlist silently _hides_ nullability gaps at every boundary with a package you haven't added yet — e.g. a nullable request-DTO field flowing into a value-object/record constructor in an unlisted `action`/`model` package is accepted with no error, even though it's a latent NPE. Collapsing to the root package once the ratchet is complete both closes those gaps (it found a real one for us the moment we switched) and makes null-safety the _default_ for any package added later, so no one has to remember to extend the list.
- **`AnnotatedPackages` (what NullAway checks) and `XepExcludedPaths` (what Error Prone analyzes at all) are independent knobs — use both.** Set `AnnotatedPackages` to the root package for full coverage, and keep generated code / dev-only tooling / test sources out via `XepExcludedPaths=.*(/generated-sources/|/testapp/|/src/test/).*`. Excluded files are never _analyzed_, but their annotations are still _honored_ at call sites — which is exactly what you want for generated DTOs: enforce their nullability contract on your code without trying to fix the generated code itself.
- **Make the generated API DTOs' nullability honest, or NullAway enforces a wrong contract.** Once the generated model package is in `AnnotatedPackages`, its annotations bind your call sites. Two common mismatches with the OpenAPI (openapi-generator) Spring generator: (1) a genuinely-optional response field left in the schema's `required` list generates as a `@NonNull` constructor arg, so you can't pass the `null` you return at runtime — remove it from `required` and it becomes a clean `@Nullable` wither. (2) Optional _container_ fields (maps/arrays) default to `@NonNull` empty collections; set `<containerDefaultToNull>true</containerDefaultToNull>` in `configOptions` so non-required containers are `@Nullable` — this both matches reality and keeps the wire format omitting them (rather than emitting `{}`/`[]`). A shared spec regenerates the client too, so re-run the client's type-check after either change.

#### SpotBugs

- Spring's constructor-injected beans store references to mutable objects, triggering `EI_EXPOSE_REP2`. The injected objects are Spring-managed singletons, so this is safe by design. Create a `spotbugs-exclude.xml` and exclude `EI_EXPOSE_REP2` for your `@Component`, `@Service`, and `@RestController` classes rather than suppressing it per site.
- **SpotBugs reads `jakarta.annotation.Nullable` _globally_, unlike NullAway's package scoping — so making one shared getter `@Nullable` can cascade `NP_*` findings across every caller, including packages outside `AnnotatedPackages`.** The recurring trap is the _call-twice_ pattern: `if (x.getFoo() != null) use(x.getFoo())` re-invokes the getter, and SpotBugs won't assume the second call is still non-null (`NP_NULL_ON_SOME_PATH_FROM_RETURN_VALUE`). Hoist the value into a local (`var foo = x.getFoo(); if (foo != null) use(foo);`). This surfaces the moment you annotate a getter used in a guard, and again whenever a generated DTO getter turns `@Nullable`.
- Do not throw bare `RuntimeException` — SpotBugs flags it as `THROWS_METHOD_THROWS_RUNTIMEEXCEPTION`. Create a specific exception subclass for each module boundary. Add `@java.io.Serial private static final long serialVersionUID = 1L` to every custom exception.

#### ArchUnit

- When constructing `ClassFileImporter`, always add `.withImportOption(ImportOption.Predefined.DO_NOT_INCLUDE_TESTS)`. Without it, test classes that live in the same package as production classes (e.g. `controller`) will appear as production-code dependencies and cause false cross-package violation failures.
- Also exclude generated code and any dev-only tooling package via a custom `ImportOption` (`location -> !location.contains("/generated/") && !location.contains("/testapp/")`), so the rules describe only hand-written code — same rationale as excluding them from PMD/JaCoCo.
- **Sanity-check with a real bytecode dependency, not an unused `import`.** ArchUnit reads bytecode, where an unused import leaves no trace — inject an actual _usage_ (a field or parameter of the forbidden type), confirm the rule goes red, then revert. (A bonus signal: a genuine cross-layer usage often trips _two_ rules — the direct one and a new cycle — which confirms both fire.)
- **A rule set without a cycle rule looks complete and is not — check for one before you trust an existing `ArchitectureTest`.** Direction rules (`noClasses().that().resideInAnyPackage(A).should().dependOnClassesThat().resideInAPackage(B)`) each forbid _one named edge_, so a file full of them reads as thorough while the graph is free to knot itself anywhere you did not name: two sibling feature packages that call each other violate none of them. Cycles also arrive from refactorings that look like pure improvements — extracting a collaborator out of a god class, or adding a marker interface so a lower package can hand something back up — and once several exist, every later extraction has to route around them. `beFreeOfCycles()` is the only rule that constrains the _whole_ graph rather than a list of pairs; add it first, then add direction rules for the edges you specifically care about.
- **Adopt a cycle rule (`slices()...should().beFreeOfCycles()`) on an existing codebase with `FreezingArchRule`** — the ArchUnit-native ratchet. `FreezingArchRule.freeze(rule)` baselines the current violations to a store and fails only on _new_ ones; the default matcher ignores line numbers, so it's robust to code shifts. It's the right tool because untangling long-standing package cycles (e.g. `game ↔ state` via a marker interface referenced downward) is a real refactoring project, not a gate you can flip green in one pass. Mechanics:
  - `src/test/resources/archunit.properties`: `freeze.store.default.allowStoreCreation=true` for the **first** run (creates the baseline), then flip it to **`false`** so a missing store fails loudly instead of silently re-baselining and accepting whatever exists.
  - **Commit the `archunit_store/` directory — do NOT gitignore it.** It _is_ the baseline. Gitignoring it plus `allowStoreCreation=true` means CI recreates a fresh baseline every run and the guard checks nothing (the same vacuous-green failure mode as the boundaries resolver).
- **`slices()` cannot see the root package — a cycle through a root-level helper is reported as green.** A slice pattern needs at least one subpackage to capture, so `com.example.(*)..` matches `com.example.feature` but never matches classes sitting *directly* in `com.example`: the `@SpringBootApplication` class, servlet filters, and — the one that bites — a shared `Log`/`Constants`/`Util` helper someone dropped in the root. Those classes are excluded from the slice graph entirely. When a feature package calls that helper you have a genuine cycle (root composes features, features depend back up on root) that `beFreeOfCycles()` will never report. It needs its own rule alongside the cycle rule:
  ```java
  @ArchTest
  static final ArchRule featurePackagesDoNotDependOnTheApplicationRoot =
      noClasses()
          .that()
          .resideInAnyPackage("com.example.feature..", "com.example.other..")
          .should()
          .dependOnClassesThat()
          .resideInAPackage("com.example");
  ```
  `resideInAPackage("com.example")` matches that package **exactly** — note the missing `..`, which is the whole point; `"com.example.."` would match every class in the project and fail on the first line. The fix when it goes red is to move the shared helper *down* into a leaf package (`util`), not to loosen the rule: the root package should hold only the entry point and the framework glue that composes the features. Add the rule **before** doing that move — its failure output enumerates precisely which classes and call sites are in the way, which is the work list.
- **Checkstyle `ConstantName` collides with ArchUnit's field-naming convention.** `@ArchTest` rules are `static final` fields named in camelCase so each reads as a sentence (and reports as a readable test name); `ConstantName` demands `UPPER_SNAKE`. Suppress `ConstantName` for the arch-test class rather than uglifying the rule names.

#### JaCoCo coverage

- Exclude the `@SpringBootApplication` bootstrap class and `@Configuration`/`@ConfigurationProperties` classes from coverage enforcement. They contain only Spring lifecycle glue that cannot be meaningfully unit-tested. Use the `<excludes>` block in the JaCoCo check execution:
  ```xml
  <exclude>com/example/YourApplication.class</exclude>
  <exclude>com/example/config/YourConfig.class</exclude>
  ```

#### `@RestControllerAdvice` exception ordering

- A catch-all `@ExceptionHandler(Exception.class)` will also match `ResponseStatusException` (which is a subclass of `RuntimeException`). This causes Spring MVC's own error responses (404, 405, etc.) to be swallowed and returned as 500. Register a more specific `@ExceptionHandler(ResponseStatusException.class)` _before_ the catch-all to preserve the intended status code.

#### `@MockBean` deprecation (Spring Boot 3.5+)

- `@MockBean` is deprecated in Spring Boot 3.5. Use `@MockitoBean` from `org.springframework.test.context.bean.override.mockito` instead.

#### Error Prone `.mvn/jvm.config` location

- Error Prone requires `--add-exports` JVM flags. These must be placed in `.mvn/jvm.config` **relative to the directory from which Maven is invoked**. If your project layout is a monorepo (`repo/backend/pom.xml`) and CI runs `mvn` from `backend/`, create `backend/.mvn/jvm.config` — the file at the repo root will not be picked up.

#### JDK compatibility (non-LTS versions)

- Many Maven plugins lag behind the JDK release cycle. When targeting a non-LTS JDK (e.g. JDK 25), add explicit `<version>` overrides in the pom for JaCoCo, SpotBugs, PMD, ArchUnit, and Error Prone even if the Spring Boot BOM already manages them — the BOM version may be too old to support the new class-file version.
- Spring Boot 3.3.x bundles ASM 9.6, which cannot parse class files compiled by JDK 25. Upgrade to Spring Boot 3.4.x or later (ASM 9.8+) before running `@WebMvcTest` or any test that loads the Spring context on JDK 25.

### Context-load smoke test

- [ ] Add a `@SpringBootTest` test that loads the full context and asserts a bean wires (e.g. `context.getBean(X.class)`). Unit tests construct beans by hand and ArchUnit is static, so neither exercises real DI — without this, broken wiring (e.g. a `@Component` with two constructors and no `@Autowired`, or a missing bean) only fails when the app actually starts, not in the build. Inject the context as a test-method parameter to avoid a NullAway-flagged `@Autowired` field.
  - **`webEnvironment = NONE` only for a non-web app.** For a web app (`@RestController`, SSE, filters) NONE strips the servlet context and those beans fail to wire, so the context won't load at all. Use the default **`MOCK`** — it loads the _full_ context, web beans included, without binding a real port, which is exactly what you want. (The "don't bind a port" goal is already satisfied by MOCK; only `RANDOM_PORT`/`DEFINED_PORT` bind one.)

### Coverage

- [ ] JaCoCo with `<minimum>0.90</minimum>` for line and branch coverage

### Mutation testing

- [ ] PIT (Pitest) — catches weak tests; target 70–80% mutation score

### Selenium / browser integration tests (Failsafe ITs)

- [ ] **Retry the whole test on any `WebDriverException` — and know that a timeout _is_ one.** The dominant flake in a multi-browser IT suite is not a code bug, it's a timing timeout: a 3-player test drives 3 Chromes against one Spring server, and under CI load a `WebDriverWait` that normally settles in 1–2 s blows past an 8 s ceiling, failing the build on a run that passes clean on retry. Add a JUnit 5 `TestExecutionExceptionHandler` extension that re-runs the test method (re-invoking `@BeforeEach` so a dead driver is recreated) up to N times on `WebDriverException`. **The load-bearing detail: `org.openqa.selenium.TimeoutException extends WebDriverException`,** so a single handler catches both a genuinely-crashed session (`NoSuchSessionException`) _and_ these load-induced `WebDriverWait` timeouts. **The trap that actually bit us:** the retry is opt-in per method (`@ExtendWith(...)` + a marker annotation), so one test that _forgot_ the annotation is the one that reddens CI — grep that every browser test carries it, or move the extension to the class/`@ExtendWith` on the base so it can't be missed.
- [ ] **Don't chase a driver/browser version skew that doesn't exist.** It's tempting to blame flakes on the cached chromedriver lagging the auto-updating Chrome (`150.0.7871.124` driver vs `.182` browser). It's a red herring: **chromedriver is compatible across patch versions within the same major** — a `150.x` driver drives any `150.x` Chrome. `SessionNotCreated` only fires on a _major_ mismatch. Setting `options.setBrowserVersion("stable")` (so Selenium Manager resolves a Chrome-for-Testing pair) is harmless and buys hermeticity from the dev's own Chrome profile, but it will **not** fix a timing flake — measure before attributing a flake to versions, or you'll ship a no-op fix and the red stays red.
- [ ] **Reap the per-instance `--user-data-dir` profiles.** A unique profile dir per driver (`/tmp/chrome-user-data-<nanoTime>`) avoids cross-instance conflicts when ITs run in parallel, but nothing deletes it on `quit()` — they silently accumulate into _thousands_ of stale dirs (2 700+ observed on one machine, minutes to `rm`). Add `rm -rf /tmp/chrome-user-data-* 2>/dev/null || true` to the pre-test/deploy cleanup alongside the process kill, or delete the dir in driver teardown at the source.
- [ ] **Scope the process cleanup to test-only names.** `pkill -f chromedriver` + `pkill -f "Chrome for Testing"` reaps orphaned drivers/browsers from a crashed run without touching the developer's real Chrome (a second, minor reason to prefer CfT: orphaned test browsers become safe to kill by name).

### Dependency management

- [ ] `maven-enforcer-plugin` — enforce minimum Maven/Java versions, ban duplicate dependencies
- [ ] **Resolve personal projects from Maven Central, not the employer Nexus.** `~/.m2/settings.xml` mirrors every repository (`<mirrorOf>*</mirrorOf>`) to the work Nexus, so a personal project's downloads would be proxied, cached and logged there — and they fail outright when the JDK doesn't trust its certificate (`PKIX path building failed`). A build that passes is no proof: it only means every artifact was already in `~/.m2/repository`, and the first new dependency fails. Give the project its own settings next to the pom (in the same `.mvn/` as `jvm.config`, see above):
  - `.mvn/settings.xml` — an empty `<settings/>`, so no mirror applies and Maven falls back to Central.
  - `.mvn/maven.config` — `--settings=${maven.multiModuleProjectDirectory}/.mvn/settings.xml`. Use the variable rather than a relative path so it works both from the module dir (IDE) and from the repo root with `--file backend/pom.xml` (CI, deploy scripts).
  - Verify: `mvn -B clean verify | grep nexus` prints nothing. Artifacts cached from the Nexus are re-checked once against Central and then reused, so nothing is downloaded twice. If IntelliJ still uses the global file, point Settings → Build Tools → Maven → User settings file at `.mvn/settings.xml`.
- [ ] **In CI, write plugin goals in full: `org.springframework.boot:spring-boot-maven-plugin:run`, not `spring-boot:run`.** A shorthand prefix makes Maven look up what it stands for on Maven Central: the metadata of every plugin group (`org.apache.maven.plugins`, `org.codehaus.mojo`, ...) and the descriptors of plugins the build never runs (install, deploy, site). The Maven cache never holds these, because the jobs that fill it (`mvn verify`) don't need them, so the step asks Central on every run. GitHub runners share IP addresses, and Central rate-limits them: one day it answers `429 Too Many Requests`, Maven retries until the step's wait runs out, and the job fails with an unrelated error like "Backend failed to start". With the full name, Maven takes the version from the pom and asks Central nothing for the lookup.
  - Verify offline: `mvn -o org.springframework.boot:spring-boot-maven-plugin:help` succeeds and names the pom's version. The same applies to any other shorthand used in a workflow step (`versions:`, `dependency:`, `spotbugs:`).

---

## Python

### CI install

- [ ] **Install wheels only in CI: `pip install --only-binary=:all: -e ".[dev]"`.** (Not `--no-binary`, which does the opposite: it forces every package to build from source.) Packages often have no wheels yet for the newest Python, and pip then quietly builds them from source, on every run and every OS in the matrix. In one project scikit-image had no wheels for Python 3.15, so the install took almost 3 minutes for 11 seconds of tests. With `--only-binary` the install fails fast with `No matching distribution found for ...` instead. That makes it the gate for Renovate, which cannot check for wheels itself: a Python bump that a dependency has no wheels for yet goes red, and stays unmerged until the wheels are there.
  - The option contains `: `, which YAML reads as a key. Put the command in a `run: |` block, or the workflow fails to parse.
  - Pin the Python version in `.python-version` alone, and point `actions/setup-python` at it with `python-version-file`, plus `cache: pip`, so downloaded wheels are kept between runs.

---

## OpenAPI / API contract

### Lint the spec in CI — the codegen build will NOT catch malformations

- [ ] Add `redocly lint` as a CI gate, run **before** the codegen build. `openapi-generator` (and swagger-parser) are lenient by design — they pass structurally broken specs and emit silently-wrong output, so a green build is **not** evidence of a valid contract. Failure modes observed in practice, all of which built green:
  - invalid schema keywords (`min`/`max` instead of `minLength`/`minimum`) — **ignored**, so no validation annotation is generated
  - a malformed inline response schema (a bare `sessionId:` directly under `schema:`, with no `type`/`$ref`) — generates an **empty model**
  - a media-type typo (`appplication/json`) — accepted as a valid _custom_ media type, so the response body binds to **nothing**
  - `nullable: true` in an **OpenAPI 3.1** spec — 3.1 removed the keyword, so it's **silently ignored** and the field generates as plain non-null. `struct` catches it; the fix is the union type `type: [string, 'null']`. **But** with openapi-generator's **Spring** generator that union produces `JsonNullable<T>`, which changes the field's Java type and breaks hand-written call sites — so for a field that's merely optional (not explicitly nullable), prefer just `type: string` and leave it out of `required` rather than the union.
- [ ] Use **Redocly**, not Spectral, as the structural gate. Redocly's `recommended` config enables the `struct` rule, which validates schema objects against the OpenAPI meta-schema and catches the invalid-keyword and malformed-inline-schema cases above. Spectral's default `spectral:oas` ruleset does **not** catch them (unknown keywords are valid JSON-Schema annotations, so they pass; it only flagged the missing `operationId` and the unused component). They're complementary — Spectral uniquely catches `oas3-unused-component` — but if you run one structural gate, run Redocly.
- [ ] Redocly exits non-zero only on **errors**, not warnings — so `struct`/keyword violations fail CI while style nits (missing 4xx response, license, `localhost`/example server URL) stay visible but non-blocking. Good default; don't promote warnings to errors without triage.
- [ ] Turn off `security-defined` for APIs with **no auth by design** — its recommended severity is `error`, so it fails the build with one finding _per operation_. Important: OpenAPI security schemes are **declarative only** — they document the API and hint codegen, they do **not** enforce anything. If you add a scheme you must also add server-side enforcement (Spring Security / a filter); the spec half is the easy half.
- [ ] Pin the linter version (`@redocly/cli@2`, not `@latest`) so a new major's rule changes can't turn CI red on an untouched spec.
- [ ] Tune the remaining warnings honestly — don't blanket-disable, and don't fabricate:
  - `operation-4xx-response` is high-value (it surfaced real undocumented error responses — e.g. a GET returning 400/404/500 that the spec omitted), but it false-positives on no-input list endpoints that only ever return 200. **Fix the real gaps; scope the genuine exceptions to a `.redocly.lint-ignore.yaml` (with a comment) rather than turning the rule off** — a global off would have hidden the real bugs it found.
  - `info-license` — turn **off** for an unlicensed hobby/internal project; don't add a `license` block claiming terms the repo doesn't have.
  - `no-server-example.com` (fires on `localhost` too) — fix by using a **relative server URL** (`url: /`, same origin — also the right `basePath` for a generated SPA client) and document the dev URL in prose, instead of hard-coding `http://localhost:...`.

### The gap a linter cannot close

- [ ] A linter proves the spec is **well-formed**; it cannot prove the spec **matches the running server**. The media-type typo above slipped past _both_ linters because a media-type key is free-form text. Close this with **codegen + a contract test**: generate models from the spec, compile the server against the generated interfaces, and assert real endpoint responses (status code + body shape) in an integration test. This is what actually catches "spec says X, server returns Y".
- [ ] Treat the spec as the single source of truth — **delete hand-written DTOs that duplicate generated models** (they drift apart). Re-run the generator in CI and fail on any diff vs committed output (see the generated-code item in the CI section).
  - **If you instead gitignore the generated code** (a valid choice — the spec is then the only source of truth and drift is impossible by construction), the `git diff --exit-code` drift gate becomes a **no-op that silently protects nothing** (a gitignored path never shows in the diff). Delete that CI step rather than leave it implying a guarantee it doesn't provide; the real gate in this model is spec-lint + regenerate-before-build. Pick one model — commit-and-diff, _or_ ignore-and-regenerate — and make the CI match it.

---

## CI / GitHub

### Branch protection (Settings → Rules → Rulesets → New ruleset → Import a ruleset)

- [ ] Import [`ruleset.json`](ruleset.json). It targets the default branch and enforces:
  - a pull request before merging (no direct pushes; 0 approvals, since it's a solo repo)
  - the `ci` status check from GitHub Actions must pass
  - no force pushes, no branch deletion
  - no bypass list, so admins can't override it either
- [ ] Add a single `ci` job that `needs:` every other job. The ruleset requires only that one job, so the same file works in every repo however its jobs are named, and adding or renaming a job never means editing the ruleset:
  ```yaml
  ci:
    if: always()
    # Delete any job this project doesn't have. A name with no matching job makes the whole workflow invalid.
    needs: [lint, openapi-lint, backend, frontend, e2e, mutation]
    runs-on: ubuntu-latest
    steps:
      - run: exit 1
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
  ```
  `if: always()` matters: without it, a failed dependency _skips_ `ci`, and a skipped required check counts as passing.
- [ ] **Settings → General → Pull Requests:** turn on **Allow auto-merge** and **Automatically delete head branches**. These are repository settings, not ruleset rules, so importing `ruleset.json` does not set them. 
- [ ] **Don't** require branches to be up to date before merging (`strict_required_status_checks_policy: false`). With slow test suites, every merge forces each other open PR to rebase and run CI again, so merging N PRs costs N² CI runs. The risk you accept is that two PRs that are each green may conflict in meaning (not in text) once both are merged. To catch that, also run CI on `push: branches: [main]`.

### Who can merge (outside contributors)

On a personal repo, only you and collaborators you invited can merge. Anyone else can only open a PR from a fork. So `required_approving_review_count: 0` is safe, and setting it to 1 would block _you_, because you can't approve your own PR. The real risks are elsewhere:

- [ ] **Settings → Collaborators:** keep it empty, or only people you'd trust with merge rights.
- [ ] **Settings → Actions → General → "Require approval for all external contributors"**, so a stranger's PR can't run workflows until you click approve.
- [ ] **Never use `pull_request_target` or `workflow_run`** to build or test PR code. They run fork code with your secrets and a write token. Plain `on: pull_request` from a fork only gets a read-only token.
- [ ] **Settings → Actions → General → leave "Allow GitHub Actions to create and approve pull requests" off.**

### Every pull request pipeline must run

- [ ] `npx @redocly/cli@2 lint <spec>` — if the project has an OpenAPI spec; run it before any step that generates code from the spec
- [ ] `npm ci`
- [ ] `npm run lint`
- [ ] `npm run test -- --coverage`
- [ ] `npm run build`
- [ ] `mvn clean verify`

### CI must fail on

- [ ] TypeScript compiler warnings or errors
- [ ] ESLint warnings (`--max-warnings=0`)
- [ ] Prettier formatting violations
- [ ] Failed tests
- [ ] Coverage below threshold
- [ ] Java compiler warnings (`-Werror`)
- [ ] Static analysis violations (Checkstyle, SpotBugs, PMD)
- [ ] Architectural violations (ArchUnit for Java; `eslint-plugin-boundaries` for Angular/TS)
- [ ] Vulnerable dependencies (`npm audit`, OWASP Dependency-Check) — **do not run OWASP on pull requests**. Move it to a dedicated `security.yml` workflow that triggers on push to `main` and on a weekly schedule (e.g. every Monday at 06:00 UTC: `cron: '0 6 * * 1'`). Running it on PRs causes a red cross whenever a CVE exists for which no patched version is yet available, blocking unrelated work. The weekly run keeps findings visible without polluting the PR pipeline. Supply an NVD API key via `${env.NVD_API_KEY}` (free at nvd.nist.gov/developers/request-an-api-key); without it the NVD database update takes 20–30 minutes per run.
- [ ] **Open an issue, assigned to you, when the security scan fails and there is a fix.** A red scheduled run blocks nothing and is easy to miss: one project's audit was red for at least five weeks unnoticed. An issue shows up under your assigned issues; limiting it to findings with a fix means each issue is something you can act on.
  - **npm** reports whether a fix exists. Count the high and critical findings that have one, and only open the issue when the count is above 0:
    ```bash
    npm audit --json | jq '[.vulnerabilities[] | select((.severity == "high" or .severity == "critical") and .fixAvailable != false)] | length'
    ```
  - **OWASP Dependency-Check** does not report whether a fix exists, so open the issue on any failure of that job. If there is no fixed version yet, add a suppression with a reason and an `until` date, so the finding comes back by itself.
  - Create it with `gh issue create --assignee <you>` in a step or job with `if: failure()` and `permissions: issues: write`. First check with `gh issue list --state open` that the previous one isn't still open, or you get a new issue every week.
- [ ] OpenAPI spec lint errors (Redocly `struct`/keyword rules, run before the codegen build — see the OpenAPI section)
- [ ] Generated-code diffs (re-run generator in CI and fail if output differs from committed files)

### Quality gates

| Area                    | Target |
| ----------------------- | ------ |
| Angular line coverage   | 90%    |
| Angular branch coverage | 90%    |
| Java line coverage      | 90%    |
| Java branch coverage    | 90%    |
| Mutation score          | 70–80% |
| ESLint warnings         | 0      |
| Java compiler warnings  | 0      |
| Security critical/high  | 0      |
| Formatting violations   | 0      |

### Social preview (once the style is settled)

- [ ] Once the app's look has settled, give the repo a social preview: the 1280×640 image a shared link to the repo shows in chats and on social media. Write it for **players, not developers** — the name, one plain line saying what it is, at most three tags a player decides on (player count, variants, "Phone & desktop") and real screenshots; never the language, framework, server or hosting. The `social-preview` skill has the details.
- [ ] Generate it, don't draw it: an HTML template next to the PNG, rendered by the existing screenshot generator from the screenshots it just took. Add the PNG to the same regenerate-and-diff check as the other generated images, and check any count it claims ("15 sheet variants") against the code.
- [ ] Upload it by hand under **Settings → General → Social preview** — there is no API — and again after every change to it.

### Pre-commit hooks

- [ ] `npm install --save-dev husky` and `npx husky init`
- [ ] `pre-commit`: run lint and format check on the entire codebase
- [ ] `pre-push`: run build and tests

---

## Refactoring & code design

Applies whenever you touch existing code, not just greenfield. The ones that matter most:

- [ ] **Cohesion over god classes.** Group logically-related behaviour together and split large classes along _concept_ boundaries — each class (and file) should be one clear responsibility. When a class accretes unrelated concerns, extract a cohesive collaborator it delegates to (e.g. a 900-line `GameState` → a `TradeManager`, `PlayerRoster`, `TileReachability`; a controller doing routing + seeding + HTML → three classes). Keep the extracted unit's interface narrow — if it needs 6+ collaborators injected, it isn't a clean seam; leave it.
- [ ] **Folders are units too — group by concept, not by technical kind.** The one-responsibility rule doesn't stop at the file. A flat folder of forty files is a god class spread across forty files: nothing says what belongs in it, so everything does. Two things go wrong independently: **no concept** — `utils/` is wrong at any size, with 8 files or 2, because "utils" is the absence of a concept; and **too many files** — a well-named folder is wrong once it's large, because a concept with 30 files underneath has sub-concepts it hasn't named (`checkout/` at 30 files isn't one thing, it's payment + address + tax + confirmation sharing a room — nest them). A good name does not buy you a high file count. **Target ≤8 non-test files per folder; 10–15 means look now; past 15, split** — the same bound as a class, i.e. you can take the folder in on one screen and predict its contents before reading the names. **The one real exception is a catalogue, not a well-named module**: folders you index into rather than read — DB migrations, generated models, icon sets, fixtures, a `domain/` of independent entities — have no sub-structure to find and may run long. Ask "do I read this folder, or look things up in it?". Other smells: you can't describe the folder in one sentence without "and"/"various"; bucket names (`utils`, `helpers`, `common`, `misc`, `core`); its files change for unrelated reasons; one feature change touches five sibling folders. That last one is the tell for kind-based grouping (`components/` + `services/` + `models/` at the top level) — put the feature at the top (`checkout/{form, service, model}`) and let kind be a subfolder. Keep the folder's public surface narrow (barrel `index.ts` / package-private), and watch for the inverse smell, a chain of single-child folders. **There is no off-the-shelf lint rule for this**, so the gate is a script: `git ls-files 'src/**' | grep -Ev '\.(spec|test)\.' | xargs -n1 dirname | sort | uniq -c | sort -rn`, committed as a baseline, failing CI when any directory grows past its count (ratchet each directory against *itself* like the file-size caps, and exempt the catalogue directories by path so the exemption is a reviewed list rather than a number everyone ignores — `git ls-files` skips `node_modules`/`dist`/generated for free). In Java it's a custom ArchUnit condition over `slices()` under `FreezingArchRule`. Splitting a bucket is a **file-move-only commit** — a move plus a content edit reads as a 100% rewrite and destroys blame; and re-check `beFreeOfCycles()` after each split, since carving one fat leaf package into two that import each other is the classic way to introduce a cycle.
- [ ] **Single level of abstraction per method (SLAP).** Within a method keep every statement at the _same_ level: it should read either as a sequence of named operations _or_ as low-level detail — never a mix. If a method both orchestrates and fiddles with details, push the details into a named helper so the caller reads as a story. (A thin controller endpoint that builds HTML with a `StringBuilder` inline is the classic violation.)
- [ ] **Intention-revealing, human-readable names.** Methods and variables name _what_ they do in domain terms, so the code reads intuitively without comments. Replace magic numbers/strings with named constants (`LAST_TILE`/`SECTION_SIZE`, not bare `15`/`16`). Collapse near-duplicate blocks into one well-named helper (pass the varying part as a parameter) rather than repeating the pattern.

**Do it under a safety net.** Before changing code, confirm it's covered by tests (and read the class it lives in). If coverage is thin, pin the current behaviour with characterization tests _first_, then refactor and re-run the full suite — plus mutation testing if set up — to confirm the change is genuinely behaviour-preserving. A "behaviour-preserving" refactor without that net can silently alter behaviour.
