# Project 51: Home Lab Network Map

## Overview

This project documents the design of a segmented home server network built and operated by the author. The network supports home automation, a local AI and camera platform, filtered access for children, and remote access for family devices. All services are self-hosted on hardware owned by the operator.

Design priorities, in order: segmentation between trust levels, all inbound access via a Cloudflare Tunnel, an encrypted tunnel established outbound from the site through the Cloudflare network and terminated by the cloudflared connector on site, local operation that uses cloud services without depending on them, and controlled, auditable change.

The lab also hosts web applications and websites. Services that the family uses day to day, including the home dashboard, media, files, and the children's application platform, are published as web applications with normal URLs, so they are reached in a browser like any other site. Every one of them is reached through an encrypted tunnel or sits behind the authentication gate described in this document. Cloud services are used where they are useful, for example media, notifications, and the tunnel relays. The lab is not dependent on them: core functions run on site, and the one-button isolation control severs those connections without stopping the house. A URL makes a service easy to reach for its intended users. It does not make it open: no application in this lab is reachable from the internet without a tunnel connection or a login. All inbound access is via a Cloudflare Tunnel.

Child protection on the phones is provided by Guardian, a custom built Android application and companion web application for parents. Guardian is built on the foundation of KinderGuard. It monitors children's online activity and enforces restricted access on the device itself: which applications may be installed and run, which sites may be opened in its controlled browser, and how the device connects to the network. Guardian is the device layer of the link and access controls described in this document. The network layer, the VLAN firewall and DNS enforcement, operates independently of it, so protection does not depend on a single control.

## Compliance basis

This home lab was built to comply with, and to test the effectiveness of, the following laws, codes, and frameworks, applied to a residential environment:

**Laws and regulations**
- **COPPA, the Children's Online Privacy Protection Act (15 U.S.C. 6501-6506; 16 CFR Part 312).** Federal law governing collection of personal information from children under 13. The lab's no call home, cache clearing, and local processing controls exist so that children's data is not collected by vendors in the first place.
- **CIPA, the Children's Internet Protection Act (47 U.S.C. 254(h)).** Requires internet safety policies and technology that blocks or filters harmful content for minors. The kids segment allowlist, forced DNS filtering, and dual-layer link blocking implement this model in the home.
- **FERPA, the Family Educational Rights and Privacy Act (20 U.S.C. 1232g).** Protects student education records. School access from this network is restricted to approved destinations, and no school credential or record transits a vendor service under the lab's control.
- **Section 5 of the FTC Act and state data breach notification laws, including the Pennsylvania Breach of Personal Information Notification Act (73 P.S. 2301 et seq.).** Used as the standard for reasonable security practices and for breach readiness: monitoring, alerting, and the one-button isolation control.

**Frameworks and standards**
- **NIST Cybersecurity Framework (CSF) 2.0.** The Govern, Identify, Protect, Detect, Respond, and Recover functions structure the controls in this document.
- **NIST SP 800-53 Rev. 5.** Source of the control families applied here, in particular Access Control (AC), Audit and Accountability (AU), Configuration Management (CM), Identification and Authentication (IA), Incident Response (IR), System and Communications Protection (SC), and System and Information Integrity (SI).
- **NIST SP 800-171 Rev. 2, and CMMC.** Requirements for protecting controlled information, applied here to access limitation (3.1.1), audit review (3.3.1), and configuration control. The access review in this portfolio is written against 800-171.
- **NIST SP 800-207, Zero Trust Architecture.** No implicit trust by network location. Identity, device pinning, and per-segment policy replace perimeter trust.
- **NIST SP 800-61, Computer Security Incident Handling.** The response model behind the alerting tiers, the daily digest, and the narrow scope of automated response.
- **CIS Critical Security Controls v8.** Applied in particular to inventory of assets (Control 1), secure configuration (Control 4), account management (Control 5), access control management (Control 6), malware defenses (Control 10), and audit log management (Control 8).
- **MITRE ATT&CK.** The detection rules in the SIEM are mapped to ATT&CK techniques, so alerts are described in a standard adversary behavior vocabulary.

