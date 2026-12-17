# [2.7.0](https://github.com/axeptio/sample-app-android/compare/v2.5.1...v2.7.0) (2026-12-17)


### Bug Fixes

* **release:** stop the changelog action's version guess from disagreeing with the declared version ([98c9aeb](https://github.com/axeptio/sample-app-android/commit/98c9aeb31dea3da07063f9108442f36b33d2f9bd))


### Features

* **sdk:** align the sample with the LTS Android SDK 2.7.0 [MSK-574] ([2f01591](https://github.com/axeptio/sample-app-android/commit/2f015917c1ceaba15309f2acba34a7d9570fe5e9))



## [2.5.1](https://github.com/axeptio/sample-app-android/compare/v2.5.0...v2.5.1) (2026-09-07)


### Features

* **sdk:** bump io.axept.android:android-sdk to 2.5.1 ([e3bf9e1](https://github.com/axeptio/sample-app-android/commit/e3bf9e10ce70ec5cde63b4e2ed2ee105b0695763))



# [2.5.0](https://github.com/axeptio/sample-app-android/compare/v2.4.0...v2.5.0) (2026-09-03)


### Bug Fixes

* add explicit permissions to workflow jobs ([6121c90](https://github.com/axeptio/sample-app-android/commit/6121c901b156584f683155ffd0b45dd537f3e00d))
* address actionlint issues in release workflow ([0f4c147](https://github.com/axeptio/sample-app-android/commit/0f4c147c9f20576f01674b6aabc46bd0ac80be02))
* **build:** tolerate whitespace when parsing axeptioSdkVersion ([0a5788b](https://github.com/axeptio/sample-app-android/commit/0a5788b34246ba659b9853b853583f39043ee30a))
* **build:** track package-lock.json so the release job can run ([770b432](https://github.com/axeptio/sample-app-android/commit/770b432554b9080d13b2a8a2d6c904def587707a))
* **config:** pair cookiesVersion with targetService and apply popup toggles live ([7f738a2](https://github.com/axeptio/sample-app-android/commit/7f738a2004c2934b8af5842d4417bed75e46a356)), closes [#43](https://github.com/axeptio/sample-app-android/issues/43)
* **release:** drive releases from the declared version, not tag reachability ([535690c](https://github.com/axeptio/sample-app-android/commit/535690cf63205938061487a848909fa410e14615)), closes [#45](https://github.com/axeptio/sample-app-android/issues/45)
* **release:** fail the release gate on a tag-query error instead of releasing ([c3f25d5](https://github.com/axeptio/sample-app-android/commit/c3f25d58834b9b3152888ea9c4c46120ecee8235))
* replace semantic-release with GPG-signed manual release workflow ([5229552](https://github.com/axeptio/sample-app-android/commit/522955275720d9c2218b3b6346a38491a0986b87))
* resolve CI build failure due to invalid versionCode = NaN ([ba5f490](https://github.com/axeptio/sample-app-android/commit/ba5f4904d580ad5534d0a49ca64c62317fbfb6f9))
* tcf fields api alignment ([8396418](https://github.com/axeptio/sample-app-android/commit/8396418a64063674df93f71200296085fd6f89f9))


* feat!: align sample app with Axeptio Android SDK 2.4.0 ([ee90040](https://github.com/axeptio/sample-app-android/commit/ee900405dba2305f284952390d68225ad10df12d))
* feat!: align sample app with Axeptio Android SDK 2.2.0-beta.1 ([472ed53](https://github.com/axeptio/sample-app-android/commit/472ed534d584b8ca9c3dec2cb99fba2743b974aa))


### Features

* **kotlin:** demonstrate onConsentSaved() and the new AxeptioStore counters ([8bbface](https://github.com/axeptio/sample-app-android/commit/8bbface39a27410c66de21234a442230ac086dba))
* **sdk:** bump io.axept.android:android-sdk to 2.5.0 ([96b5004](https://github.com/axeptio/sample-app-android/commit/96b500498ae89eb7b038d54b8996825fea65e021))


### BREAKING CHANGES

* the samplejava module is removed. The SDK dropped Java
language support in 2.2.0 and removed the @JvmStatic companions.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
* the Java sample (samplejava/) is removed. The Android SDK
dropped Java language support in 2.2.0-beta.1 (MSK-160), so the Java module
can no longer compile against the SDK. Consumers needing a Java reference
should stay on master (SDK 2.0.x / 2.1.x).

- Bump axeptio-android-sdk dependency to 2.2.0-beta.1 in samplekotlin.
- Delete the samplejava/ module and scrub its references from
  settings.gradle.kts, scripts/update-version.js, .github/workflows/release.yml,
  .releaserc.json, .gitignore, generate-config.sh, and .idea/gradle.xml.
- Expand samplekotlin init to the full signature (widgetType, prId,
  consentExpirationDays, shouldUpdateConsentExpiration) and register
  setForceShowConsentDebug() and the new onError listener callback.
- Extend ConfigurationManager / CustomerConfiguration with the new config
  fields and SharedPreferences persistence; align the stored default
  cookiesVersion with "google cmp partner program sandbox-en-EU".
- Add AxeptioStoreDemoScreen demonstrating the StateFlow-based AxeptioStore
  in Jetpack Compose, reachable from a new entry on MainScreen — this is the
  Android analogue of iOS 2.2.0-beta.1's SwiftUISampleView.
- Bump samplekotlin versionName/versionCode and package.json to 2.2.0-beta.1.
- Add a prominent beta banner, rewrite the README Overview section, and add
  a 2.2.0-beta.1 CHANGELOG entry.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>



# [1.0.0-beta.2](https://github.com/axeptio/sample-app-android/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2025-09-02)


### Bug Fixes

* apply feedback from PR ([27b0954](https://github.com/axeptio/sample-app-android/commit/27b0954f69db40c4eb0e43d3df5c35b4673c1019))
* deprecated-api-warnings-in-android-sample-app ([681d812](https://github.com/axeptio/sample-app-android/commit/681d8123fa0fe5f8977697abf870db4dd9dff4a8))



