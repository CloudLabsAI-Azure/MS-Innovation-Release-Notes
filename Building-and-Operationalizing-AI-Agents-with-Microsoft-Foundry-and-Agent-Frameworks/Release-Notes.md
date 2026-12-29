# Building and Operationalizing AI Agents with Microsoft Foundry and Agent Frameworks

Welcome to the **Building and Operationalizing AI Agents with Microsoft Foundry and Agent Frameworks** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

**This is a newly onboarded lab.**

# Release Notes

<details>
<summary>2026-12-29</summary>

## Release Date: 2026-12-29

### Summary of Changes

Updated the lab deployment files, lab guide, and lab notebooks based on Microsoft Ignite 2026 updates and an end-to-end test of the lab. Azure AI Search is now referred to as Foundry IQ (Azure AI Search), the Getting Started page has been redesigned, and outdated screenshots have been replaced.

### Infrastructure Changes

**ARM Template**
- Upgraded the chat model to `gpt-5.5` (version 2026-04-24), ahead of the earlier `gpt-5` version retiring on 9 February 2027.
- Removed the `gpt-5-mini` deployment, which the lab does not need.

**Lab Files Package**
- Refreshed the package with the tested notebooks.
- Corrected two notebook file names to match the lab guide.
- Fixed the `.env` path in three Exercise 2 notebooks.

### Lab Code Changes
- Fixed the MCP notebook so that queries use the created agent.
- Fixed the `top_p` error in the middleware notebook.
- Set the default model name to match the deployment (`gpt-5`).
- Updated the multi-agent notebook to the Python pipeline.
- Applied the Foundry IQ naming in the notebooks and README.
- Removed the OpenTelemetry objective from the basics notebook.
- Added optional cleanup cells, commented out, at the end of notebooks.

### Content Changes

**Getting Started**
- Redesigned the lab environment section with three animated tours.
- Updated the component descriptions, repository structure image, and title ("Agent Frameworks").

**Exercise 1**
- Task 1: Added Azure CLI sign-in (`az login`) steps.
- Task 2: Updated the step for opening the project from **All resources**.
- Task 4: Renamed to **Foundry IQ (Azure AI Search) + Foundry Agent Service**.
- Task 5: Renamed to **Grounding with Bing Search**.
- Task 6: Rewritten as a Python multi-agent pipeline instead of a YAML-based workflow.
- Task 7: Corrected the heading and objective.
- Task 9: Clarified where to paste the connection ID and added a production approval note.
- Updated notebook section references and fixed step numbering, dashes and spacing.

**Exercise 2**
- Task 1: Updated the kernel selection step and added a note if **.venv** isn't listed.
- Task 1: Removed the note about the `False` output, as the cell now returns `True`.
- Tasks 2 and 3: Updated workflow run time to about 5-10 minutes.

**Exercise 3**
- Task 1: Merged the Step 7 and Test 1 instructions.
- Task 2: Added a note on multi-turn and custom rubric evaluators.

### Screenshot Updates
- Replaced screenshots where the UI, folder names or service names had changed.
- Blurred deployment IDs and other sensitive values.

### Testing Notes
- **Testing Date:** 2026-12-28

### Testing Scope
- Ran all three exercises end to end; all passed.
- Telemetry, agent evaluation and tool call accuracy checks passed.
</details>

<details>
<summary>2026-12-01</summary>

## Release Date: 2026-12-01

### Summary of Changes

Updated the lab guides based on the latest review feedback and a complete end-to-end test of the lab. All review feedback items have been accommodated. All exercises now match the current Microsoft Foundry portal and Visual Studio Code experience, with helpful notes added where learners may need guidance and clear, updated screenshots.

### Content Changes

**Getting Started**
- Lab Objectives and Explanation of Components: corrected titles and formatting.

**Exercise 1**
- All review feedback items for Exercise 1 accommodated.
- Task 2, Step 3: Added a note on what to do if a cell keeps running on first execution.
- Task 6, Step 10: Added Azure CLI sign-in steps (`az login`).
- Task 6, Steps 18–19: Updated for the current portal and added the **Workflows** tab step.
- Task 9: Corrected the task heading and rewrote Step 1 for the new **Tools > Foundry MCP Server (preview)** flow.

**Exercise 2**
- Task 2, Step 3: Added a note that the `False` output is expected.
- Task 2, Step 10: Clarified where the approval input box appears and how to approve or revise the plan.
- Task 3, Step 9: Removed the approval step (this workflow runs on its own) and added notes on expected output and run time.

**Exercise 3**
- Scenario: Rewritten to match the telemetry, evaluation and tool-call accuracy tasks.
- Task 2, Step 13: Added a note on evaluation run time.
- Task 3, Step 19: Corrected the evaluation name to **Banking Tool Call Accuracy Evaluation**.

