<p align="center">
  <img src="assets/branding/play_store_icon_512.png" width="112" alt="Kwam icon" />
</p>

<h1 align="center">Kwam</h1>

<p align="center">
  <b>An offline, hardware-backed encrypted vault for Android.</b><br/>
  Photos, videos, documents, scans and notes, unreadable without your PIN or fingerprint, and without this phone.
</p>

<p align="center">
  <a href="https://github.com/Nithya-Varshini/secure_files_application/actions/workflows/ci.yml"><img src="https://github.com/Nithya-Varshini/secure_files_application/actions/workflows/ci.yml/badge.svg?branch=develop" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter" alt="Flutter 3.47" />
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/tests-104-success" alt="104 tests" />
</p>

---

## Why Kwam

Most "vault" apps hide files behind a PIN screen, but the files on disk are often stored in plaintext or under a key kept beside them. Kwam is built around one claim:

> **Someone who copies the app's storage, even from a rooted phone, gets only ciphertext they cannot attack offline.**

To make that true:

- **Everything is encrypted at rest:** file contents, thumbnails, file names, folders and dates.
- **Keys are tied to this phone's secure hardware** (Android Keystore), so a PIN can't be brute-forced on another machine.
- **No servers.** There are no accounts, analytics or network calls. Your data never leaves the phone unless you export a backup yourself.

## Features

| | |
|---|---|
| 🖼️ **Media vault** | Import photos and videos with the Android Photo Picker (no storage permission needed). Thumbnails are encrypted too, and videos play in-app. |
| 📁 **Files** | Documents in folders, with built-in previews for images, PDFs and text. Search, rename, move and export. |
| 📄 **Document scanner** | Capture, filter and rotate pages, then save them as an encrypted multi-page PDF. Pages stay in memory and never touch disk as plaintext. |
| 📝 **Notes** | Encrypted notes with titles stored in the encrypted index. |
| 🔐 **Unlock** | PIN, plus optional fingerprint unlock through a biometric-bound Keystore key. A 24-word recovery phrase (BIP39) is the fallback. |
| 💾 **Backup & restore** | Portable encrypted backups that open on a new phone with the recovery phrase. |
| 🛡️ **Security Center** | A log of unlocks, failed attempts and security changes. |
| 🙈 **Privacy** | Blocks screenshots, screen recording and the recent-apps preview. Auto-locks when you leave the app. Discreet name and icon. |

## Security architecture

### Key hierarchy

```mermaid
flowchart TD
    PIN["PIN"] -->|"Argon2id<br/>19 MiB · 2 passes"| KEK["PIN key"]
    KEK -->|"AES-256-GCM"| W1["Wrapped master key"]
    W1 -->|"wrapped again by a non-exportable<br/>Android Keystore key"| HDR[("vault header")]
    BIO["Fingerprint"] -->|"unlocks a biometric-bound<br/>Keystore key for a few seconds"| HDR
    PHRASE["24-word recovery phrase"] -->|"HKDF (256-bit entropy)<br/>→ AES-256-GCM"| HDR
    HDR --> MK["Master key<br/>(memory only, while unlocked)"]
    MK -->|"HKDF-SHA256"| IK["Index key"]
    MK -->|"wraps"| DEK["Per-file random keys (DEKs)"]
    IK --> IDX[("Encrypted metadata index")]
    DEK --> BLOB[("Encrypted file blobs")]
```

