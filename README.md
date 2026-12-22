# HASD (Help ASD)

**Open-source ESP32 assistive device & adaptive sensory trainer for children with ASD and language delay.**

> Designed with clinical grounding, strict sensory-safety constraints, and a tamper-resistant physical architecture for home and speech-language pathology (SLP) use.

---

## 🎯 Core Architecture
* **Front (Child Interface):** Tactile, matte neutral enclosure with soft sage/dusty-blue accents (avoiding high-saturation colors that trigger sensory overload). No distracting front screen.
* **Rear (Parent/SLP Control Panel):** Recessed, screw-locked sliding cover housing a low-glare monochrome OLED/LCD screen protected by polycarbonate.
* **Core Hardware:** ESP32 microcontroller supporting local BLE/Wi-Fi sync, NVS profile storage, and a two-stage adaptive loop (**Calm Gate** & **Graduated Speech Trainer**).
* **Companion Sync:** Structured JSON protocol (`slp_protocol` & `child_profile`) allowing SLPs and parents to customize targets, monitor latency/mastery, and export logs without interrupting the child's routine.

---

## 🚫 Non-Goals (Scope & Ethics)
To maintain clinical and ethical integrity, **HASD does NOT**:
* Replace professional medical diagnosis or speech-language therapy.
* Continuously record ambient room audio (logs contain session metrics only).
* Depend on mandatory cloud services (local-first architecture for child privacy).

---

## 🧠 Open Design Questions (RFCs Wanted)
We welcome input from Embedded Engineers, CAD/3D Designers, and SLPs on the following trade-offs:
1. **`rfc(esp32)`:** Optimal BLE vs. local Wi-Fi power/latency trade-off for instant `CALM_MODE` triggering.
2. **`rfc(enclosure)`:** Tamper-resistant, recessed rear panel locking mechanism optimized for standard FDM 3D printing.
3. **`rfc(clinical)`:** Anti-false-demotion rules for `prompt fading` when a child presses buttons playfully or exploratively.

---

## 📂 Planned Repository Structure
* `firmware/` — ESP32 state machine, BLE/HTTP sync, and NVS fallback.
* `hardware/` — BOM, wiring notes, and 3D enclosure files (STEP/STL).
* `protocol/` — JSON schemas for SLP custom protocols and session summaries.
* `docs/` — Sensory design guidelines, ethics, and safety limits.

---

## 📄 License
Code and firmware are licensed under the **MIT License**.
