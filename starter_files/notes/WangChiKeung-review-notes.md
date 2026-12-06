# Gerald's IoT Rebuild & Prototype Review

## 1. Executive Summary & Sections Checked
- Checked the report sections against the local Node-RED flow and test results, specifically reviewing **Data Flow**, **Results**, and **Limitations**.
- Confirmed that local prototype test cases (G1 to G4) execute correctly and align with the expected MQTT message captures.

## 2. Test Observations & Verification
- **Test G1 & G2 (Version 1):** Confirmed V1 displays records without content validation; altered payloads (`"Waiver DENIED"`) pass through without system alerts.
- **Test G3 & G4 (Version 2):** Verified that Version 2 compares checksums and successfully handles a prepared checksum mismatch, resulting in the expected alert message: `"INTEGRITY ALERT: Tampering detected!"`.

## 3. Limitations & Security Notes
- V2 detected the prepared mismatch. It does not prove who sent the record or stop repeated messages. Changed data can still be accepted if its checksum is recalculated.