**Terminology used in this document**
- **Segmentation:** dividing a network into isolated zones by trust level, with controlled crossings.
- **Default deny:** traffic is blocked unless a rule expressly permits it.
- **Least privilege:** a user or device holds only the access its function requires.
- **Allowlist:** an explicit list of permitted destinations or applications. Anything not listed is denied. The inverse of a blocklist.
- **Fail closed:** on failure, a control blocks access rather than allowing it. The opposite is fail open.
- **Defense in depth:** multiple independent controls protect the same asset, so one failure does not expose it.
- **SIEM:** security information and event management. A platform that collects, correlates, and alerts on logs from many systems.
- **FIM:** file integrity monitoring. Detection of unauthorized change to monitored files.
- **MFA:** multi-factor authentication. Authentication that requires more than one independent factor.
- **CUI:** controlled unclassified information, the category of information NIST SP 800-171 protects.

## Network map

```
                  Internet (two providers)
                      |               |
                   WAN-A primary    WAN-B backup
                      \               /
                       [EDGE-RTR-01]
                  Custom router, see below
                             |
                      [WAN-RELAY-01]
                      Remote VPN relay
                             |
                    VPN overlay subnet
                    172.30.70.0/24, hub at .1
                             |
   ----------------------------------------------------------------
   |                          |                                   |
Trusted LAN              Kids segment                       IoT segment
VLAN 10                  VLAN 30                            VLAN 20
172.26.10.0/24           10.147.30.0/24                     172.19.20.0/24
   |                          |                                   |
HOME-CTRL-01  .31        Kid laptops and phones             Sensors, smart
LAB-AI-01     .27        School devices                     plugs, appliances
Family PCs               Filtered DNS only                  No access to LAN

TV segment               Camera segment
VLAN 40                  VLAN 50
10.62.40.0/24            172.24.50.0/24
   |                          |
MEDIA-TV-01   .19        CAM-01, CAM-02, CAM-03
Streaming applications   No internet, no LAN access
                         Recorder pulls the streams

Guest and new device range
VLAN 60
10.198.60.0/24
   |
Any new or unknown device is assigned here first
One WiFi broadcast, WPA3, for the whole site
```

## Principal hosts

| Name | Address | Role |
|---|---|---|
| HOME-CTRL-01 | 172.26.10.31 | Custom built home hub controller: IoT control, home automation, dashboard, and security, linked to the home AI |
| LAB-AI-01 | 172.26.10.27 | AI workstation: camera recording and detection, local voice services, and the SIEM |
| WAN-RELAY-01 | 172.30.70.1 | Off-site VPN hub that joins remote devices to the home network |
| EDGE-RTR-01 | 172.26.10.1 | Custom built router and firewall: all segments, VLANs, and the DNS filter |

## Router and gateway addresses

A single router, EDGE-RTR-01, serves every segment. Each VLAN requires a gateway address on the router so traffic can leave its segment under firewall control. The router assigns the .1 address of each subnet as that segment gateway and enforces the inter-segment policy at that point.

| Segment | Subnet | Gateway on EDGE-RTR-01 |
|---|---|---|
| Trusted, VLAN 10 | 172.26.10.0/24 | 172.26.10.1 |
| IoT, VLAN 20 | 172.19.20.0/24 | 172.19.20.1 |
| Kids, VLAN 30 | 10.147.30.0/24 | 10.147.30.1 |
| TV, VLAN 40 | 10.62.40.0/24 | 10.62.40.1 |
| Cameras, VLAN 50 | 172.24.50.0/24 | 172.24.50.1 |
| Guest, VLAN 60 | 10.198.60.0/24 | 10.198.60.1 |
| VPN overlay, 70 | 172.30.70.0/24 | 172.30.70.1 (tunnel hub) |

## Multi-WAN failover and the custom router

The network originally ran on a consumer router using its built-in multi-WAN function. It provided two internet links, but it could not deliver the required level of control: per-segment firewall policy, enforced DNS filtering for the kids segment, separate handling for IoT, TV, and camera traffic, and policy that remains stable when a link fails.

The router was therefore replaced with a custom build:

