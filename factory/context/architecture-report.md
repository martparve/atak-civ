# ATAK-CIV Architecture Report

Version: 5.5.1.10 | takkernel: 8.30.5 | compileSdk: 35 | NDK: 25.1.8937393

## Directory Layout and Module Boundaries

```
atak-civ/
  atak/                          # Gradle root for the Android app (settings.gradle here)
    ATAK/app/                    # Main Android application module
      src/main/java/             # 2175 Java source files
      src/common/java/           # 2 files shared across flavors (ATAKFragment, MapComponentLoader)
      src/test/                  # 25 JUnit 4 unit test files
      src/androidTest/           # 55 instrumentation test files
      src/androidUITest/         # UI tests (included unless ci property set without uiTests)
      src/small/assets/          # Assets for "Small" flavor variants
      build.gradle               # App-level build config (flavors, signing, tasks)
    gradle/                      # Shared Gradle scripts
      versions.gradle            # Centralized dependency versions
      functions.gradle           # Version name/code from git, flavor detection
      takrepo.gradle             # TAK Maven repository config
      typst.gradle               # Typst document generation support
    PluginTestHarness/           # Optional (excluded via local.properties flag)
  takkernel/                     # Core engine library (Gradle root: own settings.gradle)
    annotation/                  # Annotation module (no deps, empty build.gradle)
    port/                        # Platform portability layer (depends on annotation)
    engine/                      # Native + Java engine (depends on annotation, port; CMake build)
    shared/                      # Shared utilities (depends on engine, annotation, port)
    aarbundle/                   # AAR packaging
    all/                         # Aggregate module
    testsupport/                 # Test support utilities
  takengine/                     # Native C/C++ engine source
    thirdparty/                  # Vendored native dependencies (tinygltfloader, apache-commons-lang-slim)
  commoncommo/                   # Communications library
    core/                        # C/C++ core (71 .cpp/.h files, Makefile build)
    jni/                         # JNI bridge (44 Java files, native/ Makefile)
    objc/                        # Objective-C bindings
    support/                     # Gradle support module (build.gradle)
  takthirdparty/                 # Third-party native dependency build system (Makefile)
    ci-support/                  # Conan package export scripts
    target-config/               # Target platform configs (.mk files)
    mk/                          # Per-package build rules
    distfiles/                   # Source distribution archives
  takcot/                        # Cursor-on-Target protocol definitions (XSD schemas)
  takproto/                      # Protobuf definitions (.proto files for TAK messaging)
  draco/                         # Google Draco 3D compression (vendored, CMake)
  cesium-native/                 # Cesium 3D tiles support (CMake, Conan)
  khronos/                       # OpenGL/EGL headers
  depends/                       # Vendored tarballs (GDAL 2.4.4, ASSIMP 4.0.1, LASzip, libLAS, tinygltf)
  plugin-examples/               # 28 plugin SDK examples
  atak-gradle-takdev/            # Gradle plugin for ATAK plugin development
  factory/                       # MVP Factory workflow (agents, context, validation)
```

## Build Commands

All Gradle commands run from `atak/` directory (where `gradlew` and `settings.gradle` live).

### Build

```bash
cd atak
./gradlew assembleCivDebug          # Debug APK (default flavor, all ABIs)
./gradlew assembleCivRelease        # Release APK (minified with ProGuard/R8)
./gradlew assembleCivSmallDebug     # arm64-v8a only variant
```

### Install

```bash
cd atak
./gradlew installCivDebug           # Build + install to connected device
./gradlew installCivRelease         # Release build + install
```

### Test

```bash
cd atak
./gradlew testCivDebugUnitTest                          # Unit tests only
./gradlew -Pcoverage createCivDebugJacocoTestReport     # Unit + instrumentation tests with Jacoco coverage
./gradlew -Pcoverage createCivReleaseJacocoTestReport   # Same for release
```

The `-Pcoverage` flag is required for coverage reports and raises minSdkVersion to 24 for debug builds.

### Lint

Lint is configured in `atak/ATAK/app/build.gradle`:
- `checkReleaseBuilds true` - lint runs on release builds
- `abortOnError true` - lint failures block the build
- Disabled checks: `AppCompatCustomView`, `AppCompatResource`, `CoarseFineLocation`, `AppLinkUrlError`, `PermissionImpliesUnsupportedChromeOsHardware`

```bash
cd atak
./gradlew lintCivDebug              # Run lint on debug
./gradlew lintCivRelease            # Run lint on release
```

