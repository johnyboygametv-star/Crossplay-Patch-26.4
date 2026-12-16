Paper 26.4 crossplay • compat1 • unofficial development build

Install on a test copy first. Stop Paper and back up the server, including both plugin folders and the Floodgate key. Move the two old plugin JARs outside plugins. Copy only the two JARs from this archive's plugins folder into the server's plugins folder. Keep the existing settings and key. Do not install duplicate versions.

Use Java 25. Keep online-mode=true. In plugins/Geyser-Spigot/config.yml check the existing java section and set auth-type: floodgate. If the file does not exist, start once and stop before editing. For the dual transport configuration used here, edit existing entries under bedrock as follows, keeping the other options.

bedrock:
  address: 0.0.0.0
  port: 19132
  webrtc-port: 19133
  transport: both
  clone-remote-port: false
  signaling:
    mode: builtin

Java uses TCP 25565 by default. For remote Bedrock players with these settings, allow and forward TCP 19132 for signaling, UDP 19132 for RakNet, and UDP 19133 for NetherNet to the server PC. Players enter port 19132. If you already use a different working transport configuration, keep it.

Start Paper fully. Run plugins and geyser version in the console. Check that Floodgate and Geyser stay enabled and that Java 26.4 and Bedrock 26.70 appear. Test from a signed-in Bedrock device on the LAN, then externally. Verify movement across chunks, inventory and offhand swaps, commands, reconnecting and player data before going live. Roll back by stopping Paper, removing the two compat1 JARs and restoring your backup.

Validation
Paper 26.4 build 67 alpha, Linux x64, Temurin 25.0.5.1. Both plugins enabled together. Original startClientVerification and ArgumentTypeInfos exceptions did not recur. The version command reported Java 26.4 and Bedrock 26.40–26.70. Two local UDP RakNet status replies advertised protocol 2259 and 26.70. Geyser core 173/173, MCProtocolLib 30/30, selected Cloud tests 7/7. Unit tests used the local compilation classpath. Server checks used the packaged JARs.
The test host could not resolve some Mojang, skin and STUN endpoints. External authentication, skin sync, NetherNet connectivity, a full player join, Windows, Paper build 64 and gameplay under load remain unverified.

Provenance
Based on the supplied official Geyser build 1333 and Floodgate build 141. Recompiled Geyser core and Spigot injector, MCProtocolLib protocol module, affected Cloud Bukkit classes and Floodgate login/proxy classes with javac 25. Repackaged with original dependencies using ASM. Preserves the newer inventory handling. Development version metadata distinguishes this build from official updates.
Source changes are relative to the Git commits in the patch filenames. The source folder includes integration scripts and new files for review. It is not a standalone Gradle distribution. Original licenses and notices apply.
https://github.com/GeyserMC/Geyser/pull/6982
https://github.com/GeyserMC/Geyser/pull/6998
https://github.com/GeyserMC/Floodgate/pull/694
https://github.com/Incendo/cloud-minecraft/pull/175
https://github.com/GeyserMC/MCProtocolLib/pull/944
https://github.com/GeyserMC/MCProtocolLib/pull/945
https://github.com/GeyserMC/mappings/pull/133
