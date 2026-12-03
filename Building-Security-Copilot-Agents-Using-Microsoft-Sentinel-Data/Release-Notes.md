# Building Security Copilot Agents Using Microsoft Sentinel Data

Welcome to the **Building Security Copilot Agents Using Microsoft Sentinel Data** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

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

<summary>2026-12-03</summary>

**Release Date:** 2026-12-03

## Summary of Changes

Updated the **Building Security Copilot Agents Using Microsoft Sentinel Data** lab guide to align with the latest Microsoft Security Copilot, Microsoft Defender, Microsoft Sentinel, and Visual Studio Code user interfaces. This release improves learner experience by updating instructions, standardizing callouts, and refreshing screenshots to match the current UI and workflow.

## Infrastructure Changes

N/A

## Content Changes

- Updated Lab 03 instructions to align with the latest Microsoft Security Copilot, Microsoft Defender, Microsoft Sentinel, and Visual Studio Code experiences.
- Added numbered callouts to improve alignment between instructions and screenshots.
- Updated agent creation, publishing, configuration, and execution steps to match the current workflow.
- Enhanced Sentinel MCP server setup instructions, including authentication and configuration guidance.
- Added learner notes for GitHub sign-in, Visual Studio Code setup, and authentication prompts.
- Updated workspace selection, capacity configuration, and expected results to reflect the current experience.
- Improved step numbering, formatting consistency, and overall instructional clarity throughout the lab.
- Updated the Getting Started guide with revised callouts and environment management instructions.

## Screenshot Updates

- Refreshed screenshots throughout the lab guide to align with the latest Microsoft Security Copilot, Microsoft Defender, Microsoft Sentinel, and Visual Studio Code UI.
- Added new screenshots where required to support updated workflows and learner guidance.
- Ensured all screenshots accurately match the latest instructions and documented experience.

## Testing Notes

**Testing Date:** 2026-12-03

### Testing Scope

- Completed end-to-end testing and validation of the lab after implementing all documentation updates.
- Verified all exercises, tasks, and instructions follow the correct sequence.
- Confirmed updated screenshots accurately reflect the current user experience.
- Validated agent creation, publishing, MCP server configuration, and execution workflows.
- Tested all links and reviewed the documentation for formatting and rendering consistency.
- Confirmed all updates provide a clear and accurate learner experience.

</details>
<details>
  <summary>2026-11-05</summary>

## Release Date: 2026-11-05

### Summary of Changes

Updated the lab guide to improve learner experience, documentation consistency, and screenshot accuracy. This release includes refreshed GitHub Copilot response screenshots, updated Getting Started page images to reflect the current lab environment, and improvements to the GitHub sign-in instructions in Lab 03 to ensure proper Markdown rendering and a more polished learning experience.

### Infrastructure Changes

N/A

### Content Changes

- Updated the GitHub sign-in instructions in Lab 03 to correctly format screenshots using Markdown blockquotes.
- Improved the GitHub authentication section to ensure consistent rendering across supported Markdown viewers.
- Refined instructional content for better readability and usability.
- Updated lab documentation to align with the current learner experience and workflow.

### Screenshot Updates

- Updated GitHub Copilot response screenshots across the lab guide to reflect the current experience.
- Refreshed Getting Started page screenshots to align with the latest environment setup workflow.
- Replaced multiple screenshots under the `media/` and `media/gettingstarted/` folders with updated images.
- Updated screenshots associated with the GitHub sign-in and authentication experience.

### Testing Notes

- Testing Date: 2026-11-05

### Testing Scope

- Completed end-to-end validation of the lab guide after implementing the documentation updates.
- Verified the GitHub sign-in instructions render correctly using the updated blockquote formatting.
- Validated that all updated GitHub Copilot response screenshots display correctly and align with the documented steps.
- Confirmed that the Getting Started page screenshots accurately reflect the current environment setup experience.
- Reviewed all updated image references to ensure proper rendering throughout the documentation.

</details>

<details>
  <summary>2026-09-30</summary>

## Release Date: 2026-09-30

### Summary of Changes

Updated the lab guide based on End-to-End (E2E) testing. Made minor updates to the lab instructions and refreshed screenshots to align with the current lab experience.

### Infrastructure Changes

N/A

### Content Changes

- Completed End-to-End (E2E) testing of the lab.
- Made minor updates to the lab instructions based on the E2E testing results.
- Updated the relevant steps and instructions to improve clarity and align with the current lab flow.

### Screenshot Updates

- Updated screenshots based on the latest UI observed during End-to-End testing.
- Refreshed the relevant screenshots to match the updated instructions and current lab experience.

### Testing Notes