### Screenshot Updates

- Replaced screenshots where the Microsoft Foundry portal or Visual Studio Code interface has changed.
- Replaced small or blurry screenshots with sharp, easy-to-read images.
- Blurred sensitive values such as subscription IDs, tenant IDs, project names, endpoints and report URLs.
- Verified alignment between every updated screenshot and its step instructions.

### Testing Notes

- **Testing Date:** 2026-12-01

  Performed a complete end-to-end run of the lab on a fresh environment.

### Testing Scope

- Completed full lab validation across all three exercises.
- Verified all notebook cells, portal navigation, agents, workflows and evaluations.
- Confirmed screenshot accuracy and content consistency with the current UI.

</details>

<details>
<summary>2026-11-12</summary>

## Release Date: 2026-11-12

### Summary of Changes

Updated the workshop lab guides to align with the latest Microsoft Foundry portal experience. The release includes streamlined instructions, enhanced AI agent and Bing grounding best practices, updated navigation guidance, improved formatting consistency, and refreshed screenshots throughout the lab.

### Content Changes

- Removed duplicate cleanup instructions from Exercise 1 and Exercise 3 to simplify the learner experience.
- Streamlined the workflow after agent and evaluation creation.
- Added Best Practices guidance for AI agents, including financial AI safety, data handling, compliance, security, and Bing grounding recommendations.
- Updated instructions and navigation paths to match the latest Microsoft Foundry portal experience, including Foundry MCP Server (preview).
- Improved markdown formatting consistency, callouts, notes, portal labels, and overall content readability.
- Refreshed supporting screenshots and media assets to align with the updated lab flow and portal UI.

### Screenshot Updates

- Updated screenshots throughout the lab to reflect the latest Microsoft Foundry portal interface and workflow.
- Verified alignment between screenshots and corresponding instructions.

### Testing Notes

- **Testing Date:** 2026-11-12

  Performed end-to-end validation of the lab after implementing content, formatting, navigation, and screenshot updates.

### Testing Scope

- Completed full lab validation from start to finish.
- Verified updated Microsoft Foundry portal navigation and workflows.
- Confirmed screenshot accuracy and content consistency.
- Validated that all instructions, links, and exercises function as expected.

</details>

<details>
<summary>2026-10-23</summary>

## Release Date: 2026-10-23

### Summary of Changes

- Refreshed the workshop documentation and screenshots to match the current Azure Portal and Microsoft Foundry experience.

- Updated learner guidance for authentication, VS Code setup, and common execution flow issues.

- Added troubleshooting notes for long-running agent workflows and notebook steps.

- Standardized product naming and descriptions to reflect the latest Foundry terminology and AI Search experience.


### Infrastructure Changes

- Changed Vm Size from Standard_D2s_v3 to Standard_D4s_v4

### Content Changes

- Updated the content in Exercise 01, Exercise 02, and Exercise 03 to align with current Microsoft Foundry terminology.

- Replaced older references to “Azure AI Search” with “AI Search (Foundry IQ)” across the lab guides.

- Added clearer Azure sign-in and authentication steps for VS Code users.

- Added guidance to return to VS Code after browser authentication and confirm successful sign-in.

- Added notes explaining how to uncomment code in VS Code using Ctrl + / before executing setup or cleanup cells.

- Added workflow timing guidance for multi-agent research tasks, including waiting for execution to complete before proceeding.

- Updated exercise summaries to better reflect Microsoft Foundry, Agent Service, Foundry IQ, Bing grounding, and MCP-based enterprise integrations.

- Improved wording and readability to reduce learner confusion and increase clarity during execution.

### Screenshot Updates

Added/updated Getting Started screenshots:
- Labs/media/zoom.png — updated zoom option screenshot
- Labs/media/et.png — updated Environment tab screenshot
- Labs/media/split.png — updated split-window screenshot
- Labs/media/resize.png — updated VM resize screenshot

Added/updated Exercise 01 screenshots:
- Labs/media/x.png — VS Code / authentication-related visual
- Labs/media/x1.png — post-authentication confirmation visual
- Labs/media/g8.png — Azure sign-in credentials screen
- Labs/media/g13.png — Temporary Access Pass entry step
- Labs/media/w109new.png — updated workflow/output screenshot

Updated markdown references to point to the refreshed image assets and ensure the visuals match the current lab environment.


### Testing Notes

- **Testing Date**: 2026-10-23
- Validated the updated lab steps end-to-end for correctness and flow.

- Confirmed the screenshots match the current Azure Portal and lab UI.

