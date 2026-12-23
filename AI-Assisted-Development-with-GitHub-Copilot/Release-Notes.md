# AI-Assisted Development with GitHub Copilot

Welcome to the **AI-Assisted Development with GitHub Copilot** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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
  <summary>2026-12-23</summary>

## Release Date: 2026-12-23

### Summary of Changes

Updated the lab guide with the review feedback, and refreshed steps and screenshots that no longer matched the current VS Code, GitHub, and GitHub Copilot interface.

### Infrastructure Changes

- No infrastructure changes in this release.

### Content Changes

- Updated the architecture diagram, custom agent wording, and support details in Getting Started.
- Updated the Copilot plan, Ask Mode, and Plan Mode descriptions in Exercise 1.
- Updated the **Set Agent** steps and model selection steps to match the current Copilot Chat panel.
- Revised the steps to run and stop the application server in Exercise 2.
- Clarified the Azure credentials, workflow annotations, GitHub CLI sign-in, and deployment steps in Exercise 4.
- Clarified where to save custom agent files, and updated the agent model to Claude Opus 5.5 in Exercises 5 and 6.
- Added file read access to the security-review agent in Exercise 5.
- Added the **Local** session step in Exercise 6 so that the agent handoff buttons appear.
- Simplified the steps to draft and create a GitHub issue in Exercise 7.

### Screenshot Updates

- Refreshed screenshots across the lab guide to reflect the current interface.
- Matched the numbers and highlights in screenshots to the steps.
- Blurred sensitive details, such as lab IDs and account information.
- Updated screenshots related to:
  - Architecture diagram
  - Agent selection and Agent Customizations editor
  - Application server output
  - Service principal details and GitHub repository secrets
  - GitHub CLI and workflow runs
  - Custom agent and instruction file creation
  - Agent handoff workflow
  - GitHub issue creation

### Testing Notes

- Testing Date: 2026-12-23

### Testing Scope

Tested Exercises 1 to 7 in the lab environment. Verified the GitHub Copilot setup, application build, Microsoft Foundry integration, Azure deployment through GitHub Actions, custom agents and instruction files, agent handoffs, and the GitHub issue and pull request workflow. Compared the instructions and screenshots with the current interface and updated them where they did not match.

---
</details>

<details>  
  <summary>2026-12-01</summary>

## Release Date: 2026-12-01

### Summary of Changes

Updated the lab guide to align with VS Code 1.148.0 Stable, reflecting the latest GitHub Copilot Agent experience, updated workflows, permission settings, and agent customization process.

### Infrastructure Changes

- Updated the Foundry resource name and model name, and pinned the VS Code installation to version **1.148.0** to ensure consistent deployment across lab environments.

### Content Changes

- Updated instructions for switching between Agent Mode and Ask Mode, and accessing Plan Mode using the `/plan` command.
- Revised instructions for configuring Agent permissions, including Manual permissions, Assisted permissions, and Allow all.
- Updated Autopilot mode instructions to reflect its availability under Agent Mode.
- Revised the custom instruction file creation workflow using the Workspace Instructions option and `/create-instructions` command.
- Updated the steps for generating, reviewing, and saving project-specific custom instructions.

### Screenshot Updates

- Refreshed screenshots to reflect the VS Code 1.148.0 interface.
- Updated screenshots related to:
  - Agent and Ask mode selection
  - Plan mode workflow
  - Agent permissions configuration
  - Allow all permission selection
  - Autopilot mode selection
  - Agent Customizations and Instructions panel
  - Workspace instruction file creation and editing

### Testing Notes

- Testing Date: 2026-11-30

### Testing Scope

Validated the updated VS Code installation and GitHub Copilot workflows against VS Code 1.148.0 Stable. Verified the updated Agent and Ask mode selection, Plan mode access, permission configuration options, Autopilot workflow, and custom instruction file creation process. Reviewed the updated lab instructions and screenshots to ensure they accurately reflect the current VS Code interface and provide clear guidance for learners.

---
</details>

<details>
  <summary>2026-11-10</summary>

## Release Date: 2026-11-10

### Summary of Changes

Updated the lab guide to align with the latest GitHub Copilot and Microsoft Foundry experience by refreshing agent workflows, updating Claude model references, improving environment setup instructions, standardizing configuration variables, enhancing validation guidance, correcting Markdown formatting, and updating screenshots throughout the lab to reflect the current user experience.

