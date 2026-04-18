# IPsec Site-to-Site VPN Implementation Guide

**Purpose:** Step-by-step guide to establish an encrypted IPsec tunnel between the **OPTO Health cloud backend** (AWS VPC + Elastic Beanstalk) and a **hospital's on-premise network** for secure transmission of patient data.

**Companion file:** [`ipsec_implementation.json`](./ipsec_implementation.json) (machine-readable version of this guide)

**Owner:** OPTO Health — Platform / Security
**Audience:** OPTO DevOps engineer, Hospital network admin, Information Governance officer
**Version:** 1.0.0 — Last updated: 2026-04-18

---

## 1. Architecture Decision

**Chosen pattern:** **AWS Site-to-Site VPN** with a **Virtual Private Gateway (VGW)** attached to the existing Elastic Beanstalk VPC.

### Why this pattern

- Fully managed by AWS — two redundant tunnels with automatic failover, no EC2 to patrol.
- Terminates directly on the VPC that hosts Elastic Beanstalk, so EC2 / RDS in private subnets reach the hospital transparently via route tables.
- Supported by virtually every hospital firewall (Cisco ASA / Firepower, Fortinet FortiGate, Palo Alto, Check Point, Juniper SRX, pfSense).
- Meets NHS DSPT / HIPAA transport-encryption expectations when combined with strong IKEv2 parameters.

### Alternatives considered

| Option | When to use |
|---|---|
| Site-to-Site VPN via **Transit Gateway** | Later, if more than one VPC or multi-region must reach the hospital |
| **Self-managed strongSwan / Libreswan on EC2** | Only if the hospital requires non-standard IPsec options AWS VPN cannot express |
| **AWS Client VPN** | Not appropriate — this is user-to-cloud, not site-to-site |

### Topology

```text
Hospital LAN (e.g. 10.50.0.0/16)                     AWS VPC (e.g. 10.20.0.0/16)
  [EHR / PAS systems]                                   [Elastic Beanstalk EC2]
          |                                                     |
  [Hospital Firewall] <===== IPsec / IKEv2 =====> [Virtual Private Gateway]
   Public IP: <HOSP_PUBLIC_IP>      Tunnel 1 + Tunnel 2 (AWS public IPs)
                                                attached to VPC ->
                                             Private subnet route tables
```

---

## 2. Phase 0 — Information to Collect From the Hospital

Send this list to the hospital's network team **before** any AWS work starts.

| Key | Required | Example | Notes |
|---|---|---|---|
| `hospital.publicIp` | Yes | `203.0.113.10` | Static public IPv4 of the hospital VPN concentrator / firewall. Must be reachable on **UDP 500** and **UDP 4500**. |
| `hospital.deviceVendorModel` | Yes | `Cisco ASA 5516-X, 9.16` | AWS offers a vendor-specific config download after the VPN is created. |
| `hospital.onPremiseCIDRs` | Yes | `["10.50.10.0/24"]` | Subnets on the hospital side that must reach our VPC. Keep narrow. |
| `hospital.routingMode` | Yes | `static` | Static is simplest. Use BGP only if hospital asks. |
| `hospital.bgpAsn` | Only if BGP | `65000` | |
| `hospital.allowedProtocolsAndPorts` | Yes | `tcp/443 hospital->opto` | Exact app-level flows to allow. |
| `hospital.natBehindPeer` | Yes | `false` | If true, NAT-T (UDP 4500) is used — AWS supports by default. |
| `hospital.maintenanceWindow` | Yes | `Tue 22:00–23:00` | For changes and key rotations. |
| `hospital.technicalContacts` | Yes | Network lead + IG contact | Name, email, phone. |
| `hospital.informationGovernance` | Yes | DPA signed, DSPT compliant, Data Flow ref | Required before any PID crosses the tunnel. |

---

## 3. Phase 1 — AWS Prerequisites

