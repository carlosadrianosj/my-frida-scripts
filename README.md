# my-frida-scripts

This repository is a collection of Frida scripts that I have worked on and merged with existing ones to assist my work in Android security research and penetration testing.

## Organization

Scripts are organized by purpose into the following directories:

### SSL Pinning Bypass (`ssl/`)

- **`android-ssl-pinning-bypass-multilibrary.js`**: Comprehensive SSL/TLS certificate pinning bypass covering multiple Android frameworks and libraries including OkHTTP 3.x (quadruple bypass), Trustkit (triple bypass), TrustManagerImpl for Android 7+, Appcelerator Titanium, Fabric, OpenSSL implementations (Conscrypt, Apache Harmony), PhoneGap, IBM MobileFirst/WorkLight, Conscrypt CertPinManager, CWAC-Netsecurity, Netty, Squareup (OkHTTP v2), Android WebView, Apache Cordova, Chromium Cronet, and Flutter pinning plugins. Includes dynamic SSLPeerUnverifiedException patching for uncommon pinning methods.

- **`conscrypt-trustmanagerimpl-recursive-bypass.js`**: Minimal and targeted bypass specifically for Android 7+ devices that hooks `com.android.org.conscrypt.TrustManagerImpl.checkTrustedRecursive` to return an empty ArrayList, effectively skipping certificate chain verification.

### Root Detection Bypass (`root-detection/`)

- **`android-root-detection-bypass-xbin-focused.js`**: Focused root detection bypass that hides common root indicators including root packages, binaries in `/system/xbin/`, system properties, shell command execution (`Runtime.exec`, `ProcessBuilder`), native library calls (`libc.so` functions like `fopen` and `system`), and build.prop file reads. Does not include SSL pinning components.

### Emulator Detection Bypass (`emulator-detection/`)

- **`framgia-emulator-detection-bypass.js`**: Specialized bypass for applications using the `com.framgia.android.emulator.EmulatorDetector` library. Hooks all detection methods (`detect`, `checkBasic`, `checkAdvanced`, `checkPackageName`, `checkTelephony`, `checkPhoneNumber`, `checkDeviceId`, `checkImsi`, `checkOperatorNameAndroid`, `checkQEmuDrivers`, `checkFiles`, `checkQEmuProps`, `checkIp`) to return false, while keeping `isSupportTelePhony` returning true for realistic behavior.

### Combined Bypasses (`combined/`)

- **`android-root-and-ssl-bypass-combined.js`**: All-in-one script that combines comprehensive root detection hiding with SSL pinning bypass capabilities. Includes all root detection bypasses from the dedicated script plus SSL bypasses for OkHTTP 2/3, Appcelerator Titanium, Squareup libraries, WebView clients, HttpsURLConnection, xUtils, httpclientandroidlib, Conscrypt TrustManagerImpl, OpenSSL implementations, and Trustkit. Ideal for applications that implement both root detection and SSL pinning.

## Usage

Run scripts with Frida on a connected Android device or emulator:

```bash
# SSL Pinning Bypasses
frida -U -f com.your.app -l ssl/android-ssl-pinning-bypass-multilibrary.js --no-pause
frida -U -f com.your.app -l ssl/conscrypt-trustmanagerimpl-recursive-bypass.js --no-pause

# Root Detection Bypasses
frida -U -f com.your.app -l root-detection/android-root-detection-bypass-xbin-focused.js --no-pause

# Emulator Detection Bypasses
frida -U -f com.your.app -l emulator-detection/framgia-emulator-detection-bypass.js --no-pause

# Combined Bypasses
frida -U -f com.your.app -l combined/android-root-and-ssl-bypass-combined.js --no-pause
```

## Notes

- Choose the most appropriate script based on your target application's security mechanisms
- For applications using specific libraries (e.g., only Trustkit or only OkHTTP), prefer targeted scripts to minimize side effects
- Some hooks may vary across Android versions and vendor customizations
- The combined script is useful for comprehensive bypass but may have higher overhead
- Always test scripts on non-production environments first