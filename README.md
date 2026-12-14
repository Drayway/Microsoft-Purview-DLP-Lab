# Microsoft Purview DLP Lab

Microsoft Purview Data Loss Prevention lab demonstrating sensitive data detection, external sharing controls, policy simulation, incident investigation, troubleshooting, and enforcement in Microsoft 365.

> **Project status:** In progress — the DLP policy is currently running in simulation mode. Detection, investigation, and enforcement results will be added only after they are validated.

## Project Objective

The goal of this lab is to simulate an HR data-protection scenario in which a Microsoft 365 administrator must identify and control sensitive employee information stored in SharePoint.

The lab focuses on protecting documents containing U.S. Social Security Number (SSN) data when a user attempts to share the content with someone outside the organization.

Rather than immediately enforcing the policy, the control is first deployed in simulation mode so its behavior can be observed and validated before enforcement.

## Technologies

- Microsoft Purview Data Loss Prevention (DLP)
- Microsoft SharePoint Online
- Microsoft 365
- Microsoft Purview sensitive information types
- DLP policy simulation
- DLP alerts and incident reporting

## Lab Scenario

An HR SharePoint environment contains employee records that may include sensitive personal information. A DLP policy is configured to identify documents containing the built-in **U.S. Social Security Number (SSN)** sensitive information type when those documents are shared externally.

The intended policy logic is:

1. Content is shared from Microsoft 365 with people outside the organization.
2. The content contains a U.S. Social Security Number (SSN).
3. The event is evaluated by Microsoft Purview DLP.
4. During simulation, the activity is monitored without enforcing the restriction.
5. After validation, the policy will be enabled to restrict external access.

## Project Phases

### Phase 1 — SharePoint HR Environment

A SharePoint site was used to represent an HR environment containing an **Employee Records** document area.

A synthetic test document named **Employee-Test-Record.docx** was created for DLP testing.

No real employee SSNs are used in this project.

**Evidence**

![HR SharePoint environment](screenshots/01-sharepoint-environment/01-hr-sharepoint-site.jpg)

![Synthetic employee record](screenshots/01-sharepoint-environment/02-synthetic-employee-record.jpg)

---

### Phase 2 — DLP Policy Creation

A custom Microsoft Purview DLP policy was created:

**Policy:** `HR Sensitive Data Protection - SSN`

The policy was configured for SharePoint content. The lab initially attempted to scope the policy specifically to the newly created HR SharePoint site.

#### Troubleshooting: SharePoint Site Not Available in Purview

The HR SharePoint site was active and accessible in SharePoint, but it did not appear in the Purview SharePoint location picker.

**Observed issue:** Purview returned no available site result when attempting to select the HR site.

**Decision:** The lab continued by applying the policy to all SharePoint sites rather than waiting for the new site to become selectable.

This demonstrates an important deployment consideration: recently created Microsoft 365 resources may not immediately become available across every administrative portal.

**Evidence**

![DLP policy locations](screenshots/02-policy-creation/04-policy-locations.jpg)

![SharePoint site picker issue](screenshots/02-policy-creation/05-sharepoint-site-picker-issue.jpg)

---

### Phase 3 — Sensitive Information Detection Rule

A custom DLP rule was created:

**Rule:** `Detect U.S. Social Security Numbers`

The rule uses the Microsoft Purview built-in sensitive information type:

- **U.S. Social Security Number (SSN)**
- Confidence level: **Medium**
- Instance count: **1 to Any**

The external-sharing condition was combined with SSN detection so the rule targets sensitive HR content being shared outside the organization.

Final condition order:

```text
Content is shared from Microsoft 365
    → with people outside my organization

AND

Content contains
    → U.S. Social Security Number (SSN)
    → Medium confidence
    → Instance count: 1 to Any
```

### DLP Action

The rule was configured to:

**Restrict access or encrypt the content in Microsoft 365 locations → Block only people outside the organization.**

User notifications and policy tips were enabled.

Administrative alerting/incident reporting was also configured with **High** severity.

---

### Phase 4 — Rule Configuration Error and Resolution

The first attempt to complete the policy failed.

Purview returned the following configuration error:

> To use Block External as an action, you must have 'Content is shared with people outside your organization' as the first condition along with operator 'AND' with other conditions or groups in your rule.

This was intentionally retained as part of the project documentation rather than hidden.

#### Root Cause

The rule contained the required external-sharing condition, but Microsoft Purview required that condition to be evaluated **first** when using the Block External action.

#### Resolution

The conditions were reordered so that:

