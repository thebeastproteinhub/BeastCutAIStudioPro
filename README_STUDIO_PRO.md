# BeastCut AI Studio Pro v6.0 (Cloud GitHub APK Ready)

## Zero-PC APK Build via GitHub Actions
Because this repository includes `.github/workflows/build-apk.yml` configured with `gradle/actions/setup-gradle@v6` (which provisions Gradle 8.9 automatically without needing a local `gradlew` wrapper), GitHub will build your installable `.apk` in the cloud in ~3–5 minutes:

1. Create a new repository on **GitHub** (e.g., `BeastCutAIStudioPro`).
2. Upload all contents inside the `BeastCutAI_StudioPro_v6` folder to the root of your repository (make sure `.github/workflows/build-apk.yml`, `app/`, `build.gradle.kts`, `settings.gradle.kts`, and `gradle.properties` are at the root).
3. Open the **Actions** tab in your GitHub repository — the **Build BeastCut AI Studio APK** workflow starts automatically (or click **Run workflow**).
4. Once the green checkmark appears, click the workflow run, scroll to **Artifacts**, and download **`BeastCutAIStudioPro-debug-apk`** to get `app-debug.apk`.
