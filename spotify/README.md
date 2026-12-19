# FilmCraft Spotify Patches (Mornye Downloader)

Independent Morphe patch module for Spotify Android that embeds a Mornye-powered on-device downloader without running Python, hosting a server, or installing a separate Mornye app.

> **Status:** Early working milestone (`0.1.0-dev`). Verified end-to-end on Android 15 (API 35) ARM64 emulator with a synthetic open-audio `.mornye-ext` test provider. Signed-in Spotify menu/catalog UI and physical-device testing remain pending a disposable test Spotify account and explicit device approval.

## Scope & Target

- Package: `com.spotify.music`
- Target version: `9.2.4.2644` (build `148916300`, ARM64 / universal APK)
- Reference APK SHA-256: `997b1abe9c5f47df677d3d2d8ec05d5333e968fa89f51cc1cddfc03aad7ec82c`
- Official Spotify signer SHA-256: `6505b181933344f93893d586e399b94616183f04349cb572a9e81a3335e28ffd`
- Spotify's native Premium download controls are left untouched.
- No extension registry or third-party provider is bundled or preconfigured; users supply their own Mornye-compatible `registry.json` URLs or `.mornye-ext` / `.sflx` packages.

## Architecture

- `native/crates/filmcraft-mornye/` — Thin safe-JNI Rust `cdylib` (`libfilmcraft_mornye.so`, ARM64, API 24+, 16 KB page aligned) linking Mornye's `mornye-core`, `mornye-network`, `mornye-providers`, and `mornye-extensions` crates (QuickJS via `rquickjs`, `rustls` with Android `/apex/com.android.conscrypt/cacerts`, FLAC/ID3/MP4/OGG/WAV taggers, cover embedding, progress and cancellation registries).
- `extensions/spotify/` — Android extension (`extensions/spotify.mpe`) containing `MornyeNative`, `MornyeConfig`, `MornyeModels`, `SpotifyMetadataBridge`, `MornyeDownloadManager`, `MediaStorePublisher`, `MornyeSettingsDialog`, and `MornyeAppHooks`.
- `patches/src/main/smali/` — Minimal smali bridge classes assembled into `extensions/mornye_bridge.dex`.
- `patches/src/main/kotlin/` — Morphe patch bundle (`Download with Mornye`) that embeds `lib/arm64-v8a/libfilmcraft_mornye.so`, verifies Spotify `9.2.4.2644` Esperanto field numbers and hook shapes, and hooks:
  - `Lp/cve1;->onCreate` (`MornyeAppHooks.onApplicationCreate`)
  - `Lp/ggb1;<init>` / `shutdown` (`NativeRouter` metadata bridge)
  - `Lp/ec2;->create` / `Lp/p6o0;-><init>` (`FilmCraft Mornye` row in Spotify Settings)
  - `Lp/umj1;->e` (Track context menu: `Download with Mornye` and `Download album with Mornye`)
  - `Lp/wj3;->a` (Album context menu: `Download album with Mornye`)
  - `Lp/mve0;-><init>` (Playlist / Liked Songs list menu: `Download playlist with Mornye`)

## Build

Prerequisites: JDK 21, Android SDK + NDK `30.0.16248370`, Rust toolchain with `aarch64-linux-android` target, and Xcode CLT / `libclang` (on macOS for `rquickjs` bindgen).

```sh
cd spotify
./scripts/fetch-mornye.sh          # fetches pinned Mornye commit into gitignored native/vendor-mornye/
./scripts/build-native.sh          # builds 16 KB aligned ARM64 libfilmcraft_mornye.so
./gradlew buildAndroid checkAndroidApi --no-daemon
```

Output bundle: `spotify/delivery/0.1.0-dev/filmcraft-spotify-0.1.0-dev.mpp`.

## Licensing & Notices

See [NOTICE](NOTICE) and `../LICENSE`.
