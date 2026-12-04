# DRM-GBM with Flutter 3.50.0 (x64)

Use a `libflutter_engine.so` built from the same Flutter engine revision as the app. The Flutter 3.50.0 SDK used for this setup reports engine revision `371f77202a73e8dff57a8b3bff75bca55c090aee`. Its source is in the Flutter monorepo under `engine/src`; the public `linux-x64-embedder` download is not available for this revision, so build the engine locally.

Install Chromium `depot_tools` and make `gclient` available in `PATH`. For example:

```sh
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git "$HOME/depot_tools"
export PATH="$HOME/depot_tools:$PATH"
"$HOME/depot_tools/ensure_bootstrap"
export FLUTTER_ROOT=/path/to/flutter-3.50.0
```

The Flutter 3.50.0 checkout contains the matching engine source; syncing fetches its third-party dependencies. Preserve an existing `.gclient` configuration:

```sh
if [ ! -f "$FLUTTER_ROOT/.gclient" ]; then
  cp "$FLUTTER_ROOT/engine/scripts/standard.gclient" "$FLUTTER_ROOT/.gclient"
fi
(cd "$FLUTTER_ROOT" && gclient sync --no-history)
```

Build the debug x64 engine and the DRM-GBM runner:

```sh
(
  cd "$FLUTTER_ROOT/engine/src"
  ./flutter/tools/gn --runtime-mode=debug --unoptimized \
    --embedder-for-target --disable-desktop-embeddings \
    --no-build-embedder-examples --enable-fontconfig
  ninja -C out/host_debug_unopt -j4 libflutter_engine.so
)

cd /path/to/flutter-embedded-linux
mkdir -p build
cp "$FLUTTER_ROOT/engine/src/out/host_debug_unopt/libflutter_engine.so" \
  build/libflutter_engine.so
cmake -S . -B build \
  -DUSER_PROJECT_PATH=examples/flutter-drm-gbm-backend \
  -DFLUTTER_ENGINE_SOURCE_DIR="$FLUTTER_ROOT/engine/src"
cmake --build build
```

`FLUTTER_ENGINE_SOURCE_DIR` makes CMake compile against the Embedder API header from the same Flutter source tree as the library. Keep it and the engine library on the same revision.

Build the Flutter app with the matching SDK and mode:

```sh
cd /path/to/flutter-app
"$FLUTTER_ROOT/bin/flutter" build linux --debug
```

From an active text virtual terminal, with no X11/Wayland compositor using the DRM device, launch it directly:

```sh
LD_LIBRARY_PATH="/path/to/flutter-embedded-linux/build${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
FLUTTER_DRM_DEVICE=/dev/dri/card0 \
  /path/to/flutter-embedded-linux/build/flutter-drm-gbm-backend \
  --bundle=/absolute/path/to/flutter-app/build/linux/x64/debug/bundle
```

The DRM backend runs fullscreen. The launching user needs access to the DRM card and input event devices. No systemd unit is involved.

## References

- [Flutter engine development setup](https://github.com/flutter/flutter/blob/ab2912035e160d9cad6306df307576da6128ebdb/docs/engine/contributing/Setting-up-the-Engine-development-environment.md)
- [Sony embedded Linux usage guide](https://github.com/sony/flutter-embedded-linux/wiki/How-to-use-Flutter-for-Embedded-Linux)
