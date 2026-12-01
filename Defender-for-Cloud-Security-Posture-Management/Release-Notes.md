# Microsoft Defender for Cloud Security Posture Management

Welcome to the **Microsoft Defender for Cloud Security Posture Management** release notes. On this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
  <summary>2026-12-01</summary>

## Release Date: 2026-12-01

### Summary of Changes

- Updated the Getting Started page to reflect the latest product terminology and improve content clarity. Refreshed the lab architecture diagram and upgraded the VM SKU from D4s v3 to D4s v5.

### Infrastructure Changes

- Updated the VM SKU from D4s v3 to D4s v5.

### Content Changes

- Refreshed the Getting Started page with the latest product terminology.
- Reviewed and updated the introductory content for clarity and consistency.

### Screenshot Updates

- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.

### Testing Notes

- **Testing Date**: 2026-12-01

Testing activities were carried out on the same date to validate the latest content, screenshots, and feature behavior.

### Testing Scope

- Performed complete end-to-end lab testing with the new content. Verified all instructions, interactions, and user flows with the latest UI. 
- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

----
</details>

<details>
  <summary>2026-11-02</summary>

## Release Date: 2026-11-02

### Summary of Changes

Performed comprehensive end-to-end validation of all Microsoft Defender for Cloud lab modules, updated company context for consistency across all lab scenarios (Contoso → Zava), refreshed screenshots to reflect the latest Azure portal experience, and refined instructional wording and grammar throughout the guide for improved clarity and consistency.

### Infrastructure Changes

NA

### Content Changes

- Updated instructions and corrected grammatical errors.
- Refreshed screenshots to match the latest Azure portal experience.
- Added a note explaining that dashboard numbers may vary depending on the user's environment.

### Screenshot Updates

- Updated the lab guide images to match the latest UI.
- Refreshed screenshots to match the latest Azure portal experience.

### Testing Notes

- **Testing Date**: 2026-11-02

### Testing Scope

Validated all Microsoft Defender for Cloud lab modules, including instructions, navigation steps, screenshots, and company references, and verified that the screenshots reflect the latest Azure portal experience. The content was also reviewed for grammatical and formatting issues.

----
</details>

<details>
  <summary>2026-09-07</summary>

## Release Date: 2026-09-07

### Summary of Changes

Performed comprehensive end-to-end validation of all Microsoft Defender for Cloud lab modules, updated company context for consistency across all lab scenarios (Contoso → Zava), refreshed screenshots to reflect the latest Azure portal experience, and refined instructional wording and grammar throughout the guide for improved clarity and consistency.



### Infrastructure Changes

NA

### Content Changes

- Updated instructions and corrected grammatical errors.
- Refreshed screenshots to match the latest Azure portal experience.
- Added a note explaining that dashboard numbers may vary depending on the user's environment.

### Screenshot Updates

#### Environment & Setup Navigation (3 Images)
- **`images/ayl.png`** → "Access Your Lab Guide"
  - Replaces: `18042026(1).jpg`
  - Used in: **Lab 00, Accessing Your Lab Environment section**
  - Shows: VM and lab guide access interface within web browser
  
- **`images/env1.png`** → "Explore Lab Resources - Environment Tab"
  - Replaces: `env.png`
  - Used in: **Lab 00, Exploring Your Lab Resources section**
  - Shows: Environment tab displaying Azure credentials for lab access

- **`images/split1.png`** → "Split Window Feature"
  - Replaces: `split.png`
  - Used in: **Lab 00, Utilizing the Split Window Feature section**
  - Shows: Location of Split Window button and split view interface

#### Dashboard & Overview Navigation (3 Images)
- **`images/wn.png`** → "What's New Release Notes"
  - Replaces: `L2T1S3.2-2304.png`
  - Used in: **Lab 02, Task 1: Understanding Microsoft Defender for Cloud Dashboard**
  - Shows: Latest Microsoft Defender for Cloud release notes and feature updates

- **`images/sp.png`** → "Security Posture - High-Level Summary Numbers"
  - Replaces: `M1-T1-S5.png`
  - Used in: **Lab 02, Task 1, Step 4**
  - Shows: Top menu bar displaying subscriptions count, assessed resources, attack paths discovered, and active security alerts
  - **Added Note:** "The exact numbers shown for subscriptions, assessed resources, attack paths, and security alerts may vary for each user, depending on their environment's configuration and current security posture."

