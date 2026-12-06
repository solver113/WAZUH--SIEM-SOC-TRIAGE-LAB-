
# Enterprise Wazuh SIEM Deployment & SOC Tier 1 Alert Triage Lab
**Author:** Peter Okonkwo | **Brand:** Solver Cybertech  
**GitHub:** [solver113](https://github.com/solver113)  
**LinkedIn:** [Peter Okonkwo](https://www.linkedin.com/in/peter-okonkwo-3b6610230)

---

## CORE COMPETENCY
**Key Practical Skills Demonstrated:**
- **SIEM Operations & Resource Tuning:** Deployed Wazuh v4.14.11 (`wazuh-indexer`, `wazuh-manager`, `filebeat`, `wazuh-dashboard`) on Ubuntu 24.04 LTS (`solver-siem`) and tuned the Indexer JVM heap (`-Xms1g` / `-Xmx1g`) to keep an 8 GB host stable under multi-VM load.
- **Endpoint Telemetry & Sysmon Engineering:** Enrolled Windows 11 Enterprise (`DESKTOP-MBALM6D`, Agent `001`) and configured `ossec.conf` to ship `Microsoft-Windows-Sysmon/Operational` event channel logs alongside CIS benchmark and vulnerability telemetry.
- **SOC Tier 1 Alert Triage & MITRE ATT&CK Mapping:** Investigated a 586-event Threat Hunting spike and triaged raw JSON alert payloads (Rule `92033`) mapped to `T1087` (Account Discovery) and `T1059.001` (PowerShell).

---

## Project Overview
This portfolio project demonstrates an end-to-end **SOC Tier 1** detection engineering and alert triage workflow built from scratch. It simulates how a security analyst monitors a Windows 11 Enterprise workstation (`DESKTOP-MBALM6D`), forwards high-fidelity **Sysmon** process telemetry into a centralized **Wazuh SIEM** (`192.168.245.181`), spots suspicious PowerShell and discovery activity during a telemetry spike, and inspects raw JSON forensic fields to separate true-positive simulation activity from benign administrative noise.

---

## Architecture & Lab Environment
- **Virtualization:** VMware Workstation on an 8 GB RAM host
- **SIEM & Log Pipeline:** Ubuntu 24.04 LTS (`solver-siem`, IP `192.168.245.181`) running Wazuh v4.14.11 (Indexer with `1g` JVM heap cap, Manager, Filebeat, and Dashboard)
- **Monitored Endpoint:** Windows 11 Enterprise (`DESKTOP-MBALM6D`, Build `10.0.26200.9874`, Agent ID `001`) with Wazuh Agent v4.14.11 and Sysmon operational logging
- **Network Scope:** Private Virtual Lab Network (`192.168.245.0/24`)

---

## Full Workflow & Deployment Documentation

### Phase 1: Endpoint Enrollment & SIEM Health Verification
- **Step 1 — Active Windows Agent & Posture Baseline:** Enrolled `DESKTOP-MBALM6D` (`ID: 001`) into `solver-siem` and verified live telemetry across System Inventory, MITRE ATT&CK top tactics, Vulnerability Detection, and the CIS Microsoft Windows 11 Enterprise Benchmark.  
  ![Active Windows Agent Overview](01-wazuh-agent-overview.png)

- **Step 2 — SIEM Stack Health & JVM Heap Optimization:** Verified all four core services (`wazuh-indexer`, `wazuh-manager`, `filebeat`, `wazuh-dashboard`) are `active` on `solver-siem` with `/etc/wazuh-indexer/jvm.options` capped at `-Xms1g` and `-Xmx1g` to prevent memory pressure on an 8 GB host.  
  ![SIEM Stack Health](02-siem-stack-health.png)

---

### Phase 2: Sysmon Log Forwarding Configuration
- **Step 3 — Windows Agent Event Channel Ingestion (`ossec.conf`):** Added `<location>Microsoft-Windows-Sysmon/Operational</location>` (`<log_format>eventchannel</log_format>`) to `C:\Program Files (x86)\ossec-agent\ossec.conf` and restarted `WazuhSvc` so Sysmon process-creation and file/event telemetry streams into Wazuh.  
  ![Sysmon Log Collection](03-sysmon-log-collection.png)

---

### Phase 3: Attack Simulation, JSON Triage & MITRE ATT&CK Mapping
- **Step 4 — Threat Hunting Spike & Alert Volume Analysis:** Executed controlled PowerShell execution and local account/group discovery tests on `DESKTOP-MBALM6D`, capturing **586 total events** (including **4 Level 12+ alerts**) and a clear telemetry spike across `sysmon`, `sysmon_eid1_detections`, and PowerShell rules.  
  ![Threat Hunting Events](04-threat-hunting-events.png)

- **Step 5 — Raw JSON Forensic Triage (Rule `92033`):** Expanded the JSON alert payload for **Rule `92033`** (*"Discovery activity spawned via powershell execution"*) under `Microsoft-Windows-Sysmon`, confirming MITRE ATT&CK techniques **`T1087`** (*Account Discovery*) and **`T1059.001`** (*PowerShell*) across *Discovery* and *Execution* tactics.  
  ![Alert Forensic Triage](05-alert-forensic-triage.png)

- **Step 6 — MITRE ATT&CK Framework Mapping:** Reviewed endpoint detections mapped across MITRE ATT&CK tactics and techniques to validate end-to-end visibility from raw host events to structured threat framework reporting.  
  ![MITRE ATT&CK Mapping](06-mitre-attack-mapping.png)

---

## SOC Tier 1 Analysis & Triage Concepts Applied
- **True-Positive Validation vs. Noise:** Correlated Sysmon `Microsoft-Windows-Sysmon` provider events and rule groups (`sysmon`, `sysmon_eid1_detections`, `windows`) with simulated PowerShell and discovery commands rather than treating every alert at face value.
- **Process Lineage & Command-Line Inspection:** Checked parent-child execution context and command-line arguments to determine whether PowerShell discovery (`T1087` + `T1059.001`) came from an authorized admin or an unauthorized script/user session.
- **False-Positive Tuning & Infrastructure Resilience:** Identified how routine administrative enumeration can be baselined safely while keeping Wazuh Indexer memory bounded (`1g` heap) on a resource-constrained lab host.

---

**Author:** Peter Okonkwo  
**Lead Engineer & Founder, Solver Cybertech**  
**GitHub:** [https://github.com/solver113](https://github.com/solver113)  
**LinkedIn:** [https://www.linkedin.com/in/peter-okonkwo-3b6610230](https://www.linkedin.com/in/peter-okonkwo-3b6610230)