### Infrastructure Changes

- Updated VM size from `Standard_D2s_v3` to `Standard_D2s_v5` to align with current lab infrastructure requirements and improve environment consistency.

### Content Changes

- Updated all references from Claude Opus 4.8 to Claude Opus 5.5 across the lab guide.
- Refreshed GitHub Copilot Agent workflows in Exercise 02 to align with the latest approval and prompt experience.
- Added clearer guidance for approval prompts, environment setup, dependency installation, and `.env` configuration.
- Improved application testing and validation instructions, including localhost verification and browser-based testing.
- Updated Microsoft Foundry navigation and configuration steps to reflect the current portal experience.
- Standardized environment variable names and clarified configuration consistency between local and Azure environments.
- Revised custom agent creation and testing instructions, including updates to the `.github/agents` workflow.
- Enhanced the GitHub issue generation process with additional validation and save guidance.
- Corrected Markdown formatting, note placement, and instructional callouts throughout the documentation.

### Screenshot Updates

- Refreshed screenshots across the lab to align with the latest GitHub Copilot, Microsoft Foundry, and Azure experiences.
- Updated screenshots related to:
  - Claude model selection and recommendations
  - GitHub Copilot Agent workflows
  - Permission approval dialogs
  - Python environment setup
  - Application testing and validation
  - Microsoft Foundry navigation
  - API key and endpoint configuration
  - Custom agent creation and testing
  - GitHub issue generation workflow
  - Updated portal experiences and UI changes
- Added new screenshots and replaced outdated media assets throughout the lab documentation to improve accuracy and learner experience.

### Testing Notes

- Testing Date: 2026-11-06

### Testing Scope

Performed end-to-end validation of the complete lab using the latest GitHub Copilot and Microsoft Foundry experiences. Validated environment setup, approval workflows, dependency installation, application execution, Microsoft Foundry configuration, custom agent creation, issue generation workflows, and overall lab completion flow. Verified that screenshots, instructions, configuration values, and validation checkpoints accurately reflect the current product experience and infrastructure configuration.

---

</details>​‌
<details>
  <summary>2026-09-30</summary>

## Release Date: 2026-09-30

### Summary of Changes

- Reviewed lab exercises and improved content quality by correcting spelling, terminology, and consistency issues.
- Standardized product names and instructional text to ensure a consistent learner experience.
- Applied minor formatting updates to improve readability and presentation.

### Infrastructure Changes

N/A

### Content Changes

- Corrected spelling and grammar issues across Exercises 1-6.
- Standardized references to Copilot, GitHub, GitHub Actions, and VS Code.
- Updated terminology and wording for consistency throughout the lab guide.
- Applied minor formatting improvements, including button text styling.

### Screenshot Updates

- No screenshot updates were required.

### Testing Notes

- **Testing Date**: 2026-09-30

### Testing Scope

- Reviewed Exercises 1-6 for spelling, terminology, and consistency issues.
- Validated formatting updates and content presentation.
- Verified that all changes render correctly and do not impact lab functionality.

---
</details>

<details>
  <summary>2026-09-21</summary>

## Release Date : 2026-09-21

### Summary of Changes

- Performed a complete end-to-end validation of the lab and verified that all tasks can be completed successfully using the current environment and portal experience.

- Reviewed and validated the lab instructions to ensure they align with the latest product UI and workflows.

- Verified that all screenshots used throughout the lab remain accurate and reflect the current user interface.

- Reviewed the Cost Estimation Sheet and confirmed that the calculations, resource mappings, and documentation are up to date.

- Reviewed the supporting PowerPoint presentation and validated that the content aligns with the latest lab flow and deployment experience.

### Infrastructure Changes

N/A

### Content Changes

- No content updates were required, as the existing lab instructions were found to be accurate and up to date.

### Screenshot Updates

- Screenshots in Exercises 1-5 were updated according to the new UI. The lab guide was also updated accordingly to align with the updated screenshots and UI changes.

### Testing Notes

- **Testing Date**: 2026-09-21

### Testing Scope

- Completed end-to-end validation of the entire lab deployment and exercise flow.
- Verified successful execution of all lab tasks and expected outcomes.
- Reviewed the latest portal experience to ensure alignment between the lab guide and the current UI.
- Validated the Cost Estimation Sheet and confirmed accuracy of the documented estimates.
- Reviewed the PowerPoint presentation and verified consistency with the lab instructions and deployment process.