| # | Check | How |
|---|---|---|
| 1 | Identify the VPC hosting Elastic Beanstalk | `aws ec2 describe-vpcs --query 'Vpcs[].{Id:VpcId,Cidr:CidrBlock}'` |
| 2 | List private subnets (EB + RDS) | `aws ec2 describe-subnets --filters Name=vpc-id,Values=<VpcId>` |
| 3 | **No CIDR overlap** between hospital CIDRs and VPC CIDR | Manual review — stop immediately if overlap |
| 4 | IAM permissions for the engineer | `ec2:*Vpn*`, `ec2:CreateCustomerGateway`, `ec2:CreateVpnGateway`, `ec2:AttachVpnGateway`, `ec2:CreateVpnConnection`, `ec2:CreateRoute`, `cloudwatch:*`, `logs:*` |
| 5 | Region | VPN must be created in the same region as the VPC |
| 6 | Agreed IPsec parameters | See section 4 |

---

## 4. Recommended IPsec Parameters

| Setting | Value |
|---|---|
| IKE version | **IKEv2** |
| Phase 1 encryption | AES256-GCM-16 or AES256 |
| Phase 1 integrity | SHA2-256 / SHA2-384 |
| Phase 1 DH group | **14, 19, 20, 21** |
| Phase 1 lifetime | 28,800 s |
| Phase 2 encryption | AES256-GCM-16 or AES256 |
| Phase 2 integrity | SHA2-256 |
| Phase 2 PFS group | 14 / 19 / 20 |
| Phase 2 lifetime | 3,600 s |
| DPD | 30 s, action = restart |
| Replay window | 1024 |
| Authentication | Pre-shared key (PSK) — AWS auto-generated or 32+ char random; stored in **AWS Secrets Manager** |

> **Why these:** IKEv2 + AES-256 + SHA-2 + DH14+ aligns with NHS DSPT, UK NCSC and HIPAA Security Rule guidance. **Do NOT** negotiate DH2 / DH5, SHA1, 3DES.

---

## 5. Phase 2 — AWS Build Steps

Execute in order. Each step has both Console and CLI paths.

### Step 1 — Create the Customer Gateway (CGW)

Represents the hospital's device in AWS.

- **Console:** VPC → Customer Gateways → Create. Name = `hospital-<name>-cgw`. Routing = Static. IP = `<HOSP_PUBLIC_IP>`.
- **CLI:**

```bash
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip <HOSP_PUBLIC_IP> \
  --bgp-asn 65000 \
  --tag-specifications 'ResourceType=customer-gateway,Tags=[{Key=Name,Value=hospital-<name>-cgw}]'
```

- **Output:** `CustomerGatewayId` (e.g. `cgw-xxxx`).

### Step 2 — Create the Virtual Private Gateway (VGW) and attach it to the VPC

- **Console:** VPC → Virtual Private Gateways → Create → Attach to VPC.
- **CLI:**

```bash
aws ec2 create-vpn-gateway --type ipsec.1 \
  --tag-specifications 'ResourceType=vpn-gateway,Tags=[{Key=Name,Value=opto-<env>-vgw}]'

aws ec2 attach-vpn-gateway --vpn-gateway-id <vgw-id> --vpc-id <vpc-id>
```

### Step 3 — Create the Site-to-Site VPN Connection

Two redundant tunnels are created automatically.

- **Console:** VPC → Site-to-Site VPN Connections → Create. Target = VGW. Select `vgw-xxxx` and `cgw-xxxx`. Routing = Static. Add hospital CIDRs in **Static IP Prefixes**. Under **Tunnel Options**, set Phase 1 / Phase 2 to the values in section 4.
- **CLI:**

