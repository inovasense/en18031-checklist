# EN 18031 Pre-Certification Checklist

> Pre-certification hardware and documentation checklist for the RED Delegated Act (EU 2022/30) — mandatory from **August 1, 2025** for all internet-connected radio equipment in the EU.

📖 **Full technical breakdown:** [RED Delegated Act & EN 18031 — What It Actually Requires in Hardware](https://inovasense.com/en/insights/red-delegated-act-en-18031)

---

## Who This Is For

Embedded hardware engineers and product managers preparing for EN 18031 conformity assessment. The RED Delegated Act activates Articles 3.3(d), (e), and (f) of the Radio Equipment Directive — separate from the standard RED certificate most products already have.

---

## EN 18031-1 — Network Protection (Art. 3.3(d))

Mandatory for all internet-connected radio equipment.

**Hardware:**
- [ ] Secure Boot implemented with hardware root of trust — ROM-resident bootloader strongly recommended; software-based implementations require robust justification in the Technical File
- [ ] eFuse/OTP bits burned and verified in manufacturing
- [ ] No open network interfaces by default (telnet, unprotected MQTT, open debug ports)
- [ ] Firmware update mechanism verified — only signed updates accepted

**Best practices (beyond minimum compliance):**
- [ ] Rate-limited reconnection logic to prevent network disruption on repeated failures
- [ ] Debug interfaces disabled or credential-protected in production builds

**Documentation:**
- [ ] Secure Boot implementation documented in Technical File with threat model
- [ ] Network interface inventory with default-closed justification
- [ ] Test evidence for firmware signature verification

---

## EN 18031-2 — Privacy Protection (Art. 3.3(e))

Applicable if device processes, stores, or transmits personal, traffic, or location data.

**Hardware:**
- [ ] Secure Storage Mechanism (SSM) implemented for cryptographic keys
  - Hardware options: TrustZone + key service, Secure Element (ATECC608B / STSAFE-A / SE050), OTP/eFuse-based storage
  - Software-based SSM: permitted but requires extensive Technical File justification demonstrating equivalent security
- [ ] No plaintext keys accessible from application context
- [ ] No universal default passwords — unique per device or forced first-use change
- [ ] Flash encryption enabled if using software-layer key protection
- [ ] Children's device requirements reviewed if applicable

**Documentation:**
- [ ] SSM implementation described with justification for technology choice
- [ ] Per-device credential provisioning process documented
- [ ] Data minimization architecture documented

---

## EN 18031-3 — Fraud Prevention (Art. 3.3(f))

Applicable **only** if device handles financial transactions or monetary value.

**Hardware:**
- [ ] Secure Boot with hardware root of trust (digital signature alone insufficient without hardware trust anchor)
- [ ] Anti-replay protection implemented
- [ ] Hardware-isolated payment interface verified

**Documentation:**
- [ ] Verification chain documented from silicon root of trust to application
- [ ] Anti-replay mechanism described

---

## Silicon Decision Matrix

| Requirement | Hardware path |
|---|---|
| Secure Boot (HW root of trust) | ROM bootloader + eFuse/OTP: STM32U5, nRF5340, ESP32-S3, STM32H5 |
| Key storage SSM | TrustZone (Cortex-M33+), Secure Element, or OTP-backed key derivation |
| Anti-rollback | HW-enforced version counter: nRF9160, STM32H5, ESP32-S3, STM32WBA |
| Per-device credentials | eFuse or SE provisioning at manufacturing |

> ⚠️ **STM32F4 / STM32F7** (Cortex-M4/M7, no TrustZone) — limited Secure Boot support. Hardware gap may require board revision for full EN 18031-1 compliance.

---

## Conformity Assessment Path

| Scenario | Assessment required |
|---|---|
| Standard product, all EN 18031 clauses met | Self-declaration (Module A) |
| Password-bypass mechanism present | Notified Body required |
| Children's device with parental controls | Notified Body required |
| Payment device (EN 18031-3) | Notified Body required |

---

## References

- [RED Delegated Act (EU 2022/30)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32022R0030) — EUR-Lex
- [Full technical guide with silicon comparison](https://inovasense.com/en/insights/red-delegated-act-en-18031) — Inovasense

---

## About

Maintained by [Inovasense](https://inovasense.com) — embedded hardware design and EU compliance engineering (CRA, RED, CE marking, LVD).

*Contributions and corrections welcome via Issues.*