- **Two layers on the PIN path.** Argon2id makes each PIN guess expensive. The hardware wrap means guesses only work *on this device*, where the app's lockout policy applies: 5 free attempts, then waits that double from 30 s up to 16 min, and the count survives restarts.
- **The right derivation for each secret.** A PIN has very little entropy, so it gets the memory-hard Argon2id. The recovery phrase already carries 256 bits of entropy, so plain HKDF is enough. Stretching it would only slow restores without adding security.
- **Each file has its own key.** Nonces can never collide across files, and deleting an item destroys its key along with its index record. The data stays unreadable even if the bytes linger in flash memory (*crypto-shredding*).
- **Key separation.** The master key never encrypts bulk data directly. Purpose-specific keys are derived with HKDF.
- **Only vetted primitives:** AES-256-GCM, Argon2id and HKDF-SHA256, via [`package:cryptography`](https://pub.dev/packages/cryptography). No home-made cryptography.

### File format: streaming authenticated encryption

Large files are encrypted in 64 KiB segments using the STREAM construction (Hoang et al., 2015), the same design behind Google Tink's streaming AEAD:

```text
header  = "VLT" | version | 7-byte random nonce prefix
segment = AES-256-GCM(file key,
            nonce = prefix | segment index | last-segment flag,
            aad   = header | item id)
```

| Attack | Result |
|---|---|
| Reorder or duplicate segments | ❌ the segment index in the nonce no longer matches |
| Truncate the file | ❌ the final segment wasn't sealed as "last" |
| Swap one item's file for another's | ❌ the item id is authenticated in every segment |
| Flip a single bit | ❌ the GCM tag fails |

Writes are atomic (temp file plus rename), so a crash never leaves a half-encrypted item. Memory use stays flat for videos of any size.

### Backups

Backups are encrypted twice. The vault's already-encrypted files are packed into an archive, which is sealed again with a key derived from the master key. The master key travels inside, wrapped by the recovery phrase. The header is authenticated by every segment, and on restore every entry name is checked against the vault layout, so a crafted backup can't write outside the vault (`../` path traversal). Nothing is written until the whole backup has been decrypted and verified.

### Platform hardening

- `FLAG_SECURE` (Kotlin platform channel) blocks screenshots, screen recording and the recents thumbnail.
- `allowBackup="false"` plus data-extraction rules keep the vault out of Google cloud backup and device-to-device transfer.
- Plaintext that plugins must write (the PDF renderer, pickers, camera) goes to the app cache, which is wiped on lock, on close and at start-up.
- Decrypted data lives in memory only while the vault is unlocked. Locking clears every in-memory store.

### Known limitations

These are the honest edges of the design, and they're recorded in the threat model:

- **Dart can't securely wipe memory.** Locking destroys the key bytes the app controls, but the garbage collector may keep copies it can't reach.
- **Plugin cache files.** A few plugins need a real file, so plaintext exists briefly in the app-private cache until the next wipe.
- **A compromised, unlocked phone is out of scope.** Malware with root access *while the vault is open* can read what the app can read.

## Architecture

Feature-first clean architecture. Every platform service sits behind an interface, so the whole app runs in tests with fake hardware.

```text
lib/
├── app/            Composition root (get_it), router + auth guard (go_router), splash
├── core/
│   ├── crypto/     AES-GCM, Argon2id, HKDF, STREAM file encryption
│   ├── security/   In-memory vault key, auto-lock guard
│   ├── storage/    Encrypted index, per-file blob store, vault paths
│   ├── platform/   Keystore, biometrics, FLAG_SECURE, pickers, thumbnailer
│   └── theme/ widgets/ utils/
└── features/       Each one has domain / data / presentation (Cubit)
    ├── authentication   onboarding   security_center   settings
    ├── media_vault      files        notes             scanner
    └── home             backup_restore
android/…/kotlin/   KeystoreChannel.kt (AES-GCM keys in Android Keystore, StrongBox
                    when available), MainActivity.kt (FLAG_SECURE, FragmentActivity)
```

**Stack:** Flutter · Dart · Kotlin · BLoC/Cubit · go_router · get_it · cryptography · local_auth · camera (Camera2) · pdf/pdfx · video_player

### Key decisions

| Decision | Choice | Why |
|---|---|---|
| Where crypto runs | Dart (`package:cryptography`), with native Keystore only | One audited implementation that can be tested on every platform. Only key custody needs hardware. |
| Metadata storage | Encrypted JSON index, not SQLCipher | At the expected scale, one sealed document per collection is simpler and has less attack surface. SQLCipher is the planned upgrade path. |
| PIN protection | Argon2id **and** a hardware wrap | Argon2id alone can be brute-forced offline. The hardware wrap forces guesses onto the device, where the lockout applies. |
| Biometrics | Keystore key with `setUserAuthenticationRequired` | A fingerprint check alone is just a boolean. Here, a successful check is the only way to make the key usable. |

## Quality

- **104 automated tests:** unit, widget and integration. They include tamper tests (truncation, reordering, wrong key or context, path traversal), cross-device restore, the lockout policy, and fakes for the Keystore and biometrics.
- **CI** (GitHub Actions) runs format check, `flutter analyze` and the full test suite on every PR.
- **Real-device testing** on a MediaTek phone (Android 14) found and fixed:
  - CameraX never returned the captured still, so the app moved to Camera2 with a capture timeout.
  - Android's native HMAC rejected an empty HKDF salt, so the app now passes the RFC 5869 default salt explicitly. The output is identical, so existing vaults still open.
  - A route transition caused a Duplicate GlobalKey crash on fast biometric unlock.
- **Git Flow lite:** feature branches, squash-merged PRs, green CI before every merge.

## Getting started

```sh
flutter pub get
flutter run                 # debug build: com.nithya.privacyvault.dev ("Kwam Dev")
flutter run --release       # judge startup speed and smoothness only in release
flutter test
```

Requires Flutter 3.47 and Android 7.0+ (API 24). The fingerprint feature needs a device with strong biometrics.

- **App icons** are generated from one source image: `dart run tool/generate_icon.dart`
- **Releasing** to Google Play: see [docs/RELEASING.md](docs/RELEASING.md)
