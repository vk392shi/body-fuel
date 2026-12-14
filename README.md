# BodyFuel

An iPhone app and Home Screen widget concept: a body silhouette with a liquid fuel level. The estimate uses sleep, resting heart rate, HRV, active energy, and exercise minutes from Apple Health.

## Open in Xcode

This starter uses XcodeGen. On a Mac with Xcode and XcodeGen installed, run `xcodegen generate` in this folder, then open `BodyFuel.xcodeproj`. Set a unique bundle identifier and Apple Developer Team for both targets before installing on an iPhone.

For Codemagic, connect the Git repository containing this folder and configure Apple signing in Codemagic. The root `codemagic.yaml` generates the Xcode project and builds a signed IPA. Replace `com.example.BodyFuel` with your registered app bundle ID in both `project.yml` and `codemagic.yaml`, and update the app group in both entitlement files and `Shared/FuelStore.swift`. Create App Store distribution profiles for the app and the `.widget` extension; the widget profile is required because it is a separate target.

Enable HealthKit for the app target and App Groups for both targets. Set the same app group in `Shared/FuelStore.swift` and the target entitlements. The project spec configures these capabilities and privacy strings.

The score is a transparent personal wellness estimate, not a medical measurement. Health data stays on device. Health permissions are requested at runtime. Widget refresh timing is controlled by iOS.
