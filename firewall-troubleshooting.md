# pfSense Firewall Troubleshooting

Two real issues encountered and resolved during lab work with a segmented pfSense environment. Each entry documents the reported symptom, diagnosis methodology, root cause, and resolution.

---

## Issue 1: Sales Cannot Reach Customer Service Segment

### Symptom
Users on the Sales network segment reported inability to connect to resources hosted on the Customer Service segment. Connectivity to other segments and to the internet was unaffected.

### Diagnosis Methodology

1. **Confirmed the symptom** — Attempted ping and application-layer connectivity from a Sales host to a Customer Service host. Both failed.
2. **Checked routing** — Verified that both segments had correct subnet definitions and that pfSense had routes for both. Routing table was correct.
3. **Reviewed firewall rules** — Navigated to pfSense → Firewall → Rules → Sales interface. Inspected existing rules.
4. **Identified the gap** — An explicit allow rule existed for Sales → Internet and Sales → Management, but no rule permitted Sales → Customer Service traffic. pfSense's default-deny behavior was silently dropping the traffic.
5. **Confirmed with packet capture** — Used pfSense's built-in packet capture on the Sales interface. Outbound packets from Sales hosts destined for Customer Service addresses were visible leaving the Sales segment but not arriving on the Customer Service interface — consistent with firewall drop.

### Root Cause
Missing inter-segment firewall rule. pfSense operates default-deny between interfaces; traffic between segments requires an explicit allow rule on the source interface. No such rule had been created for Sales → Customer Service.

### Resolution
Created a new allow rule on the Sales interface:
- **Source:** Sales subnet
- **Destination:** Customer Service subnet
- **Protocol:** Any (scoped to TCP/specific ports in production)
- **Action:** Pass
- **Logging:** Enabled

Connectivity confirmed immediately after rule was saved and applied.

### Lesson
Inter-VLAN traffic in pfSense is not implicitly permitted even when routing is configured. Every permitted traffic flow between segments requires an explicit rule on the originating interface. Default-deny is the correct security posture — the gap here was documentation and rule completeness, not a pfSense misconfiguration.

---

## Issue 2: HR Segment Has No Internet Access

### Symptom
Users on the HR network segment had full connectivity to internal resources but could not reach any external internet addresses. DNS resolution for internal names worked; external DNS queries failed or returned no results.

### Diagnosis Methodology

1. **Confirmed the symptom** — Attempted to browse to an external site from an HR host. Timed out. Pinged an external IP (bypassing DNS) — also timed out, ruling out DNS as the sole issue.
2. **Checked firewall rules** — Reviewed HR interface rules in pfSense. An allow rule for HR → Any existed. Firewall rules were not the bottleneck.
3. **Checked NAT** — Verified outbound NAT rules. HR subnet was included in the NAT policy.
4. **Inspected gateway configuration** — Navigated to System → Routing → Gateways. Identified that the HR segment had been assigned an incorrect default gateway — the IP of an internal management interface rather than the WAN gateway.
5. **Confirmed with traceroute** — Ran traceroute from an HR host. First hop resolved to the internal management interface address, then stopped — consistent with traffic being routed internally instead of toward the WAN.

### Root Cause
Misconfigured default gateway on the HR interface. The gateway assignment was pointing HR traffic to an internal interface rather than the WAN-facing gateway. Traffic was routing internally and never reaching the internet uplink.

### Resolution
Updated the HR interface gateway assignment to the correct WAN gateway. Applied changes. Tested connectivity — HR hosts could immediately reach external addresses.

### Lesson
Firewall rules control what traffic is permitted; gateway configuration controls where permitted traffic goes. Both must be correct for end-to-end connectivity. When troubleshooting outbound connectivity failures, check the routing path (gateway assignment, NAT) independently of the firewall rule set. Symptoms that look like firewall blocks are sometimes routing misconfigurations.
