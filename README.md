# NexusTrace

Find the failed call behind a successful request. NexusTrace reads OpenTelemetry traces locally and shows where a failure was observed, which attempts repeated, and how long each retry took.

**[Download v1.15.0-beta.1](https://github.com/arkarjinz/NexusTrace-Releases/releases/tag/v1.15.0-beta.1)** · Free evaluation for everyone, including schools and companies. No production use or redistribution. Share the release link with other testers.

**[Download the illustrated guide (PDF, 28 pages)](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-Guide.pdf)** · [Read online](USAGE.md) · [Download Markdown](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/USAGE.md)

Start on page 4 for macOS, page 5 for Windows or page 6 for Linux. Pages 18–22 walk through a request across two services and show how to identify a failed dependency.

[Connect an application](USAGE.md#connect-your-application) · [Try a Python caller](USAGE.md#add-a-python-caller) · [Inspect a request](USAGE.md#inspect-a-request) · [Troubleshoot](USAGE.md#troubleshooting)

## Choose a download

| Platform | Native package |
| --- | --- |
| Apple silicon, macOS 26 or newer | [DMG](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-macos-arm64.dmg) or [ZIP](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-macos-arm64.zip) |
| Windows x64 | [Portable ZIP](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-windows-x64.zip) |
| Linux x64 | [tar.gz](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-linux-x64.tar.gz) |
| Linux ARM64 | [tar.gz](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/NexusTrace-1.15.0-beta.1-linux-arm64.tar.gz) |

No Java, database or model installation is required for local diagnosis. The Linux builds target glibc and were tested on Ubuntu 22.04. GitHub’s automatic source archives contain the public documentation only.

## Verify and run

Compare the SHA-256 of your download with [SHA256SUMS](https://github.com/arkarjinz/NexusTrace-Releases/releases/download/v1.15.0-beta.1/SHA256SUMS). Use `shasum -a 256 <file>` on macOS, `Get-FileHash <file> -Algorithm SHA256` in PowerShell or `sha256sum <file>` on Linux. A matching hash checks file integrity. Publisher signing and Apple notarization are still pending. Keep OS protections on and stop if the operating system blocks the app.

Extract the whole archive into a new folder, or copy the NexusTrace folder from the disk image. Open a terminal inside the folder. In PowerShell use `.\nexustrace.exe` in place of `./nexustrace`.

```sh
./nexustrace doctor --json
./nexustrace traces list harbor.pb
./nexustrace traces show harbor.pb --trace-id 48000000000000000000000000000042
```

The synthetic Harbor example includes a 104 ms request. A dependency returned HTTP 503, then a 26 ms retry succeeded after a 50 ms gap. Another trace has no root span. Its outcome stays `UNKNOWN`.

Ready to test your app? [Choose which services to trace](USAGE.md#choose-the-services), then [start a local receiver](USAGE.md#start-a-receiver). All platforms support live monitoring and saved exports. Raw capture requires macOS or Linux.

Open `START-HERE.md` in the package for live monitoring, incident correlation, anomaly detection and rollback. Keep test history separate from existing data. The monitor may rewrite older history on startup.

## Beta limits and feedback

The Windows x64 executable was exercised on Windows Server 2025. Windows 11 has no independently verified result here. The uninterrupted 24-hour run is pending. Use a development machine with synthetic data.

[Report an issue](https://github.com/arkarjinz/NexusTrace-Releases/issues) with your OS, architecture, version, expected behavior and a sanitized example. Keep raw traces, credentials, personal paths, endpoints and reports out of public issues.

## Evaluation terms

NexusTrace 1.15.0-beta.1
Free evaluation license

Copyright 2026 arkarjinz
https://github.com/arkarjinz/NexusTrace-Releases

Anyone, including individuals, schools and companies, may download,
install and run this version free of charge to evaluate NexusTrace in
a non-production environment. You may make the local copies needed
for that evaluation. You may use the included examples and guides
for the same purpose.

Production use is excluded. This grant does not include permission to
redistribute, sublicense or sell the software. Please share the official
GitHub release link. The author retains all other rights in NexusTrace.

These terms apply only to the author's contribution. Third-party
components retain their own terms and notices in the notices folder.
Those terms govern those components. This license does not restrict
rights that applicable law protects.

The beta is provided as is, without warranties to the extent permitted
by law. It may lose data or report an incorrect diagnosis. Use synthetic
examples or copies of test data and keep your originals.
