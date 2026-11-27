# Roles, Coordination and Decision Rights

## 1. Coordination principle

The Incident Commander (IC) coordinates the incident response, maintains priorities and ensures decisions are recorded. The IC does not automatically acquire engineering authority, life-safety authority, legal authority or service-owner authority. Each function retains its delegated responsibilities.

## 2. Functional roles

| Role | Primary responsibility | Authority boundary |
|---|---|---|
| Incident Commander / Duty Manager | Overall coordination, incident objectives, decision log, escalation and cadence | Does not independently direct OT process changes or override emergency/life-safety authority |
| Security Manager / GSOC Supervisor | Physical-security triage, access restrictions within delegation, guard coordination, evidence preservation | Does not diagnose or alter facility-control systems |
| Data Center Operations / Service Owner | Service status, business/customer impact, operational priorities and service restoration acceptance | Does not replace OT engineering technical authority |
| Facilities / OT Engineering Lead | Facility safety, OT condition, technical diagnosis, approved control actions and return-to-service technical validation | Technical actions remain within engineering procedures and delegated authority |
| IT/OT Cybersecurity Lead | Cybersecurity assessment, identity/session analysis, log preservation and containment recommendations | Does not perform unilateral OT actions or bypass change/emergency authority |
| HSE / Emergency Controller | Life safety, emergency arrangements, evacuation/shelter decisions and coordination with emergency services | Follows site emergency plan and statutory emergency-service authority |
| Legal / Compliance / DPO | Legal interpretation, reporting-threshold assessment, privacy, disclosure and evidence-handling advice | Legal notifications and personal-data decisions are made by authorised roles |
| Communications / Customer Liaison | Approved internal, customer and public messaging | Does not disclose unverified facts or sensitive facility information |
| Supplier / Vendor Manager | Supplier coordination, contract escalation, named personnel and service accountability | Does not grant technical access or approve changes outside delegated process |
| Supplier Representative | Provides identity, session, work and technical facts; supports investigation | No independent authority to continue access or make site changes |

## 3. Decision authority matrix

| Decision | Lead / accountable function | Required consultation |
|---|---|---|
| Activate incident coordination | Incident Commander / Duty Manager | Security, Operations, Facilities/OT, IT/OT Cyber |
| Restrict or suspend physical access | Security under approved delegation | Sponsor, Operations, HSE where relevant |
| Verify contractor identity and work authorisation | Security + sponsor / supplier manager | HR/procurement as relevant |
| Pause or terminate supplier remote session | Authorised IT/OT or service owner under approved process | OT engineering, Cybersecurity, supplier manager |
| Change facility-control operating state | Facilities / OT technical authority | Operations, HSE, Cybersecurity as relevant |
| Declare service impact / service status | Data Center Operations / service owner | Facilities/OT, IT, customer liaison |
| Preserve security evidence | Security evidence custodian | Legal/DPO, IT/OT system owner |
| Disclose personal data / video | Authorised Legal/DPO process | Security, HR, competent authority where applicable |
| Customer / public statement | Designated Communications / customer authority | Operations, Legal, Incident Commander |
| Regulatory reporting decision | Legal / Compliance / designated accountable officer | Security, IT/OT, Operations, DPO as relevant |
| Accept technical recovery | Facilities/OT technical owner | Operations / service owner |
| Accept service restoration | Data Center Operations / service owner | Facilities/OT, IT, Security as relevant |
| Close incident and approve AAR | Accountable management authority | All relevant functions |

## 4. Mandatory decision record

For every material decision record:
- Timestamp and decision ID.
- Decision owner and approving authority.
- Facts available at the time.
- Assumptions and unknowns.
- Options considered.
- Safety, service and privacy impacts.
- Decision and rationale.
- Required actions, owners and deadlines.
- Review trigger / next update time.

## 5. Non-negotiable boundaries

- Security does not independently shut down, isolate, reboot, patch or reconfigure OT.
- No action may obstruct emergency egress or compromise life safety.
- Cyber containment must be coordinated with the system owner and relevant technical authority.
- No external notification is made by exercise participants; the responsible legal/compliance and communications functions assess and approve any real notification.
- The IC coordinates; it does not erase specialist accountability.
