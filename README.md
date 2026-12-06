# demOS releases

Download builds of **demOS**, free tools for groups to govern together. This repository holds only
the installable files; there is no source code here.

## Download

Get the newest build from the [latest release](https://github.com/Worldsquaredev/demOS-releases/releases/latest):

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | `demOS-windows-x64-setup.exe` |
| Android | `demOS-android.apk` |

There is no version for iPhone, Mac or Linux yet.

## Beta

These are beta builds. Expect rough edges, and save a backup of your account from Settings.

- **Windows:** the installer is not code-signed yet, so Windows SmartScreen may warn you. Choose
  "More info", then "Run anyway".
- **Android:** open the downloaded file and allow your browser to install apps when Android asks.
  Future versions install over this one and keep your data.

## Check your download

Each release includes `SHA256SUMS.txt`. Compare it with the hash of the file you downloaded:

- Windows (PowerShell): `Get-FileHash .\demOS-windows-x64-setup.exe -Algorithm SHA256`
- Android or Linux: `sha256sum demOS-android.apk`

The Android app is signed with the demOS release key. Its SHA-256 certificate fingerprint is:

```
EB:E6:A2:A9:0E:6D:9D:B6:79:A8:46:DD:99:DF:49:27:70:3D:B3:DA:AE:2C:EC:87:EC:00:5A:B7:3A:62:0A:35
```
