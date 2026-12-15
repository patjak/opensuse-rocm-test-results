# openSUSE ROCm Test Matrix

Automated validation suite for AMD ROCm across openSUSE distributions and GPUs.

📊 **[View Detailed Web Dashboard](https://patjak.github.io/opensuse-rocm-test-results/)** | 📜 **[Browse All Past Test Runs](https://patjak.github.io/opensuse-rocm-test-results/history/index.html)**

### Current Status Overview

#### OS: `leap-16.1-rocm-devel`

| # | GPU | GFX | ROCm | Status | Last Tested |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 51 | AMD Radeon Pro W5700 | `gfx1010` | `7.14.60850` | <span style="cursor: default;" title="FAIL">❌</span> | 2026-12-15 00:29 UTC |
| 48 | AMD Radeon RX 7900 XTX | `gfx1100` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:34 UTC |
| 51 | AMD Radeon RX 7800 XT | `gfx1101` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:27 UTC |
| 48 | Radeon RX 9070 / 9070 XT (Navi 48) | `gfx1201` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:32 UTC |

#### OS: `rocm-devel`

| # | GPU | GFX | ROCm | Status | Last Tested |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 51 | AMD Radeon Pro W5700 | `gfx1010` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:08 UTC |
| 48 | AMD Radeon RX 7900 XTX | `gfx1100` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:17 UTC |
| 51 | AMD Radeon RX 7800 XT | `gfx1101` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:08 UTC |
| 33 | AMD Radeon 890M | `gfx1150` | `7.2.53211` | <span style="cursor: default;" title="FAIL">❌</span> | 2026-11-30 08:24 UTC |
| 48 | Radeon RX 9070 / 9070 XT (Navi 48) | `gfx1201` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:17 UTC |

#### OS: `rocm-preview`

| # | GPU | GFX | ROCm | Status | Last Tested |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 51 | AMD Radeon Pro W5700 | `gfx1010` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:14 UTC |
| 48 | AMD Radeon RX 7900 XTX | `gfx1100` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:22 UTC |
| 51 | AMD Radeon RX 7800 XT | `gfx1101` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:14 UTC |
| 33 | AMD Radeon 890M | `gfx1150` | `7.14.60850` | <span style="cursor: default;" title="FAIL">❌</span> | 2026-11-30 08:30 UTC |
| 48 | Radeon RX 9070 / 9070 XT (Navi 48) | `gfx1201` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:22 UTC |

#### OS: `tumbleweed`

| # | GPU | GFX | ROCm | Status | Last Tested |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 51 | AMD Radeon Pro W5700 | `gfx1010` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:21 UTC |
| 48 | AMD Radeon RX 7900 XTX | `gfx1100` | `7.2.53211` | <span style="cursor: default;" title="FAIL">❌</span> | 2026-12-12 00:29 UTC |
| 51 | AMD Radeon RX 7800 XT | `gfx1101` | `7.14.60850` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-15 00:20 UTC |
| 33 | AMD Radeon 890M | `gfx1150` | `7.2.53211` | <span style="cursor: default;" title="PASS">✅</span> | 2026-11-30 08:36 UTC |
| 48 | Radeon RX 9070 / 9070 XT (Navi 48) | `gfx1201` | `7.2.53211` | <span style="cursor: default;" title="PASS">✅</span> | 2026-12-12 00:27 UTC |

---
*Updated automatically by `mama` test runner.*