---
</details>

<details>
  <summary>2026-09-02</summary>

## Release Date : 2026-09-02

### Summary of Changes

- Performed a complete end-to-end validation of the lab and verified that all tasks can be completed successfully using the current environment and portal experience.

- Reviewed and validated the lab instructions to ensure they align with the latest product UI and workflows.

- Verified that all screenshots used throughout the lab remain accurate and reflect the current user interface.

- Reviewed the Cost Estimation Sheet and confirmed that the calculations, resource mappings, and documentation are up to date.

- Reviewed the supporting PowerPoint presentation and validated that the content aligns with the latest lab flow and deployment experience.

### Infrastructure Changes

N/A

### Content Changes

- The lab guide instructions were updated to align with the latest UI changes.

### Screenshot Updates

- No screenshot updates were required. Existing screenshots were reviewed and confirmed to match the current UI and workflow.

### Testing Notes

- **Testing Date**: 2026-09-02

### Testing Scope

- Completed end-to-end validation of the entire lab deployment and exercise flow.
- Verified successful execution of all lab tasks and expected outcomes.
- Reviewed the latest portal experience to ensure alignment between the lab guide and the current UI.
- Validated the Cost Estimation Sheet and confirmed accuracy of the documented estimates.
- Reviewed the PowerPoint presentation and verified consistency with the lab instructions and deployment process.

---
</details>

<details>
<summary>2026-08-06</summary>
  
## Release Date: 2026-08-06

### Summary of Changes

Updated the lab guide to align with the latest GitHub Copilot experience by refining Agent mode workflows, improving prompt guidance, adding validation notes for varying Copilot behaviors, documenting Azure App Service configuration requirements, and refreshing screenshots to reflect the current UI.

### Infrastructure Changes

- N/A

### Content Changes

- **Exercise 2 – Task 1:** Updated guidance to encourage learners to explore **Autopilot** mode while keeping approval settings configurable.
- **Exercise 2 – Task 2:** Added instructions to configure **Allow all** approval mode before executing Agent tasks.
- **Exercise 2 – Task 2:** Improved deployment guidance by documenting that the local `.env` file should not be committed to the repository.
- **Exercise 2 – Task 3:** Added steps to configure the required **Azure App Service Environment variables** before validating the deployed application.
- **Exercise 2 – Task 3:** Added instructions to restart the Azure Web App after applying environment variables and validate the deployed application.
- **Exercise 2 – Task 3:** Added a note explaining that **Deployments** may appear as **Models** in Azure AI Foundry due to a temporary UI inconsistency.
- **Exercise 4 – Task 4 – Step 4:** Added a note instructing learners to select **Workspace** if prompted for the instruction file location.
- **Exercise 4 – Task 4 – Step 4:** Added a note instructing learners to select **All of the above** if prompted to choose conventions for the instruction file.
- **Exercise 4 – Task 4 – Step 5:** Added guidance to verify that the generated instruction file is saved under the **.github** folder and named **copilot-instructions.md**.
- **Exercise 5 – Task 1 – Step 7:** Updated the follow-up prompt to explicitly instruct GitHub Copilot to modify the **Issue.MD** file with the generated GitHub issue details.
- Removed obsolete instructions that were no longer applicable with the latest GitHub Copilot Agent workflow.
- Improved instructional notes throughout the lab to account for variations in GitHub Copilot behavior across environments.

### Screenshot Updates

- Updated screenshots across multiple exercises to reflect the latest GitHub Copilot interface and Azure portal experience.
- Updated screenshots related to:
  - GitHub Copilot approval settings
  - Agent customization and instruction generation
  - Azure App Service Environment variables
  - Azure AI Foundry navigation
  - Updated deployment and validation workflow

### Testing Notes

- **Testing Date:** 2026-08-06

### Testing Scope

Performed end-to-end validation of the lab using the latest GitHub Copilot experience and Azure portal UI. Verified application generation, local execution, GitHub Actions deployment, Azure App Service configuration, AI Foundry integration, custom instruction generation, issue creation workflow, and successful application validation after deployment. Updated the lab guide to accommodate observed GitHub Copilot behavioral differences and instructor review feedback.

