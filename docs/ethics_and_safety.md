# Ethics, Privacy, and Sensory Safety

**HASD (Help ASD)** is built around a strict rule: assistive hardware for children must prioritize safety, calm regulation, and privacy over feature bloat.

## 1. Non-Medical Scope
* HASD is an assistive and training aid; it does **not** diagnose autism spectrum disorder (ASD) or replace speech-language pathologists (SLPs), clinicians, or caregivers.
* Clinical parameters (such as prompt fading thresholds) should be reviewed with a qualified specialist.

## 2. Privacy & Local-First Data
* **No continuous ambient audio recording:** Speech/interaction modules should avoid storing raw room audio by default.
* **Local-first storage:** Profiles and session summaries (`slp_protocol`) are designed to work locally via NVS/BLE/local network without mandatory cloud uploads.
* **Pseudonymous identifiers:** Avoid embedding real names or sensitive personal data inside exported JSON logs.

## 3. Sensory Safety Limits
* **Visuals:** Matte neutral enclosure on the child-facing side; low-glare monochrome rear display protected by polycarbonate.
* **Audio & Haptics:** Configurable volume caps, no jarring alarm tones, and predictable cooldowns to avoid sensory overload.
* **Physical Tamper Resistance:** Recessed rear control panel locked with a low-profile/security screw so curious handling does not expose wiring or battery cells.

## 4. Hardware & Thermal Hygiene
* Follow battery-management and enclosure-ventilation limits for ESP32 builds; never leave prototype cells unattended during charging.
