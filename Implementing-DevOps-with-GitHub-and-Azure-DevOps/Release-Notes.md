# Implementing DevOps with GitHub and Azure DevOps

Welcome to the **Implementing DevOps with GitHub and Azure DevOps** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
<summary>2026-12-28</summary>

## Release Date: 2026-12-28

## Summary of Changes

Updated the Lab Guide for **Implementing DevOps with GitHub and Azure DevOps** to apply all 30 review feedback items, match the current Azure, GitHub, and Azure DevOps UI, and improve clarity and consistency across the getting-started guide and Labs 1 to 5.

## Infrastructure Changes

- added a parameter file because in Rg2 selenium vm passward was hard codded.
- created a new custom lab validation.
- In RG - 02 vm sku changed from Standard D2_v2 to Standard D2S_V5

## Content Changes

- **Getting Started:** Updated the layout instructions, image descriptions, and architecture diagram.
- **Lab 1:** Removed the Azure CLI device code sign-in steps, corrected the resource group name, and clarified the secret, workflow, and quota instructions.
- **Lab 2:** Removed the paid parallel job step, replaced the hard-coded password with inject keys, and updated the agent, pipeline, and release steps.
- **Lab 3:** Corrected the pipeline trigger block and path, and updated the pull request steps.
- **Lab 4:** Updated the region, App Service plan, and web app commands, clarified the approval and gate settings, and rewrote the steps that check the release gate.
- **Lab 5:** Clarified the Mend Bolt task and its YAML alignment, and added a step to revoke the token.

## Screenshot Updates

- Updated 84 existing images across the guide, including the architecture diagram.
- Added 3 new screenshots for the Lab 4 release gate steps.
- Hid IDs, subscription names, and account names in the updated screenshots, and set the red highlight boxes to 3 px.

## Testing Notes

- **Testing Date:** 2026-12-28

## Testing Scope

- Tested Labs 1 to 5 in a live CloudLabs environment and compared the steps and screenshots with the current UI.

</details>

<details>
<summary>2026-12-07</summary>

## Release Date: 2026-12-07

## Summary of Changes

Updated the Lab Guide for **Implementing DevOps with GitHub and Azure DevOps** to improve instruction clarity, accuracy, and consistency across the getting-started guide and lab exercises. Updated and added screenshots to align with the revised instructions and provide clearer visual guidance for learners.

## Infrastructure Changes

- NA

## Content Changes

- **Getting Started:** Updated setup instructions and initial lab guidance.
- **Exercise 1:** Revised lab instructions for improved clarity and consistency.
- **Exercise 3:** Refined lab instructions to improve clarity and align with the updated workflow.
- **Exercise 4:** Updated lab instructions to reflect the revised steps and workflow.
- **Exercise 5:** Refined lab instructions for consistency and readability.

## Screenshot Updates

- Updated existing screenshots across the affected lab exercises.
- Added new screenshots to support revised instructions and key lab steps.
- Refreshed setup, environment configuration, and navigation screenshots to improve learner guidance.

## Testing Notes

- **Testing Date:** 2026-12-07

## Testing Scope

- Reviewed and updated the getting-started guide and affected lab documentation.
- Validated the consistency of the revised instructions and corresponding screenshots.
- Reviewed the updated architecture diagram and supporting images.

</details>

<details>
<summary>2026-11-04</summary>

## Release Date: 2026-11-04

## Summary of Changes

Updated the Lab Guide for **Implementing DevOps with GitHub and Azure DevOps** to improve instruction clarity, accuracy, and consistency across the getting-started guide and lab exercises. Updated and added screenshots to align with the revised instructions and provide clearer visual guidance for learners.

## Infrastructure Changes

- NA

## Content Changes

- **Getting Started:** Updated setup instructions and initial lab guidance.
- **Exercise 1:** Revised lab instructions for improved clarity and consistency.
- **Exercise 3:** Refined lab instructions to improve clarity and align with the updated workflow.
- **Exercise 4:** Updated lab instructions to reflect the revised steps and workflow.
- **Exercise 5:** Refined lab instructions for consistency and readability.

## Screenshot Updates

- Updated existing screenshots across the affected lab exercises.
- Added new screenshots to support revised instructions and key lab steps.
- Refreshed setup, environment configuration, and navigation screenshots to improve learner guidance.

## Testing Notes

- **Testing Date:** 2026-11-04

## Testing Scope

- Reviewed and updated the getting-started guide and affected lab documentation.
- Validated the consistency of the revised instructions and corresponding screenshots.
- Reviewed the updated architecture diagram and supporting images.

</details>

<details>
<summary>2026-10-13</summary>

## Release Date: 2026-10-13

## Summary of Changes

Updated the Lab Guide for **Implementing DevOps with GitHub and Azure DevOps** to improve instruction clarity, accuracy, and consistency across the getting-started guide and lab exercises. Updated and added screenshots to align with the revised instructions and provide clearer visual guidance for learners.

