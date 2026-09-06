# Soundboard

Welcome to the **Soundboard** wiki!

Soundboard is a desktop application for organizing and playing audio clips quickly. It is built with **Python** and **PySide6** and is designed primarily for **Windows**, with support for **Linux** as well.

The application can play sounds locally while also allowing them to be used in applications such as Discord, games, voice chats, and recording software.

---

## Features

* Add audio files to your soundboard
* Remove sounds you no longer need
* Preview sounds directly from the application
* Quickly play saved audio clips
* Persistent storage of sound file paths using SQLite
* Application logging for easier debugging
* Configurable application settings
* Theme switching
* Handling of long audio filenames
* Support for Windows and Linux

---

## Supported Platforms

### Windows

Windows is the primary platform for Soundboard.

Soundboard uses **VB-CABLE** when sending audio to applications such as Discord, games, or other programs that accept microphone input.

See the **VB-CABLE Setup** page of this wiki for configuration instructions.

### Linux

Soundboard also supports Linux, including **Arch Linux**, using **PipeWire** for the necessary audio functionality.

Linux support may continue to evolve as development progresses.

See the **PipeWire Setup** page of this wiki for Linux configuration instructions.

---

## Getting Started

You do not need to install Python, PySide6, or the application's other development dependencies to use Soundboard.

Pre-built executable versions of the application are provided through the repository's **Releases** page.

To get started:

1. Open the repository's **Releases** page.
2. Download the latest release for your operating system.
3. Extract the downloaded archive if necessary.
4. Run the Soundboard executable.
5. Add one or more audio files to your soundboard.
6. Preview a sound to make sure it plays correctly.
7. Configure your preferences from the **Settings** page.

### Windows

Download the Windows version from the latest GitHub release.

If you want to use Soundboard with applications such as Discord or in-game voice chat, you may also need to install and configure **VB-CABLE**.

### Linux

Download the Linux version from the latest GitHub release.

Linux audio functionality uses **PipeWire**. Depending on your distribution and desktop environment, PipeWire may already be installed and configured.

---

## Settings

The Settings page is used to control application behavior and audio-related options.

Depending on the version of Soundboard, available settings may include:

* Audio device configuration
* Playback volume options
* Maximum playback volume
* Theme selection
* Other application preferences

---

## Volume Safety

Soundboard includes controls intended to prevent unexpectedly loud audio playback.

When adding or playing unfamiliar audio files, previewing them at a lower volume first is recommended.

The application's maximum-volume setting can also be used to place a limit on playback volume.

---

## Project Status

Soundboard is under active development.

Core functionality currently includes:

* Adding audio
* Removing audio
* Previewing audio
* Application logging
* SQLite-based storage

Additional settings, theming, audio functionality, and quality-of-life improvements are being developed as the project progresses.

---

## Wiki

This wiki contains documentation for installing, configuring, and using Soundboard.

Suggested pages include:

* **Installation**
* **Getting Started**
* **VB-CABLE Setup**
* **PipeWire Setup**
* **Settings**
* **Troubleshooting**
* **Development**
* **FAQ**

---

## Contributing

Contributions, bug reports, and suggestions are welcome.

If you encounter a problem, please include useful information such as:

* Your operating system
* The version of Soundboard you are using
* The steps needed to reproduce the issue
* Relevant log output
* Your audio device configuration, if the issue is audio-related

---

## License

See the repository's `LICENSE` file for licensing information.
