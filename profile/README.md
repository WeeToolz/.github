# WeeToolz

We’re building a Rust toolchain and practical developer tools for Nintendo Wii
homebrew. The goal is to make Rust a first-class systems programming language
on the Wii, from low-level hardware access to everyday application development.

| Project | What it does |
| --- | --- |
| [libogc-rs](https://github.com/WeeToolz/libogc-rs) | Rust SDK for Wii homebrew, with a developer preview of the Rust standard library on Wii. |
| [hbc-rs](https://github.com/WeeToolz/hbc-rs) | A Rust port of the Wii Homebrew Channel. |
| [EasyCap Studio](https://github.com/WeeToolz/easycap-studio) | macOS video and audio capture for supported Somagic EasyCap adapters. Firmware is not included. |

## Start here

- **Build a Wii app:** Follow the [Rust developer preview](https://github.com/WeeToolz/libogc-rs/blob/main/docs/wii-std-developer-preview.md) to build a standalone app and package it for the Homebrew Channel.
- **Capture a Wii session:** Use the [EasyCap Studio setup guide](https://github.com/WeeToolz/easycap-studio#quick-start) for live preview, recording, and CLI capture.

The preview app has passed launch and return tests through the Homebrew
Channel in Dolphin. Emulator results do not count as physical Wii verification.
Each project documents which features have been tested and what still needs
hardware checks.
