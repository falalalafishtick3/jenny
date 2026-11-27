# Jenny-style Companion Mod — Minecraft-style (B) starter

Forge 1.12.2 single-player companion mod starter. This B version keeps Minecraft-style proportions and a vanilla-compatible humanoid model, with room for custom blocky textures, outfits, and animations.

## Requirements
- Minecraft Forge MDK 1.12.2 / Forge `14.23.5.2860`
- Java JDK 8
- Compatible Gradle 4.x / ForgeGradle 2.3 setup

## Open and build
1. Extract the ZIP and open the folder as a Gradle project in IntelliJ IDEA or Eclipse.
2. Set the project SDK and Gradle JVM to JDK 8.
3. With a compatible Gradle 4.x installation, run `gradle setupDecompWorkspace`.
4. Generate IDE files with `gradle idea` or `gradle eclipse`.
5. Launch `runClient` to test.
6. Run `gradle build` to create the mod JAR in `build/libs/`.

This is a source starter, not a precompiled or tested JAR. Forge 1.12.2 and ForgeGradle 2.3 are legacy; local setup may need adjustment.

## In-game test
```mcfunction
/summon jennycompanion:companion
/give @p jennycompanion:rose 5
```
Right-click the companion with a rose to increase affection.

## Included in this starter
- Companion entity registration
- Basic wandering, swimming, and player-looking AI
- Affection saved in entity NBT
- Rose gift item
- Random greeting and gift dialogue
- Basic Minecraft humanoid renderer
- Resource placeholders and GitHub `.gitignore`

## Planned follow-up work
Custom blocky character geometry, higher-resolution pixel textures, outfit variants, animation states, multiple named companions, a dialogue GUI, and expanded relationship/gift mechanics are not fully implemented yet.

## Content boundary
The project can support adult-themed aesthetics, affectionate dialogue, and non-explicit romance between adult fictional characters. It does not include explicit sexual acts or genital content.

## Push to GitHub
Create an empty repository on GitHub, then run:
```bash
git init
git add .
git commit -m "Initial Forge 1.12.2 companion mod"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```
