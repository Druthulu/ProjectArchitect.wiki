# Security

Every PA3 release since 3.36.2 is **signed** and **scanned** before it is published. Since 3.36.8, PA3's updater
checks both for itself instead of taking the developer's word: the signature, that the scanned archive is exactly the
code it installs, and that the public repository's own workflow found VirusTotal's report on it clean.

## Signed releases

A release is a git tag (`v3.36.2` and on) signed with the developer's SSH key. PA3's own code pins the two public keys
below, and an install or update takes only the newest release tag whose signature verifies against them:

- It never falls back to an older tag. If the newest one fails, the update is refused loudly, with the reinstall step.
- It never takes the tip of `main`. The public `main` also carries the weekly bench's result commits, which are not
  releases.
- It fetches only from this repository. The address is fixed in the code, and a copy whose `origin` points anywhere
  else is refused.

| Key | Fingerprint |
|---|---|
| `pa3-release` | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` |
| `pa3-release-backup` | `SHA256:l+X31UMzylfP/yAI2HCN1FcHgK5cC555dXhbsIvk/n4` |

## Scanned releases

Before signing, a zip of the exact release commit is uploaded to [VirusTotal](https://www.virustotal.com). Any
engine's malicious or suspicious verdict blocks the release. The signed tag's message carries the archive's SHA-256
and the link to its report, so the signature covers both. Since 3.36.8 the archive is an uncompressed zip (`git
archive -0`), so any git rebuilds the same bytes from the tag.

## What the updater checks (3.36.8)

An update takes the newest release tag only when all of these hold; otherwise it stays on the release it has:

1. **The signature.** The tag verifies against the two pinned keys above.
2. **The archive.** The updater rebuilds the uncompressed zip from the tag it fetched and requires the SHA-256 in the
   signed tag. So the VirusTotal report the tag links is a report on exactly the code being installed.
3. **The public scan.** On every release tag, this repository's [tests workflow](https://github.com/Druthulu/ProjectArchitect/actions/workflows/tests.yml)
   runs a job named **release scan**: it checks the signature against the pinned keys alone, rebuilds the archive to
   the signed hash, and reads VirusTotal's report on it (the workflow's key is a repository secret). The updater asks
   GitHub's public API whether that job passed for the tag's exact commit, and waits until it has. A job that ran and
   failed refuses the release. The workflow's code is public in the same commit, so anyone can read what passing
   means, and its result is the VirusTotal badge on the README and an entry in the [test report](https://druthulu.github.io/ProjectArchitect/).
4. **Optionally, VirusTotal itself.** With your own free VirusTotal API key in the environment variable
   `PA3_VIRUSTOTAL_API_KEY`, the updater also reads the report directly and refuses unless no engine flags it.
   (VirusTotal answers scripts only with a key: its public page loads the report behind a CAPTCHA.)

A release the developer overrides as a checked false positive passes only with the override and its reason in the
signed tag, and the badge then says "override", not "clean". The developer's own machines, where a release is signed
before it is pushed, skip only the wait for the public scan.

Every release so far has had no detections. VirusTotal's behaviour tab still lists notes from its sandbox and Sigma
rules: PowerShell started hidden or with the execution policy bypassed (the Windows notifications and the launcher),
`python -c` in the install scripts, process listings. These come from what any Claude Code mod with hooks and
notifications does, and they are notes, not detections.

## Check a release yourself

You need git 2.34 or newer and `ssh-keygen` (Git for Windows ships one).

```sh
git clone https://github.com/Druthulu/ProjectArchitect.git && cd ProjectArchitect
printf '%s\n' \
  'pa3-release namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPvk09HXeggKOeXKVN0gj/I6G0K6t+RCD+yXCg9pAR/0' \
  'pa3-release-backup namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILQUZW22ekIosSu6959vYhJ4BfhK9Vah53xxML0pe292' \
  > ../pa3-signers