## Infrastructure Changes

- Updated the logontask script to automate Azure DevOps project creation using a PowerShell script.
- Updated the VM size from Standard_D2s_v3 to Standard_D2s_v5 due to the planned retirement of Standard_D2s_v3 from Microsoft.

## Content Changes

- **Getting Started:** Updated setup instructions and initial lab guidance.
- **Exercise 1:** Revised lab instructions for improved clarity and consistency.
- **Exercise 2:** Updated instructions to create an Azure DevOps project using a PowerShell script instead of Azure DevOps Generator.
- **Exercise 3:** Refined lab instructions to improve clarity and align with the updated workflow.
- **Exercise 4:** Updated lab instructions to reflect the revised steps and workflow.
- **Exercise 5:** Refined lab instructions for consistency and readability.

## Screenshot Updates

- Updated existing screenshots across the affected lab exercises.
- Added new screenshots to support revised instructions and key lab steps.
- Updated the architecture diagram to reflect PowerShell-based Azure DevOps project creation.
- Refreshed setup, environment configuration, and navigation screenshots to improve learner guidance.

## Testing Notes

- **Testing Date:** 2026-10-13

## Testing Scope

- Reviewed and updated the getting-started guide and affected lab documentation.
- Validated the consistency of the revised instructions and corresponding screenshots.
- Reviewed the updated architecture diagram and supporting images.
- Committed and pushed the changes to the `custom-devOps` branch.

</details>


<details>
  <summary>2026-06-17</summary>

### Release Date: 2026-06-17

## Summary of Changes

Enhanced the lab guide by improving scenario consistency, refining instructions, correcting step numbering, and aligning notes with images. Updated screenshots to reflect the latest UI and improved overall clarity and structure for a better learner experience.

## Infrastructure Changes

N/A

## Content Changes

- **Getting Started Page**: Updated scenario for consistency, improved note alignment, refined instructions, corrected numbering, and updated images.
- **Exercise 01**: Improved note alignment and numbering, updated GitHub UI screenshot, and enhanced clarity of instructions.
- **Exercise 02**: Refined lab requirements, improved note placement and clarity, added guidance notes, corrected numbering, enhanced headings, and improved instruction clarity across tasks.
- **Exercise 03**: Corrected numbering and added clarity notes for improved understanding.
- **Exercise 04**: Improved note alignment and corrected numbering across tasks.
- **Exercise 05**: Simplified steps, refined instructions, ensured proper numbering alignment, and updated screenshots.
- Improved overall readability, consistency, and learner guidance across all exercises.

## Screenshot Updates

- Updated multiple screenshots across Getting Started and all exercises to align with the latest Azure DeVops and GitHub UI.
- Improved step-number alignment within images for better navigation and understanding.

### Testing Notes

- **Testing Date**: 2026-06-17

## Testing Scope

- Executed end-to-end validation of the lab.
- Verified consistency of updated scenarios and instructions.
- Validated corrected step numbering and note placements.
- Ensured all updated screenshots match the latest UI.
- Confirmed improved clarity, formatting, and overall learner experience.

</details>

<details>
  <summary>2026-06-07</summary>

### Release Date: 2026-06-07

## Summary of Changes

Updated the lab guide by adding a business-driven lab scenario to provide learners with better context before starting the exercises. Improved overall formatting and readability across the lab, updated screenshots to align with the latest UI, and enhanced link formatting and step annotations for a better learner experience.

## Infrastructure Changes

N/A

## Content Changes

- **Getting Started Page**: Added a lab scenario to provide business context and objectives for the overall lab.
- **All Labs**: Corrected indentation and formatting inconsistencies throughout the lab guide.
- **All Labs**: Enhanced link formatting to make URLs easier to identify, copy, and use.
- Improved overall readability and consistency of instructions across the lab.

## Screenshot Updates

- **Getting Started Page**: Updated the **Zoom In/Out** screenshot to reflect the latest UI.
- **Lab 04**: Updated a screenshot with the correct step marking to improve learner guidance and navigation.

### Testing Notes

* **Testing Date**: 2026-06-07

## Testing Scope

- Executed thorough end-to-end validation of the lab environment.
- Verified newly added lab scenario content and formatting.
- Validated updated screenshots against the current UI.
- Confirmed links, formatting, indentation, and step annotations were accurate and user-friendly.
- Ensured overall lab flow and learner experience remained consistent after updates.

</details>

<details>
<summary>2026-06-01</summary>

## Release Date: 2026-06-01

### Summary of Changes

Modified Azure DevOps and GitHub lab instructions in accordance with the latest interface changes. Added the Note in the labs as required.

### Infrastructure Changes

* No changes


### Content Changes

* Added instructions in **Lab 01 - Excercise 2 - Task 1** to do `az login` and updated the Screenshots as well.

* In **Lab 01 - Excercise 2 - Task 1** at Step 6 changed the location from eastus to canadacentral.

