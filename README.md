# Airships (Fabric, Minecraft Java 26.3)

Build a ship out of any blocks, add **Lift Blocks** and a **Ship Helm**, and fly it.

## How to play

1. **Craft**
   - **Lift Block**: iron / phantom membrane / iron, feather / glowstone dust / feather, iron / phantom membrane / iron
   - **Ship Helm**: stick _ stick, stick compass stick, log log log
2. **Build** your ship. Every block touching the Helm (face to face) becomes part of the ship.
   Natural ground (dirt, stone, sand, grass...) is ignored, so you can build right on the ground.
3. **Lift**: each Lift Block carries 48 blocks. A 300-block ship needs 7 Lift Blocks.
4. **Fuel**: right-click the Helm with anything that burns in a furnace (coal, charcoal, blaze rods, lava buckets...).
5. **Launch**: right-click the Helm with an empty hand (or any non-fuel item). You'll take the wheel.

### Controls (while at the wheel)

| Key | Action |
| --- | --- |
| W A S D | Move (relative to where you're looking) |
| Space | Climb |
| X | Descend |
| Z / C | Turn 90° left / right (ship must be stopped) |
| G | Land (blocks go back into the world) |
| Shift | Leave the wheel (ship hovers in place) |

Right-click the Helm of a flying ship to refuel it or to take the wheel again.
Out of fuel? You can still descend and land.

All keys can be changed in Options → Controls → Airships.

## Settings

`config/airships.json` (created on first launch). Restart after editing.

| Setting | Default | Meaning |
| --- | --- | --- |
| `maxShipBlocks` | 2048 | Biggest ship allowed (same as Create's `maxBlocksMoved`) |
| `liftPerLiftBlock` | 48 | Blocks each Lift Block can carry |
| `horizontalSpeed` | 0.35 | Blocks per tick (x20 for blocks/second) |
| `verticalSpeed` | 0.2 | Blocks per tick |
| `fuelPerMovingTick` | 1.0 | Fuel burned per tick while moving (coal = 1600) |
| `fuelPerBlockPerMovingTick` | 0.0039 | Extra fuel per block per tick while moving |
| `maxFuel` | 102400 | Fuel capacity (64 coal) |
| `ignoreTerrainBlocks` | true | Don't grab natural ground when launching |

## Build and validate

Install **JDK 25** and run these commands from the repository root. Use the checked-in Gradle wrapper.

| Task | Windows PowerShell | Linux or macOS |
| --- | --- | --- |
| Build the mod | `.\gradlew.bat build` | `./gradlew build` |
| Run the server game tests | `.\gradlew.bat runGameTest` | `./gradlew runGameTest` |
| Run the automated client game test in a game window | `.\gradlew.bat runClientGameTest` | `./gradlew runClientGameTest` |
| Watch the automated client test step by step | `.\gradlew.bat runClientGameTest -Pwatch` | `./gradlew runClientGameTest -Pwatch` |
| Open a client for manual testing | `.\gradlew.bat runClient` | `./gradlew runClient` |

The built JARs are in `build/libs/`. Use the versioned mod JAR without the `-sources` suffix when installing the mod.

The [Build and test workflow](.github/workflows/build.yml) runs two GitHub Actions jobs.

- **Build + server game tests** runs `./gradlew build runGameTest --no-configuration-cache` and uploads the JARs as `airships-mod`. Look for `server-test-reports` when the run produces reports or logs.
- **Client game test (headless)** runs `runClientGameTest --no-configuration-cache` using Xvfb with GLX and Mesa software rendering on Linux. Look for `client-test-screenshots` when the run produces screenshots, logs, or crash reports.

Before approving a pull request, check its **Checks** tab and confirm that both jobs passed on the revision you reviewed. If new commits are pushed, wait for the new results and review the updated changes.

For a change that needs in-game review, record the client and server versions, how you tested, and what you observed. Use two clients for multiplayer checks and a disposable test world for save and reload checks.

### Two-client multiplayer validation

1. Use two Minecraft clients on the same trusted LAN. Match the Minecraft, Fabric Loader, Fabric API, and Airships versions on both clients. For a build from source, use the versions in [`gradle.properties`](gradle.properties) and install the same Airships JAR on both clients.
2. On the host, create a disposable Creative world. Use **Open to LAN → Start LAN World** in the pause menu. On the second client, join from **Multiplayer**. If the session does not appear in the LAN list, use **Direct Connection** with the host's LAN address and the port shown in the host's chat.
3. Build a small ship with a deck, a Ship Helm, enough Lift Blocks, and fuel. Have the second player stand on the deck. Take the helm, press **Space** to climb, and use **W A S D** to move. The passenger should see the ship move smoothly and stay on the deck. Press **G** to land and record what both players observed. These are the default controls.

Record the tested commit or exact JAR version, the Minecraft and Fabric versions, the host and client setup, and whether the passenger saw smooth motion and stayed on board. Note any lag, desynchronization, or unexpected movement and how to reproduce it. If two builds share a version, record the JAR's SHA-256 so others can identify the exact build.

## Known limits (v0.1)

- Ships stay level and turn in 90° steps (no tilting or physics).
- Chests, signs, beds and other block-entity models are invisible while flying (contents are kept and come back on landing).
- You can't open chests or use blocks while the ship is flying.
- Ships pass through each other.

[Repository documentation](docs/PROJECT_CHARTER.md) · [Architecture](docs/ARCHITECTURE.md) · [Compatibility](docs/COMPATIBILITY.md) · [Changelog](CHANGELOG.md)
