# VAISR POSITION_APP → ATAK CoT Integration

**Project:** SPEC5 Copilot Nucleus Integration
**Platform:** Nucleus Meshtastic ATAK Bridge
**Environment:** Alpha & Bravo Nucleus Nodes
**Author:** SomeGuy-dev

---

# Executive Summary

This project extended the Nucleus Meshtastic ATAK bridge to support native Meshtastic `POSITION_APP` packets transmitted by a SPEC 5 Copilot, this module is what I call the Visual Airial Intelligence Surveillance Resonance (VAISR) node.

Prior to this work, the bridge only processed Meshtastic `ATAK_FORWARDER` packets. Although the VAISR Copilot successfully transmitted GPS updates across the LoRa mesh, those position reports were never displayed inside ATAK because they were transmitted as native Meshtastic position packets rather than ATAK-forwarded Cursor-on-Target (CoT) messages.

The implemented solution introduces a new receive path that converts native Meshtastic `POSITION_APP` packets into standard ATAK CoT events and injects those events into the existing multicast network.

The original ATAK forwarding functionality remains completely unchanged.

---

# Project Objectives

The primary goals of this effort were:

* Preserve all existing ATAK bridge functionality.
* Receive native Meshtastic `POSITION_APP` packets.
* Determine whether the Meshtastic API already decoded GPS information.
* Convert decoded position information into valid Cursor-on-Target XML.
* Inject generated CoT into the existing multicast network.
* Display VAISR inside ATAK without modifying VAISR firmware.
* Deploy identical functionality on both Alpha and Bravo.

---

# Original Bridge Architecture

Originally, the bridge only processed Meshtastic packets using:

```text
ATAK_FORWARDER
```

The receive path was essentially:

```text
LoRa
   │
   ▼
ATAK_FORWARDER
   │
Decompress TAKPacketV2
   │
Build CoT XML
   │
Inject to 239.2.3.1:6969
   │
ATAK
```

Any Meshtastic packet that was **not** `ATAK_FORWARDER` was ignored.

---

# Investigation

The first objective was determining what packet type VAISR actually transmitted.

Temporary debug logging was added to `cot_bridge.py` to capture:

* Port Number
* Payload Length
* Raw Payload
* Full Decoded Packet

Logging quickly demonstrated that VAISR never transmitted:

```text
ATAK_FORWARDER
```

Instead, every GPS update appeared as:

```text
POSITION_APP
```

This explained why the bridge ignored VAISR position reports.

---

# Packet Analysis

Additional debugging confirmed that the Meshtastic Python API had already decoded the GPS information.

Example decoded fields:

```text
position
 ├── latitude
 ├── longitude
 ├── altitudeHae
 ├── groundSpeed
 ├── groundTrack
 ├── PDOP
 ├── locationSource
 └── time
```

This eliminated the need to write a custom protobuf decoder.

The bridge could simply consume the already-decoded dictionary.

---

# Bridge Modification

A new receive handler was inserted immediately before the existing
`ATAK_FORWARDER` processing block.

The handler performs the following steps:

1. Detect VAISR node ID
2. Verify packet type is `POSITION_APP`
3. Read decoded GPS fields
4. Generate CoT XML
5. Inject CoT into existing multicast path

The original ATAK forwarding code was left untouched.

---

# Generated CoT Structure

The bridge generates a standard Cursor-on-Target (CoT) event using the decoded position information received from Meshtastic.

The example below illustrates the structure of the generated event. The `uid` and `callsign` reflect the current implementation, while the position and timestamp values are shown as placeholders.

```xml
<event version="2.0"
       uid="meshtastic-02eb8f10"
       type="a-f-G-U-C"
       how="m-g"
       time="<timestamp>"
       start="<timestamp>"
       stale="<timestamp>">

    <point
        lat="<latitude>"
        lon="<longitude>"
        hae="<altitude>"
        ce="10"
        le="10"/>

    <detail>
        <contact callsign="VAISR"/>
    </detail>

</event>
```

## Dynamically Generated Fields

The following values are populated from every incoming `POSITION_APP` packet:

* Latitude
* Longitude
* Altitude (HAE)
* Time
* Start Time
* Stale Time

## Static Fields

The current implementation intentionally uses:

| Field    | Value                 |
| -------- | --------------------- |
| UID      | `meshtastic-02eb8f10` |
| Callsign | `VAISR`               |
| Type     | `a-f-G-U-C`           |
| How      | `m-g`                 |
| CE       | `10`                  |
| LE       | `10`                  |

---

# Runtime Data Flow