### Native Third-Party Build (prerequisite, Linux only confirmed)

```bash
cd takthirdparty
make TARGET=android-arm64-v8a GDAL_USE_KDU=no build_spatialite build_gdal build_commoncommo build_assimp
make TARGET=android-armeabi-v7a GDAL_USE_KDU=no build_spatialite build_gdal build_commoncommo build_assimp
make TARGET=android-x86 GDAL_USE_KDU=no build_spatialite build_gdal build_commoncommo build_assimp
```

Supported targets (from `takthirdparty/target-config/*.mk`): `android-arm64-v8a`, `android-armeabi-v7a`, `android-x86`, `android-x86_64`, `linux-amd64`, `linux-arm32v7`, `linux-arm64v8`, `macos-64`, `win32`, `win64`, `ios-arm64`, `ios-armv7`, `ios-universal`, `ios-x86_64-simulator`.

### Clean

```bash
cd atak
./gradlew clean
```

## CI Configuration

**No CI configuration found in the repository.** There is no `.github/` directory, no `Jenkinsfile`, no `.gitlab-ci.yml`, and no workflow YAML files. The `CLAUDE.md` mentions "CI runs on PRs" and `build.gradle` references a `ci` project property (`rootProject.hasProperty('ci')`) that:
- Adds LinkedIn TestButler for instrumentation tests
- Controls whether `androidUITest` sources are included

The CI system is external to this repository. The `ci` property is presumably set by the CI server when invoking Gradle.

## Key Entry Points and Responsibilities

### Android Application

| File | Path | Responsibility |
|------|------|---------------|
| `ATAKApplication` | `atak/ATAK/app/src/main/java/com/atakmap/app/ATAKApplication.java` | Android `Application` subclass. App lifecycle entry point. |
| `ATAKActivity` | `atak/ATAK/app/src/main/java/com/atakmap/app/ATAKActivity.java` | Main activity. `singleTask` launch mode. Handles `tak://` scheme intents. |
| `ATAKFragment` | `atak/ATAK/app/src/common/java/com/atakmap/app/ATAKFragment.java` | Shared fragment across flavors. |
| `MapComponentLoader` | `atak/ATAK/app/src/common/java/com/atakmap/android/maps/MapComponentLoader.java` | Shared component loading logic across flavors. |
| `SystemComponentLoader` | `atak/ATAK/app/src/main/java/com/atakmap/app/system/SystemComponentLoader.java` | Loads system-level map components. |
| `FlavorProvider` | `atak/ATAK/app/src/main/java/com/atakmap/app/system/FlavorProvider.java` | Flavor-specific component provider interface. |
| `BackgroundServices` | `atak/ATAK/app/src/main/java/com/atakmap/app/BackgroundServices.java` | Foreground service for GPS/TTS (Android 8+ requirement). |
| `ImportFileActivity` | `atak/ATAK/app/src/main/java/com/atakmap/android/maps/ImportFileActivity.java` | Handles file imports via Android SEND/VIEW intents (.zip, .kml, .kmz, .shp, .gpx, etc.). |
| `SettingsActivity` | `atak/ATAK/app/src/main/java/com/atakmap/app/SettingsActivity.java` | Settings UI entry. |

### Manifest-Registered Components

- **Activities:** ATAKActivity (main launcher), ImportFileActivity, Gv2FMobilePlayer, CotInputsListActivity, AddNetInfoActivity, CotStreamListActivity, TadilJListActivity, CotOutputsListActivity, KmlImportListActivity, SettingsActivity, LocationSettingsActivity, NetworkSettingsActivity, AppMgmtSettingsActivity, AppMgmtActivity
- **Services:** BackgroundServices (foreground, location), HTTPRequestService
- **Receivers:** ImageEditReceiver
- **Providers:** PluginProvider (plugin registry blocker), FileProvider

### Test Runner

Custom instrumentation test runner: `com.atakmap.android.androidtest.ATAKTestRunner`

## Product Flavors

Defined in `atak/ATAK/app/build.gradle`. All flavors share `src/civ/java` and `src/common/java` source sets.