- **Hardware:** a retired PC rebuilt as the router. All components are standard and replaceable on site.
- **Virtualization:** Proxmox hosts the router as a virtual machine. The router can be snapshotted before a change, rolled back in minutes, and migrated to replacement hardware if the host fails.
- **Routing platform:** OpenWrt provides multi-WAN failover, the VLANs, and the firewall rules for every segment. On failure of WAN-A, traffic moves to WAN-B. On recovery, traffic returns to WAN-A. A WAN failure changes the exit path only. It does not change segment borders, firewall policy, or DNS filtering.
- **DNS platform:** AdGuard provides one controlled DNS layer for all segments, including the kids allowlist, TV filtering, and the DNS enforcement rules described below.

## Subnets and VLANs

Naming rule: segments use round numbers, 10 through 70. For local segments, the VLAN number and the third octet of the subnet are identical, so an address identifies its segment and VLAN without a lookup table. The VPN overlay takes the next number in the series, 70. It has no VLAN because it is a tunnel, not a local segment.

Every local segment is a /24, which provides 254 usable addresses per segment. That is well above the device count of any segment in a residence. It also keeps the third octet as the segment identifier, so an address reads as network, segment, device, and it limits broadcast traffic to a single segment.

### Trusted LAN, VLAN 10, 172.26.10.0/24

Family computers and the home servers. This is the only segment permitted to reach server administration interfaces. Low-trust devices are never placed on this segment.

### IoT segment, VLAN 20, 172.19.20.0/24

Sensors, smart plugs, and appliances. These devices receive internet access only where required and cannot initiate connections into the trusted LAN. IoT firmware is the least frequently patched code on the network, so this segment carries the smallest blast radius.

### Kids segment, VLAN 30, 10.147.30.0/24

Children's laptops and phones. Access is allowlist-only through the filtered DNS resolver. Approved school and learning sites are reachable. General browsing is not. VPN services and alternate DNS paths are blocked at the network layer so the policy cannot be bypassed from the device.

Link protection on kids phones is enforced at two independent layers:

1. **Device layer.** A custom web application with AI control evaluates each link before a page loads. A blocked site stops in the application and presents a request-access option to the child.
2. **Network layer.** The VLAN firewall and DNS layer apply independent blocks, rules, and redirects. DNS lookups are forced through the house filter, alternate DNS paths are dropped, and blocked names are refused or redirected before a connection is established.

Kids phones are additionally locked to the house VPN tunnel in always-on, locked-down mode with fail-closed behavior. If the tunnel drops, the device has no network access. It does not fall back to a direct connection, at home or away.

### TV segment, VLAN 40, 10.62.40.0/24

Streaming televisions only. Streaming services do not operate reliably under a strict allowlist, so applications on this segment have full internet access. All DNS lookups pass through the house DNS filter, which blocks advertising and known malicious domains and keeps queries visible for review. Televisions cannot initiate connections into the trusted LAN. Televisions do not contact vendor services independently. Updates are delivered only through the controlled update process described below.

### Camera segment, VLAN 50, 172.24.50.0/24

Cameras are separated from the rest of IoT because of the sensitivity of audio and video data. Rules for this segment are the most restrictive on the network:

- No internet access. A camera does not initiate external connections and does not contact vendor services.
- No access to the trusted LAN, the kids segment, or any other segment.
- The recorder on LAB-AI-01 initiates and pulls the video streams. Detection, recording, and alerting are performed on LAB-AI-01 and the hub controller, on site.

### Guest and new device range, VLAN 60, 10.198.60.0/24

Every new device, guest or family, is assigned to this range on first connection. The range provides internet access through the DNS filter and no path into any home segment.

Assignment to a permanent segment is a manual, four-step change:

1. The device connects and receives an address in the guest range.
2. The operator reviews the device: type, owner, and intended segment.
3. The device is moved manually to its assigned segment: trusted, IoT, kids, TV, or cameras.
4. The device is pinned in that segment by its device signature and a static MAC assignment, and WiFi access is authenticated per device with 802.1X certificates, so segment identity is cryptographic and cannot be assumed by another device spoofing an address.