</details>

<details>
<summary>2026-07-31</summary>
 
## Release Date: 2026-07-31
 
### Summary of Changes

Updated the lab guide by improving content formatting, refining section headings, aligning instructions with the latest UI changes, and refreshing screenshots across multiple exercises to reflect the correct organization and current user experience.

### Infrastructure Changes

- N/A
 
### Content Changes

* **Exercise 1 – Task 4 – Use Agent Mode:** Corrected formatting to improve consistency and readability.
* **Exercise 1 – Task 4 – Experiment with Context Injection:** Removed numbering, as this section is a heading.
* **Exercise 7 – Task 1 – Step 12:** Updated the instructions to align with the latest UI changes.

### Screenshot Updates

* Updated the screenshots in the following steps to reflect the correct organization:
  * **Exercise 1 – Task 3 – Step 3**
  * **Exercise 1 – Task 4 – Step 4**
  * **Exercise 4 – Task 1 – Step 8**
  * **Exercise 4 – Task 2 – Steps 7 and 8**
  * **Exercise 4 – Task 3 – Steps 6 and 10**
  * **Exercise 7 – Task 1 – Step 1** and the **Note** section
  * **Exercise 7 – Task 1 – Step 10**
  * **Exercise 7 – Task 2 – Steps 16, 17, and 18**
  * **Getting Started – GitHub Login** step
* **Exercise 7 – Task 1 – Step 12:** Updated the screenshot to reflect the latest UI changes.

### Testing Notes
 
- **Testing Date**: 2026-07-31

### Testing Scope

 Validated the updated content formatting, heading structure, and UI-specific instructions for accuracy and consistency. Reviewed all updated screenshots to ensure they reflect the correct organization, align with the latest UI, and provide clear guidance throughout the lab.

 
</details>

<details>
<summary>2026-07-20</summary>
 
## Release Date: 2026-07-20
 
### Summary of Changes

Updated the lab documentation by adding new validation steps and refreshing screenshots to align with the current Visual Studio Code and Microsoft Foundry experience.
 
### Infrastructure Changes

New Validations are added:

- Exercise 1: Introduction to GitHub Copilot > Task 3: Project Initialization and Requirements

- Exercise 4: DevOps with GitHub CoPilot – Azure Deployment via Prompts > Task 2: Deploy and Validate Application

- Exercise 4: DevOps with GitHub CoPilot – Azure Deployment via Prompts > Task 4: Introduce GitHub CoPilot Custom Chat Instructions
 
### Content Changes

- gettingstarted.md

  - Added a Copilot pop-up note and supporting screenshot advising learners to close the “Start using Copilot” pop-up when it appears.
  - Small heading/copy adjustments (e.g., "Lab Overview", "Prerequisites").

- Exercise01.md

  - Task 3 (Project initialization / clone): Updated example fork URL and Owner name used in instructions (repository name injection example changed).
  - Replaced several fork/clone/sign-in screenshots to match current VS Code/GitHub screens.
  - Added a "Congratulations" / validation guidance block after the cloning steps.
  - Task 4 (Discover Copilot Tools): Clarified sign-in guidance and ensured the step text matches current VS Code behavior (no screenshot changes for Task 4 in this PR).

- Exercise02.md

  - Updated left-navigation instruction wording from “Models” → “Deployments”.
  - Replaced Foundry-related screenshots to reflect the Deployments view and wording.

- Exercise04.md

  - Adjusted validation block (validation step ID updated).
  - Fixed a minor typographical issue.

- Exercise05.md

  - Removed/repositioned a legacy validation block and adjusted summary placement.
  - Minor copy edits across files for clarity and consistency (headings, notes, and small wording fixes).

### Screenshot Updates

- media/clf.png Replaces media/2026-04-24_01.png in Exercise01 Task 3 (fork / Copy link step).

- media/cnf.png Replaces media/E1T3S2-1501.png in Exercise01 Task 3 (Create a new fork dialog — Owner/Repository name).

- media/url.png Replaces media/E1T3S3-1501.png in Exercise01 Task 3 (forked repo main page / copy URL).

- media/tsb.png Replaces media/ex1-task3--4.png in Exercise01 Task 3 (VS Code clone/search bar screenshot).

- media/gasi.png Replaces media/ex1-task3--2.png in Exercise01 Task 3 (VS Code GitHub sign-in / authorize flow).

