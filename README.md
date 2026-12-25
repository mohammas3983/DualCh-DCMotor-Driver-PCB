<div align="center">
  <img src="docs/banner.svg" alt="Dual-Channel DC Motor Driver PCB" width="100%" />
  <br/><br/>
  <a href="#hardware-architecture"><img alt="Altium" src="https://img.shields.io/badge/Altium%20Designer-PrjPcb-0ea5e9?style=for-the-badge" /></a>
  <a href="#bill-of-materials--key-ics"><img alt="ICs" src="https://img.shields.io/badge/DRV8701%20%2B%20TPH11006NL-34d399?style=for-the-badge" /></a>
  <a href="#license--author"><img alt="License" src="https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---
## Table of Contents

- [Executive Summary & Problem Statement](#executive-summary--problem-statement)
- [Hardware Architecture](#hardware-architecture)
- [Bill of Materials & Key ICs](#bill-of-materials--key-ics)
- [Manufacturing & Output Jobs](#manufacturing--output-jobs)
- [File Inventory (SHA-256)](#file-inventory-sha-256)
- [License & Author](#license--author)

## Executive Summary & Problem Statement

**DualCh-DCMotor-Driver-PCB** is a multi-sheet Altium Designer hardware project (`dualCH_DCMotor_DRV.PrjPcb`) implementing a dual-channel brushed DC motor driver. The design separates top-level harness (`Wrap.SchDoc`), buck/LDO power regulation (`power.SchDoc`), logic/control (`control.SchDoc`), and high-current H-bridge gate driving (`drive.SchDoc`).

## Hardware Architecture

<div align="center">
  <img src="docs/architecture.svg" alt="Dual-Channel DC Motor Driver Block Diagram" width="100%" />
</div>

```mermaid
flowchart LR
    Wrap["Wrap.SchDoc (Top Sheet)"] --> Power["power.SchDoc (MP1584 + SPX3819M)"]
    Wrap --> Control["control.SchDoc (Logic / PWM)"]
    Wrap --> Drive["drive.SchDoc (2x DRV8701 + TPH11006NL)"]
    Power --> Control
    Power --> Drive
    Control --> Drive
```

## Bill of Materials & Key ICs

| Component | Datasheet / Role | Schematic Sheet |
| :--- | :--- | :--- |
| **TI DRV8701** | `drv8701.pdf` — Brushed DC Motor Gate Driver | `drive.SchDoc` |
| **Toshiba TPH11006NL,LQ** | `TPH11006NL,LQ-TOSHIBA.pdf` — Power N-Channel MOSFET | `drive.SchDoc` |
| **MP1584** | `MP1584-Module-(Adjust)-Buy-From-Alibaba.pdf` — Step-Down Buck Stage | `power.SchDoc` |
| **SPX3819M** | `SPX3819M.pdf` — Low-Noise LDO Regulator | `power.SchDoc` |

## Manufacturing & Output Jobs

- Open `dualCH_DCMotor_DRV.PrjPcb` in **Altium Designer**.
- Inspect `PCB.PcbDoc` (and `PCB_test.PcbDoc`) and `dualCH_DCMotor_DRV.BomDoc`.
- Run `Job1.OutJob` to generate Gerber, NC Drill, and BOM fabrication outputs.

## File Inventory (SHA-256)

| File | Size (Bytes) | SHA-256 (8-char) |
| :--- | ---: | :---: |
| `.gitignore` | 600 | `33088d94` |
| `control.SchDoc` | 347,648 | `34715d4f` |
| `docs/architecture.svg` | 3,676 | `ec9752c1` |
| `docs/banner.svg` | 3,238 | `26819da9` |
| `drive.SchDoc` | 158,720 | `ee53321b` |
| `drv8701.pdf` | 2,282,531 | `8f211bc6` |
| `dualCH_DCMotor_DRV.BomDoc` | 29,206 | `d87c4658` |
| `dualCH_DCMotor_DRV.PrjPcb` | 32,969 | `358b7e26` |
| `dualCH_DCMotor_DRV.PrjPcbStructure` | 1,114 | `875eeb90` |
| `Job1.OutJob` | 5,556 | `5a636290` |
| `LICENSE` | 1,116 | `e2ac7042` |
| `MP1584-Module-(Adjust)-Buy-From-Alibaba.pdf` | 390,669 | `0ad8de07` |
| `PCB.PcbDoc` | 4,333,568 | `ab9632bf` |
| `PCB_test.PcbDoc` | 4,021,248 | `41bad798` |
| `power.SchDoc` | 142,336 | `5a11d4ca` |
| `SPX3819M.pdf` | 1,203,718 | `878b3c7e` |
| `TPH11006NL,LQ-TOSHIBA.pdf` | 242,014 | `d3a4be39` |
| `Wrap.SchDoc` | 67,584 | `2d3c103b` |

---

## License & Author

Licensed under the [MIT License](LICENSE).

**MohammadSadegh Ghasemi** — Electrical & Computer Engineering, Isfahan University of Technology (IUT) — [@mohammas3983](https://github.com/mohammas3983)
