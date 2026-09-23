# Minestom RNG Sim

Gradle project for a Minestom server.

## Minestom version

The project is configured for the newest Minestom release currently selected:

`2026.09.12-26.2`

Gradle downloads the dependency from Maven Central when the project is built; the Minestom JAR is intentionally not committed to Git.

## Requirements

- Java 25+
- Gradle 8.14+ or the Gradle wrapper

## Build

```bash
gradle build
```

The shaded server JAR is written to `build/libs/`.
