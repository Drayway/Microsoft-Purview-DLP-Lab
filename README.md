# Microsoft Purview DLP Lab

Hands-on Microsoft Purview Data Loss Prevention lab demonstrating sensitive-data classification, SharePoint external-sharing controls, policy simulation, troubleshooting, notifications, and final enforcement in Microsoft 365.

> **Project status: Complete — detection, notification, policy-tip, and external-sharing enforcement were validated.**

## Project Objective

The goal of this lab was to simulate an HR data-protection scenario in which sensitive employee information stored in SharePoint must be detected and prevented from being shared outside the organization.

The project intentionally documents both successful results and failed configurations. No real Social Security numbers or production employee data were used.

## Lab Prerequisites

- Microsoft 365 E3 license used for access to the Microsoft Purview DLP capabilities demonstrated in this lab
- Microsoft Purview portal access
- SharePoint Online
- Test users / external recipient for controlled sharing validation
- Synthetic test data only — no real employee PII was used

## Technologies

- Microsoft Purview Data Loss Prevention (DLP)
- Microsoft Purview Sensitive Information Types
- Microsoft SharePoint Online
- Microsoft 365
- Regular expressions and keyword-based classification
- DLP policy simulation
- Policy tips and user notifications
- DLP incident/alert configuration
- External-sharing enforcement

## Final Architecture

```text
Synthetic HR document
        ↓
SharePoint Online
        ↓
Custom SIT: HR Employee SSN - Lab
        ↓
External-sharing condition
        ↓
Purview DLP policy
        ↓
Simulation / notification validation
        ↓
Policy enabled
        ↓
External sharing blocked
```

## Project Phases

### Phase 1 — SharePoint HR Environment

The lab began by creating a dedicated **Human Resources SharePoint site** to represent an HR workspace where employee records could be stored and protected.

The site included an **Employee Records** area for the controlled DLP test documents.

![Human Resources SharePoint site and Employee Records area](screenshots/2026-12-15%2012_30_03-Greenshot.png)

A synthetic Word document, **Employee-Test-Record.docx**, was then created to provide controlled sensitive-data content for the DLP test. The document contained:

- A fictional employee name and employee ID
- **Department:** Human Resources
- A synthetic SSN-formatted value: `987-65-4320`
- **Classification:** Confidential – HR Use Only

The SSN-formatted value was intentionally synthetic and was used only to test sensitive-information detection. No real employee PII was used.

![Contents of the synthetic HR employee test record](2026-12-15%2012_46_48-C__Users_drolle_Desktop_2026-12-15%2012_32_50-Home%20-%20File%20Explorer.png%20-%20Greenshot.png)

A second fresh document, **Employee-Test-Record-Alert-Test.docx**, was later used to generate a clean validation event after the DLP configuration changed.

The lab used a **Microsoft 365 E3 license** to provide access to the Microsoft Purview DLP capabilities used throughout this project.

No real employee SSNs or production employee data were used.

---

### Phase 2 — DLP Policy Creation

A custom Microsoft Purview DLP policy was created to protect the HR test data.

**Policy:** `HR Sensitive Data Protection - SSN`

The policy creation workflow began by selecting the policy/template options and assigning the HR-focused policy name.

![Create DLP policy and choose template](screenshots/02-create-policy-template-choice.png)

![Name the HR DLP policy](screenshots/03-policy-name.png)

The policy was then scoped to **SharePoint sites**. Because the newly created Human Resources site was not immediately available in the Purview site picker, the lab continued with **All sites** selected for SharePoint.

![SharePoint selected as the DLP policy location](screenshots/2026-12-15%2012_32_50-Home%20-%20File%20Explorer.png)

#### Troubleshooting: SharePoint Site Picker

The Human Resources SharePoint site was confirmed as active in SharePoint administration, but Purview did not immediately make the site available for individual selection. This was treated as a portal/site propagation issue rather than a failure of the DLP policy itself.

![Human Resources site confirmed active while troubleshooting site selection](screenshots/05-sharepoint-site-picker-issue.png)

After confirming the policy scope, the configuration was reviewed and created.

![Review and finish the DLP policy](screenshots/02-review-and-finish.png)

![Created DLP policy](screenshots/03-policy-created.png)

---

### Phase 3 — Initial DLP Rule and Block External Error

The first rule used Microsoft's built-in **U.S. Social Security Number (SSN)** sensitive information type.

The intended logic was:

```text
Content is shared from Microsoft 365
    → with people outside my organization

AND

Content contains
    → U.S. Social Security Number (SSN)
```

