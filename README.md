# GymBuddy
Offline Flutter gym companion. Upload the contents of this folder (including .github) to a GitHub repository. Open Actions > Build Android APK > Run workflow. Download GymBuddy-APK from the successful run's Artifacts section, unzip and install app-release.apk on Android.

Local build: install Flutter and Android SDK, run `flutter create --platforms=android --org com.gymbuddy --project-name gymbuddy .`, `flutter pub get`, then `flutter build apk --release`.

The workflow generates Android scaffolding. No backend or account is needed. Data is stored locally using shared_preferences; uninstalling may erase it. Scheduled days are evaluated on reopening/resuming the app. Schedule edits apply prospectively after reconciliation. Optional rest-day workouts earn XP. The avatar is a custom vector drawing, not a physiological simulation. Nutrition targets are rough estimates for adults. This MVP does not include background notifications, unlockable outfits, cloud sync or detailed exercise tracking. Flutter SDK was not available in the authoring environment, so compilation and device testing remain outstanding.
