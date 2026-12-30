# Trial Application

A Flutter application project built on the `Common-Template` structure, featuring organized source code, release APK packaging, visual assets, and automated commit/changelog tooling.

![App Shell](Common-Template/assets/screenshots/01-app-shell.png)

## Repository Structure

```text
trial-application/
├── README.md
└── Common-Template/
    ├── opencode.json               # OpenCode skills, instructions, and /commit command config
    ├── Source-Code/                # Flutter application source code
    ├── apk/                        # Release APK builds
    ├── assets/
    │   └── screenshots/            # App screenshots for documentation and store listings
    └── setup/
        ├── AGENTS.md               # Repository agent workflow instructions
        ├── COMMIT_COMMAND.md       # /commit command template
        ├── README.md               # Template setup guide
        ├── .agents/skills/         # Commit progression & changelog builder skill
        └── keylogger/              # Windows build/run/check scripts and keylogger utilities
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (for building and running the app in `Common-Template/Source-Code/`)
- [Git](https://git-scm.com/)
- Python 3 (optional, for the changelog progression helper in `Common-Template/setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`)

### Running the Application

1. Clone the repository:
   ```bash
   git clone https://github.com/kavina26bcscs-pixel/trial-application.git
   cd trial-application/Common-Template/Source-Code
   ```

2. Fetch dependencies and run:
   ```bash
   flutter pub get
   flutter run
   ```

3. Build a release APK:
   ```bash
   flutter build apk --release
   ```
   Copy the generated release APK into `Common-Template/apk/`.

## Documentation & Workflow

- **Template Setup:** See [`Common-Template/setup/README.md`](Common-Template/setup/README.md) for the folder contract and workflow details.
- **Agent Instructions:** See [`Common-Template/setup/AGENTS.md`](Common-Template/setup/AGENTS.md) for commit and changelog conventions.
- **Keylogger Utilities:** See [`Common-Template/setup/keylogger/README.md`](Common-Template/setup/keylogger/README.md) for Windows setup and usage.

## License

This project is maintained by [@kavina26bcscs-pixel](https://github.com/kavina26bcscs-pixel).
