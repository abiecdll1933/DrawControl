# DrawControl — Android prototype source

A small Android companion prototype for TraceDraw. It includes:
- Floating overlay panel with drag-to-move header.
- Touchpad that tracks a screen coordinate and Accessibility gesture tap/long-press.
- Custom QWERTY input method with letters, digits, modifier toggles, F1–F12, navigation and editing keys.

## Build
Open this folder in Android Studio (recent version), allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).

Requirements: Android SDK Platform 35 and JDK 17. The project uses Android Gradle Plugin 8.7.3.

## First-run setup
1. Install the debug APK built by Android Studio.
2. Open DrawControl and grant “Display over other apps”.
3. In Android Accessibility settings, enable DrawControl.
4. In Android keyboard settings, enable DrawControl Keyboard; select it using the app's picker.
5. Start the floating panel, then open TraceDraw.

## Important Android limitations
- Android Accessibility gestures simulate touch gestures, not a real hardware mouse pointer. The touchpad therefore moves the point where the next tap/long-press is sent; it does not display a system cursor.
- RIGHT/HOLD is implemented as a long-press gesture, not a native mouse right-button event. Some apps may not interpret it as right-click.
- Native middle-click and true mouse-wheel events are not available through ordinary Accessibility APIs; the middle button is informational and scroll is approximated by swipe gestures.
- Keyboard key events depend on the target app's focused input and support. Text entry works through the Input Method connection; shortcuts may not work in every drawing canvas or app.
- This is a source prototype, not a compiled or device-tested APK. Test carefully before relying on it for important work.
