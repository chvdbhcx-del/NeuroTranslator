<p align="right"><a href="README.md">Русский</a> · <b>English</b></p>

<h1 align="center">NeuroTranslator</h1>

<p align="center"><b>All your NeuroTranslator models under one command.</b><br>
Download and verify models by SHA-256 and upload them to S3 or Google Drive.</p>

<p align="center">
<a href="https://github.com/chvdbhcx-del/NeuroTranslator/releases"><img src="https://img.shields.io/badge/version-in%20releases-2ea043?labelColor=3a3f47" alt="Version in releases"></a>
<img src="https://img.shields.io/badge/Windows-exe-0078d4?labelColor=3a3f47" alt="Windows, exe">
<img src="https://img.shields.io/badge/Python-3.8%2B-3776ab?labelColor=3a3f47" alt="Python 3.8+">
<img src="https://img.shields.io/badge/license-not%20specified-6e7681?labelColor=3a3f47" alt="License not specified">
</p>

<p align="center">
<a href="#download"><b>Download: Windows, Python</b></a>
</p>

<p align="center">
<a href="#features">Features</a> · <a href="#limitations">Limitations</a> · <a href="#license">License</a>
</p>

## Download

| | What | File | Version |
|---|---|---|---|
| **Windows** | Windows, a ready program, no installation needed | [Download](https://github.com/chvdbhcx-del/NeuroTranslator/releases) | in releases |
| **Python** | Python 3.8+, the `neurotranslator` command through `pipx` or `pip` | `pipx install git+https://github.com/chvdbhcx-del/NeuroTranslator.git` | always up to date |

Older builds: [all releases](https://github.com/chvdbhcx-del/NeuroTranslator/releases).

## Who it is for

People who work with NeuroTranslator models: they download them as a list, check integrity by SHA-256 and upload them to S3 or Google Drive with one command.

## Features

`neurotranslator` is a command line on top of a set of scripts for installing dependencies, downloading and verifying models. It uses only the Python standard library.

| Download | Verify | Upload |
|---|---|---|
| The `download` command downloads models from a list and verifies them | The `checksums` command calculates SHA-256, `list` shows the list of models | Upload to S3 (AWS CLI) or to Google Drive (rclone) |

The scripts come in two variants: Bash for Linux and macOS, PowerShell for Windows.

## Limitations

<details>
<summary>What to know before you start</summary>

- There is no separate Android app, so no `.apk` is released.
- The scripts need Python 3, curl or wget, jq and unzip. For upload, AWS CLI and rclone are optional.
- The releases page has no ready release yet, so the `.exe` may be unavailable.

</details>

## License

The license is not specified yet.
