# Contribute to Kafka Open Source

## 1. Fork and Clone the Repository

1. Fork the official Kafka repo on GitHub: [apache/kafka](https://github.com/apache/kafka).
2. Clone your fork locally:

   ```bash
   git clone git@github.com:<your-username>/kafka.git
   cd kafka
   ```
3. Add the official repo as `upstream`:

   ```bash
   git remote add upstream https://github.com/apache/kafka.git
   git fetch upstream
   ```

* **origin** → your fork (where you push your changes).
* **upstream** → the official Kafka repo (where you sync new changes from).

## 2. Create a JIRA Issue

Apache Kafka uses [Apache JIRA](https://issues.apache.org/jira/projects/KAFKA) to track work.

* Search to see if the bug/feature is already reported.
* If not, create a new issue.
* Use the issue key (e.g., `KAFKA-12345`) in your branch name and commit message.

## 3. Create a Feature Branch

Always branch from the latest `trunk`:

```bash
git checkout trunk
git pull upstream trunk
git checkout -b KAFKA-12345-fix-bug
```

## 4. Build & Test

Kafka uses Gradle (Java 17, Scala 2.13).

### Build

```bash
./gradlew clean assemble
```

### Run the full test suite

```bash
./gradlew test
```

### Run tests for a single module

```bash
# Core module
./gradlew :core:test

# Other common tasks in core (if present)
./gradlew :core:unitTest
./gradlew :core:integrationTest
```

### Run a single test class

Use the fully-qualified class name or a glob:

```bash
# Fully-qualified (preferred; matches package at top of the file)
./gradlew :core:test --tests "kafka.server.KafkaConfigTest"

# Or with a glob (handy when unsure of the exact package)
./gradlew :core:test --tests "*KafkaConfigTest*"
```

### Run a single test method

Append the method name:

```bash
./gradlew :core:test --tests "kafka.server.KafkaConfigTest.testGroupCoordinatorRebalanceProtocols"
```

### Useful Gradle flags

```bash
# Show more logs
--info
# Full stack traces on failures
--stacktrace
# Re-run tasks even if up-to-date
--rerun-tasks
# Clean only test outputs for faster re-runs
:core:cleanTest
```

Examples:

```bash
./gradlew :core:cleanTest :core:test --tests "kafka.server.KafkaConfigTest.testGroupCoordinatorRebalanceProtocols" --info --stacktrace
```

### Discoverability tips (Scala/ScalaTest)

Kafka’s Scala tests are discovered by ScalaTest. If Gradle reports **“No tests found”**:

1. **Check the package** at the top of the file and use that in `--tests`.
   Example: if the file starts with `package kafka.server`, use `kafka.server.KafkaConfigTest` (not `unit.kafka.server...`).

2. **Ensure it’s a ScalaTest suite**. Typical patterns:

   ```scala
   import org.scalatest.funsuite.AnyFunSuite

   class KafkaConfigTest extends AnyFunSuite {
     test("example") { /* ... */ }
   }
   ```

   If you prefer JUnit-style, you can mix in or use the JUnit runner for ScalaTest:

   ```scala
   import org.scalatestplus.junit.JUnitRunner
   import org.junit.runner.RunWith
   import org.scalatest.funsuite.AnyFunSuiteLike

   @RunWith(classOf[JUnitRunner])
   class KafkaConfigTest extends AnyFunSuiteLike { /* ... */ }
   ```

3. **Clean and retry**:

   ```bash
   ./gradlew :core:cleanTest :core:test --tests "*KafkaConfigTest*"
   ```

4. **List test tasks** (to see what’s available in the module):

   ```bash
   ./gradlew :core:tasks --all | grep -i test
   ```

### Quick sanity checks

* You should see a banner like:

  ```
  Starting build with version <...> using Gradle <...>, Java 17 and Scala 2.13.<...>
  ```
* If you see many tests named `KafkaConfigTest > ... PASSED`, your filters are correct.
* For flaky discovery errors, verify the file compiles into `core/build/classes/scala/test` or `core/build/classes/java/test` as appropriate.

## 5. Make Your Changes

* Implement the bug fix or feature.
* Add or update unit tests.
* Verify everything builds and tests pass:

  ```bash
  ./gradlew clean test
  ```

## 6. Commit Your Changes

Write clear, descriptive commits. Include the JIRA issue key:

```bash
git add .
git commit -m "[KAFKA-12345] Fix producer retry logic"
```

## 7. Push Your Branch

Push to your fork:

```bash
git push origin KAFKA-12345-fix-bug
```

## 8. Open a Pull Request

* Go to your fork on GitHub.
* Click **New Pull Request** → target `apache/kafka:trunk`.
* Fill in the PR template:

  * Reference the JIRA issue.
  * Describe the bug/feature and how you fixed it.
  * Include testing details and steps to reproduce if applicable.

## 9. Address Review Feedback

Core committers will review your PR.

* Make changes locally.
* Amend commits or add new ones:

  ```bash
  git commit --amend
  git push origin KAFKA-12345-fix-bug -f
  ```

## 10. Keep Your Branch Updated

If `trunk` changes while your PR is open, rebase:

```bash
git fetch upstream
git rebase upstream/trunk
git push origin KAFKA-12345-fix-bug -f
```
