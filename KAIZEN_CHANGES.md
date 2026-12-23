# Kaizen Launcher changes (fork of MojoLauncher, GPL)

Original project: https://github.com/MojoLauncher/MojoLauncher (license in LICENSE is kept).

Done:
- App name "Kaizen Launcher", new shuriken logo and launcher icons
- Black theme (blue accents removed), Discord invite link https://discord.gg/q7D8JkcjU
- "Install mods (Modrinth / CurseForge)" button in the Create instance screen:
  search mods, pick a version, pick an instance, mod jar goes to that instance's mods folder
- Local account: skin and cape (PNG) pickers on the local login screen. Files are copied to
  CustomSkinLoader/LocalSkin before launch, so the CustomSkinLoader mod must be installed to see them in game

Added in v3:
- Source selector (Modrinth / CurseForge) beside the filter icon on the Modpacks, Mods, Shaders and Resource packs pages
- Mods, Shaders and Resource packs: "Import local / manage installed" (import a file, enable, disable, remove)
- CurseForge mod versions show loader names (Fabric, Forge, NeoForge, Quilt)

Added in v2:
- Separate sections: Mods, Shaders, Resource packs (Modrinth + CurseForge), each installs into the chosen instance
  (mods / shaderpacks / resourcepacks folders)
- Main menu: "Custom wallpaper" and "Custom mouse cursor" (pick an image; long-press the button to reset)

Not done:
- FPS meter (a correct game FPS needs a native swap-buffers hook; not added)
- Discord Rich Presence (needs the Discord Social SDK, which has to be downloaded from the Discord developer portal)
- These changes were written without compiling. Build with Android Studio or GitHub Actions and fix any errors.

Build: ./gradlew assembleDebug   (needs JDK 17+, Android SDK, NDK as in the original README)