- **`images/score.png`** → "Security Posture Tile - Secure Score"
  - Replaces: `M1-T1-S8.png`
  - Used in: **Lab 02, Task 1, Step 5**
  - Shows: Current Secure Score with completed controls count and total recommendations

#### Recommendations & Filtering (3 Images)
- **`images/rec.png`** → "Recommendations Page Overview"
  - Replaces: `L2T3S1.png`
  - Used in: **Lab 02, Task 3: Exploring Security Controls and Recommendations, Step 1**
  - Shows: Recommendations list interface with all recommendation details and filters

- **`images/csv.png`** → "Download CSV Report Button"
  - Replaces: `L2T3S3.png`
  - Used in: **Lab 02, Task 3, Step 3**
  - Shows: Download CSV report option for exporting resource snapshots and health status

- **`images/sapa.png`** → "Storage Account Public Access Recommendation"
  - Replaces: `L2T3S4-2304.png`
  - Used in: **Lab 02, Task 3, Step 4**
  - Shows: Search results highlighting "Storage account public access should be disallowed" security recommendation

### Testing Notes

- **Testing Date**: 2026-09-07

### Testing Scope 
Validated all Microsoft Defender for Cloud lab modules, including instructions, navigation steps, screenshots, and company references, and verified that the screenshots reflect the latest Azure portal experience. The content was also reviewed for grammatical and formatting issues.

----
</details>

<details>
  <summary>2026-08-19</summary>

## Release Date: 2026-08-19

### Summary of Changes

Made minor content and formatting updates across several module files to improve clarity and troubleshooting guidance.

### Infrastructure Changes

N/A

### Content Changes

- modules/module1-mdcwalkthrough.md
  - Added a new action step: "You'll create two standards and then review the 'Lowest compliance standard' values to confirm the changes."
  - Added a troubleshooting note instructing learners to refresh the Security posture page if values don't load.
  - Minor punctuation and formatting fixes (e.g., changed "Recommendations (1)" to "Recommendations.").

- modules/module2-understanding-your-cloudattack-surface.md
  - Minor formatting/whitespace adjustment in an explanatory note.

- modules/module3-dashboards.md
  - Added terminal punctuation (periods) to each completed-item bullet in the lab summary.

- modules/module4-governance-rule.md
  - Added terminal punctuation (period) to the completed-item summary.

### Screenshot Updates

N/A

### Testing Notes

- **Testing Date**: 2026-08-19

### Testing Scope

Performed content review and validation to ensure updates render correctly and improve learner guidance; verified formatting and troubleshooting text display as intended.

</details>

<details>
  <summary>2026-07-30</summary>

## Release Date: 2026-07-30

### Summary of Changes

Performed end-to-end validation of the lab, updated the AKS Kubernetes version from 1.33.2 to 1.34.3 to align with the currently supported AKS release, and refreshed screenshots throughout the guide to reflect the latest Azure portal experience. Also added navigation screenshots and standardized the numbering and formatting of instructional steps for improved clarity and consistency.

### Infrastructure Changes

Updated the AKS Kubernetes version from 1.33.2 to 1.34.3 in the deployment template to ensure compatibility with the currently supported AKS release.

### Content Changes

- Standardized the numbering and formatting of instructional steps across the guide.

- Added navigation screenshots to improve the user experience.

### Screenshot Updates

- Lab 02 > Task 4 > Step 13,14 Run option and Save as option layout has updated.

### Testing Notes

- **Testing Date**: 2026-07-30

### Testing Scope 

Performed complete end-to-end lab testing. Verified all instructions, deployment flow, interactions, and user experience with the latest Azure portal UI and the updated AKS Kubernetes version.

</details>

<details>
  <summary>2026-07-17</summary>

## Release Date: 2026-07-17

### Summary of Changes

Performed end-to-end validation of the lab and updated screenshots throughout the guide to reflect the latest Azure portal experience. Added screenshots for navigation to the next page and standardized the numbering and formatting of all instructional steps for improved clarity and consistency.

### Infrastructure Changes

NA

### Content Changes

NA

### Screenshot Updates

- Lab 04 > Task 3 > Step 8,9,10 Updated blured the sensitive information of Azure Workbook.
- Across the guide added the navigation screenshot.

### Testing Notes

- **Testing Date**: 2026-07-17

### Testing Scope 

Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI.

</details>

<details>
  <summary>2026-06-10</summary>

## Release Date: 2026-06-10

### Summary of Changes