- **Testing Date**: 2026-09-30
- **Testing Type**: End-to-End (E2E)
- Completed End-to-End testing of the updated lab flow.
- Verified the updated instructions and screenshots against the current lab experience.

### Testing Scope 

- End-to-end lab validation completed successfully, verified all updated workflow steps and instruction sequence. Confirmed all screenshots align with the current Microsoft Defender and Security Copilot portal UI, and verified all image references, formatting, and hyperlinks are functioning correctly.

</details>

<details>
  <summary>2026-09-09</summary>

## Release Date: 2026-09-09

### Summary of Changes

Updated the lab guide to align the optional MCP workflow with the Microsoft Sentinel MCP Triage experience. The release includes updated task descriptions, MCP guidance, architecture content, terminology, and investigation scenarios based on successful end-to-end testing.

### Infrastructure Changes

N/A

### Content Changes

- Updated the lab **Overview** to describe the Microsoft Sentinel MCP Triage workflow.
- Updated the **Objectives** to reflect the revised Task 1–5 flow and MCP Triage activities.
- Updated **Environment Context** and **Scenario** to align with security incident investigation.
- Updated Task 1 terminology from **Data Lake Readiness** to **Security Data Readiness** where applicable.
- Removed the dependency statement that MCP requires an active Sentinel Data Lake for the optional MCP workflow.
- Updated **Task 4** to use the **Microsoft Sentinel MCP Triage server** instead of the previous Data Exploration/Data Lake-based MCP flow.
- Updated Task 4 titles, objectives, MCP explanation, connection instructions, and validation criteria to reflect MCP Triage.
- Added guidance explaining **MCP Triage**, including its role in incident, alert, and entity investigation.
- Updated **Task 5** to focus on security incident investigation using natural language through MCP Triage.
- Replaced the previous raw telemetry/process-level investigation prompts with validated incident-based prompts.
- Updated Task 5 scenarios to cover incident retrieval, severity filtering, affected users and devices, multi-device investigation, lateral movement indicators, and investigation summaries.
- Updated the **KQL vs MCP** comparison to distinguish incident triage through MCP Triage from deeper and customized investigation using KQL.
- Updated the **What You Learned**, **When to Use Each Method**, and **Summary** sections to reflect the new MCP Triage workflow.
- Updated terminology throughout the guide to consistently use **MCP Triage** where applicable.

### Screenshot / Architecture Updates

- Updated the architecture diagram to reflect the revised lab workflow and optional MCP Triage path.
- Updated the architecture flow to show:
  - Microsoft Sentinel
  - Security Copilot Investigation Agent (NL2Agent)
  - Code-First Agent (YAML)
  - Microsoft Sentinel MCP Triage
  - VS Code + GitHub Copilot
  - Natural-language security incident investigation
- Removed the representation of Sentinel Data Lake as a required component of the optional MCP investigation flow.

### Testing Notes

- **Testing Date**: 2026-09-09

### Testing Scope

- End-to-end validation of the updated MCP workflow was completed successfully.
- Verified the Microsoft Sentinel MCP Triage connection using `https://sentinel.microsoft.com/mcp/triage`.
- Validated security incident retrieval using natural-language prompts.
- Validated high-severity incident filtering and incident status retrieval.
- Validated incident summarization, including affected users, devices, and other entities.
- Validated multi-device incident investigation and incident progression across `dc01` and `SMB01`.
- Validated lateral movement and credential access indicators returned through incident investigation.
- Validated generation of an executive investigation summary using natural language.
- Confirmed the updated Task 4 and Task 5 workflow is functional and aligned with the tested MCP Triage capabilities.

</details>

<details>
  <summary>2026-08-12</summary>

## Release Date: 2026-08-12

### Summary of Changes

Updated the lab guide to address identified gaps in the Microsoft Sentinel and Security Copilot configuration workflow. The release adds explicit instructions for reviewing the connected Sentinel workspace details and configuring the Microsoft Sentinel plugin in Security Copilot.

### Infrastructure Changes

N/A

### Content Changes

- Updated **Task 1.1** to have learners first verify that the Microsoft Sentinel workspace status is **Connected**.
- Added steps to open the connected Sentinel workspace and review the **Sentinel workspace name, Subscription name, and Resource group name**.
- Added guidance for learners to **keep the Sentinel workspace details browser tab open** for reference in the subsequent Security Copilot configuration task.
- Added **Task 2.2 – Configure the Microsoft Sentinel Plugin**.
- Added instructions to navigate to **Security Copilot → Sources → Plugins → Microsoft Sentinel → Settings**.
- Added instructions to configure the Microsoft Sentinel plugin using the workspace details reviewed in **Task 1.1**:
  - **Configuration Level**
  - **Default workspace name**
  - **Default subscription name**
  - **Default resource group name**
