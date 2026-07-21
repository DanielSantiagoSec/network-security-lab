# IDS Analysis — Components, Detection Methods, and Architecture

This document covers IDS component identification and CIA triad mapping, a comparison of anomaly-based and signature-based detection, an IDS architecture design for a sample enterprise environment (MusketLabs), and hands-on experience with IDS and network analysis tools.

---

## IDS Component CIA Triad Mapping

Each IDS component serves a distinct role in protecting one or more CIA triad pillars.

| IDS Component | Function | CIA Triad Mapping |
|---------------|----------|-------------------|
| **Sensor / Agent** | Captures network or host traffic for analysis | Confidentiality — detects unauthorized access attempts |
| **Detection Engine** | Analyzes captured traffic against rules or baselines | Integrity — identifies anomalous or malicious modification attempts |
| **Signature Database** | Stores known attack patterns for matching | Confidentiality, Integrity — enables identification of known threats |
| **Alert Manager** | Generates and routes alerts on detection events | Availability — enables response before service disruption occurs |
| **Management Console** | Centralized visibility, rule management, reporting | All three — provides the operational layer for acting on IDS output |
| **Log Storage** | Retains event history for forensic and compliance use | Integrity, Confidentiality — supports post-incident investigation |

---

## Detection Methods: Anomaly-Based vs. Signature-Based

### Signature-Based Detection

Signature-based IDS compares observed traffic against a database of known attack patterns (signatures). When a match is found, an alert is generated.

**Strengths:**
- Low false positive rate for known threats
- Fast and computationally efficient
- Well-understood and widely deployed

**Weaknesses:**
- Cannot detect zero-day attacks or novel variants without a matching signature
- Requires continuous signature updates to remain effective
- Attackers can intentionally craft traffic to evade known signatures

**Best for:** Environments where rapid detection of known attack patterns is the priority; mature SOC environments with signature update processes in place.

### Anomaly-Based Detection

Anomaly-based IDS establishes a baseline of normal network behavior and alerts when observed traffic deviates from that baseline.

**Strengths:**
- Can detect previously unknown attacks and zero-days
- Does not require signature updates
- Useful for detecting insider threats and slow-burn reconnaissance

**Weaknesses:**
- Higher false positive rate, especially during baselining periods or during legitimate operational changes
- Baseline must be established during a clean period — if the network is already compromised during baselining, malicious activity becomes "normal"
- More computationally intensive than signature-based detection

**Best for:** Environments facing advanced persistent threats or zero-day risk; environments with stable, predictable traffic patterns where deviations are meaningful.

### Practical Approach
Most enterprise IDS deployments use both methods in combination. Signature-based detection handles the volume of known threats efficiently; anomaly-based detection provides coverage for novel or targeted attacks that signatures would miss.

---

## IDS Architecture Design: MusketLabs

**Environment:** MusketLabs is a mid-size organization with a corporate LAN, a DMZ hosting web-facing services, and a management network. The threat model includes external attackers targeting the DMZ, insider threats on the corporate LAN, and lateral movement between segments.

### Proposed Architecture

**Sensor Placement:**

| Location | Sensor Type | Rationale |
|----------|-------------|-----------|
| Internet-facing perimeter (outside firewall) | Network IDS (NIDS) | Captures all inbound traffic before firewall filtering; establishes full threat visibility |
| DMZ segment | NIDS (span port or tap) | Monitors web server and DMZ host traffic; detects exploitation attempts against public-facing services |
| Corporate LAN core switch | NIDS (span port) | Monitors east-west traffic between internal segments; detects lateral movement |
| Critical endpoints (file servers, AD) | Host IDS (HIDS) | Detects file system changes, privilege escalation, and anomalous process activity on high-value targets |

**Management and Alerting:**

- Centralized management console aggregates alerts from all sensors
- Alerts routed to SIEM for correlation with firewall and endpoint logs
- High-severity alerts trigger immediate SOC notification
- All IDS logs retained for minimum 90 days for forensic availability

**Detection Mode:**

- Signature-based detection enabled on all sensors with daily signature updates
- Anomaly-based detection enabled on corporate LAN sensor; baseline established over 30-day clean period
- Alert tuning performed monthly to reduce false positive fatigue

---

## Hands-On Tool Experience

### Snort
Used Snort as the primary NIDS in the lab environment. Configured and tested rule sets for detecting port scans, known exploit signatures, and protocol anomalies. Reviewed alert output in real time during simulated attack scenarios.

### Squert
Used Squert as the web-based front end for reviewing Snort alert data. Navigated event timelines, filtered by severity and source IP, and correlated multiple alerts to reconstruct attack sequences. Squert's summary view was useful for identifying high-frequency alert sources quickly.

### tcpdump
Used tcpdump for packet-level capture and analysis during both the firewall troubleshooting lab and IDS validation. Captured traffic on specific interfaces to confirm whether packets were reaching their destination, verify protocol behavior, and validate that IDS sensors were seeing expected traffic.

### Nmap
Used Nmap for network discovery and port scanning within the lab environment. Scans were used to inventory open ports on lab hosts and to generate IDS alert traffic for validation purposes. Nmap output was cross-referenced with IDS alerts to confirm that scanning activity was being detected as expected.
