# Native tester build

[Download JavaRock 0.5.0-dev.24](https://github.com/AvacadoWizard120/JavaRock-MC-Realms-Crossplay/releases/tag/v0.5.0-dev.24).

Join Bedrock 26.70 Realms and servers from Minecraft Java 26.4 on Windows.

## Install

1. Create a Minecraft 26.4 instance with Java 25 and Fabric Loader 0.20.1 or newer.
2. Copy all three JARs from the Windows ZIP's `mods/` folder into the instance's `mods/` folder.
3. Keep one copy each of JavaRock, Fabric API and ViaFabricPlus. Remove any
   standalone ViaFabricPlus Bedrock add-on. JavaRock includes it.
4. Open JavaRock from the title screen, sign in to Microsoft, select a Realm and join.

The ZIP includes Fabric API 0.169.4+26.4 and ViaFabricPlus 5.2.0.
If you already have those versions, you only need the JavaRock JAR.

**Coming from Minecraft 26.3?** The updater keeps that instance on
[dev.21](https://github.com/AvacadoWizard120/JavaRock-MC-Realms-Crossplay/releases/tag/v0.5.0-dev.21).
Use a separate 26.4 instance for dev.24.

Open **JavaRock → Updates → Changelog** or choose **Changelog** in the pause menu.

## Updates and support

Update checks and downloads need no access code. On Windows, the updater
verifies the signed release and installs JavaRock with any required Fabric API
and ViaFabricPlus changes. It keeps the previous JARs for rollback. Automatic
checks and downloads can be turned off in JavaRock's update settings.

Open **Support ZIP** to save a report and add a note. The ZIP includes your
profile name, note, mod list, recent redacted logs and packet counts. It leaves
out account caches, credentials and raw packets. You can review the local copy.

Sending a report is optional and needs no access code. JavaRock encrypts it
before upload. Reports expire after 30 days. If you hit the upload limit, keep
the ZIP and try again later.

## Realm add-ons

Accept the Realm's pack prompt to load its visuals and sounds. Supported custom
blocks can use different textures on each face and a separate model in your hand.
JavaRock uses the block's Bedrock hitboxes when you aim at it or walk around it.
Blocks can change shape and color together. The converter also supports
animated textures, hidden model parts and custom block sounds.
The Realm runs recipes and scripts.

## Skins

**Skins → New outfit** opens the character editor. It reads bundled parts
from Bedrock Edition installed on your PC. You can wear saved outfits without
opening Bedrock.

**Your items** checks the signed-in account's inventory. **Edit** appears only
for supported available character pieces. Subscriptions and catalog collections
are labelled separately. Encrypted Marketplace pieces remain unsupported.

You can also use your Java skin, import PNGs or readable skin packs, or import
the outfit equipped in Bedrock through the local import receiver.

## Source and test coverage

The release includes source code and a verification report. The native client
and translator use GPL-3.0-or-later. Original Go backend code uses PolyForm
Noncommercial 1.0.0. Dependency notices and licenses are included.

Automated checks cover packets, inventory, menus and rendering in the packaged
client. Some Realms and Marketplace packs may still have issues.