- Reviewed the updated instructions for authentication, code execution, and troubleshooting flow.

- Verified the revised content is clearer and easier for learners to follow.
 

### Testing Scope

Documentation review for Exercises 01, 02, and 03.
Screenshot validation for Getting Started and exercise steps
Authentication flow validation in VS Code and Azure sign-in steps, Troubleshooting note validation for long-running workflow and code uncommenting guidance



</details>

<details>
<summary>2026-10-05</summary>

## Release Date: 2026-10-05

### Summary of Changes

Updated the ARM template to align with the latest deployment requirements and improved the lab guide to reflect the current UI experience. Additionally, reviewed the cost estimate, updated screenshots and supporting content, and added release notes to document the latest changes.

### Infrastructure Changes

Updated the ARM template by replacing the nested Bing connection deployment with a direct Bing connection resource.

### Content Changes

- Getting Started Page: Updated onboarding instructions and standardized formatting across introductory steps.
- Exercise 1: Corrected spelling and grammar issues, improved instructional wording, and updated screenshots to reflect the latest UI.
- Exercise 2: Refined step-by-step instructions for better clarity, corrected content inconsistencies, and updated screenshots where required.
- Across the Lab Guide: Removed unnecessary HTML formatting, standardized Markdown styling, and improved content consistency.
- Reviewed and verified the lab cost estimate.
- Updated the PPT with the latest content and screenshots.
- Added release notes documenting the implemented changes.

### Screenshot Updates

- Several screenshots were refreshed to match the current user interface. Associated instructions were reviewed and updated to ensure consistency between the visuals and the documented steps.

### Testing Notes

- **Testing Date**: 2026-10-05

  Performed end-to-end validation of the lab after implementing content, infrastructure, and screenshot updates.

### Testing Scope

- Completed full lab testing to verify all exercises, instructions, and user workflows.
- Validated the updated ARM template deployment and related resource configurations.
- Verified the updated content, screenshots, PPT, and cost estimate.
- Confirmed that all tasks can be completed successfully with the latest lab content.

</details>

<details>
<summary>2026-09-18</summary>
 
## Release Date: 2026-09-18
 
### Summary of Changes
 
Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Several instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners. Step-level guidance has been improved in multiple tasks to reduce ambiguity and ensure smoother navigation during the lab.
 
### Infrastructure Changes

N/A

### Content Changes
 
- Getting Started Page: Updated Resize the Virtual Machine View in lab guide to follow new format
- Exercise 1: Improved VS Code execution clarity with additional output validation step, updated output screenshots, and removed outdated UI elements across multiple tasks  
- Exercise 2: Improved VS Code execution steps with output validation step  
- Exercise 3: Updated screenshots by removing outdated UI elements (preview option and project names) to align with the latest Foundry UI
 
### Screenshot Updates
 
- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.
 
### Testing Notes
 
- **Testing Date**: 2026-09-18

  Testing activities were carried out on the same date to validate the latest content, screenshots, and feature behavior.
 
### Testing Scope
 
- Performed complete end-to-end lab testing with the new content. Verified all instructions, interactions, and user flows with the latest UI. 

- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.
 
</details>
 

<details>
  <summary>2026-06-18</summary>

## Summary of Changes

Updated the lab content to align with the latest Microsoft Foundry portal UI and improve overall learner experience. Refreshed screenshots, updated instructions, and removed outdated UI elements such as preview options. Enhanced clarity in VS Code execution steps and ensured consistency across all exercises.

## Infrastructure Changes

N/A

## Content Changes

- Getting Started Page: Updated lab guide image, Zoom instruction image and steps, and Azure portal login image aligned with current lab context  
- Exercise 1: Updated Microsoft Foundry login flow and instructions, refreshed MCP connection images, improved VS Code execution clarity with additional output validation step, updated output screenshots, and removed outdated UI elements (preview option and project names) across multiple tasks  
- Exercise 2: Improved note formatting and image alignment for better readability  
- Exercise 3: Updated screenshots by removing outdated UI elements (preview option and project names) to align with the latest Foundry UI  

## Screenshot Updates

- Getting Started page images (lab guide, Zoom, Azure login)  
- Microsoft Foundry login and navigation screens  
- MCP connection workflow images  
- VS Code execution and output visuals  
- Multiple screenshots across Exercises 1–3 aligned with latest UI  

## Testing Notes

- **Testing Date**: 2026-06-18  

## Testing Scope

- Validated the lab end-to-end after all updates  
- Verified Microsoft Foundry login and navigation flow  
- Confirmed removal of outdated UI elements matches current portal  
- Tested VS Code execution and output visibility  
- Ensured sequencing, formatting, and clarity  
- Verified screenshots align with the latest Azure and Foundry UI  

