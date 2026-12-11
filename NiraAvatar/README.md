# NiRa Avatar (Android WebView wrapper)

- `app/src/main/assets/index.html` : your NiRa 3D page (same as the browser version)
- `app/src/main/assets/js/`        : Three.js r128 + GLTFLoader + OrbitControls (offline)
- `app/src/main/assets/avatar.glb` : bundled model, auto-loaded on start (replace with aadhini.glb, keep the name)

## Build
1. Install Android Studio on a PC (Termux build is painful).
2. File > Open > select this `NiraAvatar` folder. Let Gradle sync.
3. Build > Build APK(s). APK: app/build/outputs/apk/debug/app-debug.apk
4. Install on phone (allow unknown sources).

## Test
- Open the app: the bundled avatar loads. Use 📂 GLB to load another file.
- Debug: on PC Chrome open chrome://inspect and inspect the WebView.
