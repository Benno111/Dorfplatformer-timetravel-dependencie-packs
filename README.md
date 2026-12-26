# Dorfplatformer Timetravel dependency packs

This repository holds the native, already-compiled dependencies for
[Dorfplatformer Timetravel](https://github.com/Benno111/Dorfplatformer-Timetravel), shared by Full and Lite builds. It publishes build-specific dependency packs as GitHub release assets, rather than committing generated binary files into source control.

| Pack | Dependencies |
|---|---|
| windows-x64 | MSVC x64 vcpkg binary packages |
| windows-x86 | MSVC x86 vcpkg binary packages |
| linux-x64 | Ubuntu 20.04/glibc 2.31 vcpkg binary packages, Autoconf, Python and CMake |
| ios-arm64 | iPhoneOS ARM64, minimum iOS 15, SDK-specific vcpkg binary packages |
| android-universal | Existing compiled SDL, SDL_image, SDL_ttf and SDL_mixer prefixes for arm64-v8a, armeabi-v7a, x86_64 and x86 |

The [Build dependency packs](https://github.com/Benno111/Dorfplatformer-timetravel-dependencie-packs/actions/workflows/build-packs.yml)
workflow produces a pack independently of the game. It uses the game repository's dependency lock and compatibility recipes at a pinned commit.
Each immutable release contains `dependency-pack.zip` and `dependency-pack.json` with the platform, recipe key, compiler/SDK identity, game recipe commit, SHA-256 and size.
vcpkg independently validates binary package ABI compatibility during restoration.
No game executable, game assets, credentials, signing certificates or keystores are published.

## Preparing a new pack

1. Change the dependency lock or compatibility recipes in the game repository and commit.
2. Run **Build dependency packs**, supplying the full game commit SHA. Already-published compatible packs are skipped.
3. Recompile the game normally; its CI restores matching packs automatically. If a pack is absent, it uses the usual source-build fallback.

Initial version is pinned to game recipe commit `ebfbbf949f099ca3639fb1b59e6504a3df33b5fc`.