---
</details>
<details>
  <summary>2026-05-28</summary>

## Summary of Changes

Updated the lab content and instructions to align with the latest Azure AI Foundry portal experience. Added missing navigation steps for accessing the Foundry portal and Agents page in Exercise 1, refreshed the architecture diagram and MCP server connection screenshots to match the current UI, simplified exercise overview sections, and shortened task names in Exercise 2 for better readability.

Additionally, resolved a 401 authorization failure encountered during notebook cell execution in Exercise 1 Task 7 Step 17 by updating the repository code used for the cell execution workflow.

## Infrastructure Changes

N/A

## Content Changes

- Exercise 1
  - Added missing navigation steps to access the Foundry portal > Navigate to the Agents page
  - Updated screenshots related to MCP server connection creation in Task 9 to reflect the current Azure portal UI
  - Simplified and shortened the Overview section content for improved readability
  - Fixed notebook code in: Exercise 1 → Task 7 → Step 17, resolving 401 authorization failure during cell execution
- Exercise 2
  - Shortened task names for improved learner navigation and readability

## Screenshot Updates

- Exercise 1 Task 9 (MCP server connection workflow)
- Foundry portal and Agents page navigation flow
- Architecture diagram updated
- Updated screenshots in: Ex 1 Task 2 Step 14, 15, Ex 1 Task 9, Cloudlabs UI update in the getting started page.
  
## Testing Notes

- **Testing Date**: 2026-05-26

## Testing Scope

- Validated the lab end-to-end after all updates
- Verified updated Foundry portal navigation flow
- Confirmed MCP server connection steps align with the current Azure UI
- Tested notebook execution after repository code fix for 401 issue
- Verified sequencing, formatting, and instructional clarity
- Confirmed screenshots and references match the current portal experience

---
</details>


<details>
  <summary>2026-05-07</summary>

## Summary of Changes

Enhanced the Getting Started page by improving the content structure, adding additional guidance and screenshots for better user experience and interaction, and updating screenshots to reflect the latest implementation and UI changes.

## Infrastructure Changes

N/A

## Content Changes

- Added additional supporting content including Lab Scenarios, Pre-requisites, Architecture Explanation with Architecture Diagram, Components Explanation, and Repository Structure documentation to provide users with a clearer understanding of the lab guide, solution architecture, and overall implementation flow.

## Screenshot Updates

- Exercise 1, Task 2, Step 2 – Added an additional screenshot highlighting the correct Python virtual environment selection in Visual Studio Code to improve user guidance during notebook execution and environment configuration.
  
- Exercise 1, Task 2, Step 14 – Masked environment-specific and system-generated identifiers in the screenshots to align with documentation security and data privacy best practices.

  
## Testing Notes

- **Testing Date**: 2026-05-07

## Testing Scope

- The testing scope for this update includes validation of the enhanced Getting Started experience, newly added instructional content, updated screenshots, and usability improvements across the lab guide. Testing will verify that all added sections—including Lab Scenarios, Pre-requisites, Architecture Explanation and Diagram, Components Explanation, and Repository Structure—are accurate, properly formatted, and improve overall user understanding of the lab environment and workflow.

- Additionally, validation will ensure that newly added screenshots display correctly and that the Visual Studio Code environment selection guidance in Exercise 1 Task 2 Step 2 is accurate and aligned with the lab instructions.

---
</details>


<details>
  <summary>2026-04-07</summary>

## Summary of Changes

Minor update to reflect updated Azure portal interface - UI screenshots refreshed for better alignment with the latest layout. No functional or instructional changes made.

## Infrastructure Changes

N/A

## Content Changes

- **Change**: Added a few **Notes** and **Instructions** for better user understandability.
  
## Screenshot Updates

- **Change**: 

    1. Screenshots have been updated as per new UI changes and updated instructions.
  
## Testing Notes

- **Testing Date**: 2026-04-13

## Testing Scope 

- Performed full validation of all lab tasks with the new UI. The lab is functioning as expected.

---
</details>

<details>
  <summary>2025-03-24</summary>

## Summary of Changes

Minor update to reflect updated Azure portal interface - UI screenshots refreshed for better alignment with the latest layout. No functional or instructional changes made.

## Infrastructure Changes

N/A

## Content Changes

- **Change**: Added a few **Notes** and **Instructions** for better user understandability.
  
## Screenshot Updates

- **Change**: 

    1. Screenshots have been updated as per new UI changes and updated instructions.
  
## Testing Notes

- **Testing Date**: 2025-03-24

## Testing Scope 

- Performed full validation of all lab tasks with the new UI. The lab is functioning as expected.

---
</details>