* **Lab 01 - All Exercises** Updated the GitHub Scheenshots and Azure Portal Screenshots which relflects new UI.

* **Lab 02 - Set up an Azure DevOps organization** Update the Screenshot at Step 1 with clear instructions.

* **Lab 03** Updated the instructions

* Added additional notes in **Lab 04**,for the clarification of User.

### Screenshot Updates

* Replaced outdated image references with updated screenshots(includes new logo changes) for:

  * GitHub Portal.
  * Azure DevOps Portal.

### Testing Notes

* **Testing Date**: 2026-06-01

### Testing Scope

* End-to-end validation of Azure DevOps and GitHub workflow instructions was completed successfully.

* Verified updated screenshots, pipeline execution flow, branch policy configuration, self-hosted agent setup, and YAML pipeline onboarding against the latest Azure DevOps and GitHub UI experience.

---

</details>

<details>
<summary>2026-05-27</summary>

## Release Date: 2026-05-27

### Summary of Changes

Updated Azure DevOps and GitHub lab instructions to align with the latest Azure DevOps and GitHub UI experience, refreshed screenshots across multiple exercises, improved workflow clarity, and added additional validation guidance for billing configuration, pipeline execution, and branch management scenarios.

### Infrastructure Changes

* Updated Lab virtual machine/Selenium VM, OS disk SKU from HDD to SDD.


### Content Changes

* Added additional execution validation guidance for pipeline completion before proceeding with dependent tasks.

* **Getting Started Guide**: Updated Environment tab and Split Window screenshots to match the latest UI experience.
* **Lab 02 - Exercise 0 - Task 1**: Updated Azure DevOps billing configuration steps and added conditional guidance for subscriptions that are already configured.

* Added additional note section, to guide for pipeline completion before proceeding with dependent tasks.

### Screenshot Updates

* **Getting Started Guide**: Updated Environment tab and Split Window screenshots to match the latest UI experience.

* Refreshed existing screenshots and added new screenshots across **Lab 01, Lab 02, Lab 03, and Lab 04** to match the latest Azure DevOps and GitHub UI experience.

* Replaced outdated image references with updated screenshots(includes new logo changes) for:

  * GitHub Portal.
  * Azure DevOps Portal.

* Standardized screenshot naming conventions across updated exercises.

### Testing Notes

* **Testing Date**: 2026-05-27

### Testing Scope

* End-to-end validation of Azure DevOps and GitHub workflow instructions was completed successfully.

* Verified updated screenshots, pipeline execution flow, branch policy configuration, self-hosted agent setup, and YAML pipeline onboarding against the latest Azure DevOps and GitHub UI experience.

---

</details>


<details>
<summary>2026-05-05</summary>
 
## Release Date: 2026-05-05
 
### Summary of Changes
 
Updates have been implemented throughout the guide, incorporating multiple screenshots to enhance clarity and refining instructions to improve overall understanding 
 
### Infrastructure Changes
 
N/A
 
### Content Changes
 
Updated the lab guide to ensure consistency in the UI experience and improve overall clarity.

Key improvements include:

- Updated Task and Exercise heading sizes as per the quality checklist recommendations.

- Added architecture diagram and explanation of components to the Getting Started page.

- Removed MFA-related steps from the Getting Started page as they are no longer required.

- Lab 02 – Exercise 4, Task 3: Added steps to update agent configuration, NuGet version, and required .NET dependencies to fix pipeline failures.

- Updated "Review" sections to "Summary" and added a concluding summary at the end of the lab as per the quality checklist.

- Fixed typos, improved phrasing, and enhanced overall readability.

### Screenshot Updates
 
**Major updates**: Updated major screenshots by replacing blurred and outdated images with clear ones and aligning them with the latest GitHub and Azure DevOps UI changes.

### Testing Notes
 
- **Testing Date**: 2026-05-05
 
### Testing Scope
 
- Performed complete end-to-end lab testing. Verified all instructions, and user flows with the latest UI. 
 
</details>

<details>
  <summary>2025-07-01</summary>

  **Implementing DevOps with GitHub and Azure DevOps** is a newly onboarded lab inspired from Az 400 and DevOps with GitHub lab 
  
- **Testing Date**: 2025-05-23

## Infrastructure Changes

NA

## Content Changes

### LAB 2

The newly added **Exercise 4** in **Lab 2** introduces the **Implementation of Selenium tests using a self-hosted Azure DevOps agent**.

### Lab 5: Implementing Security and Compliance in an Azure Pipeline

Introduces the integration of **Mend Bolt** to enhance security and compliance by scanning for vulnerabilities within the Azure DevOps pipeline.
  

## Screenshot Updates

- **Change**: All step-by-step instructions have been documented with corresponding screenshots added for each stage of the process.

## Validation

Implemented and tested the lab with validation

## Testing Notes

- **Test Validation Summary**: The lab was successfully onboarded and tested end-to-end (E2E) to ensure full functionality and workflow validation.


---
</details>