Because segment membership is determined by pinned identity rather than by network name, the site operates a single WPA3 WiFi broadcast. This removes the need for multiple SSIDs and channels, reduces radio congestion, and eliminates misconfiguration caused by a device joining the wrong network name.

### VPN overlay, 172.30.70.0/24

An encrypted tunnel network for phones and the off-site relay. Remote devices receive limited, named access rather than full LAN trust, because a device away from the site presents a different risk from a device on site.

All inbound access is via a Cloudflare Tunnel. The tunnel is established outbound from the site, so no service is exposed for direct scanning or credential attacks from outside.

## Security measures

- Segmentation by trust level, with firewall rules that deny by default between segments.
- Host firewalls on the servers in addition to the router firewall, so a single rule error does not expose a host.
- SSH access by RSA key only. Password authentication is disabled. Failed access attempts trigger automatic bans through fail2ban.
- Filtered DNS on the kids segment, with alternate DNS, DNS over TLS, and known DNS over HTTPS exits blocked.
- Allowlist access model for the kids segment. Unapproved destinations are unreachable.
- Local-first services. Cameras, voice processing, and home control run on site hardware, so a vendor cloud outage or account compromise does not disable or expose the site.
- All inbound access is via a Cloudflare Tunnel. This applies to administration and to every application and website the lab publishes.
- Public web pages are gated behind authentication, with one deliberate exception: the operator's public portfolio page, which serves no control or data function. No dashboard, camera view, or control page is publicly reachable.
- Custom scripts execute routine work: scheduled updates, filter synchronization, health checks, and alert delivery. Each run is logged.
- A watchdog monitors critical services. A stopped service is restarted or reported by alert. Failures are not silent.
- A local Sentinel agent monitors server and camera events, including person detection and unknown-person flagging, and delivers alerts to the operator.
- Tunnel traffic is monitored and logged in both directions.
- A SIEM collects and correlates logs from all servers, the router, the DNS platform, and the tunnels. See Monitoring, SIEM, and active defense.
- Server administration is by SSH with key authentication only, and all remote administrative access enters through a single designated host, so shutting that one host down severs every administrative path into the site.
- Intrusion detection inspection runs at the router edge, with alerts fed to the SIEM, and threat intelligence feeds update the DNS blocklist on a schedule.
- Configuration and data backups are taken before significant changes, with copies held on more than one machine, so a single host failure does not take the only copy.

## Redundant gateways, multi-layer NAT, and the false gate

**Redundant gateways and firewall.** The site does not depend on a single gateway. The multi-WAN router provides the primary gateway and firewall for every segment, and a secondary gateway path is available if the primary fails, under the same segment and filtering policy. A gateway failure changes the route. It does not open the network or drop its rules.

**Multi-layer NAT.** Traffic crossing the site boundary passes through network address translation at more than one layer: at the router for each WAN link, and again at the tunnel relay for remote and cloud-connected services. Internal addresses are never exposed outside, a reply can only return through a translation an internal device created, and each layer is an independent point where traffic can be logged and controlled.

**The false gate.** One gateway address on the network is a decoy. No legitimate device, service, or family member uses it, and nothing real is reachable through it. Because it has no legitimate traffic, any connection attempt to the false gate is treated as an intrusion indicator by definition: a scanner, a misdirected device, or an intruder mapping the network. Attempts are logged, fed to the SIEM and Sentinel, and alerted to the operator. The false gate turns the first touch of an intruder into a detection, before any real gateway or service is reached.

## Monitoring, SIEM, and active defense

**Platform.** Wazuh, operated as a single-node deployment in containers on LAB-AI-01, allocated 4 cores and 8 GB of memory within its own boundary. Placement was based on measured capacity. The virtualization host did not have the required memory headroom. LAB-AI-01 did. A documented consequence of this placement is that the SIEM also monitors the host it runs on.

**Log sources.**

