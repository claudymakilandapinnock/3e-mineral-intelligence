# 3E Mineral Intelligence 3.0 — Samsung-only build route

This is an Android Studio/Gradle project scaffold built around the existing 3E Mineral Intelligence 2.0 HTML app. It packages the existing dashboard, sample register, offline local storage, measurement/vein modules, and image selection in an Android WebView shell.

## Important scientific status

**There is no trained copper AI model in this project.** The scanner must not return a copper grade or pretend to identify copper chemistry from a photograph. Visual observations are not Cu assay. Until a validated model is trained, scanner results must remain clearly marked as visual review only / AI unavailable. Actual Cu grade requires a laboratory assay or validated XRF result.

## Build the APK using only your Samsung phone

1. Download and extract this ZIP on your phone.
2. Open a browser and sign in to GitHub (create an account if needed).
3. Create a new repository named `3e-mineral-intelligence`.
4. Upload the extracted project files and folders to the repository root. Ensure `.github/workflows/build-apk.yml` is included.
5. Open the repository's **Actions** tab. Select **Build 3E Android APK** and tap **Run workflow** (or push to `main`).
6. When the workflow succeeds, open the run, scroll to **Artifacts**, and download `3E-Mineral-Intelligence-3.0-debug`.
7. Extract the artifact ZIP and tap `app-debug.apk` to install. Android may ask you to allow installation from that browser/files app.

The APK is a debug build for testing, not a Play Store release. The cloud build is still required; Android Studio is not running on the phone.

## Copper model training data needed

For a genuine model, assemble photographs paired with reliable labels from the *same physical samples*: lab assay/XRF certificate ID, Cu percentage, sample type, location/block, depth, and photo conditions. Keep a sample-level train/validation/test split so photos of one sample cannot leak across sets. Include non-copper rocks and visually confusing minerals. A photo classifier can estimate visible mineral class; it cannot reliably calculate elemental Cu grade. Grade prediction needs a representative dataset of paired images and assay values and must be reported with measured validation error and an abstain/low-confidence option.

No model file is included because no labelled training dataset and validation results were supplied. Do not put synthetic grades into production.
