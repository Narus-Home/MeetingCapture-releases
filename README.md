# MeetingCapture

Installers for MeetingCapture, a Mac app that records one app and an optional microphone on separate tracks and transcribes meetings locally with Whisper. It can tell speakers apart and translate lines on your Mac. The interface is in English, Russian and German and follows the macOS language. This repository contains releases only.

**[Download the latest release](https://github.com/Narus-Home/MeetingCapture-releases/releases/latest)**

## Install

Requires macOS 26 or later on Apple Silicon. The DMG is ad hoc signed and has no Apple notarization, so Gatekeeper may block it.

1. Download the DMG and `SHA256SUMS` into one folder and run `shasum -a 256 -c SHA256SUMS` there.
2. Quit any earlier version, open the DMG and drag MeetingCapture into Applications.
3. Launch the app and click **Install Whisper**, then choose a model under **Whisper**.

Obtain consent from participants before recording.

## License

[MIT](LICENSE). Bundled Python, engine packages and downloaded models retain their own licenses.