- All servers: authentication and SSH logs, sudo activity, system journals, and fail2ban events.
- The router, by syslog export without an agent: firewall drops and rejects, DHCP events, and connection events, providing the edge view of traffic at the boundary.
- AdGuard: the DNS query log, including blocked names on the kids segment and known malicious lookups from any segment, which is typically the first indicator of a compromised IoT device.
- The camera platform on LAB-AI-01: Sentinel alerts, camera detection events, and home automation authentication logs, ingested as monitored files.
- All tunnels: connection, disconnection, and error events, correlated in a single timeline.

**Detection and reporting.**

- Detection rules mapped to the MITRE ATT&CK framework, evaluated across all sources together, so activity that appears minor on one system is assessed in full context.
- File integrity monitoring on system files. Unauthorized change generates an alert.
- Vulnerability detection against installed packages, coordinated with the scheduled patch process.
- Critical alerts are pushed immediately to the operator through a self-hosted notification service. Remaining activity is reviewed in the SIEM console.

**Active defense.** Automated response is deliberately narrow:

- One automated action is enabled: repeated authentication failures against a server result in a temporary ban of the source address on that server, enforced by fail2ban.
- No automated action touches a camera, a VPN peer, or a running service, and no network-level blocking is automated. Those events alert the operator, who decides the response.

## Resilience, endpoints, and recovery

**SIEM log protection.** The SIEM operates on LAB-AI-01 and also monitors that host. Scheduled copies of the indexed logs to a second system are a planned control, listed under Future plans. Until that control is in place, the log record carries the same single-host exposure as the platform itself, and that exposure is accepted and documented.

**Endpoint coverage.** The servers, the virtualization host, the DNS host, and the tunnel relay are enrolled in the SIEM with agents. Family workstations are not yet enrolled; extending agent coverage to them is a planned control, listed under Future plans.

**Management access.** Administration is by SSH with key authentication only, and remote administrative access enters the site through a single designated host, which acts as a one-point cutoff for all administrative paths. A dedicated management segment with hardware security key authentication is a planned control, listed under Future plans.

**Server egress control.** Per-server egress allowlists are a planned control, listed under Future plans. They are not enforced today, and this document does not claim them as a current control.

**Edge intrusion detection.** In addition to policy filtering, traffic crossing the router's WAN edge is inspected by a Suricata intrusion detection service running on the virtualization host, which receives a copy of the edge traffic. It runs the Emerging Threats Open rule set, updated nightly, and its alerts feed the SIEM as a monitored log source. Detection is passive: the service observes and alerts, and does not sit inline, so it cannot interrupt connectivity. Threat intelligence feeds update the DNS blocklist on a schedule, so known malicious domains are refused at resolution, before a connection is attempted.

**Backup and recovery.** Backups are taken before significant changes and for critical data on a schedule, with copies held on more than one machine. A rotating offline copy, disconnected except during its backup window, with a restore tested and logged every quarter, is a planned control, listed under Future plans.

**Response plans.** Written one-page response plans are a planned control, listed under Future plans. Incident handling today follows the alerting tiers above: critical alerts reach the operator immediately, and one-button isolation is the first containment step.

## Home hub controller and one-button isolation

HOME-CTRL-01 is a custom built hub controller, not a vendor product. It controls IoT devices, lighting, sensors, the home alarm, camera integration, and the family dashboard. It is linked to the home AI on LAB-AI-01 over the trusted LAN, so voice processing, person and face detection, and automation decisions are performed on site. It is linked to cloud services only through a monitored tunnel, for the limited functions that require external access, such as music services and remote notifications. Tunnel traffic is logged.

The controller provides one-button isolation. A single action severs all non-essential cloud connections at once. The hub, IoT devices, alarm, cameras, and home AI continue to operate, because none of them depend on cloud services. This control is the immediate response to a vendor breach, a defective vendor update, or anomalous vendor service behavior.

## Custom voice satellites

Room voice interfaces are custom built satellites rather than vendor smart speakers. Each unit is an ESP32-based device with a microphone and speaker, built and flashed on site.

- Wake word detection is performed on the device. No audio is transmitted before the wake word.
- Audio after the wake word is sent only to the voice services on LAB-AI-01, over the house network. Speech processing is performed on site, and no voice data is sent to a vendor cloud.
- Satellites reside on the IoT segment. Their only permitted destination is the voice service on LAB-AI-01.
- Failure or removal of a satellite affects one room only.

