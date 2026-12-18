# OpenBitFun Mobile

This directory contains the standalone NSH Personal Agent product.

## Product

`ai-messenger/` is the product entrypoint. It contains the NSH screens, shared
UI components, domain models, local fixtures and the runtime bridge used by the
prototype.

The main navigation is organized around the user's conversation with Bifang,
current work and personal settings. The UI is implemented with reusable
components under `ai-messenger/ui` and business compositions under
`ai-messenger/components`.

## Development

Use NSH CLI 0.10.0 for the app checks. The HarmonyOS plugin in `nsh.lock` targets NSH 0.10.

```sh
cd src/apps/mobile/ai-messenger
nsh check .
node --experimental-strip-types --test domain/*.test.ts
node --test theme/tokens.test.mjs
nsh build
```

From the repository root, use `pnpm run check` for the design lab, color
governance, domain tests and UI contract checks.

## Mobile packages

`.github/workflows/mobile-package.yml` builds the Android APK and iOS package on
hosted runners. The HarmonyOS job uses a self-hosted runner labelled
`harmonyos`, with DevEco Studio's `hvigorw`, `ohpm`, `hdc`, and the OpenHarmony
NDK configured. A `mobile-v*` tag runs all three jobs and publishes the APK,
IPA and HAP to a prerelease. Pull requests build the Android package and an
unsigned iOS app for validation. A signed iOS IPA requires the
`MOBILE_IOS_CERTIFICATE_P12_BASE64`, `MOBILE_IOS_CERTIFICATE_PASSWORD`,
`MOBILE_IOS_PROVISIONING_PROFILE_BASE64` and `MOBILE_IOS_SIGNING_IDENTITY`
secrets.

The optional repository variables `OPENBITFUN_IOS_TESTFLIGHT_URL` and
`OPENBITFUN_HARMONY_INVITE_URL` are copied into release notes. The build cannot
create either invitation URL by itself because those links are issued by App
Store Connect and AppGallery Connect after upload.

The legacy native controller project is preserved on the `1.0.0-backup` branch.
It is not part of the current product build or CI.
