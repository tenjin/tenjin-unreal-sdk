# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

Source repository for the Tenjin Unreal Engine plugin (UE 5.3+, iOS and Android only). It wraps the native Tenjin
iOS SDK (vendored as a committed xcframework) and Android SDK (pulled from Maven Central at package time) behind a
static `UBlueprintFunctionLibrary` callable from C++ and Blueprints. Studios copy or submodule `TenjinSDK/` into
`<Project>/Plugins/`; releases are GitHub tags/releases, with no marketplace package built here. User docs:
`README.md`; internals: `CONTRIBUTING.md`.

## Commands

Nothing here compiles without a local Unreal Engine install; there are no unit tests, linters or formatters.

- `./Scripts/test-ios.sh`: RunUAT `BuildCookRun` of `Sample/TenjinSample` for iOS
  (`-build -cook -stage -pak -package -archive`), producing a signed `.ipa` under
  `Sample/TenjinSample/Saved/Archive/`. `--deploy [--device <UDID>]` installs, runs and streams the device console;
  `--no-package` skips the build.
- `./Scripts/test-android.sh`: packages (`-cookflavor=ASTC`, `-pak -package`), `adb install -r`, launches
  `com.tenjin.unreal.sample`, tails logcat filtered to Tenjin tags. Flags: `--device <serial>`, `--no-package`.
- Both auto-locate a launcher install of UE 5.7 down to 5.3 unless `UE_ROOT` is set; toolchain setup is in
  `CONTRIBUTING.md#packaging`. `--help` prints usage without building; check edits with `bash -n Scripts/<script>.sh`.
- No script builds the editor target. The standard UBT invocation is
  `"$UE_ROOT/Engine/Build/BatchFiles/Mac/Build.sh" TenjinSampleEditor Mac Development -project="$PWD/Sample/TenjinSample/TenjinSample.uproject"`
  (Windows: `Build.bat ... Win64`). Compiles the non-mobile branches only.

## Where things live

- `TenjinSDK/` is the only thing that ships. `Sample/TenjinSample/Plugins/TenjinSDK` is a symlink to
  `../../../TenjinSDK`: edit `TenjinSDK/` directly, never replace the symlink with a copy (Windows clones without
  `core.symlinks` check it out as a plain file).
- `TenjinSDK/ThirdParty/iOS/TenjinSDK.xcframework/` is the vendored native iOS SDK binary, committed (not gitignored,
  whatever the `CONTRIBUTING.md` layout comment says). Replace it wholesale; never hand-edit it. Its `Headers/` are
  the source of truth for iOS selectors; its `PrivateHeaders/` are not public API, so never call into them.
- `TenjinSDK/Source/TenjinSDK/Private/Android/TenjinSDKBridge.java` is not compiled by UBT.
  `TenjinSDK_UPL_Android.xml` copies it into the generated Gradle project as
  `src/com/tenjin/unreal/TenjinSDKBridge.java`.
- Native SDK versions: Android is the `com.tenjin:android-sdk` line in `TenjinSDK_UPL_Android.xml`; iOS is the
  committed xcframework. They are restated in `README.md` (*Add the SDK*), `CONTRIBUTING.md` (*deps*: Android;
  *Releasing*: both) and `TenjinSDK/ThirdParty/iOS/README.md` (iOS); update them together.

## Architecture

- `UTenjinBPLibrary` (`Public/TenjinBPLibrary.h`, `Private/TenjinBPLibrary.cpp`): each method is a `static`
  `UFUNCTION(BlueprintCallable, Category = "Tenjin|…")`. Its body branches on `PLATFORM_IOS` (calling `TenjinIOS::Foo(...)`)
  and `PLATFORM_ANDROID` (calling `TenjinSDKBridge.foo` over JNI); other platforms compile to nothing, a `(void)` or a
  `Verbose` log. The `.uplugin`
  `PlatformAllowList: ["IOS", "Android"]` keeps the module out of packaged desktop games, but the editor still builds
  it, so the non-mobile path must compile.
- iOS: `Private/iOS/TenjinSDK_iOS.h` declares `namespace TenjinIOS` with plain UE types and `TFunction` completions,
  all inside `#if PLATFORM_IOS`. `TenjinSDK_iOS.mm` is Objective-C++ calling `TenjinSDK` class methods or
  `[TenjinSDK sharedInstance]`. Dictionaries return to C++ as JSON strings (`{}` on nil).
