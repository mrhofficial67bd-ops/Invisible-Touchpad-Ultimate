# Invisible Touchpad Ultimate — Complete Project

Native Java Android project for Android 10+ (minSdk 29), 32-bit ARM-compatible APK output. Root is not required.

## Build with GitHub Actions
1. Create a GitHub repository.
2. Upload all files and folders in this ZIP to the repository root.
3. Open Actions → Build Android APK → Run workflow (or push to main).
4. Download the `InvisibleTouchpad-Ultimate-APK` artifact.
5. Extract `app-debug.apk` and install it on the phone.

## First-time setup
1. Install and open the app.
2. Tap the Accessibility Settings button.
3. Find and enable “Invisible Touchpad Ultimate”.
4. Return to the app and tap Start.
5. Press Home to switch to the app you want to control. The transparent overlay remains active.
6. Return to this app and tap Stop to dismiss the overlay.

## Gestures in this build
- One finger: on-screen software pointer movement.
- Short tap: dispatch a tap at pointer location.
- Long press: dispatch a long-press gesture.
- Two fingers: vertical swipe/scroll gesture.
- Sensitivity slider: pointer movement multiplier.

## Important engineering limitation
Android's public AccessibilityService.dispatchGesture API sends touch gestures; it does not create a true OS mouse device or hardware mouse pointer. This project draws a software cursor in an accessibility overlay and dispatches tap/press/swipe gestures. Right-click semantics, robust continuous drag, simultaneous multi-touch, and compatibility with secure/system surfaces are not guaranteed by Android's public API and are not claimed as fully implemented. This is a best-effort rootless implementation, not a guaranteed universal desktop mouse replacement.

The overlay intercepts touch input while enabled. Use the app's Stop button to remove it. If the overlay is inconvenient, disable the service in Android Accessibility settings.