- media/deploy.png Replaces media/2026-04-24_08-n1.png in Exercise02 (Foundry left-nav; instruction updated from “Models” → “Deployments”).

- media/pop.png New screenshot added to gettingstarted.md showing the Copilot “Start using Copilot” pop-up (guidance: close it).

### Testing Notes
 
- **Testing Date**: 2026-07-20

### Testing Scope

 Validation performed by running end-to-end walkthroughs of the updated lab content in the lab VM environment and verifying the updated screenshots, copy, and validation guidance.

 
</details>

<details>
<summary>2026-07-07</summary>
 
## Release Date: 2026-07-07
 
### Summary of Changes
 
Updated the lab to support the latest Microsoft Foundry experience by replacing Azure OpenAI references, aligning the content with the latest Visual Studio Code UI, enhancing user guidance, and refreshing screenshots to accurately reflect the current workflow and portal experience.
 
### Infrastructure Changes
 
- Replaced the Azure OpenAI resource with Microsoft Foundry since the Azure OpenAI does not support new foundry portal experience.
 
### Content Changes

* Added a **Resize the virtual machine view** section to the **Getting Started** page to improve the overall user experience.
* **Exercise 1, Task 3, Steps 5 and 11; Task 4, Step 1** – Updated the instructions and note to align with the latest **Visual Studio Code** UI and improved content clarity.
* **Exercise 2, Task 2, Steps 2, 6–11** – Replaced references to **Azure OpenAI** with **Microsoft Foundry**.
* **Exercise 4, Task 1, Step 10** – Corrected a typographical error.
* **Exercise 4, Task 2, Step 1; Task 3, Step 2; Exercise 7, Task 2, Step 5** – Updated the instructions for launching a new terminal to align with the latest **Visual Studio Code** experience.

### Screenshot Updates

* Added a screenshot for the **Resize the virtual machine view** section on the **Getting Started** page.
* **Exercise 1, Task 3, Step 5; Task 4, Steps 1–2** – Updated screenshots to align with the latest **Visual Studio Code** UI and improve clarity.
* **Exercise 2, Task 1, Steps 2 and 13; Task 2, Steps 2, 6–11; Task 3** – Updated screenshots to reflect the latest **Visual Studio Code** UI and replaced **Azure OpenAI** with **Microsoft Foundry** where applicable.
* **Exercise 3, Task 1, Step 1; Task 2, Step 1; Task 3, Step 1** – Updated screenshots to align with the latest **Visual Studio Code** UI.
* **Exercise 4, Task 1, Steps 1, 8, and 10; Task 2, Step 1; Task 3, Step 2** – Updated screenshots to reflect the latest **Visual Studio Code** UI, GitHub repository view, and **Environment** tab.
* **Exercise 5, Task 1, Step 10; Task 2, Steps 11 and 14** – Updated screenshots to align with the latest **Visual Studio Code** UI and lab workflow.
* **Exercise 6, Task 1, Steps 21, 24, and 26; Task 2, Step 2** – Updated screenshots to align with the latest **Visual Studio Code** UI.
* **Exercise 7, Task 1, Step 6; Task 2, Step 5** – Updated screenshots to align with the latest **Visual Studio Code** UI.
 
### Testing Notes
 
- **Testing Date**: 2026-07-07

### Testing Scope
 
- Validated the updated Microsoft Foundry workflow, including the revised lab instructions, Visual Studio Code UI changes, terminal launch workflow, and the replacement of Azure OpenAI references with Microsoft Foundry. Verified that the updated content and screenshots accurately reflect the latest portal experience and function correctly during end-to-end testing.
 
</details>

<details>
<summary>2026-06-16</summary>
 
## Release Date: 2026-06-16
 
### Summary of Changes
 
Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners.
 
### Infrastructure Changes
 
N/A
 
### Content Changes

- Updated outdated GitHub Copilot UI screenshots.
- Corrected step numbering and step references in multiple sections.
- Added instructional notes to provide better guidance and improve learner experience.
- Blurred unique IDs, environment-specific values, and sensitive information where applicable.

### Screenshot Updates
 
- Refreshed multiple screenshots to reflect the latest GitHub Copilot UI and workflow.
- Updated screenshots containing outdated interfaces and environment-specific information.
- Ensured screenshots are aligned with the latest instructions and learner experience.
 