- Android: `TenjinSDKBridge` holds one static `TenjinSDK` instance, created in `initialize(Activity, String)`. Every
  other method returns silently while it is null. The C++ helpers in `namespace TenjinAndroid` (`CallStaticVoid`,
  `CallStaticString`, `NewJString`) find the class via `AndroidJavaEnv::FindJavaClass` per call and delete local refs.
  Java-to-C++ callbacks are `private static native` methods implemented as
  `extern "C" JNIEXPORT Java_com_tenjin_unreal_TenjinSDKBridge_<name>` in `TenjinBPLibrary.cpp` (today only
  `nativeOnDeepLink`).
- Results: one-shot fetches take a `DECLARE_DYNAMIC_DELEGATE_*`, always invoked on the game thread (see Gotchas), even
  when the value is synchronous or the platform is non-mobile. At most one callback, never inline (none on iOS before
  `Initialize`); on failure `JsonResult` is an error message (iOS), `""` (Android) or `{}`. Pushed events go through the
  `UTenjinDelegates` singleton (`Public/TenjinDelegates.h`, `RF_MarkAsRootSet` so it is never GC'd) as
  `BlueprintAssignable` multicast delegates (`OnDeepLinkReceived`), also broadcast on the game thread. Dynamic
  delegates bind only to `UFUNCTION`s on a `UObject`, never lambdas; copy the sample's `UTenjinSampleListener` relay.
- Lifecycle: `FTenjinSDKModule::StartupModule()` (`Private/TenjinSDK.cpp`) only registers an
  `FCoreDelegates::OnPostEngineInit` hook. If `UTenjinSettings::bAutoInitialize` is true and `SdkKey` is set, the hook
  calls `SetAppStore`, `Initialize` and `Connect`. Otherwise the game calls `Initialize(SdkKey)` then `Connect()` (on
  iOS, after the game's own ATT prompt: the plugin has no ATT API, and auto-init connects before any prompt). `UTenjinSettings` (`UDeveloperSettings`) persists to
  `[/Script/TenjinSDK.TenjinSettings]` in `DefaultEngine.ini`.

## Adding or changing a public API method

Before writing either bridge, check the native names: the Android SDK's public API and the staged iOS headers in
`TenjinSDK/ThirdParty/iOS/TenjinSDK.xcframework/ios-arm64/TenjinSDK.framework/Headers/`.

1. `Public/TenjinBPLibrary.h`: add a static `UFUNCTION(BlueprintCallable, Category = "Tenjin|<Group>")` in the
   matching section. Reuse a delegate type or add a `DECLARE_DYNAMIC_DELEGATE_*` near the top. Give platform-only
   methods a doc comment that says so.
2. `Private/TenjinBPLibrary.cpp`: write the dispatcher with `PLATFORM_IOS` / `PLATFORM_ANDROID` branches, `(void)` unused
   parameters elsewhere, and callbacks marshalled to the game thread in every branch.
3. `Private/iOS/TenjinSDK_iOS.h` and `.mm`: add the declaration and implementation in `namespace TenjinIOS`. If the
   selector lives in a category header, add `#import <TenjinSDK/TenjinSDK+X.h>`.
4. `Private/Android/TenjinSDKBridge.java`: add a `public static` method that null-checks `sInstance`. Keep parameter
   types JNI-simple (`String`, `int`, `double`, `boolean`, `String[]`, `Activity`). The hand-written JNI signature in
   the dispatcher (e.g. `"(Ljava/lang/String;ID)V"`, `float` passed as `jdouble`) must match exactly; a mismatch only
   fails at runtime on a device.
5. For a Java-to-C++ callback, add a `private static native` method in Java and
   `Java_com_tenjin_unreal_TenjinSDKBridge_<method>` in `TenjinBPLibrary.cpp`.
6. Sample: add a handler and a `MakeButton(...)` slot in
   `Sample/TenjinSample/Source/TenjinSample/Widgets/STenjinTestPanel.{h,cpp}`. For callbacks, add a `UFUNCTION`
   handler to `TenjinSampleListener.{h,cpp}`.
7. `README.md`: document the method under *Additional features* (signature, snippet, platform caveats) and add it to
   the table of contents.
8. Package and exercise it on both platforms with `Scripts/` (needs devices), and check that the editor target still
   compiles.

## Conventions

- Method names and parameter order match Tenjin's other SDKs (React Native, Unity, Flutter) one-for-one:
  `EventWithName`, not `LogEvent`. Java bridge methods usually use the lowerCamel form
  (`eventWithName`; exceptions: `getAttributionInfoJson`, `getUserProfileJson`).
- Flat parameters, no `USTRUCT` wrappers for ergonomics: they would break parity with the other SDKs and the native
  signatures. Enums only for closed native value sets (`ETenjinAppStore`, `ETenjinCoarseConversionValue`), converted
  to native strings in `TenjinBPLibrary.cpp`.
- Dictionaries cross the bridge as JSON `FString`s and string lists as `String[]`, never as UE containers.
- Tabs for indentation, Unreal naming (`F`/`U`/`E` prefixes, `b` bools), and
  `// Copyright (c) Tenjin. All Rights Reserved.` atop every source file. There is no clang-format or editorconfig;
  match the surrounding code.
- Logging: each `.cpp` that logs declares its own `LogTenjin` with `DEFINE_LOG_CATEGORY_STATIC`. Non-mobile branches log at
  `Verbose` or do nothing, never `unimplemented()` or `check`. Null env/class/instance just returns; Java catches
  `Throwable` around JSON parsing and logs with tag `TenjinSDKBridge`.

## Gotchas

- **LoadingPhase must stay `Default`.** `PostConfigInit` crashed in `UClass::InternalCreateDefaultObjectWrapper`
  when `StartupModule()` read `GetDefault<UTenjinSettings>()` before CDOs existed (that read now lives in the
  `OnPostEngineInit` hook). Anything earlier belongs in the
  iOS `.mm` or Android UPL layer. (The `bAutoInitialize` comment in `TenjinSettings.h` still says "PostConfigInit";
  the hook is `OnPostEngineInit`.)
- **Never execute or broadcast a dynamic delegate off the game thread.** Native callbacks arrive on arbitrary threads,
  and touching UObjects there causes GC races and crashes. Always hop over with
  `AsyncTask(ENamedThreads::GameThread, …)`.
- **Get the activity with `AndroidJavaEnv::GetGameActivityThis()`.** Never
  `FindClass("com/epicgames/ue4/GameActivity")` (UE5 renamed the package to `com.epicgames.unreal`) or reflection.
- **R8 strips classes that only JNI reaches.** The bridge is referenced only through `FindJavaClass`, so shipping
  builds depend on the `-keep` rules in `<proguardAdditions>` of `TenjinSDK_UPL_Android.xml`. Renaming or moving the
  bridge means changing all of these together: the Java `package`, the UPL `copyFile dst`,
  `gameActivityImportAdditions` and `-keep` lines, `kBridgeClass`, and the `Java_com_tenjin_unreal_TenjinSDKBridge_*`
  export names.
- **Keep the `error_prone_annotations` 2.28.0 force** in `TenjinSDK_UPL_Android.xml` across Android SDK bumps; newer
  transitive versions crash D8/R8 on AGP 7.x.
- **Android calls made before `initialize()` are dropped**, including `setAppStore`, which needs the instance.
  Auto-init in `TenjinSDK.cpp` calls `SetAppStore` before `Initialize`, so on Android the configured store is
  currently not applied.
- **Platform asymmetries are known behaviour; don't change them in unrelated PRs.** Android `GetAttributionInfo` returns the
  bridge's last cached value and starts a fetch, so the first call usually gives `bSuccess=false`.
  `RegisterDeepLinkHandler` is a one-shot `getDeeplink` on Android but a persistent handler on iOS. `Subscription` is
  a no-op on Android. `SubscriptionWithStoreKit` is iOS 16+ and reports success once dispatched (the native call is
  fire-and-forget). `TransactionWithReceipt` and SKAdNetwork are iOS-only; `TransactionWithDataSignature` and
  `SetAppStore` are Android-only.
- **iOS selectors don't map 1:1 to the other SDKs.** `connectWithDeferredDeeplink:` takes an `NSURL*`.
  `getAttributionInfo:`, `registerDeepLinkHandler:` and `setGoogleDMAParametersWithAdPersonalization:adUserData:` are
  instance methods on `[TenjinSDK sharedInstance]`. ILRD methods live in per-network category headers.
- **Only AdMob, AppLovin and CAS ILRD are exposed**, because only those mediation platforms have Unreal plugins that
  can give a UE app impression JSON. The xcframework ships more category headers; `ThirdParty/iOS/README.md` wrongly
  says all eight are imported.
- **`UTenjinSettings::AttUsageDescription` is not read by any code.** The plist string comes from
  `TenjinSDK_UPL_iOS.xml` (hard-coded) and/or `+AdditionalPlistData` in `IOSRuntimeSettings`; the sample sets both.
- **A missing xcframework only fails at link time**: `TenjinSDK.Build.cs` just prints a WARNING. Its and
  `Scripts/test-ios.sh`'s references to `Scripts/install-ios-spm.sh` are stale; that script doesn't exist.
- **Modern Xcode signing** (the UE 5.x default) reads `CodeSigningTeam`, `CodeSigningPrefix` and
  `bUseAutomaticCodeSigning` from `[/Script/MacTargetPlatform.XcodeProjectSettings]`. `IOSTeamID` and
  `bAutomaticSigning` under `IOSRuntimeSettings` are the legacy path and are ignored. UBT caches them in an
  `.xcconfig`; delete `Sample/TenjinSample/Intermediate/ProjectFilesIOS/` after changing them.
- **Test packaged builds, not the editor's Launch button.** Editor Launch, and `BuildCookRun` without `-pak -package`,
  make a streaming build that pulls content from the Mac's Zen server. If the device can't reach that server, the app
  aborts with signal 6 before any Tenjin code runs. The scripts always pass `-pak -package`.
- **The sample pins the engine version.** `TenjinSample.uproject` has `EngineAssociation` 5.7, and both `*.Target.cs`
  files use `BuildSettingsVersion.V6` / `Unreal5_7`. Lower them locally for an older engine and don't commit that.
  Plugin code must stay compatible with UE 5.3 (no UE4-era keys like `WhitelistPlatforms`).
- **`test-android.sh` only parses `--device` correctly as the first argument** (it uses `shift` inside a `for` loop).
- **The sample config is public.** Keep `SdkKey=""` in `Sample/TenjinSample/Config/DefaultEngine.ini`; personal
  signing overrides stay uncommitted.

## Testing and verification

- CI does no builds or tests: `.github/workflows/commit-lint.yml` lints the PR title
  (`amannn/action-semantic-pull-request`) and `release-please.yml` runs on pushes to `main`.
- Before a PR that touches plugin code, package the sample on both platforms (`./Scripts/test-ios.sh --deploy`,
  `./Scripts/test-android.sh`), exercise the changed method from the on-screen panel and watch the device console or
  logcat. This needs Unreal, Xcode with signing, the Android toolchain and physical devices; if you couldn't do it,
  say so in *Testing Steps*.
- Without devices you can only build the sample's editor target, run `bash -n` on the scripts and
  `jq . TenjinSDK/TenjinSDK.uplugin`. Say which native paths went unverified. End-to-end delivery is checked with the
  Live Test Device Data Tool (README *Testing*).

## Releases and versioning

- release-please (`release-please-config.json`, `release-type: simple`, bare `X.Y.Z` tags) maintains
  `.release-please-manifest.json`, `CHANGELOG.md` and `VersionName` in `TenjinSDK/TenjinSDK.uplugin`. The
  `bump-plugin-version` job then sets the integer `Version` to main's value + 1 on the release PR branch. Smoke-test
  the release PR branch on one iOS and one Android device before merging it. Don't hand-edit these files, and don't
  reformat the `.uplugin`: that job's `sed` expects a `"Version": N,` line.
- The plugin version is independent of the bundled native SDK versions. New native SDKs ship in a `feat:` PR: bump the
  Maven line, replace the whole xcframework folder, diff the old and new public headers for removed or changed
  selectors that `TenjinSDK_iOS.mm` uses, and update the version mentions listed in *Where things live*. Steps are in
  `CONTRIBUTING.md#deps`; the "bump `CHANGELOG.md`" steps there and in `ThirdParty/iOS/README.md`
  predate release-please, so put the versions in the PR title
  instead.

## Commits and pull requests

- Use Conventional Commits with an imperative, lower-case summary, e.g.
  `fix: pin error_prone_annotations to 2.28.0 to avoid D8/R8 crash on AGP 7.x`. PRs are squash-merged, so the PR title
  (linted in CI) becomes the commit and the CHANGELOG entry. `feat` → minor, `fix` → patch, `!` / `BREAKING CHANGE` →
  major. `chore`, `docs`, `build`, `ci`, `refactor` and `test` don't trigger a release.
- Fill in `.github/pull_request_template.md` (*Proposed Changes*, and *Testing Steps* as checkboxes). Maintainers add
  a ticket link and sometimes a bracketed ticket key at the end of the title; external contributors can skip both.
- Keep code comments few and about why (see `TenjinSDK_UPL_Android.xml`); match existing patterns.
