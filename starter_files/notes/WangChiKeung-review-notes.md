# IoT Rebuild & Prototype Review Notes

## 1. Executive Summary
Completed local Node-RED prototype tests (Cases G1 to G4) for the Arthur-IoT-Rebuild repository. All automated MQTT data flows, payload captures, and integrity verification mechanisms were successfully executed and verified locally.

## 2. Test Execution Overview
- **Test G1 (V1 Normal):** Transmitted standard payload successfully (`HKEX-001`, `"Waiver approved"`).
- **Test G2 (V1 Altered):** Confirmed Version 1 design lacks content validation; altered payload passed through without system warnings.
- **Test G3 (V2 Normal):** Verified signed payload under Version 2 correctly processed and validated through the verification block.
- **Test G4 (V2 Mismatch):** Triggered tamper detection successfully, generating the expected `"INTEGRITY ALERT: Tampering detected!"` warning.

## 3. Limitations & Security Notes
- Version 2 checksum/signature mechanism provides content integrity checks against modifications in transit, but does not inherently provide device authentication or protection against replay attacks without additional protocols.
