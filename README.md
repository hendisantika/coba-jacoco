# coba-jacoco

[![CI](https://github.com/hendisantika/coba-jacoco/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/hendisantika/coba-jacoco/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![JaCoCo](https://img.shields.io/badge/JaCoCo-0.8.16-green)
![Dependabot](https://img.shields.io/badge/Dependabot-enabled-blue?logo=dependabot)

A simple Java code coverage example using [JaCoCo](https://www.jacoco.org/jacoco/) with Maven and JUnit 4.

## Tech Stack

| Component             | Version |
|-----------------------|---------|
| Java (JDK)            | 25      |
| Maven                 | 3.9+    |
| JUnit                 | 4.13.2  |
| jacoco-maven-plugin   | 0.8.16  |
| maven-compiler-plugin | 3.16.0  |
| maven-surefire-plugin | 3.6.1   |

## Prerequisites

- JDK 25 (e.g. Temurin or Corretto) — check with `java -version`
- Maven 3.9+ — check with `mvn -v`

## Build & Test

```shell
mvn clean verify
```

This compiles the sources (Java release 25), runs the unit tests with the JaCoCo agent attached,
and generates the coverage report during the `test` phase.

## Coverage Report

After the build, open the report in your browser:

```
target/site/jacoco/index.html
```

Other formats are generated in the same folder: `jacoco.xml` and `jacoco.csv`.

## Project Structure

```
src
├── main/java/com/hendisantika/jacoco/Maths.java      # simple arithmetic operations
└── test/java/com/hendisantika/jacoco/MathsTest.java  # JUnit 4 tests
```

## Continuous Integration

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every push and pull request to `master`:

1. Set up JDK 25 (Temurin) with Maven cache
2. Run `mvn -B clean verify`
3. Upload the JaCoCo HTML report as the `jacoco-report` build artifact

## Dependency Updates

[Dependabot](.github/dependabot.yml) checks weekly (Monday 07:00 Asia/Jakarta) for:

- **Maven** dependencies & plugins — grouped into `maven-plugins` and `test-dependencies`
- **GitHub Actions** — grouped into a single PR

## Author

**Hendi Santika** — [s.id/hendisantika](https://s.id/hendisantika) · Telegram [@hendisantika34](https://t.me/hendisantika34)