```text
VAISR GPS
      │
      ▼
Meshtastic POSITION_APP
      │
      ▼
Meshtastic Python API
      │
decoded["position"]
      │
      ▼
latitude
longitude
altitudeHae
      │
      ▼
Generate CoT XML
      │
      ▼
Inject to Multicast
239.2.3.1:6969
      │
      ▼
ATAK Clients
```

---

# Validation

The implementation was validated at several layers.

## 1. Meshtastic Reception

Alpha and Bravo both reported:

```text
VAISR | portnum=POSITION_APP
```

confirming successful reception.

---

## 2. CoT Generation

The bridge successfully generated:

```text
VAISR -> CoT | <latitude>, <longitude> | HAE=<altitude> | 239.2.3.1:6969
```

confirming translation into Cursor-on-Target.

---

## 3. Multicast Verification

Traffic was verified using:

```bash
sudo tcpdump -lni br-lan -A \
'udp and dst host 239.2.3.1 and dst port 6969'
```

The generated CoT XML was visible on the multicast network.

---

## 4. ATAK Verification

An ATAK client connected to Bravo displayed the VAISR marker at the expected location.

The same modification was then deployed to Alpha with identical results.

---

# Final Architecture

```text
                     LoRa Mesh
                         │
             ┌───────────┴───────────┐
             │                       │
         Alpha Nucleus          Bravo Nucleus
             │                       │
      POSITION_APP RX         POSITION_APP RX
             │                       │
      POSITION → CoT         POSITION → CoT
             │                       │
      239.2.3.1:6969         239.2.3.1:6969
             │                       │
        ATAK Clients           ATAK Clients
```

Each Nucleus independently converts native Meshtastic position packets into local ATAK multicast traffic.

No CoT forwarding between Alpha and Bravo is required.

---

# Observed Update Performance

During testing, every successfully translated VAISR position update was logged.

## Observed Intervals

| Time Range          | Interval |
| ------------------- | -------: |
| 01:01:50 → 01:02:18 |     28 s |
| 01:02:18 → 01:02:52 |     34 s |
| 01:02:52 → 01:03:43 |     51 s |
| 01:03:43 → 01:04:00 |     17 s |
| 01:04:00 → 01:04:22 |     22 s |
| 01:04:22 → 01:04:42 |     20 s |
| 01:04:42 → 01:06:30 |    108 s |
| 01:06:30 → 01:06:54 |     24 s |
| 01:06:54 → 01:07:10 |     16 s |
| 01:07:10 → 01:07:25 |     15 s |
| 01:07:25 → 01:09:02 |     97 s |
| 01:09:02 → 01:09:34 |     32 s |

## Statistics

* **Measured intervals:** 12
* **Average interval:** **38.7 seconds**
* **Median interval:** **26 seconds**
* **Shortest interval:** **15 seconds**
* **Longest interval:** **108 seconds**

The majority of updates occurred within approximately **15–35 seconds**.

Two significantly longer intervals (97 seconds and 108 seconds) increased the overall average. As a result, the **median interval of 26 seconds** is likely the best representation of normal reporting behavior observed during testing.

---

# Benefits

The completed implementation provides several advantages:

* No firmware modifications required
* No protobuf decoding required
* Existing ATAK forwarding preserved
* Existing bridge architecture preserved
* Native Meshtastic compatibility maintained
* Independent operation on Alpha and Bravo
* Stable CoT UID prevents duplicate ATAK markers
* Easily extensible to additional Meshtastic nodes

---

# Future Improvements

Potential enhancements include:

* Support any Meshtastic `POSITION_APP` node automatically.
* Derive the ATAK callsign from Meshtastic node metadata.
* Include heading and speed within generated CoT.
* Support configurable CoT icon types.
* Add configuration options for mapping multiple Meshtastic nodes to ATAK identities.

---

# Conclusion

This project successfully demonstrated that native Meshtastic `POSITION_APP` packets can be translated into standard ATAK Cursor-on-Target events without requiring any modifications to the transmitting VAISR Copilot.

By leveraging the decoded position information already provided by the Meshtastic Python API, the bridge now generates live CoT events from incoming GPS data and injects them directly into the existing multicast infrastructure.

The implementation preserves the original ATAK forwarding pipeline while extending the bridge to support native Meshtastic position reporting. Deployment on both Alpha and Bravo confirmed identical operation, successful multicast injection, and accurate visualization of the VAISR device within ATAK.

The result is a lightweight, maintainable solution that integrates native Meshtastic GPS telemetry into the ATAK ecosystem while preserving compatibility with the existing Nucleus architecture.

## Current VAISR Position Filtering and ATAK Symbology

The current VAISR integration includes additional processing intended to improve ATAK visualization and reduce the effect of noisy GPS fixes.

### Native ATAK Air Symbol

VAISR is published using the CoT type:

```text
a-f-A-M-H-Q
