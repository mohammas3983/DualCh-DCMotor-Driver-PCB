<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="طراحی PCB درایور موتور DC دوکاناله" width="100%" />
  <br/><br/>
  <a href="#معماری-سخت‌افزار"><img alt="Altium" src="https://img.shields.io/badge/Altium%20Designer-PrjPcb-0ea5e9?style=for-the-badge" /></a>
  <a href="#تراشه‌های-کلیدی"><img alt="ICs" src="https://img.shields.io/badge/DRV8701%20%2B%20TPH11006NL-34d399?style=for-the-badge" /></a>
  <p><a href="README.md">English Documentation</a> | <strong>نسخه فارسی</strong></p>
</div>

---
## فهرست مطالب

- [خلاصه مدیریتی و بیان مسئله](#خلاصه-مدیریتی-و-بیان-مسئله)
- [معماری سخت‌افزار](#معماری-سخت‌افزار)
- [تراشه‌های کلیدی](#تراشه‌های-کلیدی)
- [خروجی ساخت و مونتاژ](#خروجی-ساخت-و-مونتاژ)
- [فهرست فایل‌ها (SHA-256)](#فهرست-فایل‌ها-sha-256)

## خلاصه مدیریتی و بیان مسئله

پروژه **DualCh-DCMotor-Driver-PCB** یک طراحی برد مدار چاپی در **Altium Designer** (`dualCH_DCMotor_DRV.PrjPcb`) برای راه‌اندازی دو کانال موتور DC است که به‌صورت سلسله‌مراتبی در چهار شیت شماتیک (`Wrap`، `power`، `control`، `drive`) طراحی شده است.

## معماری سخت‌افزار

<div align="center">
  <img src="docs/architecture.svg" alt="بلوک دیاگرام درایور موتور دوکاناله" width="100%" />
</div>

```mermaid
flowchart LR
    Wrap["Wrap.SchDoc (شیت اصلی)"] --> Power["power.SchDoc (MP1584 + SPX3819M)"]
    Wrap --> Control["control.SchDoc (منطق و PWM)"]
    Wrap --> Drive["drive.SchDoc (DRV8701 + TPH11006NL)"]
```

## تراشه‌های کلیدی

| قطعه | نقش و دیتاشیت | شیت شماتیک |
| :--- | :--- | :--- |
| **TI DRV8701** | گیت‌درایور موتور DC (`drv8701.pdf`) | `drive.SchDoc` |
| **Toshiba TPH11006NL,LQ** | ماسفت قدرت پل H (`TPH11006NL,LQ-TOSHIBA.pdf`) | `drive.SchDoc` |
| **MP1584** | رگولاتور کاهنده سوئیچینگ | `power.SchDoc` |
| **SPX3819M** | رگولاتور خطی LDO کم‌نویز | `power.SchDoc` |

## خروجی ساخت و مونتاژ

فایل `dualCH_DCMotor_DRV.PrjPcb` را در آلتیوم دیزاینر باز کرده و از طریق `Job1.OutJob` خروجی‌های گربر و BOM را دریافت کنید.

## فهرست فایل‌ها (SHA-256)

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

## مجوز و نویسنده

منتشرشده تحت [مجوز MIT](LICENSE).

**محمدصادق قاسمی** — مهندسی برق و کامپیوتر، دانشگاه صنعتی اصفهان (IUT) — [@mohammas3983](https://github.com/mohammas3983)

</div>