Performed end-to-end validation of the lab and refreshed screenshots across the guide to align with the current Azure and CloudLabs experience. Updated screenshots affected by UI changes and standardized images to meet current screenshot checklist requirements.

### Infrastructure Changes

- No infrastructure changes were made as part of this release.
- Existing lab environment configuration remains unchanged.

### Content Changes

NA

### Screenshot Updates

- Replaced outdated CloudLabs environment screenshots.
- Updated resource group screenshots with current naming conventions.
- Refreshed Azure portal screenshots impacted by UI changes.
- Standardized screenshots across Labs 01–05 according to internal screenshot quality guidelines and checklist standards.

### Testing Notes

- **Testing Date**: 2026-06-09

### Testing Scope 

Completed end-to-end testing of the lab after all updates and verified that the screenshots match the current Azure and CloudLabs experience. Confirmed that the task flow, navigation, and instructional content remain accurate and unchanged, and validated all links and formatting throughout the guide.

</details>

<details>
  <summary>2026-05-15</summary>

## Release Date: 2026-05-15

### Summary of Changes

Minor updates have been made to the lab, including the addition of a Lab Scenario, UI updates, refreshed screenshots, and refined instructions to improve clarity and accuracy.

### Infrastructure Changes

N/A

### Content Changes

- Added detailed lab scenarios, resolved typographical and formatting inconsistencies, and corrected step numbering to improve the overall accuracy, structure, and readability of the lab guide.
- In Lab 2, Task 1, Step 4: Corrected typographical errors to improve the accuracy and readability of the lab guide.
- Lab 2, Task 4, Step 13 & 14: Updated the content to align with the lab workflow and improve the overall instructional flow and consistency.

### Screenshot Updates

- Modified the screenshot on the starting page to mask unique IDs and prevent exposure of sensitive information.
- Lab 2, Task 4, Step 13 & 14: Updated the screenshots to align with the latest UI changes and ensure consistency with the current user experience.
- Lab 4, Task 3, Step 4: Added step numbers to the screenshots to improve workflow navigation and help users follow the lab instructions more effectively.

### Testing Notes

- **Testing Date**: 2026-05-15

### Testing Scope 

Validation covered infrastructure compatibility, lab workflow continuity, content accuracy, screenshot alignment with the latest UI, verification of updated lab scenarios, correction of typographical issues, and validation of revised step numbering and instructional flow.

</details>

<details>
  <summary>2026-04-20</summary>

## Release Date: 2026-04-20

### Summary of Changes

Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Several instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners. Step-level guidance has been improved in multiple tasks to reduce ambiguity and ensure smoother navigation during the lab.

### Infrastructure Changes

N/A

### Content Changes

Updated the lab guide to ensure consistency in the UI experience and improve overall clarity.

### Screenshot Updates

Multiple screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.

### Testing Notes

- **Testing Date**: 2026-04-20

  Testing activities were carried out on the same date to validate the content, screenshots, and feature behavior.

### Testing Scope 

- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI. 
- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
  <summary>2026-04-03</summary>

## Release Date: 2026-04-03

### Summary of Changes 

-  Minor updates have been made, including UI updates, refreshed screenshots, and refined instructions to improve clarity and accuracy.

### Infrastructure Changes

- N/A

### Content Changes

- Updated the lab guide with refined instructions to improve clarity and accuracy.

### Screenshot Update

- Updated the screenshot for Attack Path Analysis to reflect only the settings for READ-ONLY task.

### Testing Notes

- **Testing Date**: 2026-04-03

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2026-03-06</summary>

## Release Date: 2026-03-06

### Summary of Changes 

- Introduced a **Temporary Access Password (TAP) authentication mechanism** to optimize the user authentication workflow. This enhancement minimizes repeated Multi-Factor Authentication (MFA) prompts in controlled scenarios, enabling users to access resources more efficiently while maintaining security standards.

### Infrastructure Changes

- Enabled support for **Temporary Access Password-based authentication flows**, allowing users to authenticate using a time-bound credential that temporarily bypasses standard MFA verification where applicable.

### Content Changes

- Updated authentication-related documentation and instructions to incorporate the **Temporary Access Password workflow**, ensuring users can easily follow the updated login process.

### Screenshot Update

- Added and updated screenshots reflecting the **Temporary Access Password sign-in process**, aligning the visuals with the current authentication interface and improving instructional clarity.

### Testing Notes

- **Testing Date**: 2026-03-06

