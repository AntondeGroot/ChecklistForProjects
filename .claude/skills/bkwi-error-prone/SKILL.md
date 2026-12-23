---
name: bkwi-error-prone
description: >-
  Use when fixing Error Prone, NullAway or javac lint warnings in a BKWI services-sas project
  ($ws/services-sas), typically after a project was extracted with migration-scripts and the pom
  no longer has `-XepAllErrorsAsWarnings` or `maven.compiler.failOnWarning=false`. Covers seeing
  every warning before fixing any, one warning type per commit for the user to review, when to fix
  and when to suppress (behaviour first, then readability), the decisions already made per check
  (Europe/Amsterdam time zone, static UTF_8, StringSplitter, LinkedList as queue, this-escape …),
  and the order for clearing NullAway.
---

# Fixing Error Prone warnings in BKWI projects

The goal is a build that compiles with `-Werror`, Error Prone at full severity and NullAway,
**without changing behaviour and without making the code harder to read**. A warning is not
fixed by code that reads worse than what was there.

## See everything first

- `-Werror` stops javac at its own lint warnings (`unchecked`, `fallthrough`, `static`,
  `this-escape`) before Error Prone runs. Fixing those reveals the Error Prone findings; fixing
  those can reveal more. Expect waves.
- Get the whole picture in one build, with errors downgraded and the tests run as a safety net:

  ```bash
  mvn clean verify -Derror-prone.severity=-XepAllErrorsAsWarnings -Dmaven.compiler.failOnWarning=false
  ```

  Use `verify`, not `test`: only `verify` runs the format check (`fmt-maven-plugin:check`) and
  the Javadoc jar, and both fail the pipeline. Count the warnings per check and write down what
  fails. That is the baseline: after every step the *same* things must fail, no new ones.
- Check every baseline failure on `master` in a separate `git worktree`. Only then call it
  pre-existing. A failure that is also on `master` can be an extraction leftover: a string that
  still holds the old SAS module path (e.g. a test skip list matching `services/stub/src/…`)
  matches nothing in the extracted project. Compare with the module that remains in
  `$ws/services-sas/sas`, which passes.
- Use `mvn clean …` for every check. An incremental build skips up-to-date classes and
  reports `BUILD SUCCESS` with errors still in the code.
- A step is done when `mvn clean verify` (strict, no overrides) fails on nothing more than the
  baseline. The last step is done when it passes.
- Each fix can trigger a follow-up check (`StatementSwitchToExpressionSwitch` →
  `RefactorSwitch`; making a class `final` → `ProtectedMembersInFinalClass`). Compare the list
  of check names before and after, not just the count.

## One warning type per commit — the user commits

- Fix one check at a time, then stop: show what changed and why, the test result, and a commit
  title. Never commit or push; the user reviews and commits before the next type.
- Commit style: `chore: <what changed>` with a body `Fixes error-prone <CheckName>.` plus the
  reason when something was suppressed or kept.
- Uncommitted changes from an earlier step must be committed first, or the next diff mixes two
  types.
- Several one-off checks (one occurrence each) may go together when the user asks; keep
  `this-escape` and NullAway separate.

## Fix or suppress — the decision

1. **Look at how the other services-sas projects solved it first.** `grep -r` the check name
   and the API across `$ws/services-sas`. Old pre-extraction copies (e.g. under `sas/`) live in
   other packages; do not mistake their users for users of the extracted project.
2. **Fix** when the fix is behaviour-preserving *and* at least as readable.
3. **Suppress** with `@SuppressWarnings("CheckName")` on the smallest element (local variable,
   field, method) when the fix would change behaviour — even only on edge-case input — or make
   the code harder to read. Add a short `// reason` when it is not obvious.
4. **Do only what the check asks.** Keep the author's wording, names and structure. An
   improvement beyond the check is a separate commit, offered, not slipped in.
5. When a check exposes a real bug, keep the current behaviour in this commit, say so, and offer
   the fix as a separate behaviour change.

## Decisions per check

