# Build

## Requirements

- **Java 21+** — required by Gradle toolchain
- **Gradle 9+** — build system (do not use Gradle 7.x)

## How to build

```bash
/usr/share/java/gradle/bin/gradle jar
```

The JAR will be at `build/libs/game.jar`.

## Notes

- On Arch Linux, Gradle 9 is provided by the `gradle` package at `/usr/share/java/gradle/bin/gradle`
- The default `gradle` command may resolve to an older version in `/opt/gradle-7.6.3/` — use the full path or ensure the newer version is first in PATH