### Testing Scope 

- Conducted end to end testing of contenvalidation of the Temporary Access Password authentication flow, including verification of MFA bypass behavior, user login success scenarios, documentation accuracy, and alignment between screenshots and the latest UI.

-------------

</details>

<details>
  <summary>2026-01-31</summary>

## Release Date: 2026-01-31


### Summary of Changes 

-  Minor updates have been made, including UI updates, refreshed screenshots, and refined instructions to improve clarity and accuracy.

### Infrastructure Changes

- NA

### Content Changes

- NA  

### Screenshot Update

- Updated a few screenshots to match the latest UI, making the instructions clearer and improving the overall experience.
  
### Testing Notes

- **Testing Date**: 2026-01-31

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2026-01-08</summary>

## Release Date: 2026-01-08


### Summary of Changes 

-  Minor updates have been made, including UI updates, refreshed screenshots, and refined instructions to improve clarity and accuracy.

### Infrastructure Changes

- NA

### Content Changes

- NA  

### Screenshot Update

- Updated a few screenshots to match the latest UI, making the instructions clearer and improving the overall experience.
  
### Testing Notes

- **Testing Date**: 2026-01-08

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2025-11-17</summary>

## Release Date: 2025-11-17


### Summary of Changes 

-  Minor updates have been made, including clearer UI screenshots and refined instructions to improve clarity and accuracy.

### Infrastructure Changes

- NA

### Content Changes

- Included detailed navigation instructions in each lab.  

### Screenshot Update

- Updated few screenshots to make the instructions clearer and improve the overall experience.
  
### Testing Notes

- **Testing Date**: 2025-11-17

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2025-10-16</summary>

## Release Date: 2025-10-16

### Summary of Changes 

-  Minor updates have been made, including clearer UI screenshots and refined instructions to improve clarity and accuracy. The validation for the Governance rule has been removed due to an authentication method issue. 

### Infrastructure Changes

- NA

### Content Changes

- Included detailed navigation instructions to enable Defender CSPM Plan.  

### Screenshot Update

- Updated multiple screenshots to make the instructions clearer and improve the overall experience.
  
### Testing Notes

- **Testing Date**: 2025-10-16

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2025-09-19</summary>

## Release Date: 2025-09-19

### Summary of Changes 

-  Added explicit navigation steps in the lab guide and incorporated multiple screenshots to improve clarity and ensure correct environment access.

### Infrastructure Changes

- NA

### Content Changes

- Included detailed navigation instructions to ensure users access the appropriate development environment.

### Screenshot Update

- Updated multiple screenshots to make the instructions clearer and improve the overall experience.
  
### Testing Notes

- **Testing Date**: 2025-09-18

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2025-08-20</summary>

## Release Date: 2025-08-20

### Summary of Changes

Minor updates, including clearer UI screenshots and refined instructions for improved clarity and accuracy.   

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated a few clearer screenshots.
      
### Testing Notes

- **Testing Date**: 2025-08-20

### Testing Scope 

 Conducted end-to-end architecture validation and RBAC/policy checks. And updated few instructions. 

---
</details>

<details>
  <summary>2025-07-28</summary>

### Release Date: 2025-07-28
  
- **Testing Date**: 2025-07-25

## Infrastructure Changes

  NA
  
## Content Changes

  NA

## Screenshot Updates

- **Change**: Updated several screenshots to highlight step numbers and to conceal unnecessary details for clarity and consistency.

## Validation

  NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps and updated the content to incorporate revised instructions and notes.

---
</details>

<details>
  <summary>2025-05-15</summary>

### Release Date: 2025-05-15
  
- **Testing Date**: 2025-05-15

## Infrastructure Changes

  NA
  
## Content Changes

  NA

## Screenshot Updates

- **Change**: Updated a screenshot to align with recent interface enhancements and improve visual clarity.


## Validation

  NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps, updated the content to reflect the latest UI changes, and reorganized exercises for better alignment with the overall lab flow.

---
</details>

<details>
  <summary>2025-06-16</summary>

### Release Date: 2025-06-16
  
- **Testing Date**: 2025-06-16

## Infrastructure Changes

  NA
  
## Content Changes

  NA

## Screenshot Updates

- **Change**: Updated a screenshot to align with recent interface enhancements and improve visual clarity.

## Validation

  NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps, updated the content to reflect the latest UI changes, and reorganized exercises for better alignment with the overall lab flow.

---
</details>

