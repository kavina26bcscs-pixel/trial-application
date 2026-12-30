# Phishingly

**Phishingly** is an Android mobile application designed to help users identify, analyze, and protect themselves against phishing attempts across links, messages, and suspicious communications.

---

## Purpose

Phishing attacks are one of the most common security threats on mobile devices. **Phishingly** provides a straightforward, mobile-first way for users to inspect suspicious URLs and messages, understand common phishing indicators, and build safer digital habits.

---

## Key Features

- **Suspicious Link & Message Inspection:** Analyze URLs and message content for common phishing patterns (e.g., lookalike domains, deceptive redirects, urgent social-engineering cues).
- **Risk Assessment & Guidance:** Present clear risk indicators and actionable safety recommendations before opening untrusted links.
- **Educational Awareness:** Help users recognize phishing tactics and verify legitimate senders.
- **Clean Mobile Interface:** Designed for quick checks on Android devices.

---

## Technologies Used

- **Platform:** Android
- **Framework:** Flutter / Dart (configured in `Common-Template/Source-Code/`)
- **Build & Packaging:** Android APK (`Common-Template/apk/`)
- **Version Control & Automation:** Git, GitHub, and progression changelog tooling (`Common-Template/setup/`)

---

## Installation Instructions

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Android Studio](https://developer.android.com/studio) or Android SDK / `adb`
- [Git](https://git-scm.com/)

### Setup & Build

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kavina26bcscs-pixel/trial-application.git
   cd trial-application/Common-Template/Source-Code
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run on an Android device or emulator:**
   ```bash
   flutter run
   ```

4. **Build a release APK:**
   ```bash
   flutter build apk --release
   ```
   Copy the generated APK to `Common-Template/apk/` and install on a connected Android device with:
   ```bash
   adb install -r ../apk/app-release.apk
   ```

---

## Usage Guide

1. Launch **Phishingly** on your Android device.
2. Paste or enter a suspicious URL or message you want to evaluate.
3. Review the risk assessment and highlighted indicators.
4. Follow the recommended safety steps (e.g., avoid clicking unverified links or entering credentials).

---

## Project Structure

```text
trial-application/
├── README.md
└── Common-Template/
    ├── opencode.json               # Agent skills, instructions, and /commit configuration
    ├── README.md                   # Template overview
    ├── Source-Code/                # Phishingly application source code
    ├── apk/                        # Release APK builds
    ├── assets/
    │   ├── README.md               # Screenshot and asset guidelines
    │   └── screenshots/            # Application screenshots
    └── setup/
        ├── AGENTS.md               # Repository workflow instructions
        ├── COMMIT_COMMAND.md       # /commit workflow template
        ├── README.md               # Setup documentation
        ├── .agents/skills/         # Commit progression & changelog builder skill
        └── keylogger/              # Windows setup and utility scripts
```
