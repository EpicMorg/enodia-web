---
title: Ubuntu
description: Configuring enodia to probe Ubuntu via SSH.
---

Uses the same SSH mechanism, credentials, and host key verification as
the [SSH-based OS identification](/en/configuration/products/ssh-os-probes/)
family, but — since 1.1.1 — is no longer part of the shared
`osReleaseFamilyProbe` mechanism that page describes; see below.

```yaml
targets:
  - id: ubuntu-host
    product: ubuntu
    address: host.example.com
    credentials: linux-host-ssh
```

## Its own probe, not the shared os-release one, since 1.1.1

Ubuntu's `/etc/os-release` `VERSION_ID` deliberately never changes after
a release ships — confirmed live (`14.04` through `24.10`): a fully
patched `22.04` host, several point releases and new install media in,
still reports `VERSION_ID="22.04"`, not `22.04.5`. The point release
exists only in the same file's `VERSION` field (`VERSION="22.04.5 LTS
(Jammy Jellyfish)"`), and only for an LTS release that's shipped more
than one — a non-LTS release's `VERSION` carries no extra segment at all
(confirmed live: `VERSION="24.10 (Oracular Oriole)"`, matching
`VERSION_ID` exactly). This probe prefers `VERSION`'s number over
`VERSION_ID` whenever it's strictly more precise and shares the same
major.minor prefix — no second file to read, unlike
[Debian](/en/configuration/products/debian/)'s fix for the same
underlying gap, since the precision is already in the same file, just a
different field. Every other product in the shared os-release family
was audited the same way; none of the rest have this gap.

Verified live against `ubuntu:24.04`: `ID=ubuntu`, `VERSION_ID="24.04"`.

## Recorded fields

- `version` — the precise point release when `VERSION` has one, e.g.
  `22.04.5`; otherwise the bare `VERSION_ID`
- `extra.codename` — os-release `VERSION_CODENAME`
- `extra.kernelRelease`, `extra.arch`, `extra.kernelVersion` — `uname -r`,
  `-m`, `-v`
- `packages` — installed binary packages and their versions (see below)
- `extra.hostKeyVerified`

## CVE correlation

Matched **per installed package** against Canonical's OVAL for the host's release (`com.ubuntu.<codename>.usn.oval.xml.bz2`, in `cve.oval.path`), not by release. The probe also lists the installed binary packages (`dpkg-query`) and reads `uname -r`/`-m`/`-v` in the same SSH round trip — stored as the observation's `packages`, and `extra.kernelRelease`, `extra.arch`, `extra.kernelVersion`. The running kernel's version is completed from `uname -v`'s upload number, so a kernel carrying the fix isn't misread as still missing it; kernel findings are named `kernel <flavour> (<uname -r>)`. Only CVEs with a fix newer than what's installed are reported, one finding per package, linked to its USN. Fixes published only for Ubuntu Pro are [marked as such](/en/cve/#fixes-that-need-ubuntu-pro). Packages from [third-party repositories](/en/cve/#third-party-packages) are reported as not covered instead. See [CVE correlation](/en/cve/#package-level-cves-for-linux-distributions).

## Lifecycle resolver

`endoflife:ubuntu` — unchanged.