| Check | Do |
| --- | --- |
| `JavaTimeDefaultTimeZone` | `private static final ZoneId TIME_ZONE_AMSTERDAM = ZoneId.of("Europe/Amsterdam");` per class, then `LocalDate.now(TIME_ZONE_AMSTERDAM)`, `Clock.system(TIME_ZONE_AMSTERDAM)`. This is the convention in the other projects. CI already runs with `TZ: Europe/Amsterdam` (added to every extracted project by migration-scripts' `rewrite.yml`), so behaviour does not change. Not `ZoneId.systemDefault()`. |
| `JdkObsolete` (charset) / `DefaultCharset` | Use the `Charset` overload with `import static java.nio.charset.StandardCharsets.UTF_8;`, and switch existing `StandardCharsets.UTF_8` to the static import too. `URLEncoder.encode(s, UTF_8)` no longer throws, so drop the `UnsupportedEncodingException` catch. |
| `JdkObsolete` (`LinkedList`) | `ArrayList` for a list that is filled and iterated. A `LinkedList` used as a `Queue`: keep it and suppress — `ArrayDeque` rejects `null` and the callers are often untested. |
| `StringSplitter` | Suppress on the method. `split(regex, -1)` keeps trailing empty strings and changes the result for input ending in the separator. Same choice as the other projects. |
| `ScannerUseDelimiter` | Suppress. `readAllBytes` returns `""` for an empty file where `Scanner.next()` throws. |
| `InlineFormatString` | Suppress on the constant. A named XML template says what it is; inlining makes the method longer. |
| `MissingSummary` | Turn the lone `@return` into the summary, keeping the author's words: `/** Returns a map with QName of the request operation. */`. Delete an empty `/** */`. |
| `NotJavadoc` | `/** … */` inside a method body becomes `//` lines, same text. |
| `AlmostJavadoc` | Make it `/**`, and fix `@param` names that no longer match, or the next check fires. |
| `EmptyBlockTag`, `ReturnFromVoid` | Remove the tag. |
| `UnnecessaryParentheses` | Remove them. |
| `NonApiType` | `List` / `Map` in signatures and their local variables, tests included. |
| `StatementSwitchToExpressionSwitch` | Arrow cases. When every branch assigns one variable: `x = switch (…) { case A -> …; };`. When every branch returns: `return switch` with `yield`. Keep the comments. |
| `ModifyCollectionInEnhancedForLoop` | Iterate `entrySet()` and call `entry.setValue(…)`. |
| javac `unchecked` (raw Axiom `Iterator`) | `@SuppressWarnings("unchecked")` on the local variable. |
| javac `fallthrough` | Merge the labels: `case "A", "B", "C" -> …`. |
| javac `static` | Call the static method via its class, not an instance. |
| javac `this-escape` | No subclasses (search the whole workspace): make the class `final`; a `protected` member then becomes package-private. A constructor that calls subclass hooks by design: suppress with `// reason`. |

## NullAway — in this order

Use `jakarta.annotation.Nullable`. Rebuild with `mvn clean compile` after each step and diff
the list of errors: what disappeared and what is new.

1. **Fields always assigned in the constructor:** remove the redundant `= null`, and make them
   `final` when assigned only in the constructor. A field set in an `init()` method cannot be
   `final` — do not restructure for it.
2. **Fields that are really null** (optional settings, lazily initialised, optional delegate):
   `@Nullable` on the field and its getter. Check the callers first: a field that is never
   passed `null` is a step-1 field, not `@Nullable`.
3. **Methods that return `null`:** `@Nullable` on the return type, starting at interfaces whose
   implementations return `null`. Follow the cascade into callers and parameters.
4. **Parameters and one-offs.** A method that already handles `null` gets a `@Nullable`
   parameter. Validate a parameter before assigning it to a field, not the field after.

When a value is known to be non-null but NullAway cannot see it (a check in the caller, a
getter that is always set), put `Objects.requireNonNull(x.getFoo());` as its own statement with
a one-line comment, and leave the original line as it was. Do not wrap arguments in
`requireNonNull` when it splits a readable one-liner over several lines.

When `null` already leads to a `NullPointerException` today, `requireNonNull` keeps that
behaviour and documents the assumption; report it as a latent bug.

## Formatting

Format with the plugin the build checks with, so the google-java-format version matches:

```bash
mvn com.spotify.fmt:fmt-maven-plugin:format
```

The project is already compliant, so only the lines you touched change. Run it after every
step, before `verify`. It matters most when a fix makes a line *shorter* (`StandardCharsets.UTF_8`
→ `UTF_8`, `ArrayList` → `List`, a Javadoc tag removed): the formatter joins the now-short
wrapped lines again, and the check fails if you leave them wrapped. Do not use a standalone
google-java-format jar: its version can differ from the plugin's.
