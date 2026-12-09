# Atari50Collection-Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-dc2626?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0284c7?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

**Atari50Collection-Manager** is a robust, cross‑platform application designed to help retro‑gaming enthusiasts catalog, organize, and manage their Atari 50 Collection. Whether you’re a collector, a hobbyist, or a developer looking to integrate Atari game metadata into your own projects, this tool provides a clean, intuitive interface and a powerful backend that keeps your collection up‑to‑date with the latest releases, updates, and community contributions.

---

## Overview

The Atari 50 Collection is a curated set of 50 classic Atari games that have been re‑released for modern hardware and emulation platforms. Managing such a collection manually can be tedious: tracking disk images, verifying checksums, tagging release dates, and maintaining compatibility across different operating systems. **Atari50Collection-Manager** addresses these challenges by providing:

- A **graphical user interface** (GUI) that displays your collection in a searchable, sortable table.
- A **database backend** (SQLite) that stores all metadata, including game titles, release dates, platforms, file checksums, and user‑added notes.
- A **sync module** that automatically pulls the latest metadata from the official Atari 50 repository and updates your local database.
- **Import/export** capabilities for CSV, JSON, and XML, making it easy to share your collection with friends or backup your data.
- An **integrated emulator launcher** that can launch any game directly from the collection using a user‑selected emulator.
- **Cross‑platform support** (Windows, macOS, Linux) thanks to the Electron framework and the Node.js ecosystem.

The application is built with maintainability and extensibility in mind. If you’d like to contribute, you’ll find a clear folder structure, comprehensive documentation, and a set of unit tests that cover the core functionality.

---

## Key Features

- **Intuitive UI** – Drag‑and‑drop game folders, view detailed metadata, and filter by platform or release year.
- **Automatic Metadata Retrieval** – Syncs with the official Atari 50 API to fetch the latest game information and checksum data.
- **Checksum Verification** – Ensures that your ROM files have not been corrupted or altered.
- **Custom Tags & Notes** – Add personal tags or comments to each game for better organization.
- **Multi‑format Export** – Export your collection to CSV, JSON, or XML for sharing or archival.
- **Emulator Integration** – Launch games directly from the manager with support for multiple emulators (e.g., Stella, Mednafen).
- **Cross‑Platform** – Works seamlessly on Windows, macOS, and Linux.
- **Extensible Plugin System** – Future‑proof architecture that allows developers to add new features via plugins.
- **Dark & Light Themes** – Switch between themes for a comfortable viewing experience.
- **Search & Filter** – Powerful search bar with support for regular expressions and advanced filtering options.
- **Undo/Redo** – Keep track of changes and revert accidental edits.

---

## Configuration

The application uses a YAML configuration file (`config.yml`) located in the user’s application data directory. Below is a breakdown of each configurable option:

```yaml
# General application settings
app:
 theme: "light" # Options: light, dark
 language: "en" # Default language code (en, es, fr, de, etc.)
 autoSync: true # Enable automatic metadata sync on startup
 syncInterval: 24 # Sync interval in hours

# Database settings
database:
 path: "data/collection.db" # Path to the SQLite database file

# Emulator configuration
emulator:
 default: "Stella" # Default emulator to launch games
 executables:
    Stella: "/usr/bin/stella"  # Path to Stella executable
    Mednafen: "/usr/local/bin/mednafen"

# Logging
logging:
 level: "info" # Options: debug, info, warn, error
 file: "logs/app.log" # Log file path

# Network settings
network:
 timeout: 30 # Request timeout in seconds
 retries: 3 # Number of retry attempts for API calls
```

### Editing the Configuration

1. Open the configuration file with any text editor.
2. Modify the desired options.
3. Save the file and restart the application for changes to take effect.

> **Tip:** The application will automatically create a default configuration file on first launch if none exists.

---

## Usage

Below is a step‑by‑step guide to getting started with Atari50Collection-Manager.

### 1. Install the Application

Download the installer for your platform from the releases section (the badges will be injected automatically). Run the installer and follow the on‑screen instructions. On Linux, you can also use the provided `install.sh` script.

### 2. Launch the Application

Double‑click the application icon or run the executable from the terminal:

```bash
# Windows
atari50manager.exe

# macOS
open -a Atari50Collection-Manager

# Linux
./atari50manager
```

### 3. Import Your Collection

1. **Drag & Drop** – Drag a folder containing your Atari ROMs onto the main window. The application will scan the folder recursively.
2. **Manual Import** – Click **File → Import → Folder** and select the directory.
3. **Verification** – After import, the app will automatically compute checksums and compare them against the official database.

### 4. Sync Metadata

If `autoSync` is enabled, the app will sync automatically on startup. To sync manually:

- Click the **Sync** button in the toolbar.
- A progress dialog will appear; once complete, the metadata panel will refresh.

### 5. Launch a Game

- Double‑click a game row or right‑click and select **Launch**.
- The application will call the emulator specified in the configuration and pass the game’s ROM path.

### 6. Export Your Collection

1. Click **File → Export**.
2. Choose the desired format (CSV, JSON, XML).
3. Select the destination folder.
4. The exported file will contain all metadata, tags, and notes.

### 7. Manage Tags and Notes

- Select a game and click **Edit → Tags** to add or remove tags.
- Click **Edit → Notes** to add personal comments.

### 8. Undo & Redo

Use the **Edit → Undo** and **Edit → Redo** shortcuts (Ctrl+Z / Ctrl+Y) to revert or reapply changes.

---

## Troubleshooting

Below are common issues and their solutions. If your problem is not listed, consult the logs or open a new issue on GitHub.

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Application fails to start on Windows 10 | Missing Visual C++ Redistributable | Install the latest Visual C++ Redistributable for Visual Studio 2022 |
| Emulator not launching | Incorrect path in configuration | Update `config.yml` under `emulator.executables` with the correct executable path |
| Checksum verification fails | ROM file corrupted or modified | Re‑download the ROM from a trusted source; run checksum verification again |
| Sync fails with “Network timeout” | Slow internet connection | Increase `network.timeout` in config or check your firewall settings |
| UI freezes when loading a large collection | Too many concurrent checksum calculations | Reduce the number of parallel workers in `config.yml` under `app.concurrentWorkers` (add this key if needed) |
| Export file contains incomplete data | Corrupted database | Run the built‑in repair utility: **Tools → Repair Database** |

### Viewing Logs

Logs are stored in the `logs/` directory inside the application data folder. Open `app.log` with any text editor to view detailed debug information. When reporting an issue, include the relevant log snippet.

---
