## 📝 Release Notes

# 8.5.0
(14 Dec 2026)
- Support Java 9-28 modern syntax.
- Updated Gradle resolver to v8.14.9.

# 8.4.0
(07 Dec 2026)
- Added support for [Scala](https://www.scala-lang.org/) programming  language (excluding component classes).
- Optimized the Xtend language compiler for faster performance.
- Various minor optimizations and bug fixes.

# 8.3.0
(04 Dec 2026)
- Added `add` command to create new component or helper enum into project. E.g: `fast add <component|helper> [optional-args...]`

Example of adding component:
```bash
fast add component <ComponentName> [optional-args...]
```

Example of adding helper enum:
```bash
fast add helper <HelperName> [optional-args...]
```

# 8.2.0
(03 Dec 2026)
- Added [Haxe](https://haxe.org/) language support (`except component classes`).
- Added `check`command to inspect and print extension metadata directly from local files or remote URLs.

Example:
```bash
fast check <file|url> [optional-args...]
```
- Automatically computes and writes the SHA-256 hash for built extension files.

Example:
🛡️ **SHA-256:** `d08fb416d8bbc8ee034efc68fbe1787d48d26d5175147ba51624d2863d71e264`
- Optimized the internal task runner for noticeably quicker build times.
- Deprecated `version` attribute from inside `@DesignerComponent` annotation.
- Removed the `auto_version` attribute from `fast.yml`.

# 8.1.1
(12 Nov 2026)
- Gradle Resolver has been updated to version `v8.14.7`.
- The `R8 fullMode` attribute has been added to `fast.yml`.
- Some minor bugs have been fixed.
- Changes have been made to the terminal output.

# 8.1.0
(03 Nov 2026)
- Added support for using multiple configuration files within the same project. Example:
```yaml
fast build -yml kodular.yml
```
- Added support for generating blocks on Termux.
- Updated the Dependencies map & merger.
- The logs writer has been updated.

# 8.0.0
(29 Oct 2026)
> **Important:** This is a major update with breaking changes requiring a clean installation. Please run `fast upgrade -f` to update.

- Added `override` feature to replace provided libraries with updated ones.
- Added `shared_deps` feature to bundle common libraries without optimization.
- Replaced `filter_mit_classes` with `omit_provided_classes` in `fast.yml`.
- Updated `AndroidRuntime.jar` to the latest version.

Examples:
```yaml
shared_deps:
  - groupId:artifactId:version
  - aar-library.aar:groupId:artifactId # Defining groupId and artifactId is recommended for local AARs
  - jar-library.jar:groupId:artifactId # Mandatory for local JARs
```

```yaml
override:
  - groupId:artifactId:version
  - my-library.aar
  - provided-library.jar # Note: JAR library name should match the provided one. Include the updated library inside the `dependencies` attribute.
```

# 7.7.0
(24 Oct 2026)
- Added support for attaching [app resources](https://developer.android.com/guide/topics/resources/providing-resources) located in `$PROJECT_DIR/res/`.
- Optimized the desugaring task for faster processing and fewer generated classes, resulting in a smaller extension size.
- Resolved a minor issue in the `upgrade` command.

# 7.6.1
(21 Oct 2026)
- Resolved an issue that occurred when attempting to run the optimizer task following the completion of the Relocator task.

# 7.6.0
(20 Oct 2026)
- Added [C/C++](https://developer.android.com/studio/projects/add-native-code#new-project) compilation support for Termux.
- Resolved NDK compatibility issues for macOS 10+.

# 7.5.0
(19 Oct 2026)
- Enabled full Java compilation support inside JRE environments (supports JRE 8–17+).
- Auto-detects system Gradle and falls back to a resolved one when needed.

# 7.4.0
(17 Oct 2026)
- Added Native [C/C++](https://developer.android.com/studio/projects/add-native-code#new-project) source compilation support. E.g., `$PROJECT_DIR/cpp/CMakeLists.txt`
- Added Ability to attach application-level assets.
- Added Support for bundling prebuilt JNI native libraries.
- Added ABI filtering for native library compilation and linking.
- Resolved AAPT failure caused by shorthand XML tags in AARs.

# 7.3.0
(08 Oct 2026)
- Added support for platform specific extension compilation.
- Gradle version is updated to v8.14.6.

# 7.2.0
(28 Sep 2026)
- Updated [Android Compile SDK](https://github.com/mit-cml/appinventor-sources/pull/4061) to API 36.
- Updated `AndroidRuntime.jar` to [nb207](https://community.appinventor.mit.edu/t/begin-testing-release-nb207/176026?u=jewel).

# 7.1.1
(30 Aug 2026)
- Fixed a minor issue in attaching AARs.

# 7.1.0
(25 Aug 2026)
- Updated ProGuard library to v7.1.0.
- Updated AI2 provided exclusions for dependency resolver.

# 7.0.0 🐦‍🔥
(15 Aug 2026)
- Added `FastGuard` feature to obfuscate string literals.
- [Desugar](https://developer.android.com/studio/write/java8-support) feature is now compatible with JDK 8 to JDK 25+.
- Added [relocator](https://gradleup.com/shadow/configuration/relocation/) feature to resolve duplicate class conflicts without performing full code optimization.
- Added [minimizer](https://gradleup.com/shadow/configuration/minimizing/) feature to identify and strip unused classes, reducing extension size.
- Added [coreLibraryDesugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) feature to enable modern Java API support on older Android devices.
- The `excludes` attribute now allows for excluding classes when merging dependencies.
- Updated `annotation-processor` to process helper classes directly without pre-compiling them when JDK 8/11.
- Added [manifest merging](https://developer.android.com/build/manage-manifests#merge-manifests) support to `src/AndroidManifest.xml` with `sync` command. E.g: `fast sync -mani`.
- Added `copy` command to copy selected blocks into clipboard. E.g: `fast copy`.
- Added an optional attribute (`java_home`) in `fast.yml`.
- Added an optional attribute (`default_args`) in `fast.yml`.
- Optimized `manifest-merger` & `xtend-compiler`.
- Replaced `collect_rules` with `apply_rules` in fast.yml.
- Added missing commands in default usage prints.
- Skips resolving dependencies twice when running `sync build`.
- Updated `manifest-merger`.
- Updated components version increaser to allow new short annotations.
- Updated provided dependencies to [nb204](https://github.com/mit-cml/appinventor-sources/milestone/50).
- Updated project migrators.
- Updated `logs.txt` writer.
- Fixed ProGuard/R8 include rules issues.

# 6.6.0
(13 Jun 2026)
- Optimized the dependencies merger.

# 6.5.0
(12 Jun 2026)
- Added provided libraries `override` feature.

# 6.4.0
(05 Jun 2026)
- Removed `@SimpleObject` annotation from `AndroidRuntime.jar`.

# 6.3.0
(01 Jun 2026)
- Added support for event name mismatch check in `EventDispatcher.dispatchEvent`.
- Added support for arguments count check in `EventDispatcher.dispatchEvent`.
- Added support for sequentially variables names check in `EventDispatcher.dispatchEvent`.
- Added new short annotations. E.g:
````
@DesignerComponent --> @Component
@DesignerProperty --> @Designer
@SimpleProperty --> @Property
@SimpleFunction --> @Function
@SimpleEvent --> @Event
````
- Updated sources writer with new short annotations.

# 6.2.0
(27 May 2026)
- Minor bug fixes.
- Changes made to the YAML writer.

# 6.1.0
(17 May 2026)
- Modified migrate command.
- Updated Gradle library to v8.14.5.

# 6.0.0 🔥
(06 May 2026)

<kbd>Breaking changes:</kbd>
- Added support for `Xtend` programming language.
- Added support for modern Java (9-25) syntax.
- Added `manifests-merging` feature.
- Updated `AndroidRuntime.jar` and `processor.jar` to support `YailProcedure`.
- Fix helper classes written in Kotlin were not supported.
- Allow creation of projects with `case-sensitive` project names and package names.
- Updated ProGuard library to `v7.9.1`.
- Removed unnecessary libraries from Kotlin Home.
- Gradle and Maven resolvers use custom cache directories.
- By scrapping the old licensing system, FAST now uses the new token system to determine premium users. (`Affects all users`)

# 5.8.1
(10 Apr 2026)
- A minor issue related to project sync has been resolved.

# 5.8.0
(31 Mar 2026)
- Updated the annotation processor.
- Removed the upgrade.jar.

# 5.7.1
(28 Mar 2026)
- Performance tweaks. (2x for premium users)
- Updated ProGuard Library to v7.9.0
- Updated Yaml writer.
- Added `--del-remote` flag to remove project's remote deps from cache. E.g: `fast sync --del-remote`.
- Added `--del-local` flag to remove local parsed aars from cache.

# 5.7.0
(28 Feb 2026)
- Updated `MavenResolver` to v2.0.16
- Allows sub-directory for icons & assets.
- Fix `utf-8` encoding issue.

# 5.6.0
(22 Feb 2026)
- Updated Gradle library to v8.14.4
- Download `sources.jar` only when -ns passed.
- Ensure relative child directory for defined custom XML.

# 5.5.0
(18 Jan 2026)
- Optimized the new licensing system.

# 5.4.0
(24 Dec 2025)
- The default sources writer has been updated.
- The default ProGuard library has been updated to v7.8.2.
- A new token system has been implemented to facilitate [weekly](https://buymeacoffee.com/jewelshkjony/e/491987), [monthly](https://buymeacoffee.com/jewelshkjony/e/491973), and [yearly](https://buymeacoffee.com/jewelshkjony/e/491976) premium access.

# 5.3.2
(29 Nov 2025)
- These elements (`activity-alias`, `profileable`, `uses-library`, `uses-native-library`) are allowed to be declared in AndroidManifest.xml.

# 5.3.1
(16 Nov 2025)
- Allow empty shadow value for Variable type.
- Fixed a typo in default ProGuard rules writer.

# 5.3.0
(03 Nov 2025)
- Changes in `build_info` JSON writer.
- Checks for assets & native libraries in AAR and write logs if has.
- Minor changes in project synchronization.

# 5.2.2
(19 Oct 2025)
- Fixed a minor bug related to the Gradle resolver.
- Pass `-ns` to skip downloading `sources.jar` while resolving dependencies with Gradle.

# 5.2.1
(13 Oct 2025)
- Updated Blocks generator.
- Updated default `ProGuard` version to `7.8.0`.
- Updated `processor.jar`.
- Updated `Maven` resolver.

# 5.2.0
(30 Sep 2025)
- Added new Shadow types `Getter`, `Method` & `Variable`.
- Fixed a minor bug.
- Updated the `upgrade.jar`.
- Updated docs writer to be compatible with new shadow types.

<img width="1014" height="110" alt="image" src="https://github.com/user-attachments/assets/91bbaacc-f34e-4175-8a3a-b7c05d63cedd" />

# 5.1.0
(28 Sep 2025)

<kbd>🚩 Breaking changes:</kbd>
- Shadow blocks added to the Blocks Generator.
- Added a new annotation (`@Shadow`) to customize shadow blocks.
- Added `value` tag to the `@IsColor` annotation to customize the color shadow blocks.
- Updated the annotation processor.

<kbd>💡 Improvements and bug fixes:</kbd>
- Updated Docs writer to be compatible with Shadow blocks.
- Check for valid class name while creating a new project.
- Fixed a dependency merging issue.
- Updated AARs process system.
- Fixed IDE suggestion issues for local AARs.
- Resolve sources.jar via Gradle if available.

<ins>Note:</ins> Generating shadow blocks is a premium feature.

### What's called Shadow blocks⁉️
The attached example values ​​are called shadow blocks. Learn more by exploring this [open-source](https://github.com/jewelshkjony/LabelView) project.
<img width="475" height="385" alt="image" src="https://github.com/user-attachments/assets/66767805-f6b4-488f-9e04-76387a407935" />

# 5.0.0 ❤️‍🔥
(16 Sep 2025)

<kbd>Breaking changes:</kbd>
- Uses Android API specific `D8` library.
- Changed local `AAR` parsing process.
- Changed `AndroidHome` path.
- Changed `KotlinHome` path.
- Changed `AIDL` compiler path.
- Modified `processor.jar`.
- Changed `premium` token system.
  - It'll affect all the existing premium users. (Get in touch to get new token)

<kbd>Bug fixes:</kbd>
- AIDL compiling issues for Termux have been resolved.
- Some internal changes and minor bug fixes have been made.

<kbd>Improvements:</kbd>
- Updated `filter_mit_classes` entries.
- Updated Java & Kotlin compilers.
- Enhanced overall performance.
- Updated Blocks generator.

# 4.5.0
(07 Sep 2025)
- Moved naming convention checker to annotation processor.
- Supports writing descriptions without declaring the description attribute. E.g: `@SimpleFunction("Hello description")`

# 4.4.0
(31 Aug 2025)
- Added support for <[uses-feature](https://github.com/mit-cml/appinventor-sources/pull/3570)> in `AndroidManifest.xml`.
- Added the ability to define attachable AARs within `dependencies`. E.g: `groupId:artifactId:version:aar`
- Updated the annotation processor.
- Added AIDL compiler for Android Termux.

# 4.3.2
(28 Aug 2025)
- Deletes AIDL build caches on JVM exit.

# 4.3.1
(25 Aug 2025)
- Added support for Android Interface Definition Language (`AIDL`).
- Shorthand class names should start with three dots. E.g: (`...MyService`)
- A few minor bugs have been fixed.

# 4.2.1 🆒
(23 Aug 2025)
- Added support for defining `maxSdkVersion` using the `<uses-permission>` element in `AndroidManifest.xml`.
- Support for running `fast sync` outside the project directory by passing the `self` argument. E.g., `fast sync -self`

# 4.2.0 🚩
(18 Aug 2025)
- Deprecated desugaring features and will be removed in future release!
- Support for using Gradle version 9+ with bundled or system JDK 17+.

<kbd>Breaking changes:</kbd>
- Updated `AndroidRuntime.jar` to be compatible with [nb202](https://github.com/mit-cml/appinventor-sources/milestone/48).
- Changed default Android compile SDK to 35.

# 4.1.1
(08 Aug 2025)
- GitHub Action workflows support dynamic JDK version.
- Added missing arguments to the default terminal prompts.

# 4.1.0 💧
(06 Aug 2025)
- Auto upgrade checker while running `fast sync`.
- Support for migrates old FAST projects to new (`fast migrate this`).
- A few changes in `logs.txt`.

<kbd>Breaking changes:</kdb>
- Availability to define project specific ProGuard version in `fast.yml`.

# 4.0.0 🩸
(18 Jul 2025)

<kbd>Breaking changes:</kdb>
- Bump default min SDK to 14.
- Pass `-m` to keep `activity`, `service`, `receiver`, `provider` classes declared in manifest.
- No need to specify the main component when uses multi-component elements in manifest.
- The build process has been accelerated.
- Dynamic Android compile SDK API level.

# 3.8.1
(12 Jul 2025)
- Automatically trigger `-o` command when necessary.
- Accept non-class files from runtime dependencies.
- Pass `.kt` as an argument to accept `.kotlin_builtins`, `.kotlin_module` & `.kotlin_metadata` files.

# 3.8.0
(08 Jul 2025)
- No watermark for non-premium user.
- Updated `GradleResolver` to the latest version 4.14.3.
- FAST is now compatible with JDK 26+.

# 3.7.2
(02 Jul 2025)
- No watermark for `premium` users & reduced opacity for non-premium users.
- Updated `Maven` resolver to version `2.0.10`.
- Added `androidbuilder` to `.gitignore`.

# 3.7.1
(22 Jun 2025)
- Generates PNG for `typeface` & `float` types of designer properties.
- Removed `kodular`, `niotron` & `androidbuilder` from `.gitignore`.

# 3.7.0
(17 Jun 2025)
- Manifest entries can now use shorthand class names `(e.g., .MyService)` for classes in the base package.

# 3.6.2
(16 Jun 2025)
- Fixed a minor bug in PNG generation for designer properties.

# 3.6.1
(13 Jun 2025)
- Some changes have been made to the default ProGuard rules writer to produce smaller extension. `❌`

# 3.6.0
(11 Jun 2025)
- Executes blocks generator with the `-b` argument.
- Generates `components.png` for each builder.

# 3.5.2
(09 Jun 2025)
- Updated `GradleResolver` to the latest version 4.14.2.
- Removed large watermark from `blocks.png`.
- A few bugs have been fixed.

# 3.5.1
(09 Jun 2025)
- A minor bug have been fixed.

# 3.5.0 ❤️‍🔥
(03 Jun 2026)
- Generate all blocks in a single PNG as `blocks.png`.
- Modified naming convention verifier.
- Modified writing model of docs writer.
- Docs writer won't skip deprecated blocks.
- Generates PNGs for designer properties.

# 3.4.1
(24 May 2025)
- The `GradleResolver` have been updated to v4.14.1
- Log writer writes logs to `$PROJECT/.fast/.locks/logs.txt`.
- Prints `Gradle` version in terminal.
- The `MavenResolver` have been updated to v2.0.9
- Changes in `proguard-rules.pro` writer.

# 3.4.0
(21 May 2025)
- Updated the naming convention verifier.
- Modified the `logs.txt` writer.

# 3.3.2
(18 May 2025)
- Prints the extension size in terminal.
- Prints `R8` & `D8` versions in terminal.
- Updated the `logs.txt` writer.

# 3.3.1
(15 May 2025)
- Fixed dependencies resolve issues for Action workflows.
- Custom repositories are now given first priority.
- A single change in terminal output.

# 3.3.0
(12 May 2025)
- Performance have been optimized.
- Added support for GitHub Actions workflows.

# 3.2.2
(05 May 2025)
- Fixed a null pointer issue during debug build.
- Fixed duplicate library resolving for Gradle Resolver.

# 3.2.1
(01 May 2025)
- Updated `Gradle` resolver to latest version 8.14.
- Optimized project synchronization tasks.
- Updated logs.txt writer.
- Updated bundled-jre to `JRE11`.
- Added support for handle executable permission on bundled-jre.

# 3.2.0
(29 Apr 2025)
- Optimized `Gradle` & `Maven` resolver.
- Optimized code suggestion feature for IntelliJ IDEA.
- Corrected a few typo.
- Renamed `$FAST_HOME/lib/tools/d821+.jar` to `$FAST_HOME/lib/tools/d8_11+.jar`.
- Optimized `R8` Shrinker & Dexer.
- Added `android-javadoc.jar` to `provided-deps.xml`.

# 3.1.0
(22 Apr 2025)
- Fixed compile-time dependencies resolving issues for `GradleResolver`.
- Added support for using the system's `GRADLE_HOME` if the bundle home is missing.
- Fixed duplicates classes notes while using local JARs.
- Optimized attaching AARs feature.
- Added `collect_rules` attribute in `fast.yml` to use ProGuard rules from runtime AARs.
- The default `icon.png` have been changed by [Joe J. Sanchez](https://github.com/Joejsanz).

# 3.0.0 ❤️‍🔥
(16 Apr 2025)

<kbd>Breaking changes:</kdb>
- Added `Gradle` as default resolver to fetch transitive dependencies.
- Added support for [attaching AARs](https://github.com/mit-cml/appinventor-sources/pull/2230).
- Added support for using bundled JDK/JRE <small>(version 8)</small>.
- Updated `MavenResolver` to be compatible with v3.
- Updated `jetifier` to be compatible with v3.
- Added `mavenLocal` repository to Gradle.
- R8 dexer relevant issues have been fixed.
- The default `icon.png` have been changed by [Kiran Madde](https://github.com/TheKStudio25).
- Added multi-threaded downloader to kotlin compiler resolver.
- ProGuard and R8 both can be called together.
- Updated `upgrade.jar` to remove old files during clean install.
- The `MavenResolver` have been updated to v2.0.8.
- Updated `JavaCompiler` to be compatible with JDK24+.
- Added a separate D8 tool for JDK21+.
- Moved `AnnotationProcessors.jar` to `$FAST_HOME/lib/tools/processor.jar` directory.
- Modified the `processor.jar`.
- Moved `android.jar` to `$FAST_HOME/lib/android/android.jar` directory.
- Non-premium users can use basic functions as usual.

# 2.8.4
(10 Apr 2025)
- Fixed a bug for the Docs Generator.
- Docs Generator does not add emojis for events, methods, and properties.

# 2.8.3
(08 Apr 2025)
- Added support for assets & helper blocks to the docs generator.
- Updated the `AnnotationProcessor` to accepts category for property and generate JSON in order to source by default.

# 2.8.2
(06 Apr 2025)
- The `AnnotationProcessor` now skips missing default value exceptions.

# 2.8.1
(06 Apr 2025)
- Updated the ProGuard library version to 7.7.0.

# 2.8.0
(24 Mar 2025)
- The Maven resolver has been optimized.
- `fast sync` now recommends the minimum SDK if the user is using lower than that.
- The default ProGuard rules have been modified.

# 2.7.0
(16 Mar 2025)
- Removed manifest related annotations from runtime jar.
- Uses custom annotation processor to generate JSONs.
- A few changes in default proguard rules.
- Fixed colorized print issue for Termux.

# 2.6.0 🔥
(08 Mar 2025)
- Added blocks generator for `AppInventor`, `Kodular`, `Niotron` & `AndroidBuilder` by [patryk84a](https://github.com/patryk84a).
- `UTF-8` encoding issues have been resolved.

# 2.5.0
(04 Mar 2025)
- AnnotationProcessors now also allows non-YailType parameters. ([ref](https://community.appinventor.mit.edu/t/fast-an-efficient-way-to-build-extensions/129103/337?u=jewel))
- The Maven resolver has been updated to the latest version.

# 2.4.2
(27 Jan 2025)
- Added multi-threaded downloading technique on `fast upgrade`.

# 2.4.1
(26 Feb 2025)
- Skips writing docs for deprecated events, methods & block properties.
- Fixed some Maven Resolver related bugs.
- Maven Resolver stores compressed JARs.
- Added a `.readme` file.

# 2.4.0 🔥
(25 Feb 2025)
- Added support for attaching custom [xml](https://github.com/mit-cml/appinventor-sources/pull/3292) to bundle it with APK. <mark>(Will be working from [nb201](https://github.com/mit-cml/appinventor-sources/milestone/46))</mark>
- The Maven resolver has been updated to the latest version.

# 2.3.1
(17 Jan 2025)
- The Maven resolver has been updated to the latest version.
- A few minor tweaks to optimize overall performance.

# 2.3.0 🔥
(13 Jan 2025)
- **FAST** will generates docs for your extension during build if `gen_docs` is enabled in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml))
- If [component specific](https://github.com/jewelshkjony/fast-cli/wiki/Android%E2%80%90Manifest%E2%80%90File#component-specific) elements are not defined, **FAST** will include manifest elements to the default component.

# 2.2.0
(06 Jan 2025)
- Jetifier is now accepts remote dependencies to process.
- Jetifier is now accepts AAR dependencies to process.
- Added `-f` argument to `fast upgrade` command to force a clean install.
- Added `-dir` as global argument to define working directory manually.
- Renamed a few JARs in tools directory.
- A typo is corrected in default README.md

# 2.1.0 🔥
(01 Jan 2025)
- Added `kotlin_version` attribute in the `fast.yml`.
- kotlin-compiler version can be changed from `fast.yml` dynamically.
- Added support for single line commands for `fast create`.

# 2.0.9
(24 Dec 2024)
- Added select update type feature to `upgrade` command.
- Optimized the `upgrade` feature.

# 2.0.8
(20 Dec 2024)
- Fixed a reported bug for the Maven resolver. [(Reported here)](https://community.appinventor.mit.edu/t/fast-an-efficient-way-to-build-extensions/129103/190?u=jewel)
- Modified `fast.bat` to work with relative `fast.jar`.

# 2.0.7
(18 Dec 2024)
- The exception catcher will print the line number of the source.
- A few debug prints have been changed.
- Optimized the Maven resolver.

# 2.0.6 🔥
(17 Dec 2024)
- Added `fast upgrade` command to update FAST to latest version.
- Added `fast sync build` command to run sync and build commands simultaneously.
- The Java compiler will generate debugging information if `-d` is passed.
- Fixed some dependency resolution bugs.
- Added missing argument to default prompt.

# 2.0.5
(14 Dec 2024)
- The ProGuard library has been updated to version 7.6.1.
- FAST will prioritize the `androidMinSdk` value specified in `fast.yml` or `@DesignerComponent` or `AndroidManifest.xml`, applying the higher value during the build process.
- A few minor bugs have been fixed.

# 2.0.4
(12 Dec 2024)
- R8 Shriker has been optimized.
- Changed some comments in `fast.yml`.
- Fixed some minor bugs.
- Migrators have been updated for compatibility with version 2.0.4 and later.

# 2.0.3
(04 Dec 2024)
- The processing of AAR has been optimized.
- Updated compiler info.

# 2.0.2
(23 Nov 2024)
- Added a few more additional debug info into the `logs.txt`.
- Modified the by default created project.
- Compiling `R.class` from `R.txt` for remote AAR dependencies.
- This [exception](https://community.appinventor.mit.edu/t/fast-an-efficient-way-to-build-extensions/129103/155?u=jewel) is now handled and prints the root cause.

# 2.0.1
(22 Nov 2024)
- Fixed dependency resolving for JDK11
- Changes on terminal prints (debug info).
- Downgraded Java version to `1.8` for `testing-support-R-classes.jar` to be compatible with JDK8 and above.
- Added a few more debug info.

# 2.0.0 🔥
(22 Nov 2024)
- Added Maven dependency resolver.
- The `sync` command has been optimized.
- Removed some duplicate libraries to optimize ProGuard task.
- The `.gitignore` file has been modified.
- Remove comments from default project.

# 1.2.8
(13 Nov 2024)
- Modified the default ProGuard rules to keep all required methods and values from helper classes.

# 1.2.7
(12 Nov 2024)
- Fixed warnings for kapt-compiler when using JDK11

# 1.2.6 🔥
(11 Nov 2024)
- The `.aar` file is now supported to use as dependencies. Run `fast sync` to parse AARs.
- A few minor bugs have been fixed.
- Added some extra prints into the `logs.txt`.
- Changes in IDE classpath.

# 1.2.5
(10 Nov 2024)
- The project sync issue has been successfully resolved.
- Enhanced the code recommendations classpath.
- The R8 optimizer has been deprecated and will be removed in the next update.

# 1.2.4
(08 Nov 2024)
- Added a new feature that allows to select a language when creating a new project.
- Changes in terminal prints.

# 1.2.3
(07 Nov 2024)
- A few compilation bugs have been fixed.
- Optimized the Java compiler.
- Optimized the Kotlin comliler.
- Optimized the desugar process.
- Issue regarding space has been fixed.
- Terminal prints style has changed.

# 1.2.2
(02 Nov 2024)
- Resolved an issue impacting the R8 dexer and shrinker.
- Included naming conventions warnings for helper-blocks, arguments of choices, parameters of functions and events.

# 1.2.1
(30 Oct 2024)
- FAST will print warnings if naming conventions are not followed.

# 1.2.0
(26 Oct 2024)
- Rearranged the blocks in order to the source code.

# 1.1.9
(25 Oct 2024)
- Changes in the printing process on the terminal.

# 1.1.8
(24 Oct 2024)
- Added R8 tool as an optional optimizer. Use `-s` to run R8.
- Changed proguard-rules.pro to be compatible with R8.
- Simplified proguard-rules.pro.
- A few minor bugs have been fixed.

# 1.1.7
(22 Oct 2024)
- The D8 tool is optimized to make it cross-platform compatible.

# 1.1.6
(22 Oct 2024)
- FAST now relies on the system's Java compiler.
- The Kotlin compiler has been optimized.
- A few compilation bugs have been fixed.
- The Desugar tool is optimized to fully support JDK8 & 11.
- The D8 tool has been optimized.
- A few modifications to the logging system.

# 1.1.5
(19 Oct 2024)
- Fixed DEX bytecode generating stuck issue.
- More debug information will be written to logs.txt

# 1.1.4
(19 Oct 2024)
- Fixed Java 8 sources compiling issues even desugaring is disabled.
- Added custom bootclasspath support for targeting Java 8 on JDK8+
- Now you can see all the printed logs on logs.txt file at the installed location of FAST.
- Changed title color and some prints color.

# 1.1.3
(18 Oct 2024)
- Added support for using a default `icon.png`.
- By default, `desugar_sources` is now enabled.
- Removed mock-related attributes from the `fast.yml` config.

# 1.1.2
(17 Oct 2024)
- No longer need to declare the `category` attribute on the `@SimpleProperty` annotation.

# 1.1.1
(17 Oct 2024)
- Added colorful logs to print outputs.
- Fixed a minor bug.

# 1.1.0
(17 Oct 2024)
- Fixed a major bug related to Java compilation.
- Added informative logs for error prints.

# 1.0.9
(16 Oct 2024)
- Added full Kotlin language support.
- Version names now include build dates.

# 1.0.8
(15 Oct 2024)
- Updated the ProGuard library to version 7.6.0.
- Improved core program stability and speed.

# 1.0.7
(14 Oct 2024)
- Redesigned the compiler for faster source compilation.
- Fixed compilation issues with large source files.

# 1.0.6
(14 Oct 2024)
- Added the `ai2` migrate command for App Inventor extension projects.
- Improved error message clarity.

# 1.0.5
(13 Oct 2024)
- Added the `template` migrate command for extension-template projects.
- Improved performance on Android/Linux/MacOS.

# 1.0.4
(12 Oct 2024)
- Fixed compilation issues on Linux, Mac, and Android.

# 1.0.3
(11 Oct 2024)
- Fixed manifest issue.
- Removed the author’s name from `AndroidRuntime.jar`.
- Replaced the `optimize` attribute with `proguard`.
- Added the `filter_mit_classes` attribute to reduce .aix size.
- Added the `-o` argument for optimizing .aix size when ProGuard is disabled, especially useful for Kotlin libraries.
- Enhanced VSCode code suggestions.

# 1.0.2
(10 Oct 2024)
- Fixed compilation issue when file or directory path contains spaces.
- Added the `propfix` command to automatically add missing `category` attributes on `@SimpleProperty`.
- Author’s name is now included in `AndroidRuntime.jar`.

# 1.0.1
(09 Oct 2024)
- Fixed code suggestions for Android Studio and IntelliJ IDEA.

# 1.0.0
(08 Oct 2024)
- Initial release.
