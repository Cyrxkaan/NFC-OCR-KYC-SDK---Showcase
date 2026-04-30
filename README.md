<div align="center">
  <!-- Add logo here -->
  <h1>🛡️ NFC OCR SDK</h1>
  <p><b>A robust, on-device NFC OCR SDK for seamless identity verification and e-Passport reading.</b></p>

  [![API Level](https://img.shields.io/badge/API-24%2B-brightgreen.svg?style=flat-square)](https://android-arsenal.com/api?level=24)
  [![Platform](https://img.shields.io/badge/Platform-Android-blue.svg?style=flat-square)](https://developer.android.com)
  [![License](https://img.shields.io/badge/License-MIT-orange.svg?style=flat-square)](LICENSE)
  [![Build](https://img.shields.io/badge/Build-Passing-success.svg?style=flat-square)](#)
</div>

---

## 📖 Overview

The **NFC OCR SDK** (KycSDK) is an advanced Android library designed to provide high-security, seamless identity verification. By leveraging state-of-the-art on-device AI models and secure NFC communication, it extracts, parses, and cryptographically verifies data from biometric passports and national ID cards. 

Designed with an "unbundled" architecture, it minimizes your application's size overhead by dynamically loading ML Kit models via Google Play Services, ensuring a frictionless Know Your Customer (KYC) experience completely offline without relying on third-party cloud APIs.

## ✨ Key Features

*   📷 **On-device MRZ Parsing:** Instant, offline reading of the Machine Readable Zone (MRZ) on Passports and ID cards using Google ML Kit.
*   🔒 **Secure NFC Reading (ICAO 9303):** Communicates with e-Passport chips using standard ISO-DEP protocols, utilizing both PACE and BAC fallback authentication.
*   👤 **Smart Facial Cropping & Guidance:** Intelligently frames, detects, and crops the user's face from the physical document with real-time UI positioning feedback.
*   🤖 **AI Biometric Face Verification:** Performs on-device 1:1 biometric matching between the printed ID photo and the high-resolution NFC chip photo using a lightweight TensorFlow Lite model (MobileFaceNet).
*   🛡️ **Cryptographic Validations:** Validates document authenticity via Active Authentication (AA) with Nonce challenges (DG15).
*   📂 **Comprehensive Data Extraction:** Securely retrieves Data Groups including DG1 (MRZ), DG2 (Biometric Photo), DG11 (Personal Details & Address), DG12 (Issuing Authority), and DG14 (Security Infos).

## 🏗 Architecture & Security

The SDK is built on a highly secure and optimized technology stack:
*   **Cryptography & Smart Cards:** Powered by **JMRTD**, **Scuba**, and **Bouncy Castle** to establish secure, encrypted channels to smart card chips and perform rigorous cryptographic checks.
*   **Vision & AI:** Uses **CameraX** for lifecycle-aware camera management. Visual processing is handled by **Google ML Kit** (Text Recognition & Face Detection), while biometric face similarity calculations are executed via **TensorFlow Lite**.
*   **Performance:** Optimized for multi-threading and asynchronous processing to prevent UI blocking during heavy NFC reading phases.

## 🚀 Getting Started (Installation)

### 1. Add the SDK to your project
Include the SDK `.aar` file in your application's `app/libs/` directory.

### 2. Configure Dependencies
Add the following dependencies to your `app/build.gradle.kts` file:

```kotlin
dependencies {
    // 1. SDK Core
    implementation(files("libs/kycsdk-release.aar"))

    // 2. CameraX
    val cameraxVersion = "1.3.1"
    implementation("androidx.camera:camera-core:$cameraxVersion")
    implementation("androidx.camera:camera-camera2:$cameraxVersion")
    implementation("androidx.camera:camera-lifecycle:$cameraxVersion")
    implementation("androidx.camera:camera-view:$cameraxVersion")

    // 3. JMRTD & Scuba (NFC & Cryptography)
    implementation("org.jmrtd:jmrtd:0.7.38")
    implementation("net.sf.scuba:scuba-sc-android:0.0.20")
    implementation("org.bouncycastle:bcprov-jdk18on:1.71")
    implementation("org.bouncycastle:bcpkix-jdk18on:1.71")

    // 4. ML Kit (Unbundled to save APK size)
    implementation("com.google.android.gms:play-services-mlkit-face-detection:17.1.0")
    implementation("com.google.android.gms:play-services-mlkit-text-recognition:19.0.0")

    // 5. TensorFlow Lite (Face Verification)
    implementation("org.tensorflow:tensorflow-lite:2.14.0")
    implementation("org.tensorflow:tensorflow-lite-support:0.4.4")
}
```

## ⚙️ Prerequisites & Permissions

### Minimum Requirements
*   **Minimum SDK:** API 24 (Android 7.0)
*   **Target SDK:** API 34+

### AndroidManifest.xml
Add the required permissions and hardware features to your manifest. The `meta-data` tag is critical to trigger automatic background downloads of the ML models via Google Play Services upon installation.

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.NFC" />

<uses-feature android:name="android.hardware.camera" android:required="true" />
<uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />
<uses-feature android:name="android.hardware.nfc" android:required="true" />

<application>
    <!-- Triggers automatic download of ML Kit models -->
    <meta-data
        android:name="com.google.mlkit.vision.DEPENDENCIES"
        android:value="ocr,face" />
</application>
```

## 🛠️ Usage (Quick Start Guide)

### 1. Initializing the SDK
Instantiate the `KycManager` in your Activity or Fragment:

```java
KycManager kycManager = new KycManager(requireContext());
```

### 2. Starting the Camera Flow (OCR)
First, scan the front face of the ID, then proceed to the back (MRZ) scan. The SDK manages real-time positioning feedback.

```java
// Implement the KycCallback interface
KycManager.KycCallback kycCallback = new KycManager.KycCallback() {
    @Override
    public void onScannerReady() {
        // Hide loaders, show UI
    }

    @Override
    public void onLiveInstructionUpdate(String instruction) {
        // Update your UI with user guidance (e.g., "Move Closer", "Hold Still")
        instructionTextView.setText(instruction);
    }

    @Override
    public void onFrontScanSuccess(Bitmap facePhoto) {
        // Front face successfully extracted! Proceed to scan the MRZ.
        kycManager.startMrzScanner(lifecycleOwner, previewView, frameView, this);
    }

    @Override
    public void onOcrSuccess(String documentType, String documentNo, Bitmap idPhoto) {
        // MRZ successfully read and parsed. Ready for NFC!
        promptUserToHoldNfcCard();
    }
    
    // ... other overrides
};

// Start scanning the front of the ID
kycManager.startFrontScanner(lifecycleOwner, previewView, frameView, kycCallback);
```

### 3. Transitioning to NFC Reading
Once the MRZ is scanned, intercept the NFC `Tag` in your Activity's `onNewIntent` and pass it to the manager:

```java
@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
    if (NfcAdapter.ACTION_TECH_DISCOVERED.equals(intent.getAction()) ||
        NfcAdapter.ACTION_TAG_DISCOVERED.equals(intent.getAction())) {
        
        Tag tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
        if (tag != null) {
            kycManager.processNfcTag(tag);
        }
    }
}
```

### 4. Handling Completion and Extracted Data
Monitor NFC progress and retrieve the final, comprehensive `KycDocumentData`:

```java
    @Override
    public void onNfcProgress(String stepName, int percent) {
        // Update a progress bar (e.g., "Authenticating...", "Reading DG2...")
        progressBar.setProgress(percent);
    }

    @Override
    public void onKycCompleted(KycDocumentData documentData) {
        // Success! Access all verified data
        String docNo = documentData.getDocumentNumber();
        Bitmap chipPhoto = documentData.getBiometricPhoto();
        String mrz = documentData.getMrzData();
        double similarity = documentData.getFaceSimilarityScore(); // e.g., 98.5%

        Log.i("KycSDK", "Similarity Score: " + similarity);
    }

    @Override
    public void onKycError(String errorMessage) {
        // Handle misreads, lost NFC connection, or crypto failures
        showErrorDialog(errorMessage);
    }
```

## 🎨 Customization (Optional)

The SDK uses a "Bring Your Own UI" approach. You provide the `PreviewView` (from CameraX) and a `frameView` (a generic View representing the bounding box). The SDK does not force any specific UI layout, allowing you to build completely custom overlays, animations, and branding elements on top of the camera feed. Use the `onLiveInstructionUpdate` callback to power your dynamic UI prompts.

## 🚑 Troubleshooting & FAQ

**Q: My application crashes during NFC reading with a `ClassNotFoundException`.**  
**A:** This is almost certainly an obfuscation issue. You **must** add ProGuard rules to prevent R8 from stripping BouncyCastle and JMRTD cryptographic functions:
```proguard
# JMRTD and Scuba
-keep class net.sf.scuba.** { *; }
-keep class org.jmrtd.** { *; }
-keep class org.bouncycastle.** { *; }
-keep class org.spongycastle.** { *; }

# ML Kit
-keep class com.google.mlkit.** { *; }

-dontwarn org.bouncycastle.**
-dontwarn org.spongycastle.**
-dontwarn org.jmrtd.**
```

**Q: The NFC reading constantly fails or gets interrupted ("Tag Lost").**  
**A:** NFC antennas are located in different places on different devices (usually top-back or center-back). Advise users to hold the phone flat against the ID card and not to move it during the progress bar sequence.

**Q: Face verification returns a 0.0 similarity score.**  
**A:** Ensure you have included the `mobile_face_net.tflite` model in your application's `src/main/assets/` directory.

## 📄 License & Contact

This project is licensed under the MIT License - see the LICENSE file for details.

<div align="center">
  <a href="https://www.linkedin.com/in/mehmet-kaan-telli-aa333b208/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Cyrxkaan">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://mail.google.com/mail/u/0/?fs=1&tf=cm&source=mailto&to=official.kaan46@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

---
*Built for secure, fast, and reliable digital onboarding.*