```bash
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id <cgw-id> \
  --vpn-gateway-id <vgw-id> \
  --options 'StaticRoutesOnly=true,TunnelOptions=[
      {Phase1EncryptionAlgorithms=[{Value=AES256}],Phase1IntegrityAlgorithms=[{Value=SHA2-256}],Phase1DHGroupNumbers=[{Value=14}],Phase2EncryptionAlgorithms=[{Value=AES256}],Phase2IntegrityAlgorithms=[{Value=SHA2-256}],Phase2DHGroupNumbers=[{Value=14}],IKEVersions=[{Value=ikev2}],StartupAction=start},
      {Phase1EncryptionAlgorithms=[{Value=AES256}],Phase1IntegrityAlgorithms=[{Value=SHA2-256}],Phase1DHGroupNumbers=[{Value=14}],Phase2EncryptionAlgorithms=[{Value=AES256}],Phase2IntegrityAlgorithms=[{Value=SHA2-256}],Phase2DHGroupNumbers=[{Value=14}],IKEVersions=[{Value=ikev2}],StartupAction=start}
    ]'
```

- **Output:** `VpnConnectionId`, 2 × AWS tunnel public IPs, 2 × PSKs.

### Step 4 — Add static routes for hospital CIDRs

```bash
aws ec2 create-vpn-connection-route \
  --vpn-connection-id <vpn-id> \
  --destination-cidr-block 10.50.10.0/24
```

Repeat for **every** hospital CIDR.

### Step 5 — Enable Route Propagation on the Beanstalk subnet route tables

Without this, EC2 instances won't know how to reach hospital CIDRs.

- **Console:** VPC → Route Tables → (each private subnet RT) → Route Propagation → Edit → enable `vgw-xxxx`.
- **CLI:**

```bash
aws ec2 enable-vgw-route-propagation \
  --gateway-id <vgw-id> \
  --route-table-id <rtb-id>
```

### Step 6 — Download vendor config and send to the hospital

Console → Site-to-Site VPN Connections → select connection → **Download Configuration** → pick the exact vendor / model / software version. Hand the file to the hospital network team **via a secure channel** (password manager, encrypted attachment).

### Step 7 — Hospital applies the config on their firewall

Owner: Hospital network team. Verify:

- Phase 1 (IKE) SA established on hospital device.
- Phase 2 (IPsec) SA up with hospital + VPC CIDRs as proxy-IDs.
- At least one of the two AWS tunnels shows **status = UP** in the AWS console.

### Step 8 — Tighten security groups

Allow only required ports from hospital CIDRs; never `0.0.0.0/0`.

```bash
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 443 \
  --cidr 10.50.10.0/24
```

### Step 9 — Enable VPN logging to CloudWatch

Edit the VPN connection → Tunnel log options → enable → CloudWatch log group (e.g. `/aws/vpn/opto-hospital`). Required for NHS / HIPAA audit.

### Step 10 — Create CloudWatch alarms

| Metric | Condition | Action |
|---|---|---|
| `AWS/VPN TunnelState` | `< 1` for 5 min (either tunnel) | SNS → on-call |
| `AWS/VPN TunnelDataIn / TunnelDataOut` | `== 0` during business hours | SNS → ops |

---

## 6. Phase 3 — Application Wiring

1. **Resolve the hospital endpoint** — hospital exposes a **private** IP / DNS only reachable inside their CIDR. Put it in EB env vars (`HOSPITAL_API_BASE_URL`) via the console or `.ebextensions`. Never hardcode.
2. **Secrets in AWS Secrets Manager** — PSKs, mTLS certs, API tokens. Grant the EB EC2 role `secretsmanager:GetSecretValue` scoped to the specific ARNs.
3. **TLS on top of IPsec** — always layer TLS 1.2+ end-to-end for defence in depth.
4. **Pin outbound source** — EB instances must be in **private subnets** whose route tables carry the VGW propagated route. If EB sits in a public subnet with an IGW, it will bypass the VPN.

---

## 7. Phase 4 — Testing & Acceptance

### Connectivity checks

| Test | Command | Expected |
|---|---|---|
| Tunnel status | AWS console | ≥ 1 of 2 tunnels UP (ideally both) |
| Ping (if ICMP allowed) | `ping <hospital-internal-ip>` from EB EC2 | Reply |
| TCP reach | `nc -vz <hospital-internal-ip> 443` | Succeeded |
| App call | `curl -v https://<hospital-internal-host>/healthcheck` | 200 OK |
| Reverse | Hospital → `curl -v https://<eb-private-endpoint>/health` | 200 OK |

