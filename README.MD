<div align="center">

# IoT Projects Documentation

<!-- **Labschool Project** &nbsp;•&nbsp; **ToT Project** -->

</div>

## Daftar Isi

| Bagian | Project | Board |
| :-- | :-- | :-- |
| [Bagian A](#tot) | **ToT Project** | ESP8266 NodeMCU |
| &nbsp;&nbsp;↳ [A1](#a1-irrigation-system) | Irrigation System | ESP8266 NodeMCU |

<br><br><br>

---
---

<a id="tot"></a>

<div align="center">

# BAGIAN A: TOT PROJECT

</div>

---
---
---

## ESP8266 NodeMCU 30 pin Pin-Out

![Pinout ESP32 DevKit V1](https://github.com/NugrohoESBB/ToT-Bogor/blob/main/esp8266-nodemcu-pinout.jpg)

<br>

---

<a id="a1-irrigation-system"></a>

## A1. Irrigation System

**Run Website:** not available

### Schematic

![Wiring](https://github.com/NugrohoESBB/ToT-Bogor/blob/main/schematic.png)

### Documentation

#### Soil Moisture Sensor → ESP8266 NodeMCU

| PIN Soil | Type | Pin ESP8266 NodeMCU |
| :-- | :-- | :-- |
| `DATA` | Communication | `A0` |
| `GND` | Ground | `GND` |
| `VCC` | Power | `3.3V` |

#### Relay 1 Channel → ESP8266 NodeMCU

| PIN Relay | Type | Pin ESP8266 NodeMCU |
| :-- | :-- | :-- |
| `IN` | Communication | `D1 (GPIO5)` |
| `GND` | Ground | `GND` |
| `VCC` | Power | `5V` |

#### Water Pump & Battery → Relay 1 Channel

| PIN Water Pump & Battery | Type | Pin Relay & Battery |
| :-- | :-- | :-- |
| `VCC` | Power | `NO` |
| `VCC Battery` | Power | `COM` |
| `GND` | Ground | `GND Battery` |

<br><br>

---

<div align="center">

**NUBARA © Nugroho Eko S Batubara 2020 - 2026. All Rights Reserved.**

</div>

