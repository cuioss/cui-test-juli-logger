# cui-test-juli-logger

Java library (Java 25+, parent `de.cuioss:cui-java-parent`) to configure and assert `java.util.logging` output in
JUnit 5 tests, published as `de.cuioss.test:cui-test-juli-logger` (automatic module name `de.cuioss.test.juli`). Other
cuioss repositories consume it through `cuioss-parent-pom`, so a change of the public API reaches them.

## Build

Use the Maven wrapper. CI builds on Java 25 and 27 (`.github/project.yml`).

- Build: `./mvnw clean install`
- Tests: `./mvnw test`
- One test: `./mvnw test -Dtest=TestLoggerFactoryTest#shouldInstallAndUninstall`
- Pre-commit: `./mvnw -Ppre-commit clean install` rewrites sources (licence headers and every configured OpenRewrite
  recipe, modernisation included, not only formatting): review the diff and commit it

## Code and tests

- A test enables the library with `@EnableTestLogger` and asserts with `LogAsserts`.
- Log levels are configured by the annotation, by `TestLogLevel.addLogger(...)` or by the system properties
  `cui.logging.root_log_level` and `cui.logger.<logger-name>`. The Javadoc of `EnableTestLogger` and
  `TestLoggerFactory` also names a file `cui_logger.properties`, but no code reads it.

## Git workflow

`main` is protected: never push to it directly. Every change reaches it through a pull request and the merge queue,
which squashes.

1. Create a feature branch, commit and push it.
2. Open the pull request: `gh pr create --repo cuioss/cui-test-juli-logger --base main --title "<title>" --body "<body>"`
3. Wait for CI and the automated reviews: `gh pr checks --watch`
4. Handle every review comment (`gh api --paginate repos/cuioss/cui-test-juli-logger/pulls/<pr-number>/comments`):
   - clearly valid and fixable: fix it, commit, push, reply with what changed and resolve the thread
   - disagreed or out of scope: reply with the reason and resolve the thread
   - not certain: ask the user before acting

   Every comment gets a reply and its thread is resolved.
5. Do not merge or enable auto-merge unless the user explicitly says so; wait for their approval.
6. After the merge: `git checkout main && git pull`

## Releases

Merging a change of `release.current-version` in `.github/project.yml` to `main` publishes a release to Maven Central,
so change that value only as part of a release.