| Flavor | App ID Suffix | ABI Filters | Default | Notes |
|--------|--------------|-------------|---------|-------|
| `civ` | `.civ` | all (armeabi-v7a, arm64-v8a, x86, x86_64) | Yes | Primary civilian build |
| `civSmall` | `.civ` | arm64-v8a only | No | Play Store variant |
| `dhsSmall` | `.civ.ice.dhs` | arm64-v8a only | No | DHS variant |
| `mpsSmall` | `.civ.mps` | arm64-v8a only | No | MPS variant |
| `dmucSmall` | `.civ.dmuc` | arm64-v8a only | No | DMUC variant |
| `fbi` | `.civ` | arm64-v8a only | No | FBI variant |
| `fbium` | `.civ` | arm64-v8a only | No | FBI UM variant |
| `intune` | `.civ.intune` | arm64-v8a only | No | Intune MDM variant |
| `firstnetSmall` | `.civ.firstnet` | arm64-v8a only | No | FirstNet (minSdk 24) |

Build types: `debug` (default), `release` (ProGuard minification), `sdk` (debuggable + ProGuard).

## Dependency Graph Between Internal Modules

### Gradle Multi-Project Structure

When `takkernel/` is present locally (and `takkernel.dependency.forceRemote != true`), the `atak/settings.gradle` includes it via `includeFlat`. Otherwise, takkernel is resolved from Maven as `gov.tak.kernel:takkernel-aar`.

```
atak/ATAK/app
  |-- api --> takkernel:annotation
  |-- api --> takkernel:port
  |-- api --> takkernel:engine
  |-- api --> takkernel:shared

takkernel:shared
  |-- api --> takkernel:engine
  |-- api --> takkernel:annotation
  |-- api --> takkernel:port

takkernel:engine
  |-- api --> takkernel:annotation
  |-- api --> takkernel:port
  |-- (CMake) --> native C/C++ code (libtakengine)
  |-- api --> takthirdparty (AAR or Maven)

takkernel:port
  |-- api --> takkernel:annotation

takkernel:annotation
  |-- (no internal dependencies)
```

### Native Dependency Chain

```
takthirdparty (Makefile) builds:
  |-- zlib, libiconv, libxml2, openssl (shared across all)
  |-- nghttp2, curl (shared: commo + gdal)
  |-- proj, sqlite (shared: gdal + spatialite)
  |-- protobuf, libmicrohttpd, ngtcp2 --> commoncommo
  |-- kdu, pdfium, mrsid, expat, ogdi, libkml --> gdal
  |-- mdbtools, geos --> libspatialite
  |-- assimp

takkernel/engine (CMake)
  |-- links against takthirdparty outputs via Conan packages

commoncommo/core (Makefile)
  |-- links against takthirdparty outputs (curl, openssl, protobuf, etc.)

commoncommo/jni
  |-- JNI bridge between commoncommo/core C++ and Java
```

### Application-Level Java Package Structure

The main app (`com.atakmap`) has these top-level packages:

- `com.atakmap.app` - Application/Activity lifecycle, crash handling, permissions, settings
- `com.atakmap.app.system` - System component loading, flavor providers
- `com.atakmap.android` - 90+ feature packages (maps, cot, chat, drawing, routes, video, bluetooth, geofence, etc.)
- `com.atakmap.comms` - Network communications
- `com.atakmap.coremap` - Core map utilities
- `com.atakmap.net` - Network layer
- `com.atakmap.os` - OS abstraction
- `com.atakmap.spatial` - Spatial data handling

### Plugin SDK

Plugins are separate APKs that integrate via the `plugin-api` meta-data tag and `PluginProvider` content provider authority. The `atak-gradle-takdev/` Gradle plugin provides the build tooling. The `plugin-examples/` directory contains 28 example plugins covering action bars, CoT injection, 3D models, JNI, video, sensors, radial menus, and more.

The plugin build depends on `main.jar` produced by the `combineJarsDebug` task, which packages all `civDebug` variant classes into a single JAR for compile-time reference.

## Key Version Constraints

| Dependency | Version |
|-----------|---------|
| Android Gradle Plugin | 8.9.0 |
| Kotlin | 2.1.10 |
| compileSdk | 35 |
| targetSdk | 35 |
| minSdk | 21 (24 for firstnetSmall, 24 when coverage enabled) |
| NDK | 25.1.8937393 |
| CMake | 3.14.7+ required |
| Conan | Required on PATH |
| Jacoco | 0.8.13 |
| takkernel | 8.30.5 |
| Java source/target | 1.8 |

## File Counts

| Location | Count |
|----------|-------|
| Main Java sources (`atak/ATAK/app/src/main/java/`) | 2175 |
| takkernel Java sources | 1434 |
| Unit test files (`src/test/`) | 25 |
| Instrumentation test files (`src/androidTest/`) | 55 |
| commoncommo JNI Java files | 44 |
| commoncommo core C/C++ files | 71 |
| Plugin examples | 28 |