The action was configured as:

**Restrict access or encrypt content in Microsoft 365 locations → Block only people outside the organization**

Purview initially rejected the rule with:

> To use Block External as an action, you must have 'Content is shared with people outside your organization' as the first condition along with operator 'AND' with other conditions or groups in your rule.

#### Resolution

The external-sharing condition was moved to the first position and joined to the sensitive-information condition with **AND**.

**Evidence**

![Initial DLP rule](screenshots/01-initial-rule.jpg)

![SSN condition](screenshots/02-ssn-condition.png)

![Restrict external access action](screenshots/03-restrict-access-action.jpg)

![External recipient condition](screenshots/06-external-recipient.png)

![Block External configuration error](screenshots/06-block-external-error.png)

![Corrected condition order](screenshots/07-corrected-condition-order.jpg)

---

### Phase 4 — Built-in SSN Detection Failure

After deployment in simulation mode, the policy continued to report zero matches.

To isolate the problem, **Employee-Test-Record.docx** was tested directly against the built-in **U.S. Social Security Number (SSN)** sensitive information type.

The standalone SIT test did not classify the synthetic lab values used in the document. Multiple synthetic values were tested without producing the expected match.

Changing the confidence level in the DLP rule did not solve the standalone classification issue because the rule confidence setting does not modify how the SIT itself classifies the test document.

#### Decision

Instead of continuing to guess values that might satisfy the built-in classifier, a custom sensitive information type was created specifically for synthetic lab data.

This became an important troubleshooting lesson: **validate the classifier independently before troubleshooting the entire DLP policy.**

**Evidence**

![Policy configured in simulation mode](screenshots/01-simulation-mode.png)

![Simulation running while the built-in SSN rule produced no expected match](screenshots/08-simulation-in-progress.jpg)

---

### Phase 5 — Custom Sensitive Information Type

A custom SIT was created:

**Name:** `HR Employee SSN - Lab`

**Purpose:** Detect synthetic SSN-formatted data used only in the HR DLP lab.

#### Primary element

Regular expression:

```regex
(\d{3}-\d{2}-\d{4})
```

- Regex ID: `HR_SSN_Regex`
- Match type: String match
- Recommended confidence: High
- Character proximity: 300

#### Supporting keywords

The classifier also looks for HR/SSN context near the regex match:

```text
Social Security Number
SSN
Social Security
SSN Number
```

After creation, the custom classifier appeared in Microsoft Purview under **Sensitive info types** as **HR Employee SSN - Lab**. This confirms that the custom SIT was successfully created and available for use in DLP policies.

![Custom HR Employee SSN Lab sensitive information type in Microsoft Purview](2026-12-15%2012_50_25-C__Users_drolle_Desktop_2026-12-15%2012_32_50-Home%20-%20File%20Explorer.png%20-%20Greenshot.png)

The test document was then evaluated directly against the custom SIT.

**Result:** The custom SIT successfully detected the synthetic SSN-formatted value at Low, Medium, and High confidence.

The DLP rule was updated to use:

```text
Content is shared from Microsoft 365
    → with people outside my organization

AND

Content contains
    → HR Employee SSN - Lab
    → High confidence
    → Instance count: 1 to Any
```

**Evidence**

After the custom classification logic was incorporated into the DLP workflow, notification and incident-reporting behavior was configured for validation.

![User notification configuration](screenshots/04-user-notifications.png)

![Incident reporting configuration](screenshots/05-incident-reporting.png)

---

### Phase 6 — Simulation and Detection Validation

The policy was run in **simulation with notifications** before enforcement.

After the custom SIT was added, a fresh SharePoint upload displayed a sensitive-information warning. The simulation was restarted and allowed to finish policy synchronization before another controlled external-sharing event was generated.

A fresh validation document was then shared externally.

**Validated results:**

- SharePoint recognized the document as containing sensitive information.
- The external-sharing condition matched.
- `HR Employee SSN - Lab` matched.
- Microsoft 365 generated a DLP notification email.
- SharePoint displayed a policy tip identifying both matching conditions.

**Evidence**

![DLP notification email](screenshots/05-detection-investigation/01-dlp-notification-email.webp)

The notification explicitly identified:

- Item shared with people outside the organization
- Sensitive information type: `HR Employee SSN - Lab`

This established that the detection path was working before enforcement was enabled.

---

### Phase 7 — Alert Troubleshooting

Administrative alerting and incident reporting were configured with **High** severity.

During troubleshooting:

- **Send an alert to admins when a rule match occurs** was enabled.
- Email incident reporting was enabled.
- An explicit administrator recipient was added to the alert configuration.
- A new document was used to create a fresh test event after policy synchronization.

The user-facing DLP notification and SharePoint policy tip were generated successfully, while the expected administrative alert behavior was not consistently observed during the simulation tests.

Rather than changing the already-proven detection logic, this was documented separately as an alert/reporting observation.

This distinction was important:

**Detection and notification were validated independently from administrative alert delivery.**

---

### Phase 8 — Enforcement

After simulation validated the detection logic, the DLP policy was moved from simulation into **active enforcement**.

The Purview Policies page confirmed that **HR Sensitive Data Protection - SSN** was:

- **Mode:** On
- **Policy sync status:** Sync completed
- **Location:** SharePoint sites

This provided direct evidence that the policy had been enabled and successfully synchronized before the final enforcement tests were performed.

![DLP policy enabled with Mode On and sync completed](screenshots/2026-12-15%2012_43_57-C__Users_drolle_Desktop_2026-12-15%2012_32_50-Home%20-%20File%20Explorer.png%20-%20Greenshot.png)

No changes were made to the working classifier or conditions. The configured action remained:

**Block only people outside the organization**

After the enabled policy synchronized, SharePoint displayed restriction indicators on the affected test documents.

![Protected SharePoint documents after policy enforcement](screenshots/06-enforcement-validation/01-protected-sharepoint-documents.webp)

---

### Phase 9 — Final Enforcement Validation

A controlled external-sharing attempt was performed against the protected test document.

SharePoint prevented the share and displayed:

> This item contains sensitive information. It can't be shared with people outside your organization.

The **Send** control was unavailable, demonstrating that the policy was enforcing the configured restriction rather than only warning the user.

**Evidence**

![External sharing blocked](screenshots/06-enforcement-validation/02-external-sharing-blocked.webp)

The policy-tip details also identified both reasons for the block:

- Item is shared with people outside the organization.
- Item contains `HR Employee SSN - Lab`.

![Enforcement policy tip](screenshots/06-enforcement-validation/03-enforcement-policy-tip.webp)

### Final Result

```text
Synthetic SSN-formatted data
        ↓
Custom SIT detection
        ↓
External-sharing condition matched
        ↓
Purview DLP rule matched
        ↓
User notification + policy tip
        ↓
Policy enabled
        ↓
External sharing blocked
```

**Result: Successful end-to-end DLP enforcement validation.**

## Troubleshooting & Lessons Learned

### 1. New Microsoft 365 Resources May Require Propagation Time

The HR SharePoint site did not immediately appear in the Purview location picker. The lab continued with a broader SharePoint scope rather than treating portal propagation as a policy failure.

### 2. Block External Requires Specific Condition Ordering

Purview required the external-sharing condition to be the first condition when the **Block External** action was used. Reordering the rule resolved the configuration error.

### 3. Test the Classifier Independently

The built-in U.S. SSN SIT did not classify the synthetic values used in this lab. Testing the SIT independently isolated the issue from the rest of the DLP policy.

### 4. Custom SITs Are Useful for Controlled Lab Data

A custom regex plus contextual keywords provided deterministic classification for synthetic test data without using real PII.

### 5. Fresh Test Events Matter

A new document was used after alert/configuration changes to avoid confusing previous document activity with a new validation event.

### 6. Detection, Notification, Alerting, and Enforcement Are Separate Validation Points

The project validated each layer independently instead of assuming that one successful component proved the entire control path.

### 7. Keep Failed Attempts

The failed built-in SIT tests, condition-order error, zero-match simulation, and alert troubleshooting were retained because they demonstrate the investigation process rather than presenting an unrealistic first-attempt success.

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

Screenshots are redacted where necessary to remove personal email addresses, tenant-specific identifiers, unnecessary URLs, and other information not required to demonstrate the control.

## Skills Demonstrated

- Microsoft Purview DLP policy design
- Custom Sensitive Information Type creation
- Regex and contextual keyword classification
- SharePoint Online data protection
- External-sharing controls
- DLP simulation and staged deployment
- Policy tips and user notifications
- DLP incident/alert configuration
- Security control troubleshooting
- Classification testing and root-cause isolation
- Microsoft 365 security administration
- Data-protection validation methodology
- Technical security documentation

## Project Status

✅ **Complete**

Validated outcome: **Sensitive HR test content containing synthetic SSN-formatted data was detected by a custom Purview SIT and prevented from being shared outside the organization by an enforced Microsoft Purview DLP policy.**