### Security checks

- Security groups deny any IP outside hospital CIDRs on the integration ports.
- VPN tunnel logs flowing into CloudWatch.
- Weak algorithms **not** negotiated (verify from hospital device SA output).
- PSKs rotated at go-live and every **90–180 days** thereafter.

### Data-protection checks

- Signed DPA / Data Sharing Agreement on file.
- DPIA completed if new categories of patient data flow.
- Only minimum-necessary patient data fields transmitted.

---

## 8. Phase 5 — Operations

### Monitoring

- CloudWatch dashboard: tunnel state, data in/out, tunnel IP changes.
- SNS → PagerDuty / email for tunnel-down alarms.

### Runbooks

**Tunnel down**

1. AWS console → VPN connection → Tunnel details → last state-change reason.
2. CloudWatch VPN logs — look for IKE / IPsec negotiation errors.
3. Confirm hospital public IP unchanged; PSKs match.
4. Confirm no firewall change blocked UDP 500 / 4500 or ESP.
5. Engage hospital on-call via agreed contact.

**PSK rotation**

1. Schedule in the maintenance window.
2. `ModifyVpnTunnelOptions` for tunnel 1, wait for re-establish, then tunnel 2.
3. Update hospital side in lock-step. Log in change management.

**Hospital IP change**

1. Create new Customer Gateway with new IP.
2. Modify VPN connection to the new CGW.
3. Decommission old CGW after a stability window.

### Cost

AWS Site-to-Site VPN: ~$0.05 per VPN-connection-hour + standard data-out. **~$36–40 / month** per connection + egress.

---

## 9. Hospital Handover Template

Fill in and email to the hospital's network team alongside the AWS-downloaded vendor config.

**AWS side**

- VPC CIDR: `<fill after Phase 1>`
- Tunnel 1 — AWS outside IP: `<fill>`, PSK: `<from Secrets Manager>`, inside CIDR: `169.254.x.x/30`
- Tunnel 2 — AWS outside IP: `<fill>`, PSK: `<from Secrets Manager>`, inside CIDR: `169.254.x.x/30`
- IKE: IKEv2
- Phase 1: AES256 / SHA2-256 / DH14 / lifetime 28 800 s
- Phase 2: AES256 / SHA2-256 / PFS DH14 / lifetime 3 600 s
- DPD: 30 s, restart
- NAT-Traversal: supported

**Ask the hospital to confirm**

- Their public peer IP.
- On-prem CIDRs to be routed.
- Confirmed maintenance window.
- Receipt of PSKs via secure channel (not clear email).

> **Secure transfer:** send PSKs via a password-manager share or an encrypted attachment (PGP / 7z AES-256). **Never** via plain email.

---

## 10. Compliance Mapping

| Standard | Control |
|---|---|
| NHS DSPT | 9.1 Secure configuration; 9.3 Secure data transfer |
| HIPAA Security Rule | 164.312(e)(1) Transmission security; 164.312(a)(2)(iv) Encryption |
| UK GDPR | Art. 32 — Security of processing (encryption in transit) |
| ISO 27001 | A.13.1.1 Network controls; A.13.2.1 Information transfer |

---

## 11. Deliverables

- [ ] This guide + `ipsec_implementation.json` committed to the repo.
- [ ] Filled Hospital Handover Template exchanged with the hospital.
- [ ] AWS vendor-specific VPN config file (Phase 2 Step 6).
- [ ] Change ticket approved by OPTO Security + Hospital IG.
- [ ] CloudWatch dashboard + alarms live.
- [ ] Signed DPA / Data Flow approval on file.

---

## 12. Open Questions to Close Before Build

- Does the hospital require **BGP**, or is static routing acceptable?
- Is the hospital firewall **behind NAT**?
- Confirmed **no CIDR overlap** between hospital LAN and OPTO VPC?
- Will Elastic Beanstalk run in **private subnets with a NAT gateway**? (Required for the VPN path to be used.)
- Agreed PSK rotation cadence and key custodians on both sides?