- Added verification and save steps to ensure the Microsoft Sentinel plugin is configured with the correct lab workspace details.
- Reviewed the existing **GitHub authentication workflow** and confirmed that it already includes the required **Microsoft Edge InPrivate window** flow for retrieving the GitHub verification code.
### Screenshot / Architecture Updates

- Added/updated screenshots supporting the Sentinel workspace details review and Microsoft Sentinel plugin configuration workflow.
- Updated screenshots to reflect the current Security Copilot and Microsoft Sentinel configuration experience.

### Testing Notes

- **Testing Date**: 2026-09-07

### Testing Scope

- Verified that the Sentinel workspace displays **Connected** in the Microsoft Defender portal.
- Verified that the connected Sentinel workspace details can be accessed and reviewed.
- Verified that the **workspace name, subscription name, and resource group name** are available for reference.
- Verified the Microsoft Sentinel plugin configuration flow in Security Copilot.
- Verified that the workspace details from Task 1.1 can be used to populate the corresponding Microsoft Sentinel plugin settings.
- Verified that the existing GitHub authentication flow uses an **Edge InPrivate window** for accessing Outlook and retrieving the GitHub verification code.

</details>

<details>
  <summary>2026-07-13</summary>

## Release Date: 2026-07-13

### Summary of Changes

Minor updates were applied to the lab guide to align with the latest Microsoft Defender portal UI and improve the overall learner experience. The release includes updated screenshots, formatting corrections, workflow improvements and minor content fixes.

### Infrastructure Changes

N/A

### Content Changes

- Updated images in Task 1 referring to the latest Microsoft Defender portal UI. 
- Updated the Getting Started page by fixing broken image references, restructuring heading levels, removing duplicate introductory content, updating the architecture diagram, and adding the missing Next button image.
- Improved lab readability by correcting Markdown formatting and note styles.
- Reordered Task 3 steps to follow the correct workflow (review YAML in VS Code before opening the Security Copilot portal).
- Added new learner guidance for the VS Code welcome screen and corrected the lab file path (C:\LabFiles\).
- Added troubleshooting notes for agent execution and activity generation to help learners recover from delayed responses.
- Added a missing configuration step in Task 4 to select Global as the configuration target.
- Updated terminology from Password to Temporary Access Pass to match the current authentication experience.

### Screenshot Updates

- Updated UI Screenshots:
  - Replaced multiple screenshots across Task 1 to reflect the latest Microsoft Defender portal UI.
  - Updated the Security Copilot agent creation screenshot in Task 2.
  - Added a new screenshot for the Global Configuration Target selection in Task 4.
  - Updated screenshots in Task 5 for Advanced Hunting navigation and KQL query results to match the latest portal experience.
  - Updated the architecture diagram and fixed image rendering issues on the Getting Started page.

### Testing Notes

- **Testing Date**: 2026-07-12

### Testing Scope 

- End-to-end lab validation completed successfully, verified all updated workflow steps and instruction sequence. Confirmed all screenshots align with the current Microsoft Defender and Security Copilot portal UI, and verified all image references, formatting, and hyperlinks are functioning correctly.

---
</details>

<details>
  <summary>2026-06-04</summary>

## Release Date: 2026-06-04

### Summary of Changes

Minor updates were applied to the lab guide to align with the latest Microsoft Defender portal UI changes.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: No screenshot changes were required. Existing screenshots remain valid for the updated instructions and notes.

### Testing Notes

- **Testing Date**: 2026-06-04

### Testing Scope 

- End-to-end lab validation was completed successfully. Verified the updated Defender portal experience and validated all lab steps.

---
</details>

<details>
  <summary>2026-05-12</summary>

## Release Date: 2026-05-12

### Summary of Changes

Minor updates were applied to the lab guide to align with the latest Microsoft Defender portal UI changes.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated Microsoft Defender portal screenshots to reflect the latest UI experience and navigation changes.

### Testing Notes

- **Testing Date**: 2026-05-12

### Testing Scope 

- End-to-end lab validation was completed successfully. Verified the updated Defender portal experience and validated all lab steps.

---
</details>

<details>
  <summary>2026-04-15</summary>

## Release Date: 2026-04-15

### Summary of Changes

Minor enhancements were applied, such as incorporating the latest UI screenshots and refining instructions for better clarity and accuracy. 

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated the screenshots to align with the latest VS Code GitHub Copilot user interface.

### Testing Notes

- **Testing Date**: 2026-04-15

### Testing Scope 

- End-to-end lab testing was completed successfully with all validations passing, and the lab guide was updated to improve clarity and reflect the latest UI changes.

---
</details>




