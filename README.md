# Amit Santosh Jewelers — Android Billing APK

Complete Android WebView + Gradle + GitHub Actions project built for **Amit Santosh Jewelers** (`818, Sarafa Bazaar, Jabalpur`).

## All 6 Technical Problems Resolved in This Package
1. **Android WebView `window.print()` Block:** `MainActivity.java` injects a `@JavascriptInterface` (`AndroidBridge`) and overrides `window.print()` on page load so printing never fails silently.
2. **Blank Print Pages (`@media print` CSS):** Clean print stylesheet in `index.html` resets `overflow`, `height`, and margins cleanly for A4/thermal output.
3. **Shop Settings Reverting to Defaults:** Launcher label (`strings.xml`), header, invoice, and `localStorage` fallback constants are locked to **Amit Santosh Jewelers** and **818, Sarafa Bazaar, Jabalpur** with a custom **ASJ** logo.
4. **WhatsApp PDF Attachment Permissions (`FileProvider`):** Configured `androidx.core.content.FileProvider` in `AndroidManifest.xml` + `res/xml/file_paths.xml` + `sharePdfToWhatsApp()` in `MainActivity.java` with an offline pure-JS PDF generator.
5. **GitHub Actions CI/CD Build Errors:** `.github/workflows/build.yml` uses JDK 17, Android SDK, auto-bootstraps Gradle 8.7 if `gradle-wrapper.jar` is omitted during web uploads, and exports `Amit-Santosh-Jewelers.apk`.
6. **Print Spooler Unresponsive Intents:** `PrintManager` runs strictly on the Activity UI thread (`runOnUiThread`) while retaining the `WebView` and `PrintJob` references across configuration changes.
