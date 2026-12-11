# Build A Fabric Real-Time Intelligence Solution

Welcome to the **Build A Fabric Real-Time Intelligence Solution** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team.`

`Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes
<details>
<summary>2026-12-11</summary>

## Release Date: 2026-12-11

### Summary of Changes

Updated the **Build A Fabric Real-Time Intelligence Solution in a Day** lab guide to align with the latest Microsoft Fabric experience. This update replaces outdated **Data Activator** references with **Activator**, corrects item names and UI labels, improves instructions across Getting Started and Exercises 1–4, and refreshes screenshots to provide a clearer and more consistent learner experience.

### Infrastructure Changes
- NA

### Content Changes
- **Getting Started:** Updated **Data Activator** references to **Activator**, simplified the Architecture description, added diagram alt text, and improved formatting.
- **Exercise 1:** Clarified the workspace naming note to explain how the Deployment ID ensures uniqueness and corrected minor formatting issues.
- **Exercise 2:**
  - Corrected the Eventstream name to **WebEventsStream_ES**.
  - Improved Task 3 and Task 4 instructions and clarified the GIF note.
- **Exercise 3:**
  - Clarified the Lakehouse schema note and query editor instructions.
  - Removed the outdated `createAll.kql` reference.
- **Exercise 4:**
  - Renamed Task 3 to **Create an Activator rule** and updated related references.
  - Changed the notification action from Teams message to e-mail.
  - Updated the Activator condition to **Is greater than**.
  - Corrected dashboard tile names to **Clicks by Hour**, **Impressions by Hour**, and **Impressions by Location**.
  - Updated the logo snippet formatting and clarified that the logo is provided as a sample.

### Screenshot Updates
- Renamed 5 screenshots and moved them to the `media/new/` folder for consistent organization.
- Refreshed and optimized approximately 20 existing screenshots and GIFs to reflect the latest Microsoft Fabric interface.
- Updated screenshot references across Exercises 3–4 and the guided labs to ensure consistency with the instructions.

### Testing Notes
- **Testing Date:** 2026-12-11

### Testing Scope
- Performed end-to-end testing and validation of the lab to ensure all exercises execute successfully.
- Verified that the updated instructions and UI labels match the current Microsoft Fabric experience.
- Confirmed that **Activator** references, e-mail notifications, and rule conditions are consistent throughout the lab.
- Validated the corrected Eventstream, file, and table names against the lab instructions.
- Checked that the updated screenshots, GIFs, and guided lab references display correctly.
- Verified that the step sequence, formatting, and expected outputs are consistent across all exercises.

---

</details>
<details>
  <summary>2026-12-02</summary>

## Release Date: 2026-12-02

### Summary of Changes

Updated the **Build A Fabric Real-Time Intelligence Solution in a Day** lab guide to align with the latest Microsoft Fabric experience. This update replaces the old pencil-icon editing steps with the new node-based configuration pane, clarifies the Eventstream, Eventhouse and Real-Time Dashboard instructions, corrects step numbering, and refreshes screenshots for a smoother learner experience.

### Infrastructure Changes

- NA

### Content Changes

- **Getting Started:** Improved the formatting of the **Cancel** pop-up note.
- **Exercise 1:** Simplified workspace creation by combining the **Workspaces** and **+ New workspace** steps, and by expanding **Advanced** as part of entering the workspace name.
- **Exercise 2:**
  - Updated the Eventstream steps to select a node and configure it in the right-hand pane, instead of using the pencil icon (DerivedStream, Eventhouse and Filter).
  - Clarified the **+ → Add destination → Configure** flow for each destination.
  - Added numbered callouts to the Filter configuration table.
  - Corrected the step numbering.
- **Exercise 3:** Updated the **Query with code** step to use the **Query** drop-down in the toolbar.
- **Exercise 4:**
  - Added the **Live refresh is on → Save changes** step for dashboard auto-refresh.
  - Combined the Email action and workspace selection steps.
  - Corrected wording in the Activator rule (**Is greater than**, **Occurrence**).

### Screenshot Updates

- Refreshed screenshots across Getting Started and Exercises 1–4 to reflect the latest Fabric interface.
- Added new screenshots for the Eventhouse configuration and the **Live refresh is on** dialog.
- Removed an outdated screenshot from Exercise 2.