## Local sensor mesh

Lighting, buttons, and door, presence, and leak sensors operate on a local Zigbee mesh with a radio attached to the server platform. The mesh does not use WiFi and does not depend on a vendor cloud. The hub controller operates these devices locally, and sensor traffic does not leave the site.

## Application hosting for children

The home server hosts custom applications for the children, including a web platform on which they build and run their own applications. Their projects are stored and executed on site hardware, reached under the same segment and tunnel rules as all other services, and a child project cannot open a path into the trusted LAN.

## Controlled updates

- No device on the IoT or TV segments initiates contact with vendor services. There is no standing telemetry path out of those segments.
- All updates are executed by script on a schedule set by the operator, not at vendor request.
- Before an update is applied, the device cache is cleared. Any voice data the device may have captured, and any personal data stored in its cache, is removed before the update begins, so it cannot be transmitted through the update process.
- The update path is one-way. It delivers packages to the device and carries no device data out.

## Threats addressed by this design

- A compromised IoT device cannot scan or reach family computers, because its segment has no path to the trusted LAN.
- A compromised camera cannot reach the internet or any other segment. Its only communication is the stream pulled by the recorder.
- A child device cannot bypass content policy by changing its DNS configuration. The network redirects or drops that traffic, and the device and network filtering layers operate independently.
- A child phone cannot open an unreviewed link from a message. The device application stops it, and the firewall and DNS layer stop it independently.
- A television cannot reach family computers, although its applications have full internet access.
- Voice data or personal data held in a device cache cannot leave through an update. The cache is cleared before the update, and the update path carries no outbound data.
- A stolen password alone cannot authenticate to a server. Password authentication does not exist on those systems.
- A lost remote device can be removed from the VPN without changes to the rest of the network.
- An unrecognized device cannot join a trusted segment. It is assigned to the guest range, and only a manual, pinned assignment changes its segment.

## Future plans

The following controls are planned. They are not claimed as current controls anywhere in this document.

**Quantum hardening.** Key exchange across the site is classical today: Curve25519 for the WireGuard tunnels and SSH, and elliptic curve Diffie-Hellman inside TLS. The migration path is to post-quantum key encapsulation (ML-KEM, NIST FIPS 203), adopted hybrid first, with classical and post-quantum exchange run together, as each layer of the stack supports it. SSH and TLS are expected to move first, because their mainstream implementations already ship hybrid post-quantum exchange. The WireGuard layer has no post-quantum option today and is tracked rather than replaced, because the tunnel design depends on it. The work starts with an inventory of every place key exchange happens, so no classical-only path is left by oversight.

**Red teaming.** Offensive testing is planned as a standing practice, in two forms. First, exercises inside ARTEX, a sealed sandbox segment set aside for this purpose, where a deliberately vulnerable training application is the only permitted target. Second, scheduled penetration tests of the site itself with the toolkit staged on the relay host, run under the same change control as any other work. The first external penetration test, against the tunnel entry point, was completed in December 2026 and its findings were remediated; the exercises above turn that one-time test into a repeatable control.

**Carried from the control roadmap.** Scheduled copies of SIEM logs to a second system; SIEM agents on family workstations; a dedicated management segment with hardware security key authentication for server administration, the public page gate, and VPN enrollment; per-server egress allowlists; a rotating offline backup with a tested restore every quarter; written one-page response plans for a compromised server, a lost phone, a vendor breach, and ransomware; a daily SIEM digest and continued detection tuning; and automated response at the router edge.

## Summary

The security of this network rests on layout first, and on active controls layered over it. Devices are placed on segments that match their trust level and function, inter-segment traffic is denied by default, external access exists only through an authenticated tunnel, and vendor-dependent functions are either eliminated or isolated behind a single monitored path with a one-action cutoff. Filtered DNS, edge intrusion detection, central logging and correlation, and key-only administration operate on top of that layout, and the device layer on the children's phones enforces policy independently of the network.

---

Note: Names and IP addresses were changed for this publication, and key security details were omitted.
