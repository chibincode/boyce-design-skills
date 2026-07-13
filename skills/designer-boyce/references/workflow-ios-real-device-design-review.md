# Workflow: iOS Real Device Design Review

Use this workflow when a product designer needs to run a real iOS app on an iPhone to review UI, interaction, or DesignFast-style scenes without becoming an iOS engineer.

## Goal

Get the real app onto a real iPhone with the least engineering friction.

This workflow is for design review, real-device UI validation, and fast interaction iteration. It is not for App Store release.

## Mental Model

There are four moving pieces:

- **Xcode builds the app**: it turns the project into an installable `.app`.
- **Apple signing allows installation**: the provisioning profile and certificate decide whether this device can run this app.
- **Bundle ID is the app identity**: iOS uses it to decide whether an install is a new app, a replacement, or a different sandbox.
- **The iPhone must trust the developer**: first-time installs may require Trust Computer or Trust Developer App.

For each DesignFast or design-review target, identify:

- Scheme: `<design-review-scheme>`
- Bundle ID: `<reverse-dns-design-review-bundle-id>`
- Preferred target: real iPhone
- Default stance: avoid simulator unless there is a specific reason

## Standard Run Flow

1. Connect the iPhone with a stable cable.
2. Unlock the phone and keep it awake.
3. Trust the computer if iPhone asks.
4. Run the project-provided device script when available:

   ```sh
   bash scripts/run_design_review_device.sh
   ```

5. If install succeeds, open the app on the phone.
6. Use the design entrypoint, such as a DesignFast panel or scene launcher, to reach the target UI.

Prefer a project script over manual Xcode clicking because it can fix the scheme, DerivedData, device selection, install command, and launch behavior.

## Failure Triage

### Device Not Found

Check connected devices:

```sh
xcrun devicectl list devices
```

If multiple iPhones are connected, specify one:

```sh
DESIGN_DEVICE_ID=<device-id> bash scripts/run_design_review_device.sh
```

### Trust Developer App

On the iPhone, trust the developer profile:

`Settings -> General -> VPN & Device Management`

This is a device security step, not a UI implementation problem.

### Provisioning Profile Error

This usually means the iPhone is not included in the Apple Developer device list, or the profile does not allow this bundle id.

For example:

```txt
com.example.product.designreview
```

Treat the bundle id as the app's ID card. It controls signing, install identity, app replacement, and local sandbox data.

### Build Is Slow

Do not start with clean build.

Slow builds usually mean Xcode is rebuilding a large real app: generating Swift/Objective-C modules, linking, copying frameworks, and codesigning.

First distinguish a slow build from a stuck build:

- Keep waiting when `swift-frontend`, `SWBBuildService`, `actool`, or linker/signing processes still have meaningful CPU, the build log timestamp is moving, or new `.o` / `.swiftdeps` files are being produced.
- Treat it as stuck when the log sits on a stage such as `CompileAssetCatalogVariant thinned`, `actool`, or `SWBBuildService` for 3-5 minutes with no CPU, no log movement, and no new build products.
- When stuck, stop the current build, remove only the half-built app or broken asset catalog output, quit or restart Xcode/build services, then retry the same device build.

Restarting Xcode in this case resets the build service chain. It is not a code fix; it clears a broken build-worker state or stale intermediate output.

To keep future runs faster:

- Reuse the same DerivedData when possible.
- Avoid deleting build caches unless they are clearly broken.
- Prefer editing small DesignFast or design-experiment files.
- Avoid touching large production files unless the real app hook requires it.
- Do not delete Xcode Accounts, provisioning profiles, certificates, or Keychain signing identities while troubleshooting a stuck design-review build.

## Designer Rules

- Use the real app shell when surrounding context changes the design judgment.
- Use fake data, fake location, fake permissions, or fake network when real capabilities block design review.
- Use a real iPhone for final UI and interaction judgment.
- Do not let GPS, ads, push, analytics, or third-party SDK setup block UI exploration.
- Add reviewable scenes to the design workflow instead of rebuilding standalone fake prototypes.
- Keep any hook in production-heavy files thin; put scenario data, state, and experimental UI in smaller design-specific files.

## Native Rendering Artifacts

Some visual bugs only appear when the real iPhone, native SDK, and production rendering surface are involved. Treat these as design-review findings, not just engineering noise.

For Google Maps custom markers:

- `GMSMarker.iconView` is not rendered like a normal UIKit view on screen. Google Maps captures it into marker imagery and refreshes it according to `tracksViewChanges`.
- A marker can flash or disappear for one frame when the implementation switches from a cached snapshot to a live `iconView` during selected-state motion.
- If deselect is smooth but select flashes, suspect the first selected-frame snapshot handoff before adjusting easing, scale, z-index, or shadow values.
- For DesignFast or low-marker-count review scenes, keeping selected or scenario-critical markers live with `tracksViewChanges = true` can be the right tradeoff because visual stability matters more than peak map performance.
- For production, do not blindly keep all map markers live. Prefer a narrower strategy: live tracking only for the active marker, pre-rendered default/selected marker images, or short tracking windows that have been verified on a real iPhone.

Acceptance check: tapping a map marker must not produce a blank frame, white flash, stale marker image, or visible jump before the selected state appears.

## Success Criteria

The designer can:

- Install the review app on an iPhone.
- Open the target scene from a design entrypoint.
- Review UI in real app context.
- Give feedback with screenshots, browser comments, or marked-up images.
- Iterate without asking engineering to reconstruct the entire path each time.
