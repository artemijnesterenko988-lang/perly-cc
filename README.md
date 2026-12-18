# Perly Perly

Fabric client GUI project targeting Minecraft 1.21.4.

## Build

Run `gradle build` with Java 21. GitHub Actions runs the same build on every push and pull request. The built mod is uploaded as the `perly-perly-jar` workflow artifact.

## Required original resources

The GUI source expects these original assets at runtime:

- `src/main/resources/assets/perly/fonts/Inter-Regular.ttf`
- `src/main/resources/assets/perly/fonts/Inter-Medium.ttf`
- `src/main/resources/assets/perly/fonts/Inter-SemiBold.ttf`
- `src/main/resources/assets/perly/fonts/perly-icons.ttf`
- `src/main/resources/assets/perly/fonts/icons.properties`
- `src/main/resources/assets/perly/textures/logo.png`

Do not replace these with placeholders; supply the original assets to preserve the intended design.
