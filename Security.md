# Security

Every PA3 release since 3.36.2 is **signed** and **scanned** before it is published, and PA3 installs and updates only
from releases that pass both.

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
and the link to its report, so the signature covers both.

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
git -c gpg.ssh.allowedSignersFile=../pa3-signers verify-tag v3.36.2   # Good "git" signature for pa3-release ...
git cat-file tag v3.36.2                                              # the archive-sha256 and virustotal lines
git archive --format=zip --prefix=ProjectArchitect-3.36.2/ v3.36.2 | sha256sum   # the same SHA-256
```

The archive's hash reproduces from the tag (checked with git 2.43 on Linux and 2.54 on Windows), so the VirusTotal
report is of exactly the code the tag names.

## Releases

This table is rebuilt from the signed tags with each release's wiki.

<!-- releases: written by publish.py security-page from the signed release tags -->
| Release | Signed | Key | Archive SHA-256 | VirusTotal |
|---|---|---|---|---|
| v3.36.7 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `46e6ee36e608928a1a43b086d209b2c96ac05f7af567ee8d25266264339bf4ab` | [clean (0/64)](https://www.virustotal.com/gui/file/46e6ee36e608928a1a43b086d209b2c96ac05f7af567ee8d25266264339bf4ab) |
| v3.36.6 | 2026-12-05 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `de30041220ddc9541bfe99d55e9043a8bfc9983d1433b0222e9adb0a5aa87f2f` | [clean (0/65)](https://www.virustotal.com/gui/file/de30041220ddc9541bfe99d55e9043a8bfc9983d1433b0222e9adb0a5aa87f2f) |
| v3.36.5 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `bf7967530c29d514699dacfe0f96f5644511fdeea2aea252fe278431ca07ee21` | [clean (0/63)](https://www.virustotal.com/gui/file/bf7967530c29d514699dacfe0f96f5644511fdeea2aea252fe278431ca07ee21) |
| v3.36.4 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `9bde5926581c27a957cda14382d9bb4e7fd82e4e40ba740e915f7ef2a432ed36` | [clean (0/63)](https://www.virustotal.com/gui/file/9bde5926581c27a957cda14382d9bb4e7fd82e4e40ba740e915f7ef2a432ed36) |
| v3.36.3 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `300902bef0d7b2a4d3fa6a571a580dacddb1c24359f1ab619df5dfa40fcfe96f` | [clean (0/61)](https://www.virustotal.com/gui/file/300902bef0d7b2a4d3fa6a571a580dacddb1c24359f1ab619df5dfa40fcfe96f) |
| v3.36.2 | 2026-12-04 | `SHA256:yPjVJsj44hWUmyat2yz7y14BzkL3I3O2QvapnfslM1M` (pa3-release) | `7fb8818d62abc7f0ac7b1ed7ff2adaf7296b62efaff2e227e35069cce8c7aeaa` | [clean (0/65)](https://www.virustotal.com/gui/file/7fb8818d62abc7f0ac7b1ed7ff2adaf7296b62efaff2e227e35069cce8c7aeaa) |
<!-- /releases -->
