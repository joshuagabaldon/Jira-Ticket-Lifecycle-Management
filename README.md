# Jira Service Management – Ticket Lifecycle Management

## Project Overview

In this lab, I managed simulated IT support tickets through Jira Service Management, covering the ticket lifecycle from initial customer submission through investigation, communication, and resolution.

Using separate customer and technician accounts, I simulated a help desk environment involving Windows 11 network connectivity incidents. I documented troubleshooting findings, communicated with the end user, monitored SLA performance, and recorded incident resolutions.

---

## Environments and Technologies Used

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original-wordmark.svg" width="50" />

- Jira Service Management (Cloud)
- Windows 11
- VMware Fusion
- Jira Customer Portal
- Service Level Agreements (SLAs)
- DNS and DHCP

## Lab Objectives

- Manage incoming customer support requests.
- Perform ticket triage and technician assignment.
- Manage ticket statuses throughout the resolution process.
- Communicate with customers through public responses.
- Document technical findings through internal notes.
- Monitor SLA performance and record ticket resolutions.

---

## Ticket Overview

| Ticket ID | Incident | Priority | Status |
|---|---|---|---|
| [HELP-1](#help-1--dns-resolution-failure) | DNS Resolution Failure | Medium | Resolved |
| [HELP-2](#help-2--dhcp-lease-failure) | DHCP Lease Failure | Medium | Resolved |

## Ticket Lifecycle

```mermaid
flowchart LR
    A[Customer Submission] --> B[Waiting for Support]
    B --> C[Ticket Assignment]
    C --> D[In Progress]
    D --> E[Investigation]
    E --> F[Customer Update]
    F --> G[Resolved]
```

The following walkthroughs document how I managed each support request within Jira. Detailed network diagnostics are documented separately in the networking troubleshooting labs.

---

# HELP-1 – DNS Resolution Failure

## 1. Customer Ticket Submission

Using the customer account Alex Morgan, I submitted a support request through the IT Help Desk portal reporting an inability to access websites from a Windows 11 workstation.

The request included a summary of the issue, observed symptoms, and the impact on the user's ability to perform daily tasks.

![Customer Submission](screenshots/00-help1-portal.png)

*Figure 1 — Submitting a support request through the customer portal.*

---

## 2. Ticket Intake and Triage

I accessed the technician interface and reviewed the incoming request to identify the affected system, reported symptoms, priority, and applicable SLA targets.

| Ticket Information | Details |
|---|---|
| Ticket ID | HELP-1 |
| Reporter | Alex Morgan |
| Request Type | Get IT help |
| Affected System | Windows 11 |
| Priority | Medium |
| Initial Status | Waiting for support |
| Initial Assignee | Unassigned |

![Ticket Intake](screenshots/01-help1-intake.png)

*Figure 2 — Reviewing the incoming ticket and assigned service targets.*

---

## 3. Initial Customer Acknowledgment

I acknowledged the support request using the customer-facing response feature, informing the user that the issue had been received and that an investigation would begin.

This established communication with the customer and provided expectations for future updates.

![Customer Acknowledgment](screenshots/02-help1-acknowledgment.png)

*Figure 3 — Acknowledging the customer's reported connectivity issue.*

---

## 4. Internal Investigation and Documentation

I used internal notes to document the troubleshooting process, technical findings, and planned corrective actions.

The initial investigation identified the following:

- Successful communication with the default gateway.
- Successful external IP connectivity.
- Failed hostname resolution.
- DNS queries timing out against the configured DNS server.

These findings isolated the reported issue to DNS resolution.

![Internal Investigation](screenshots/03-help1-investigation.png)

*Figure 4 — Documenting initial troubleshooting findings and next actions.*

### Root Cause and Corrective Action

The workstation was configured to use an unavailable DNS server.

I updated the workstation's DNS configuration, cleared the DNS resolver cache, and verified successful external hostname resolution.

The corrective action restored public DNS resolution and external connectivity. Active Directory services remained unavailable following the retirement of the original domain controller.

![Resolution Verification](screenshots/04-help1-verification.png)

*Figure 5 — Recording the root cause, corrective actions, and verification results.*

> **Related Networking Lab:** DNS Resolution Troubleshooting  
> Technical walkthrough link pending publication.

---

## 5. Customer Resolution Update

After verifying connectivity, I provided a customer-facing update explaining that the DNS configuration had been corrected and website accessibility had been restored.

The response summarized the corrective action in nontechnical language and encouraged the customer to report any recurring issues.

![Customer Update](screenshots/05-help1-customer-update.png)

*Figure 6 — Communicating the successful resolution to the customer.*

---

## 6. Ticket Resolution and SLA Review

I selected the resolution action, set the resolution field to **Done**, and documented the final corrective actions and verification results.

![Ticket Resolution](screenshots/06-help1-resolution.png)

*Figure 7 — Recording the final resolution and changing the ticket status.*

I then reviewed the resolved ticket and its SLA information.

![Resolved Ticket](screenshots/06b-help1-resolved.png)

*Figure 8 — Confirming ticket resolution and reviewing SLA performance.*

### Incident Summary

| Category | Result |
|---|---|
| Root Cause | Unavailable DNS server |
| Corrective Action | Updated DNS configuration |
| Verification | Successful hostname resolution and connectivity testing |
| Resolution | Done |
| Final Status | Resolved |
| First-Response SLA | Breached |

Although the technical issue was resolved, the first-response SLA was missed during the lab. This highlighted the importance of timely customer acknowledgment and monitoring service deadlines throughout the ticket lifecycle.

---

# HELP-2 – DHCP Lease Failure

## 1. Incoming Support Request

A second customer request was submitted reporting an inability to establish a network connection from a Windows 11 workstation.

I located the incoming request within the All open queue.

![Incoming Ticket Queue](screenshots/07-help2-queue.png)

*Figure 9 — Identifying the newly submitted support request.*

---

## 2. Ticket Review and Triage

I opened the ticket and reviewed the customer's description, assigned priority, request type, and SLA requirements.

| Ticket Information | Details |
|---|---|
| Ticket ID | HELP-2 |
| Reporter | Alex Morgan |
| Request Type | Get IT help |
| Affected System | Windows 11 |
| Priority | Medium |
| Initial Status | Waiting for support |
| First-Response Target | 1 Hour |
| Resolution Target | 8 Hours |

![Ticket Triage](screenshots/08-help2-triage.png)

*Figure 10 — Reviewing customer details, priority, and SLA requirements.*

---

## 3. Technician Assignment and Status Transition

I assigned the ticket to myself and transitioned the request from **Waiting for support** to **In Progress**.

During the transition, I provided an initial customer response acknowledging the incident and explaining that I would investigate the workstation's network configuration.

![Ticket Assignment](screenshots/09-help2-assignment.png)

*Figure 11 — Establishing ticket ownership and acknowledging the customer.*

---

## 4. SLA Monitoring

After beginning the investigation, I reviewed the SLA panel to monitor the remaining service time.

![SLA Monitoring](screenshots/10-help2-in-progress.png)

*Figure 12 — Reviewing the In Progress status and active SLA timers.*

Monitoring the SLA countdown allowed me to track the available resolution time and maintain awareness of service deadlines.

---

## 5. Internal Troubleshooting Documentation

I documented the technical investigation using Jira's internal note feature, including the initial findings, root cause, corrective actions, and verification results.

The investigation identified an Automatic Private IP Addressing (APIPA) address and a missing default gateway, indicating that the workstation had failed to obtain a valid DHCP lease.

The issue was caused by simulated network packet loss within the virtual environment.

After restoring network communication, I renewed the DHCP lease and verified that the workstation received a valid IP configuration.

![Internal Troubleshooting Notes](screenshots/11-help2-internal-note.png)

*Figure 13 — Documenting the DHCP failure, root cause, and corrective actions.*

> **Related Networking Lab:** DHCP and APIPA Troubleshooting  
> Technical walkthrough link pending publication.

---

## 6. Customer Communication

Following successful connectivity testing, I prepared a customer-facing response confirming that the workstation's network configuration had been restored.

The response communicated the outcome without including unnecessary technical troubleshooting details.

![Customer Resolution Update](screenshots/12-help2-customer-update.png)

*Figure 14 — Preparing the customer-facing resolution update.*

---

## 7. Ticket Resolution

I selected **Resolve this issue**, set the resolution to **Done**, and entered a final internal note confirming that a valid DHCP lease had been obtained and network connectivity had been restored.

![Ticket Resolution](screenshots/13-help2-resolution.png)

*Figure 15 — Documenting the final resolution.*

---

## 8. Resolution and SLA Verification

I reviewed the completed ticket to confirm that the status had transitioned to Resolved and that both SLA targets had been met.

![SLA Verification](screenshots/14-help2-sla-results.png)

*Figure 16 — Confirming successful resolution and SLA compliance.*

### Incident Summary

| Category | Result |
|---|---|
| Root Cause | Network communication failure preventing DHCP lease acquisition |
| Corrective Action | Restored network communication and renewed DHCP lease |
| Verification | Valid IP configuration and successful connectivity tests |
| Resolution | Done |
| Final Status | Resolved |
| First-Response SLA | Met |
| Resolution SLA | Met |
| Remaining Resolution Time | 7 Hours, 49 Minutes |

---

## Ticket Management Results

| Ticket | Incident | First-Response SLA | Final Status |
|---|---|---|---|
| HELP-1 | DNS Resolution Failure | 🔴 Breached | 🟢 Resolved |
| HELP-2 | DHCP Lease Failure | 🟢 Met | 🟢 Resolved |

Both incidents were successfully resolved and documented within Jira Service Management.

The difference in first-response performance demonstrated the importance of monitoring SLA deadlines alongside technical troubleshooting.

---

## Skills Demonstrated

- IT Service Management (ITSM)
- Ticket Lifecycle Management
- Incident Triage and Prioritization
- Technician Assignment and Ticket Ownership
- Customer Communication
- Internal Note Documentation
- Root Cause Analysis
- SLA Monitoring and Compliance
- Incident Resolution and Verification
- Technical Documentation

---

## Conclusion

In this lab, I managed simulated IT support incidents from initial customer submission through technical investigation, customer communication, and resolution.

I gained hands-on experience managing ticket ownership, maintaining accurate internal documentation, communicating technical resolutions to end users, and monitoring SLA performance.

This project strengthened my understanding of the operational responsibilities of a help desk technician and the importance of maintaining accurate service records throughout the incident lifecycle.

---

## Related Projects

- [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup)
- [Jira Queue and SLA Configuration](https://github.com/joshuagabaldon/Jira-Queue-and-SLA-Configuration)
- [Active Directory Home Lab](https://github.com/joshuagabaldon/JoshTech-Active-Directory-Lab)
