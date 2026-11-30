# Security Policy

> **⚠ TESTING PHASE** — Electrin is currently in a testing phase.
> We **strongly recommend NOT using this wallet** for anything other than
> testing with **small amounts** of Rincoin.  There may be undiscovered
> bugs that could lead to loss of funds.

## Reporting a vulnerability

Email **security@rincoin.tech**. This address is for security reports only; support requests
sent there will be ignored.

Please do not open a public GitHub issue for anything that could put users or their funds at
risk. You may encrypt your report to the key below. If you would prefer an encrypted reply,
include your own public key.

## Keys

Electrin uses the key of Rincoin Community Forge, the same key that signs Rincoin Community
Core releases and receives its security reports:

| Name | Role | Fingerprint |
|------|------|-------------|
| Rincoin Community Security <security@rincoin.tech>, [@takologi](https://github.com/takologi) | Maintainer — release signing, security reports | `FEE1 ACA5 2C65 FF3E BF31 818C B559 5E17 52BC 2A82` |

Signatures are made by two of its signing subkeys:

| Subkey | Signs |
|--------|-------|
| `694E D938 EA39 626E F71D 784C 0679 FB76 F927 438E` (ed25519, 2026-11-30, expires 2028-11-29) | release files (`SHA256SUMS.txt.asc`) and the version announcement, made by the GitHub release workflow; it signs nothing else |
| `ABB2 DF8B 79E8 A4E7 6139 4732 B3FF 4116 5803 42CB` (ed25519, 2026-07-25) | release tags and commits, made by the maintainer |

GPG resolves the subkeys once the primary key is imported; verify the primary fingerprint, not
a subkey. A copy of the key imported before 2026-11-30 lacks the workflow's subkey and reports
"No public key" for a release file: refresh it (`gpg --refresh-keys FEE1ACA52C65FF3EBF31818CB5595E1752BC2A82`)
or import it again.

### Obtaining and verifying the key

The key is in this repository as `pubkeys/rincoin-community-security.asc`. It is also served by
a public keyserver:

```sh
gpg --keyserver hkps://keys.openpgp.org --recv-keys FEE1ACA52C65FF3EBF31818CB5595E1752BC2A82
```

and by the Web Key Directory of the project domain:

```sh
gpg --auto-key-locate clear,wkd --locate-keys security@rincoin.tech
```

Then, in every case:

```sh
gpg --fingerprint FEE1ACA52C65FF3EBF31818CB5595E1752BC2A82
```

Different channels may serve byte-different copies of the same key. Compare fingerprints, not
file hashes.

## Verifying a download

Every release is published with a `SHA256SUMS.txt` covering all files and a detached signature
`SHA256SUMS.txt.asc`:

```sh
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

`gpg --verify` must report a good signature by the workflow's subkey `694E…438E`, with primary
key fingerprint `FEE1 ACA5 2C65 FF3E BF31 818C B559 5E17 52BC 2A82`. Release tags are signed by
the maintainer's subkey `ABB2…42CB` of the same key, so `git verify-tag v1.0.0-beta.2` checks
the source independently of the published binaries. If a signature does not verify, do not run the file, and please report it
to the address above.

### Android signing certificate

The Android app (application id `net.electrin.electrin`, from Electrin 1.0.0-beta.2 on) is
signed with this certificate:

| Certificate | SHA-256 digest |
|-------------|----------------|
| Electrin Android release key | `FD:8F:F6:32:56:E0:7E:58:AB:7D:F9:EC:FC:C5:74:DC:1E:D3:CE:C7:01:09:1D:9A:8D:8F:25:8F:DB:3B:27:EF` |

Check it with the Android SDK build tools:

```sh
apksigner verify --print-certs electrin-*-android-arm64-v8a.apk   # "certificate SHA-256 digest"
```

Electrin 4.7.1rc1 (application id `org.electrin.electrin`) was signed with a different
certificate (SHA-256 `6C:D0:8F:D7:27:D3:7A:E2:B3:6B:51:E9:66:00:3E:9F:F8:FE:D7:B7:DC:A9:02:AD:F5:EC:A4:13:50:D9:38:45`).
That key is retired: no later release is signed with it, and an APK signed with it that claims
to be a later version is not an Electrin release.

### Windows

The Windows binaries are not Authenticode-signed (Windows SmartScreen may warn on first start);
verify them through `SHA256SUMS.txt`.

## Upstream Electrum contacts (original project)

Electrin is forked from [Electrum](https://github.com/spesmilo/electrum).
If you believe a vulnerability also affects upstream Electrum, please
**also** report it to the original maintainers:

| Name        | Email                                  | GPG fingerprint                                   |
|-------------|----------------------------------------|---------------------------------------------------|
| ThomasV     | thomasv [AT] electrum [DOT] org        | 6694 D8DE 7BE8 EE56 31BE D950 2BD5 824B 7F94 70E6 |
| SomberNight | somber.night [AT] protonmail [DOT] com | 4AD6 4339 DFA0 5E20 B3F6 AD51 E7B7 48CD AF5E 5ED9 |

You can import a key by running `gpg --recv-keys "<fingerprint>"`. Upstream Electrum public
keys can also be found in the [Electrum git repository](https://github.com/spesmilo/electrum),
in the top-level `pubkeys` folder.


-------------------
| DEVELOPER MEMOS |
-------------------

## Release signing

Release builds are signed by the GitHub workflow `.github/workflows/build.yml` when a tag
`v<version>` is pushed; its header lists the secrets of the GitHub environment `release`
(the secret part of the workflow's OpenPGP subkey only, and the Android release keystore). A new
signing subkey, or a new Android certificate, must be published in this file, and the subkey in
the public key everywhere it is served, before a release is signed with it. The workflow's
subkey expires on 2028-11-29: extend it, or replace it in a release made before then.

## Signing the version announcement (for the in-app update checker)

The in-app update checker fetches a JSON document from `https://electrin.net/version`:

```json
{
    "version": "1.0.0",
    "openpgp_signature": "-----BEGIN PGP SIGNATURE----- ..."
}
```

The signature is a detached OpenPGP signature over the version string (no trailing newline) by
the release signing subkey. Electrin pins that key in `electrum/version_announcement.py`
(`RELEASE_KEYS`, the public-key packet and its fingerprint) and verifies the signature itself
(`electrum/openpgp.py`), without a key ring or key server. The release workflow writes the
signed `version.json`; by hand:

```bash
contrib/sign_version_announcement.sh 1.0.0 > version.json
```

Publish `version.json` as `src/content/version.json` of the electrin-web repository. A new
signing key must be added to `RELEASE_KEYS` in a release before announcements are signed with it.