### Testing Notes
 
- **Testing Date**: 2026-06-16
 
### Testing Scope
 
- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI.
 
</details>

<details>
<summary>2026-06-01</summary>
 
## Release Date: 2026-06-01
 
### Summary of Changes
 
Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners.
 
### Infrastructure Changes
 
N/A
 
### Content Changes
- Lab Scenario added in whole guide.
- Page2 - Exercise1 - Task4 -Enable Inline Suggestions screenshots and instruction is changed.
- Page7 - Exercise6 - Task1 -Point n0.21 screnshot changed.
- Next page indicating screenshot changed in whole lab.
### Screenshot Updates
 
- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.
 
### Testing Notes
 
- **Testing Date**: 2026-06-01
  Testing activities were carried out on the same date to validate the content, screenshots, and feature behavior.
 
### Testing Scope
 
- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI.
 
</details>

<details>
  <summary>2026-05-28</summary>

## Release Date: 2026-05-28

### Summary of Changes

Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Several instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners. Step-level guidance has been improved in multiple tasks to reduce ambiguity and ensure smoother navigation during the lab.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.

### Testing Notes

- **Testing Date**: 2026-05-28
  
  Testing activities were carried out on the same date to validate the latest content, screenshots, and feature behavior.

### Testing Scope 

- Performed complete end-to-end lab testing with the new content. Verified all instructions, interactions, and user flows with the latest UI. 
- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
<summary>2026-04-14</summary>
 
## Release Date: 2026-04-14
 
### Summary of Changes
 
Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners.
 
### Infrastructure Changes
 
N/A
 
### Content Changes

* **Exercise 01 – Task 4 – Step 10:** Updated screenshot for the model selection UI.
* **Exercise 01 – Task 4 – Step 10:** Updated screenshot for the “Add Context” option in VS Code.
* **Exercise 04 – Task 4 – Step 1:** Updated the screenshot to include step annotations.
* **Exercise 04 – Task 4 – Step 2:** Added a screenshot for the new “Generate agent instructions” option.
* **Exercise 05 – Task 2 – Step 2:** Updated the screenshot to include step annotations.

### Screenshot Updates
 
- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.
 
### Testing Notes
 
- **Testing Date**: 2026-04-14
  Testing activities were carried out on the same date to validate the content, screenshots, and feature behavior.
 
### Testing Scope
 
- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI.
 
</details>

<details>
  <summary>2026-03-23</summary>

## Release Date: 2026-03-23

### Summary of Changes

Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Several instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners. Step-level guidance has been improved in multiple tasks to reduce ambiguity and ensure smoother navigation during the lab.

### Infrastructure Changes

N/A

### Content Changes

* Screen 1 (Login to GitHub), Step 4: Sign-in steps have been added to the screenshot.
* Exercise 1 – Task 3, Step 5: Updated with the new GitHub UI screenshot and revised text.
* Exercise 1 – Task 4 (Use Agent Mode): Step numbering corrected as per the screenshot.
* Exercise 1 – Task 4 (Other Available Features), Step 1: Text updated to match the current UI.
* Exercise 1 – Task 4 (Other Available Features), Step 4.3: Added in both screenshot and text for better clarity.
* Exercise 2 – Task 1, Step 1: Copilot icon text updated to “Toggle Chat” to align with the current UI.
* Exercise 2 – Task 1, Step 10: Added a screenshot to enhance user experience.
* Exercise 2 – Task 2, Step 4: Added clear guidance to use Microsoft Edge for opening the Azure portal.
* Exercise 2 – Task 2, Step 6: Updated Copilot icon text as per the current UI.
* Exercise 4 – Task 1, Step 12: Added guidance to use Microsoft Edge for opening the Azure portal.
* Exercise 4 – Task 3, Step 7: Sensitive lab details have been blurred in the screenshot.
* Exercise 4 – Task 4, Step 1: Added clear instruction to navigate to the chat section and click the gear icon.
* Exercises 5, 6, 7: Updated Copilot icon text across all steps to match the current UI.

### Screenshot Updates

- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.

### Testing Notes

- **Testing Date**: 2026-03-23
  Testing activities were carried out on the same date to validate the content, screenshots, and feature behavior.

### Testing Scope 

- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI. 
- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
  <summary>2026-02-27</summary>
  
