# Kestrel fork: browser hint patch

This is a fork of Zen Browser used for one thing: carrying and checking the
Firefox per-task scheduling hint patch Kestrel's kernel ABI defines.

Zen is a Firefox overlay — this repository holds the overlay and a `surfer`
config that fetches the Firefox base (`surfer.json` pins Firefox 158.0.1), not
the browser source. The hint is therefore applied as a patch to that base,
[`kestrel/firefox-kestrel-hint.patch`](kestrel/firefox-kestrel-hint.patch).

- `scx_kestrel` classifies tasks by a per-task hint the kernel stores on them
  (`sched_attr::sched_ext_hint`, `SCHED_FLAG_KESTREL_HINT`).
- The content process hints itself from
  `ContentChild::RecvNotifyProcessPriorityChanged`, which already runs there
  with the foreground/background decision: hint 3 for foreground, 4 for
  background. It adds `dom/ipc/kestrel/KestrelHint.h`, a header-only helper
  that fails harmlessly on a stock kernel.
- The chrome/parent process is deliberately left unhinted; the broker's cgroup
  classification is the right lever for it. See
  [`kestrel/README.md`](kestrel/README.md) for what the patch covers and why.

`.github/workflows/kestrel-patch-check.yml` proves the patch still applies to the
pinned base, and `kestrel/scripts/check-kestrel-abi.py` in the payload proves the
constants in the patch still match `linux-kestrel`.

The distribution currently installs the AUR `zen-browser-bin` package, so the
shipped browser is upstream Zen; this fork is where the hinted build's patch is
maintained. A Kestrel-owned copy of the same patch is committed on the
`kestrel/hint` branch of [`kestrel-distro/firefox`](https://github.com/kestrel-distro/firefox).

## Updating the patch

Regenerate it against the Firefox tag `surfer.json` pins, keep the constants in
step with the kernel ABI, and let the apply check and the ABI check decide
whether it still lands.

Upstream Zen Browser README follows.

---

<!--
   - This Source Code Form is subject to the terms of the Mozilla Public
   - License, v. 2.0. If a copy of the MPL was not distributed with this
   - file, You can obtain one at http://mozilla.org/MPL/2.0/.
   -->
<!-- TODO: Get a job -->
<img src="./docs/assets/zen-dark.svg" width="100px" align="left">

### `Zen Browser`

[![Downloads](https://img.shields.io/github/downloads/zen-browser/desktop/total.svg)](https://github.com/zen-browser/desktop/releases)
[![Crowdin](https://badges.crowdin.net/zen-browser/localized.svg)](https://crowdin.com/project/zen-browser)
[![Zen Release builds](https://github.com/zen-browser/desktop/actions/workflows/build.yml/badge.svg?branch=stable)](https://github.com/zen-browser/desktop/actions/workflows/build.yml)

Zen is a firefox-based browser with the aim of pushing your productivity to a new level!

<div flex="true">
  <a href="https://zen-browser.app/download">
    Download
  </a>
  •
  <a href="https://zen-browser.app">
    Website
  </a>
  •
  <a href="https://docs.zen-browser.app">
    Documentation
  </a>
  •
  <a href="https://zen-browser.app/release-notes/latest">
    Release Notes
  </a>
</div>

### Firefox Versions

- [`Release`](https://zen-browser.app/download) - Is currently built using Firefox version `158.0`!
- [`Twilight`](https://zen-browser.app/download?twilight) - Is currently built using Firefox version `RC 158.0`!

### Contributing

If you'd like to report a bug, please do so on our [GitHub Issues page](https://github.com/zen-browser/desktop/issues/) and for feature requests, you can use [GitHub Discussions](https://github.com/zen-browser/desktop/discussions).

Zen is an open-source project, and we welcome contributions from the community! Please take a look at the [contribution guidelines](./docs/contribute.md) before getting started!

#### Partners

Thanks to all the partners of Zen for their support and contributions:

<a href="https://blacksmith.sh">
  <img src="./docs/assets/blacksmith-yellow.png" width="350px"/>
</a>
