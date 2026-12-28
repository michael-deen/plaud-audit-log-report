# Mobile branch build delays

Both exact branch heads built and were installed: iOS `14ebbc3d3c46be9303d8f3d3e05031d9f8afcad2`, Android `97d99fdc51634f64674b79eef46203ecbc09e846`.

- Android resource linking initially failed because generated translations were absent, including `onboarding_ask_this_folder`, `agent_camera` and `agent_voice_input`. The repository translation script resolved those missing resources.
- Android Kotlin compilation with a 2 GB heap failed after **59m 23s** at `:app:compileGlobalDebugKotlin`: `OutOfMemoryError: GC overhead limit exceeded`. Recovery with a **6 GB Kotlin heap**, **2 GB Gradle heap**, and **two workers** succeeded in **31m 18s**, reusing completed tasks. The initial heap choice and retries contributed to the elapsed time.
- iOS required Swift package preparation, local device SDK artifacts, generated localization and Pods integration. CocoaPods deployment mode rejected installed **1.17.0** versus lockfile **1.16.2**. An earlier Xcode build was interrupted; the final `Plaud-Global` workspace build succeeded.

Builds overlapped, so their durations must not be added to calculate elapsed time. No product source changes were made for this regression.

Recommended engineering improvements: a documented checkout bootstrap command for SDKs/translations/Pods, a validated QA compiler-memory setting, cache reuse, and downloadable APK/simulator artifacts for each QA branch head. Extend the doctor to check these prerequisites before starting compilation.