### Testing Notes

- **Testing Date:** 2026-12-02

### Testing Scope

- Performed end-to-end validation of the lab to ensure all exercises execute successfully.
- Reviewed all updated steps against the current Microsoft Fabric experience.
- Confirmed that the node-based configuration steps in Exercise 2 match the portal.
- Verified that the callout numbers match the screenshots, and that the step numbering is continuous.
- Checked that the screenshots, instructions and expected outputs are consistent throughout the lab.

---

</details>
<details>
  <summary>2026-11-10</summary>

## Release Date: 2026-11-10

### Summary of Changes

Updated the **Build A Fabric Real-Time Intelligence Solution in a Day** lab guide to align with the latest Microsoft Fabric experience. This update refreshes screenshots, updates workspace creation and Real-Time Dashboard instructions, adds important configuration guidance for Eventstream setup, removes outdated troubleshooting content, and improves overall consistency and learner experience.

### Infrastructure Changes

- NA

### Content Changes

- Updated workspace creation instructions to include Fabric capacity selection.
- Removed outdated notebook error troubleshooting guidance from Exercise 2.
- Improved formatting and callout consistency across Exercise 1 and Exercise 4.
- Refined lab instructions for improved learner clarity and ease of execution.

### Screenshot Updates

- Refreshed multiple screenshots throughout the lab to reflect the latest Fabric interface and branding.
- Updated images to align with the current Microsoft Fabric user experience.

### Testing Notes

- **Testing Date:** 2026-11-10

### Testing Scope

- Performed end-to-end validation of the lab to ensure all exercises execute successfully.
- Verified that workspace creation and Real-Time Dashboard instructions match the current Fabric experience.
- Confirmed that the schema-aware eventstream warning is correctly placed and easy for learners to follow.
- Validated that all updated screenshots accurately reflect the latest portal experience.
- Ensured consistency between instructions, screenshots, expected outputs, and validation steps throughout the lab
---

</details>

<details>
  <summary>2026-10-14</summary>

## Release Date: 2026-10-14

### Summary of Changes

Updated the **Build A Fabric Real-Time Intelligence Solution in a Day** lab guide to align with the latest Microsoft Fabric experience. This update refreshes screenshots, updates workspace creation and Real-Time Dashboard instructions, adds important configuration guidance for Eventstream setup, removes outdated troubleshooting content, and improves overall consistency and learner experience. The lab template was also updated to use **F8 Fabric Capacity** for the lab environment.

### Infrastructure Changes

- Updated the lab deployment template to provision and use **F8 Fabric Capacity** for the lab environment.
- Updated the virtual machine size to **Standard_D2s_v5**.
- Updated `pyodbc>=5.2.0` in the **Generate_synthetic_web_events** notebook to ensure compatibility with the latest dependency requirements.

### Content Changes

- Updated workspace creation instructions to include Fabric capacity selection.
- Clarified the latest Real-Time Dashboard creation workflow.
- Added a warning in Exercise 2 to keep the **schema-aware eventstream** option disabled during setup.
- Removed outdated notebook error troubleshooting guidance from Exercise 2.
- Improved formatting and callout consistency across Exercise 1 and Exercise 4.
- Refined lab instructions for improved learner clarity and ease of execution.

### Screenshot Updates

- Added a new screenshot in Exercise 2.
- Refreshed multiple screenshots throughout the lab to reflect the latest Fabric interface and branding.
- Updated images to align with the current Microsoft Fabric user experience.

### Testing Notes

- **Testing Date:** 2026-10-14

### Testing Scope

- Performed end-to-end validation of the lab to ensure all exercises execute successfully.
- Verified that workspace creation and Real-Time Dashboard instructions match the current Fabric experience.
- Confirmed that the schema-aware eventstream warning is correctly placed and easy for learners to follow.
- Validated that all updated screenshots accurately reflect the latest portal experience.
- Ensured consistency between instructions, screenshots, expected outputs, and validation steps throughout the lab
---

</details>
<details>
  <summary>2026-09-25</summary>

## Release Date: 2026-09-25