git -c gpg.ssh.allowedSignersFile=../pa3-signers verify-tag v3.36.12  # Good "git" signature for pa3-release ...
git cat-file tag v3.36.12                                             # the archive-sha256 and virustotal lines
TZ=UTC0 git -c core.autocrlf=false archive --format=zip -0 --prefix=ProjectArchitect-3.36.12/ v3.36.12 | sha256sum   # the same SHA-256
```

The archive's hash reproduces from the tag, so the VirusTotal report is of exactly the code the tag names. `TZ=UTC0`
matters: a zip stores its file times in local time. Releases 3.36.2 to 3.36.7 were scanned as a compressed zip in
Mountain time (leave out `-0`, use `TZ=MST7MDT`); 3.36.8 as an uncompressed zip in Mountain time.

## Releases

This table is rebuilt from the signed tags with each release's wiki.

<!-- releases: written by publish.py security-page from the signed release tags -->
| Release | Signed | Key | Archive SHA-256 | VirusTotal |
|---|---|---|---|---|
| v3.36.12 | 2026-12-06 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `d494dd9f12d3941790df8afb288b4e7a41a066cb9e802cd9c560a6152f4a9fa4` | [clean (0/65)](https://www.virustotal.com/gui/file/d494dd9f12d3941790df8afb288b4e7a41a066cb9e802cd9c560a6152f4a9fa4) |
| v3.36.11 | 2026-12-06 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `aaf2bbc9d55834e966c42b60d332bbea75da2a53cac90fb54b834ec71f4cd524` | [clean (0/64)](https://www.virustotal.com/gui/file/aaf2bbc9d55834e966c42b60d332bbea75da2a53cac90fb54b834ec71f4cd524) |
| v3.36.10 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `ab9e6e1dfbc21ace927dd4ee3316206c85dfe25f91a000303a69cd9b452ba479` | [clean (0/65)](https://www.virustotal.com/gui/file/ab9e6e1dfbc21ace927dd4ee3316206c85dfe25f91a000303a69cd9b452ba479) |
| v3.36.9 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `dd4dee9fbed22a19c682ab27b167a97db466c39e0c1cf1637b86d163208e0013` | [clean (0/65)](https://www.virustotal.com/gui/file/dd4dee9fbed22a19c682ab27b167a97db466c39e0c1cf1637b86d163208e0013) |
| v3.36.8 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `f54584658ba9780291f3ada08a3ed0c1e0873a162d2f426d71a2de9f6f0a8719` | [clean (0/64)](https://www.virustotal.com/gui/file/f54584658ba9780291f3ada08a3ed0c1e0873a162d2f426d71a2de9f6f0a8719) |
| v3.36.7 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `46e6ee36e608928a1a43b086d209b2c96ac05f7af567ee8d25266264339bf4ab` | [clean (0/64)](https://www.virustotal.com/gui/file/46e6ee36e608928a1a43b086d209b2c96ac05f7af567ee8d25266264339bf4ab) |
| v3.36.6 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `de30041220ddc9541bfe99d55e9043a8bfc9983d1433b0222e9adb0a5aa87f2f` | [clean (0/65)](https://www.virustotal.com/gui/file/de30041220ddc9541bfe99d55e9043a8bfc9983d1433b0222e9adb0a5aa87f2f) |
| v3.36.5 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `bf7967530c29d514699dacfe0f96f5644511fdeea2aea252fe278431ca07ee21` | [clean (0/63)](https://www.virustotal.com/gui/file/bf7967530c29d514699dacfe0f96f5644511fdeea2aea252fe278431ca07ee21) |
| v3.36.4 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `9bde5926581c27a957cda14382d9bb4e7fd82e4e40ba740e915f7ef2a432ed36` | [clean (0/63)](https://www.virustotal.com/gui/file/9bde5926581c27a957cda14382d9bb4e7fd82e4e40ba740e915f7ef2a432ed36) |
| v3.36.3 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `300902bef0d7b2a4d3fa6a571a580dacddb1c24359f1ab619df5dfa40fcfe96f` | [clean (0/61)](https://www.virustotal.com/gui/file/300902bef0d7b2a4d3fa6a571a580dacddb1c24359f1ab619df5dfa40fcfe96f) |
| v3.36.2 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `7fb8818d62abc7f0ac7b1ed7ff2adaf7296b62efaff2e227e35069cce8c7aeaa` | [clean (0/65)](https://www.virustotal.com/gui/file/7fb8818d62abc7f0ac7b1ed7ff2adaf7296b62efaff2e227e35069cce8c7aeaa) |
<!-- /releases -->