## Release Date: 2026-02-27

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content and screenshots update.

### Infrastructure Changes

N/A

### Content Changes

Updated content for better clarity.

### Screenshot Updates

Screenshots were good as per the latest UI.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-02-27

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions and screenshots, ensuring they are accurate, up to date, and aligned with the latest UI changes. 

---
</details>

<details>
  <summary>2026-02-04</summary>
  
## Release Date: 2026-02-04

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content and screenshots update.

### Infrastructure Changes

N/A

### Content Changes

Updated content for better clarity.

### Screenshot Updates

Screenshots were good as per the latest UI.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-02-04

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions and screenshots, ensuring they are accurate, up to date, and aligned with the latest UI changes. 

---
</details>

<details>
  <summary>2026-01-22</summary>

## Release Date: 2026-01-22

### Summary of Changes

N/A

### Infrastructure Changes

N/A

### Content Changes
N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: N/A. 

### Testing Notes

- **Testing Date**: 2026-01-22

### Testing Scope 

Performed end-to-end validation and prerequisite verification.

---
</details>

<details>
  <summary>2026-01-16</summary>

## Release Date: 2026-01-16

### Summary of Changes

Added clear screenshots and enhanced instructions.  

### Infrastructure Changes

N/A

### Content Changes
N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: A few of the images were not clear, hence replaced them with clearer ones. 

### Testing Notes

- **Testing Date**: 2026-01-15

### Testing Scope 

Performed end-to-end lab testing and validations, updating instructions and screenshots. 

---
</details>

<details>
  <summary>2025-12-31</summary>

## Release Date: 2025-12-31

### Summary of Changes

- Performed end to end lab testing, and all validations were successful. Updated lab guide for better clarity.  

### Infrastructure Changes

N/A

### Screenshot Updates

- **Minor updates**: 

N/A

### Testing Notes

- **Testing Date**: 2025-12-31

### Testing Scope 

- Completed end-to-end lab testing with all validations passing successfully.

---
</details>

<details>
  <summary>2025-12-12</summary>

## Release Date: 2025-12-12

### Summary of Changes

Made updates by adding clearer, up-to-date UI screenshots and refining instructions to enhance clarity.  

### Infrastructure Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots as per the new UI. 

### Testing Notes

- **Testing Date**: 2025-12-12

### Testing Scope 

Performed end-to-end lab testing and validations, updating instructions and screenshots. 

---
</details>

<details>
  <summary>2025-11-25</summary>

## Release Date: 2025-11-25

### Summary of Changes

Made updates by adding clearer, up-to-date UI screenshots and refining instructions to enhance clarity.  

### Infrastructure Changes

N/A

### Content Changes

- Instructions updated as per UI updates in Microsoft Foundry Portal. 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots as per the new UI. 

### Testing Notes

- **Testing Date**: 2025-11-25

### Testing Scope 

Performed end-to-end lab testing and validations, updating instructions and screenshots. 

---
</details>

<details>
  <summary>2025-11-17</summary>

## Release Date: 2025-11-17

The internal testing is currently in progress, and the final pointers will be updated upon its completion.

</details>

<details>
  <summary>2025-10-21</summary>

## Release Date: 2025-10-21

### Summary of Changes

Updated the lab guide with minor screenshot changes for UI updates.

### Infrastructure Changes

N/A

### Content Changes

Instructions were updated to be clearer.

### Screenshot Updates

Screenshots were updated to enhance the overall user experience.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2025-10-21

### Testing Scope 

  Conducted end-to-end testing, RBAC/policy checks, prerequisite checks, validated the lab guide steps, and enhanced the lab guide with new latest screenshots.

---
</details>

<details>
  <summary>2025-09-26</summary>

## Release Date: 2025-09-26

### Summary of Changes

Validations updates, including clearer UI screenshots and refined instructions for improved clarity and accuracy.

### Infrastructure Changes

N/A

### Content Changes

Instructions were updated to be more precise and clear.

### Screenshot Updates

Screenshots were updated to enhance the overall user experience.

## Validations

Validations are updated and good.

### Testing Notes

- **Testing Date**: 2025-09-26

### Testing Scope 

  - End-to-end validation
  - Role-Based Access Control (RBAC) checks
  - Policy verification
  - Prerequisite validation

---
</details>