1. **Content is shared with people outside the organization** is evaluated first.
2. The **SSN sensitive information type** condition follows using the AND operator.

After correcting the condition order, the DLP policy was successfully created.

**Evidence**

![Initial DLP rule](screenshots/03-rule-troubleshooting/01-initial-rule.jpg)

![Restrict external access action](screenshots/03-rule-troubleshooting/03-restrict-access-action.jpg)

![User notifications](screenshots/03-rule-troubleshooting/04-user-notifications.jpg)

![Block External configuration error](screenshots/03-rule-troubleshooting/06-block-external-error.jpg)

![Corrected condition order](screenshots/03-rule-troubleshooting/07-corrected-condition-order.jpg)

---

### Phase 5 — Simulation Mode

The policy was deployed using **Run the policy in simulation mode**.

Policy tips were enabled during simulation.

Simulation mode was selected deliberately so the DLP configuration could be evaluated before enforcing restrictions against users.

At this stage, the expected behavior is:

- Purview evaluates matching content and activity.
- Potential matches can be reviewed.
- The restrictive DLP action is not yet enforced.

**Evidence**

![Simulation mode configuration](screenshots/04-simulation/01-simulation-mode.jpg)

![Policy successfully created](screenshots/04-simulation/03-policy-created.jpg)

---

### Phase 6 — External Sharing Test

A synthetic HR test document was shared with an external account.

SharePoint correctly identified the recipient as being outside the organization and allowed the invitation because the DLP policy was still operating in simulation mode.

This test generates the activity that the DLP policy is intended to evaluate.

**Current result:** The external invitation was successfully created. Purview simulation processing is still in progress.

![External recipient identified](screenshots/04-simulation/06-external-recipient.jpg)

![External invitation confirmation](screenshots/04-simulation/07-external-invite-confirmation.jpg)

![Purview simulation in progress](screenshots/04-simulation/08-simulation-in-progress.jpg)

---

### Phase 7 — Detection and Investigation

**Status: Pending**

Once Purview reports the simulated match, this phase will document:

- Matching item
- Sensitive information type detected
- DLP rule/policy responsible for the match
- SharePoint location
- Items for review
- DLP alert/incident information, if generated
- Investigation findings

No detection result is claimed until Purview produces the evidence.

---

### Phase 8 — Enforcement

**Status: Pending**

After the simulation result is validated, the DLP policy will be moved into enforcement.

A new controlled external-sharing test will then be performed to validate the configured restriction.

The expected control is to restrict external users from accessing SharePoint content that satisfies both the external-sharing and SSN conditions.

Actual enforcement behavior will be documented after testing rather than assumed.

---

### Phase 9 — Final Validation

**Status: Pending**

The final phase will compare:

**Simulation**
- Sensitive sharing activity is evaluated.
- The external share is allowed while the policy is being tested.

**Enforcement**
- Sensitive sharing activity is evaluated.
- External access is restricted according to the configured DLP control.

Final screenshots and observations will be added after validation.

## Troubleshooting & Lessons Learned

### 1. New SharePoint Site Was Not Selectable in Purview

A newly created SharePoint HR site did not appear in the Purview location picker even though the site was active. The lab continued with all SharePoint sites selected.

### 2. Block External Required Specific Rule Logic

Purview rejected the first rule configuration because the external-sharing condition was not the first condition. Reordering the conditions resolved the error.

### 3. Simulation Does Not Equal Enforcement

The external SharePoint invitation succeeding during simulation is expected. Simulation is being used to validate detection before enabling restrictive controls.

### 4. Results Are Being Documented as Observed

This repository intentionally includes configuration errors, troubleshooting, and pending results. The project does not present expected behavior as a successful result until it has been validated in the environment.

## Screenshot Structure

```text
screenshots/
├── 01-sharepoint-environment/
├── 02-policy-creation/
├── 03-rule-troubleshooting/
├── 04-simulation/
├── 05-detection-investigation/
└── 06-enforcement-validation/
```

Screenshots published in this repository will be redacted where necessary to remove personal email addresses, tenant-specific identifiers, unnecessary URLs, and other sensitive information.

## Skills Demonstrated

- Microsoft Purview DLP policy configuration
- Sensitive information type detection
- SharePoint data protection
- External sharing controls
- Policy simulation and validation
- DLP alert and incident configuration
- Security control troubleshooting
- Data protection testing methodology
- Microsoft 365 security administration
- Security documentation

## Project Status

🚧 **In Progress**

Current stage: **DLP simulation processing**

Next milestone: **Validate the SSN/external-sharing match in Purview, investigate the result, and move the policy into enforcement.**