### Summary of Changes

Updated the Build-A-Fabric Real-Time Intelligence lab guide to align with the latest Microsoft Fabric portal experience. This PR refreshes and replaces outdated screenshots, updates UI labels and workflows to reflect current Fabric wording, standardizes scenario language, and improves instructional clarity and onboarding guidance. All changes are documentation and media updates — no infrastructure changes.

### Infrastructure Changes

- N/A

### Content Changes

- Refined instructions across the lab guide for better clarity, consistency, and ease of execution.

### Screenshot Updates

- Updated screenshots across the lab to match the latest UI experience.

### Testing Notes

- **Testing Date:** 2026-09-25

### Testing Scope

- Performed end-to-end validation of the lab to ensure all tasks and exercises execute successfully without issues.
- Verified that all lab instructions are accurate, sequential, and aligned with the current Microsoft Fabric portal experience.
- Validated all portal UI changes and confirmed that the screenshots accurately reflect the latest interface.
- Ensured the lab guide, screenshots, expected outputs, and validation steps remain consistent throughout the lab after incorporating the latest updates.
- Verified that the overall learner experience is seamless and that no regressions were introduced by the recent changes.
---

</details>

<details>
  <summary>2026-09-01</summary>

## Release Date: 2026-09-01

### Summary of Changes

Updated the Build-A-Fabric Real-Time Intelligence lab guide to align with the latest Microsoft Fabric portal experience. This PR refreshes and replaces outdated screenshots, updates UI labels and workflows to reflect current Fabric wording, standardizes scenario language, and improves instructional clarity and onboarding guidance (including zoom and virtual machine view resizing). All changes are documentation and media updates — no infrastructure changes.

### Infrastructure Changes

Changed the Url from old github repository to cloudlabs storage account for downloading the files inside the C drive - labfiles

### Content Changes

- Aligned step-by-step instructions with the current Fabric UI (e.g., "Visualization" → "Visual setup", "Done" → "Apply", "Live refresh (Recommended)").
- Standardized scenario and example names to "Contoso" (replacing prior "AdventureWorks" references) for consistency.
- Clarified connection and dialog-handling instructions (e.g., guidance for "Introducing task flows", "Welcome to Eventhouse", and the "Connection method" dialog with recommended "Passthrough identity").
- Added explicit lab environment guidance:
  - New "Lab Guide Zoom In/Zoom Out" instructions and screenshot.
  - New "Resize the Virtual Machine View" guidance and screenshot (how to use the slider between the VM and guide panes).
- Rewrote and tightened multiple procedure steps to match observed UI flows and reduce ambiguity (improved sequencing, clearer callouts, consistent terminology).
- Removed/updated obsolete preview labels (e.g., "Map (preview)" → "Map") and simplified outdated anomaly-detection preview content.
- Replaced local AdventureWorks logo reference in one place with an externally-hosted logo URL to ensure accessibility in the lab environment.
- Updated header names and small structural edits (e.g., "## 📖 Overview" → "## 📖 Lab Overview"; "## ⚙️ Pre-requisites" → "## ⚙️ Prerequisites").

### Screenshot Updates

