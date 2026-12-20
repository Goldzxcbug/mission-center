# Container & Mobile SoC Hardware Compatibility (Unofficial Fork)

This repository is an unofficial fork of upstream Mission Center
(`https://gitlab.com/mission-center-devs/mission-center`), modified on 2026-12-20
under the terms of the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.

## Architecture & Upstream Merge Safety

- **Zero changes to Mission Center UI/frontend source files (`src/`) or protobuf schemas.**
- All container and mobile/ARM SoC hardware detection compatibility lives in the
  `subprojects/magpie` submodule (`https://github.com/Goldzxcbug/magpie`), isolated
  under `platform-linux/src/container_compat/` via minimal fallback-only hooks.
- See `subprojects/magpie/CONTAINER_COMPAT.md` for full details on CPU, Memory,
  KGSL GPU, Disks, Network, Battery, and NPU fallback support.
