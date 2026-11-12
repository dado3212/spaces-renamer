# Releasing

Build on a Mac running macOS 27 with Xcode 27. Sign and notarize on a Mac that has the "Developer ID Application: Alex Beals (K2WR3HLA57)" certificate. Signing works on any macOS version, but the build doesn't: it needs the macOS 27 SDK.

## 1. Bump the version

Change `MARKETING_VERSION` in both places in `spaces-renamer.xcodeproj/project.pbxproj`. The staged plugin is named after the version, so if the plugin changed but the version didn't, users keep running the old plugin until WindowManager restarts.

## 2. Build (macOS 27)

`xcodebuild` uses the Xcode selected with `xcode-select`. Check that `xcodebuild -version` reports Xcode 27, and if it doesn't, run `sudo xcode-select -s /Applications/<Xcode 27>.app`. To use a different Xcode for just this build without changing the selection, put `DEVELOPER_DIR=/Applications/<Xcode 27>.app/Contents/Developer` in front of the `xcodebuild` command.

```
xcodebuild -project spaces-renamer.xcodeproj -scheme SpacesRenamer -configuration Release -derivedDataPath build/release CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= clean build
ditto -c -k --keepParent build/release/Build/Products/Release/SpacesRenamer.app build/SpacesRenamer-unsigned.zip
```

Copy `build/SpacesRenamer-unsigned.zip` to the signing Mac.

## 3. Notary credentials (once per Mac)

1. Create an app-specific password at [account.apple.com](https://account.apple.com), under Sign-In and Security → App-Specific Passwords.
2. Save it to the keychain:
   ```
   xcrun notarytool store-credentials "Spaces Renamer" --apple-id <Apple ID email> --team-id K2WR3HLA57
   ```

If it reports a missing agreement, accept the latest Program License Agreement at [developer.apple.com](https://developer.apple.com).

## 4. Sign and notarize

Run these from a checkout of the repo, after copying the zip into the checkout. Set `VERSION` to the new version.

```
VERSION=2.0.0
ID="Developer ID Application: Alex Beals (K2WR3HLA57)"
ditto -x -k SpacesRenamer-unsigned.zip .
codesign --force --timestamp --sign "$ID" SpacesRenamer.app/Contents/Resources/spaces-renamer.dylib
codesign --force --timestamp --options runtime --entitlements SpacesRenamer/SpacesRenamer.entitlements --sign "$ID" SpacesRenamer.app
codesign --verify --strict --verbose=2 SpacesRenamer.app
ditto -c -k --keepParent SpacesRenamer.app notarize.zip
xcrun notarytool submit notarize.zip --keychain-profile "Spaces Renamer" --wait
xcrun stapler staple SpacesRenamer.app
spctl -a -vv SpacesRenamer.app
ditto -c -k --keepParent SpacesRenamer.app spaces-renamer-$VERSION.zip
```

- **Plugin first:** sign the plugin before the app, because signing the app seals the plugin's signature.
- **Entitlements:** the hardened runtime (`--options runtime`) needs the Apple Events entitlement so the app can add itself to Login Items through System Events.
- **Expected output:**
  - `codesign --verify` ends with "satisfies its Designated Requirement".
  - `notarytool` ends with `status: Accepted`.
  - `spctl` reports `source=Notarized Developer ID`.
- **If notarization comes back `Invalid`,** run `xcrun notarytool log <submission id> --keychain-profile "Spaces Renamer"` to see why.

## 5. Check and publish

1. On the macOS 27 Mac, install the app from `spaces-renamer-$VERSION.zip`. Check that:
   - The app adds itself to Login Items.
   - The plugin loads: `HostPID` in `defaults read com.apple.WindowManager SpacesRenamerWindowManagerPlugin` matches `pgrep -x WindowManager`.
2. Create a GitHub release tagged `v$VERSION` and attach the zip.
3. Update the download link in `installation/apple-silicon-27.md` and the release link in `README.md`.