- Replaced outdated images and added 38 new media assets under Lab_Files/media/ to reflect the current Fabric portal visuals and updated button/label text.
- Updated image references throughout the guide to use the new media filenames (moved many references from media/new/* to media/*).
- Replaced several "Next" / navigation button images and numerous visual setup screenshots (charts, maps, stat tiles, anomaly visuals, logo and layout images).
- Added screenshots for onboarding flows and popups (trial activation, Stay Signed In, Cancel/OK dialogs) to match the tested experience.

### Testing Notes

- **Testing Date:** 2026-09-01

### Testing Scope

- Performed end-to-end validation of the lab to ensure all tasks and exercises execute successfully without issues.
- Verified that all lab instructions are accurate, sequential, and aligned with the current Microsoft Fabric portal experience.
- Validated all portal UI changes and confirmed that the screenshots accurately reflect the latest interface.
- Ensured the lab guide, screenshots, expected outputs, and validation steps remain consistent throughout the lab after incorporating the latest updates.
- Verified that the overall learner experience is seamless and that no regressions were introduced by the recent changes.
---

</details>

<details>
  <summary>2026-07-22</summary>

## Release Date: 2026-07-22

### Summary of Changes

Updated the lab guide to align with the latest Microsoft Fabric portal experience by refreshing screenshots, updating UI references, and improving instructional clarity. Added guidance for resizing the virtual machine view and updated dashboard-related workflows to reflect the latest Fabric UI.

### Infrastructure Changes

NA

### Content Changes

- Improved overall instructional clarity and aligned the lab guide with the latest Microsoft Fabric portal experience.

### Screenshot Updates

- Updated the screenshots based on the latest Microsoft Fabric portal experience.

### Testing Notes

- **Testing Date:** 2026-07-22

### Testing Scope

- Performed end-to-end validation of the lab to ensure all tasks and exercises execute successfully without issues.
- Verified that all lab instructions are accurate, sequential, and aligned with the current Microsoft Fabric portal experience.
- Validated all portal UI changes and confirmed that the screenshots accurately reflect the latest interface.
- Ensured the lab guide, screenshots, expected outputs, and validation steps remain consistent throughout the lab after incorporating the latest updates.
- Verified that the overall learner experience is seamless and that no regressions were introduced by the recent changes.
---

</details>

<details>
  <summary>2026-07-02</summary>

## Release Date: 2026-07-02

### Summary of Changes

Updated the lab guide to align with the latest Microsoft Fabric portal experience by refreshing screenshots, updating UI references, and improving instructional clarity. Added guidance for resizing the virtual machine view and updated dashboard-related workflows to reflect the latest Fabric UI.

### Infrastructure Changes

NA

### Content Changes

- Added the **Resize the Virtual Machine View** section to the **Getting Started** page.
- Improved overall instructional clarity and aligned the lab guide with the latest Microsoft Fabric portal experience.

### Screenshot Updates

- **Getting Started**
  - Added the **Resize the Virtual Machine View** section.

- **Exercise 2**
  - **Task 4:** Updated the screenshots to reflect the newly added **Set alert** option.

- **Exercise 3**
  - **Task 2 – Point 1:**
    - Updated the upload file screenshot to include the new **Materialized lake view** option.
  - **Task 2 – Point 2:**
    - Updated the screenshot by masking the visible ID.
  - **Task 3 – Point 1:**
    - Updated the upload file screenshot to include the new **Materialized lake view** option.
  - **Task 4 – (Point 10,11):**
    - Updated the screenshot to reflect the **Save to dashboard** option, replacing **Pin to dashboard**.

### Testing Notes

- **Testing Date:** 2026-07-02

### Testing Scope

- Performed end-to-end validation of the lab to ensure all tasks and exercises execute successfully without issues.
- Verified that all lab instructions are accurate, sequential, and aligned with the current Microsoft Fabric portal experience.
- Validated all portal UI changes and confirmed that the screenshots accurately reflect the latest interface.
- Tested all newly introduced features, workflows, and portal updates incorporated as part of this release.
- Verified that all resource deployments, configurations, and validation steps complete successfully and produce the expected outcomes.
- Confirmed that all hyperlinks, references, commands, and code snippets are accurate and function as expected.
- Ensured the lab guide, screenshots, expected outputs, and validation steps remain consistent throughout the lab after incorporating the latest updates.
- Verified that the overall learner experience is seamless and that no regressions were introduced by the recent changes.
---

</details>

<details>
  <summary>2026-06-16</summary>

## Release Date: 2026-06-16

### Summary of Changes

The screenshots and instructions have been refreshed to reflect the current UI, improve usability, and provide learners with additional context through real-world scenarios and enhanced guidance.

### Infrastructure Changes

NA

### Content Changes

- Added an overall lab scenario and exercise-level scenarios to provide learners with a real-world context.
- Exercises 1, 2, and 3:
  - Updated screenshots and step-by-step instructions to reflect the latest Microsoft Fabric Portal UI for creating new items and navigating the workspace.
  - Improved instructional text and descriptions for better clarity.
- Exercise 3: Added explanatory step before the KQL database script execution step to describe the purpose of creating Silver tables, transformation functions, and update policies.
- Exercise 4:
  - Updated Task 1 to align with the latest Real-Time Dashboard experience.
- Reorganized dashboard creation into multiple logical subtasks, making it easier for learners to build and understand each visualization.
- Updated instructions for creating visuals based on the revised Add visual workflow in the Fabric UI.
- Updated Task 2 instructions and screenshots for enabling dashboard auto-refresh as per the new Fabric UI. 

### Screenshot Updates

- Refreshed screenshots across Exercises 1, 2, 3, and 4 to match the latest Microsoft Fabric Portal experience.

### Testing Notes

- **Testing Date**: 2026-06-16

### Testing Scope 

- Performed end-to-end validation of the lab after incorporating the latest Microsoft Fabric Portal UI changes.  

---
</details>

<details>
  <summary>2026-05-28</summary>

## Release Date: 2026-05-28

### Summary of Changes

The lab documentation and screenshots have been updated to reflect changes in the Microsoft Fabric Real-Time Intelligence Dashboard UI. Button labels and field descriptions have been updated to match the current interface.

### Infrastructure Changes

NA

### Content Changes

- Exercise 4 Task 1:
  - Updated button label from "New tile" to "Add visual" across 6 instances where new visuals are added to the dashboard (steps 6, 13, 15, 18, 20, and 28).
  - Updated button label from "New text tile" to "Add Markdown" in step 36 when adding the logo markdown tile.

- Exercise 4 Task 3:
  - Updated button label from "Set alert" to "Add alert" in step 1 when configuring data activator alerts.
  - Updated condition field description from "On each event grouped by" to "On each event when" in the Condition table.
  - Updated Occurrence field value from "None" to "Every time the condition is met" in the Condition table.

### Screenshot Updates

- Performed the lab and updated 13 screenshots as per the new UI changes

### Testing Notes

- **Testing Date**: 2026-05-28

### Testing Scope 

- Performed end-to-end testing of the lab to validate functionality. Updated the content, improved the lab flow for better clarity, and refreshed the screenshots based on the latest UI changes.  

---
</details>
<details>
  <summary>2026-03-12</summary>

## Release Date: 2026-03-12

### Summary of Changes

The lab instructions and screenshots have been updated to align with the new Microsoft Fabric UI.

### Infrastructure Changes

NA

### Content Changes

- Exercise 1 – Task 1, Task 2  
- Exercise 2 – Task 4  
- Exercise 3 – Task 3  
- Exercise 4 – Task 2  

  Screenshots for the above tasks have been updated to reflect the new UI.

### Screenshot Updates

- Updated screenshots across all exercises based on the new Fabric UI.

### Testing Notes

- **Testing Date**: 2026-03-12

### Testing Scope 

Performed end-to-end testing of the lab to validate functionality. Updated the content, improved the lab flow for better clarity, and refreshed the screenshots based on the latest UI changes.  

---
</details>

<details>
  <summary>2026-02-19</summary>

## Release Date: 2026-02-19

### Summary of Changes

The lab instructions and screenshots have been updated to align with the new Microsoft Fabric UI. The steps have been simplified for better clarity and numbering has been added to the screenshots wherever required to improve user navigation.

### Infrastructure Changes

- Updated the OS Disk SKU from StandardHDD to StandardSSD. 

### Content Changes

- Exercise 1 Task 2:
  Updated the UI steps while creating a workspace. The License mode option is now shown as Fabric Trial instead of Trial.

- Exercise 4 Task 1:
  Previously, the RTI dashboard was created from the Fabric Workspace, and the KQL Database was added later as a data source. This approach resulted in an error while saving the dashboard due to an unidentified ScopeId.
  The steps have now been updated to create the RTI Dashboard directly from the KQL Database, which resolves the issue and allows the dashboard to be saved successfully.

### Screenshot Updates

- Updated screenshots across all exercises based on the new Fabric UI.
- Added numbering to screenshots wherever necessary for better understanding. 

### Testing Notes

- **Testing Date**: 2026-02-18

### Testing Scope 

Performed end-to-end testing of the lab to validate functionality. Updated the content, improved the lab flow for better clarity, and refreshed the screenshots based on the latest UI changes.  

---
</details>


<details>
  <summary>2026-01-30</summary>

## Release Date : 2026-01-30

### Summary of Changes

No Change Required.

### Infrastructure Changes

NA

### Content Changes

- **Change**: All instructions and screenshots are updated as per latest UI.

### Screenshot Updates

N/A

### Testing Notes

- **Testing Date**: 2026-01-30

### Testing Scope 

- Performed end-to-end testing of the lab functionality, Fabric trial capacity license features, lab workflow, content, and architecture diagram.

---
</details>

<details>
  <summary>2026-01-05</summary>
 
## Release Date: 2026-01-05
 
### Summary of Changes
 
-  Updated the guide with clearer, up-to-date UI screenshots and refined instructions for improved clarity.
 
### Infrastructure Changes
 
- NA
 
### Content Changes
 
- NA
 
### Screenshot Update
 
- Updated screenshots to enhance clarity in the instructions and improve the overall experience.
 
### Testing Notes
 
- **Testing Date**: 2026-01-05
 
### Testing Scope
 
- Validation included infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.
 
-------------
 
</details>

<details>
  <summary>2025-11-17</summary>

## Release Date: 2025-11-17

The internal testing is currently in progress, and the final pointers will be updated upon its completion.

</details>

<details>
  <summary>2025-10-13</summary>

## Release Date: 2025-10-13

### Summary of Changes

- Tested the lab end-to-end with UI up to date and smooth performance of the lab.

## Infrastructure Changes

NA

## Content Changes

NA

## Screenshot Updates

NA

## Testing Notes

- **Testing Date**: 2025-10-13

### Testing Scope

- Completed validation to ensure the revised navigation steps reliably direct users to the correct development environment, and verified the quality of the supporting documentation for improved clarity.
---
</details>

<details>
  <summary>2025-09-16</summary>

## Release Date: 2025-09-16

### Summary of Changes

The validation are implemented for this lab from 2025-09-11, few changes were made in lab guide for better understanding to enchance user experience.

### Infrastructure Changes

N/A

### Content Changes

Instructions have been changed to enhance the quality.

### Screenshot Updates

N/A

### Testing Notes

- **Testing Date**: 2025-09-11

### Testing Scope 

 Conducted end-to-end lab testing, the implemented validation are working properly. There are no issues in the lab.

---
</details>

<details>
  <summary>2025-08-18</summary>

## Release Date : 2025-08-18

### Summary of Changes

Minor instruction changes

### Infrastructure Changes

NA

### Content Changes

- **Change**: Few instructions were updated with minor changes for clarity.

### Screenshot Updates

N/A

### Testing Notes

- **Testing Date**: 2025-08-14

### Testing Scope 

- Performed end-to-end testing of the lab functionality, Fabric trial capacity license features, lab workflow, content, and architecture diagram.

---
</details>

<details>
  <summary>2025-07-28</summary>

## Infrastructure Changes

NA

## Content Changes

- **Change**: Revised certain instructions to enhance clarity and improve overall comprehension.

## Screenshot Updates

- **Change**: 
  1. Screenshots have been updated as per new UI changes and added the numberings in few images.
  2. Getting started page has been updated as per the new UI changes in the CloudLabs

## Validation

- **Change**: NA

## Testing Notes

- **Testing Date**: 2025-07-28

---
</details>
<details>
  <summary>2025-06-12</summary>

## Infrastructure Changes

NA

## Content Changes

- **Change**: Revised certain instructions to enhance clarity and improve overall comprehension.

## Screenshot Updates

- **Change**: 
  1. Screenshots have been updated as per new UI changes and added the numberings in few images.
  2. Getting started page has been updated as per the new UI changes in the CloudLabs

## Validation

- **Change**: NA

## Testing Notes

- **Testing Date**: 2025-06-12

---
</details>

<details>
  <summary>2025-05-05</summary>

## Infrastructure Changes

NA

## Content Changes

NA
  
## Screenshot Updates

- **Change**: 

    1. Screenshots have been updated to reflect the new UI changes and have been further enhanced for better visual guidance.
    2. Getting started page has been updated as per the new UI changes in the CloudLabs

## Testing Notes

- **Testing Date**: 2025-05-05

---
</details>
