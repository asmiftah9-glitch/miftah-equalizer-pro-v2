# Miftah Equalizer Pro 2.0

Android native Java audio equalizer app.

## Build APK with GitHub Actions
1. Upload the project contents to the repository.
2. Open the **Actions** tab.
3. Select **Build Miftah Equalizer Pro APK**.
4. Wait for the build to succeed.
5. Download the `Miftah-Equalizer-Pro-APK` artifact.
6. Extract the ZIP to get `app-debug.apk` and its SHA-256 checksum.

## Battery and background behavior
- The audio service runs only after the user presses START.
- The foreground notification includes a STOP action.
- The service releases BassBoost and Virtualizer when their controls are zero.
- The equalizer DSP is released when all 10 bands are flat.
- The visualizer is screen-only, uses a reduced capture rate and smaller FFT buffer, and is released when the app is minimized.
- Press STOP in the app or in the persistent notification to stop the audio service.

## Privacy and security
- No INTERNET permission is declared.
- No analytics, ads, account sign-in, or third-party runtime SDKs are included.
- Android backup is disabled.
- Microphone/audio-capture permission is requested only for the on-screen visualizer. Denying it should not prevent the equalizer service from being used.
- The GitHub Actions build generates a SHA-256 checksum for the APK. This helps verify that a downloaded APK matches the build artifact; it is not a malware certification.

## Android compatibility notes
- Audio effects use Android's built-in `android.media.audiofx` APIs and session 0. Global audio processing is device/firmware dependent; some Android versions and manufacturers restrict it.
- The app cannot guarantee effects for every third-party music/video app.
- Foreground service notifications and battery restrictions are controlled by Android and the phone manufacturer.
- Debug APK is for testing and is not a Play Store release.
- Sideloaded apps can still trigger Android's standard unknown-source warning. Do not disable Play Protect to install this app.
