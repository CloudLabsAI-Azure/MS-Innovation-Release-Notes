# AI Agents using Microsoft Agent Framework

Welcome to the **AI Agents using Microsoft Agent Framework** Release Notes repository. In this repo, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This repository contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com


# Release Notes
<details>
  <summary>2026-12-17</summary>

## Release Date: 2026-12-17

### Summary of Changes

This release improves the **AI Agents using Microsoft Agent Framework** lab guide by updating instructions to reflect the pre-deployed GPT-5 model, refining the learner experience, and improving content clarity. The updates also include revised verification prompts, updated screenshots, and formatting improvements across the Getting Started page and Labs 01–03.

### Infrastructure Changes

- N/A

### Content Changes

- **Getting Started:** Updated the Lab 01 overview, architecture description, and Microsoft Foundry Models section to reflect the **predeployed GPT-5 model**, and replaced the **Split Window** instructions with the **Hide Guide** feature to align with the current lab experience.

- **Lab 01 – Getting Started with Agents:** Updated the introduction, exercise descriptions, and summary to reflect the predeployed GPT-5 model, renamed Task 2 to **Test the Predeployed Model with the Microsoft Foundry Models SDK**, and added instructions to open `custom_agent.py` using **Open in Integrated Terminal** for easier execution.

- **Lab 02 – Multi-agent Scenarios:** Updated the verification prompt with structured customer and invoice details, revised the invoice-selection note for better clarity, and improved formatting and indentation of instructions, code blocks, notes, and images for better readability.

- **Lab 03:** Corrected image indentation and formatting to maintain consistency throughout the lab guide.

### Screenshot Updates

- **Getting Started:** Refreshed screenshots to reflect the updated Microsoft Foundry experience and **Hide Guide** functionality.
- **Lab 01:** Added screenshots for the **Open in Integrated Terminal** step and updated existing screenshots to align with the revised instructions.
- **Labs 02–03:** Updated relevant screenshots and corrected image formatting for consistency.
- Added **2 new screenshots** and refreshed **8 existing screenshots** across the lab guide.

### Testing Notes

- **Testing Date:** 2026-12-17

### Testing Scope

Completed end-to-end testing and validation of the updated lab guide, covering the predeployed GPT-5 model, Microsoft Foundry navigation, agent execution, verification prompts, and invoice-selection workflow. Confirmed that the instructions follow the correct sequence, screenshots reflect the current experience, and formatting is consistent across the Getting Started page and Labs 01–03.

---
</details>
<details>
  <summary>2026-11-25</summary>

## Release Date: 2026-11-25

### Summary of Changes

This release improves the learner experience by aligning the lab guide with the latest Microsoft Foundry interface, adding a lab overview to every lab, improving readability across the workshop, and correcting a few instruction and sample-code issues so learners can complete each task smoothly.

### Infrastructure Changes

- N/A

### Content Changes

- Added a **Lab Overview** section to Lab 01, Lab 02, and Lab 03 so learners know what they will build before they start.
- Improved readability across all labs by highlighting key terms and breaking long steps into short, easy-to-follow points.
- Getting Started: Updated the prerequisites, simplified the architecture description, and corrected the step numbering.
- Lab 01 > Task 1: Updated the Microsoft Foundry navigation steps to match the latest portal experience.
- Lab 01: Updated terminology to **OpenAI Python SDK** to accurately describe the tool used in the lab.
- Lab 02 > Exercise 2: Corrected a tool name in the multi-agent workflow instructions.

### Screenshot Updates

- Updated the navigation page diagram. 
- Getting Started: Refreshed the architecture diagram
- Lab 01 > Task 1: Updated the Microsoft Foundry screenshots (Steps 2 to 5) to reflect the latest portal experience.
- Lab 03 > Task 1: Refreshed the `.env` configuration screenshot.
- Sensitive details such as IDs, endpoints, and subscription information are masked in all updated screenshots.

### Testing Notes

- **Testing Date**: 2026-11-25

### Testing Scope

Validated the lab environment, sign-in experience, and Microsoft Foundry portal steps against the current product experience, and confirmed that the updated instructions, sample code, and screenshots are accurate and consistent with the workshop flow.

---
</details>

<details>
  <summary>2026-11-03</summary>

## Release Date: 2026-11-03

### Summary of Changes

This release focuses on improving the learner experience by updating lab instructions, aligning guidance with the latest Microsoft Foundry interface, enhancing troubleshooting documentation, refreshing screenshots throughout the workshop, and incorporating infrastructure updates to support the latest lab requirements. These changes improve clarity, reduce setup friction, and ensure the lab content accurately reflects the current product experience.

### Infrastructure Changes

- Updated the VM size from **Standard_D4s_v3** to **Standard_D4s_v5**.
- Added Microsoft Foundry model restrictions required for the lab to ensure learners use the supported models during execution.

### Content Changes

- Updated the VS Code repository setup guidance to include workspace trust instructions when launching in Restricted Mode.
- Revised Microsoft Foundry navigation steps to align with the latest user interface and workflow experience.
- Added guidance to ensure learners switch to the new Microsoft Foundry experience before proceeding with the lab.
- Improved troubleshooting documentation for UV timeout issues with clearer setup and recovery instructions.
- Enhanced Lab 02 `.env` configuration guidance with a more explicit file path reference and supporting visuals.
- Corrected the sample invoice verification value in the manager workflow instructions from **2275** to **2775** to ensure instructional accuracy.

### Screenshot Updates

- Added new screenshots for the VS Code workspace trust experience.
- Added a new screenshot highlighting the `AGENT_MODULES` configuration.
- Added a new MCP server output screenshot to better align with expected results.
- Refreshed multiple screenshots and media assets across the lab guides to reflect the latest Microsoft Foundry experience and current UI elements.

### Testing Notes

- **Testing Date**: 2026-11-03

### Testing Scope

Conducted end-to-end validation of the lab instructions, setup experience, Microsoft Foundry workflows, configuration steps, troubleshooting guidance, infrastructure updates, and updated screenshots to ensure accuracy, consistency, and alignment with the current learner experience and workshop flow.

---
</details>
<details>
  <summary>2026-10-12</summary>

## Release Date: 2026-10-12
 
### Summary of Changes

This release focuses on documentation improvements across the workshop labs to enhance clarity, consistency, and learner guidance. Updates include improved section structure and expanded overview content. No application code or lab workflow logic was changed.

### Infrastructure Changes

N/A

### Content Changes

- Reviewed and refined punctuation, corrected grammatical errors, and improved sentence structure throughout the lab content to ensure consistency, enhance readability, and provide a clear and seamless learning experience for learners.

### Screenshot Updates

- Updated the Environment tab screenshot to align with the latest UI changes, ensuring the visual documentation accurately reflects the current interface and provides learners with clear and up-to-date guidance.

### Testing Notes

- **Testing Date**: 2026-10-12

### Testing Scope 

Conducted end-to-end testing, including validation of templates, policies, and supporting documentation, to ensure content accuracy, consistency, and clarity, while verifying alignment with the workshop flow and ensuring a seamless learner experience.

---
</details>

<details>
  <summary>2026-09-15</summary>

## Release Date: 2026-09-15
 
### Summary of Changes

This release focuses on documentation improvements across the workshop labs to enhance clarity, consistency, and learner guidance. Updates include improved section structure and expanded overview content. No application code or lab workflow logic was changed.

### Infrastructure Changes

N/A

### Content Changes

- Improved formatting and structure for the Scenario, Overview, Objective, and Summary sections in Lab01.md.
- Added Overview sections to Lab02.md and Lab03.md to provide clearer context and purpose for each lab.
- Improved overall readability and learner experience across all three labs.

### Screenshot Updates
NA

### Testing Notes

- **Testing Date**: 2026-09-15

### Testing Scope 

Validated the updated documentation end to end to ensure the content remains clear, consistent, and correctly aligned with the workshop flow and learner experience.

---
</details>

<details>
  <summary>2026-09-10</summary>

## Release Date: 2026-09-10
 
### Summary of Changes

Updated naming conventions across the lab to align with current Microsoft branding, and made corrections for grammar and punctuation throughout the lab content.

### Infrastructure Changes

N/A

### Content Changes

- Updated naming conventions across the lab to match current Microsoft branding - "Azure AI Foundry SDK" to "Microsoft Foundry SDK", "Azure AI Agent Service" to "Foundry Agent Service", and "Azure Agent Framework" to "Microsoft Agent Framework".
- Replaced the outdated Azure AI Foundry logo with the current Microsoft Foundry logo in the getting started page.
- Corrected grammar and punctuation inconsistencies across the lab guide.

### Screenshot Updates
- Updated the architecture image with updated openAI logo.

### Testing Notes

- **Testing Date**: 2026-09-10

### Testing Scope 

Validated the updated lab content end to end to ensure the naming changes, corrected text, and overall workflow accurately reflect the latest lab flow and user experience.

---
</details>

<details>
  <summary>2026-08-18</summary>

## Release Date: 2026-08-18
 
### Summary of Changes

Added 10 inline quiz questions across the lab exercises to reinforce key concepts, and made corrections for grammar and punctuation throughout the lab content.

### Infrastructure Changes

N/A

### Content Changes

- Added 10 inline questions covering key concepts such as agent workflows, MCP server tool integration, environment variable configuration, multi-agent orchestration and handoff logic, and the human-in-the-loop fraud detection process.
- Each question includes single-choice options, correct/incorrect feedback, and retry logic to reinforce learner understanding at key checkpoints.
- Corrected grammar and punctuation inconsistencies across the lab guide.


### Screenshot Updates
NA

### Testing Notes

- **Testing Date**: 2026-08-18

### Testing Scope 

Validated the updated lab content, objectives, workflow descriptions, task details, and inline questions to ensure they accurately reflect the latest lab flow, correct answer logic, and overall user experience.

---
</details>


<details>
  <summary>2026-07-23</summary>

## Release Date: 2026-07-23
 
### Summary of Changes

Updated the Getting Started page and Lab 01 content to align with the latest lab workflow, including revised lab overview, objectives, prerequisites, scenario, Exercise 01 objective, and Task 01 name and objective. Also updated the relevant screenshot to reflect the latest UI and workflow changes.

### Infrastructure Changes

N/A

### Content Changes

* Automated the deployment of Microsoft Foundry, including the Foundry project and gpt-5 model.
* Updated the Lab Objectives on the Getting Started page to reflect the latest lab workflow.
* Updated the Prerequisites on the Getting Started page based on the updated lab requirements.
* Updated the Lab 01 Scenario to align with the current lab content and workflow.
* Updated the Exercise 01 Objective to reflect the activities covered in the exercise.
* Updated the Task 01 name and objective to accurately describe the task activities.

### Screenshot Updates

* Updated the screenshot in Lab 01 – Exercise 01 – Task 01 – Step 2 to reflect the latest UI and workflow changes.

### Testing Notes

- **Testing Date**: 2026-07-23

### Testing Scope 

Validated the updated lab content, objectives, workflow descriptions, task details, and screenshot to ensure they accurately reflect the latest lab flow and user experience.

---
</details>

<details>
  <summary>2026-07-22</summary>

## Release Date: 2026-07-22
 
### Summary of Changes

Updated the lab guide with the latest UI and content changes, including a new Repository Structure section, refreshed screenshots, improved code explanations and instructions, an optional AI agent customization task, output timing guidance, and interactive Q&A sections for Labs 2 and 3.

### Infrastructure Changes

N/A

### Content Changes

* Added a **Repository Structure** section to the **Getting Started** page.
* Updated the pop-up in **Lab 1 – Lab Prerequisites, Step 6** to reflect the latest Visual Studio Code UI changes.
* Updated the content in **Lab 1 – Task 1, Step 12** based on the latest Microsoft Foundry portal UI updates.
* Added explanations for the Python code in **Lab 1 – Exercise 1, Task 2, Step 9** to help users understand what each line of code does.
* Updated the instructions in **Lab 1 – Exercise 1, Task 2, Step 13** to reflect the latest changes to the agent.
* Added an optional **Task 3** that allows users to customize the AI agent to meet their specific requirements.
* Added a note in **Lab 2 – Exercise 2, Task 1** informing users that the output may take some time to appear.
* Added **Q&A sections** to Labs 2 and 3 to make the lab experience more interactive.

### Screenshot Updates

* Added a **Repository Structure** screenshot to the **Getting Started** page.
* Updated the **Welcome to VS Code** pop-up screenshot in **Lab 1 – Lab Prerequisites, Step 2** to reflect the latest UI changes.
* Updated the pop-up screenshot in **Lab 1 – Lab Prerequisites, Step 6** based on the latest Visual Studio Code UI updates.
* Updated the screenshot in **Lab 1 – Task 1, Step 12** to reflect the latest Microsoft Foundry UI changes.
* Updated the screenshot in **Lab 1 – Exercise 1, Task 2, Step 12** to reflect the code changes.
* Updated the screenshot in **Lab 1 – Exercise 1, Task 2, Step 13** to reflect the code changes.
* Added screenshots for the additional **Optional Task 3**.

### Testing Notes

- **Testing Date**: 2026-07-22

### Testing Scope 

Validated the updated lab content, UI instructions, screenshots, optional Task 3, and Q&A sections to ensure they align with the latest lab workflow and UI changes.

---
</details>

<details>
  <summary>2026-07-01</summary>

## Release Date: 2026-07-01
 
### Summary of Changes

Updated the Microsoft Foundry and Getting Started UI, standardized lab headings and numbering across Labs 01–03, improved homepage image alignment, added VM resize guidance, refreshed Microsoft Foundry deployment screenshots and instructions, and included troubleshooting notes with recommended retry regions for model deployment failures in Lab 01.

### Infrastructure Changes

N/A

### Content Changes

- Gettingstarted.md: Headings renamed ("Overview" → "Lab Overview", "Objectives" → "Lab Objectives"), removed "100%" from zoom tip, added "Resize the Virtual Machine View" section with new screenshot (media/vmresize.png), minor copy edits.

- Lab01.md: Standardized headings/numbering (Exercise/Task → two-digit format), added deployment retry note (East US 2 / South Central US), updated Foundry labels ("Models" → "Deployments", "Create Deployment" → "Deploy"), replaced deployment screenshot with aq8-inew.png, small spacing fixes.

- Lab02.md: Standardized heading ("Scenario") and task numbering (Task 02), normalized code block and screenshot formatting.

- Lab03.md: Standardized heading ("Scenario") and task numbering (Task 01/02) and cleaned up task titles.

- Media: Added aq8-inew.png (deployment screenshot) and vmresize.png (VM resize screenshot).

### Screenshot Updates

- Getting Started Page: Added vmresize.png to demonstrate how to resize VM/Lab Guide panes; removed percent text from zoom guidance screenshot references.

- Lab01: Replaced deployment UI screenshot with aq8-inew.png and added a written retry note for failing deployments. Adjusted captions to reflect new button labels ("Deploy" instead of "Create Deployment") and the "Deployments" navigation label.
      
### Testing Notes

- **Testing Date**: 2026-07-01

### Testing Scope 

Performed end-to-end validation of the lab, verified that all the Tasks are working as expected without any issues. 

---
</details>

<details>
  <summary>2026-06-16</summary>

## Release Date: 2026-06-16
 
### Summary of Changes

- Upgraded the New Foundry and Getting Started UIs, corrected homepage image alignments, highlighted key names, and added a 'Task' heading to lab03."
- 
### Infrastructure Changes

N/A

### Content Changes

- Refreshed the UI across the New Foundry and Getting Started pages, fixed image alignments, and added a 'Task' heading to lab03."

### Screenshot Updates

- Getting Started Page: Updated with the latest UI for the Environment tab.

- Lab01: Added troubleshooting screenshots to guide users from the old UI to the new Foundry interface, along with detailed steps for correct project selection.
      
### Testing Notes

- **Testing Date**: 2026-06-16

### Testing Scope 

- "Verify the updated Environment tab UI, lab01 navigation screenshots, and project selection steps across both the old and new Foundry interfaces."

---
</details>

<details>
  <summary>2026-06-02</summary>

## Release Date: 2026-06-02
 
### Summary of Changes

- Improved lab guidance and learner experience by adding troubleshooting notes, clarifying instructions, correcting step references, and removing redundant content.

### Infrastructure Changes

N/A

### Content Changes

- **Getting Started**
  - Expanded **HITL** to **Human in the Loop (HITL)** for clarity.
  - Removed unnecessary spacing in the **Prerequisites** section to improve readability.

- **Lab 01**
  - Added a note explaining how to close the sign-in pop-up if the **Skip** option is not visible.
  - Removed a duplicate **Pull** step from the prerequisites section.
  - Added guidance to save the **API Key** and **Azure OpenAI Endpoint** for use in later tasks.
  - Added a note clarifying that AI-generated responses may vary while maintaining the same meaning and intent.

- **Lab 02**
  - Added a note indicating that terminal warnings or errors displayed while running commands can be safely ignored if the application continues to function as expected.
  - Added troubleshooting guidance instructing learners to reopen the application using the URL displayed in the terminal if the expected application page is not shown.

- **Lab 03**
  - Corrected a note reference from **Step 08** to **Step 07** to align with the current step numbering.

### Screenshot Updates

- No screenshot updates were required, as all screenshots remain current and accurately reflect the lab environment.

### Testing Notes

- **Testing Date**: 2026-06-02

### Testing Scope

- Executed end-to-end validation of the lab after applying all content updates.
- Verified instructional flow, step sequencing, links, notes, and troubleshooting guidance.
- Confirmed screenshots remain aligned with the current user experience.

---
</details>
<details>
  <summary>2026-05-11</summary>

## Release Date: 2026-05-11
 
### Summary of Changes

- Updated the lab guide by adding a Lab Scenario section to provide users with a clear understanding of the lab objectives and workflow.

### Infrastructure Changes

N/A

### Content Changes

- **Minor updates**: 

    - Updated the lab guide by removing unnecessary characters and correcting grammatical and formatting inconsistencies.

### Screenshot Updates

- No screenshot updates were required, as all screenshots in the lab guide were already up to date and accurately reflected the current environment.
      
### Testing Notes

- **Testing Date**: 2026-05-11

### Testing Scope 

- Executed complete process testing and validation to ensure reliable performance, correct implementation, and seamless operational flow.

---
</details>

<details>
  <summary>2026-04-23</summary>

## Release Date: 2026-04-23
 
### Summary of Changes

- Updated the lab guide and related screenshots to use the replacement model GPT-5 following the retirement of GPT-4.1.

### Infrastructure Changes

N/A

### Content Changes

- **Minor updates**: 

    - Updated the Lab guide with revised instructions and screenshots to align with the GPT-5 model replacement.

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots in Lab 1 Exercise 1 to to align with the GPT-5 model replacement.
      
### Testing Notes

- **Testing Date**: 2026-04-23

### Testing Scope 

- Completed comprehensive end-to-end testing, validating all steps for accuracy, functionality, and seamless workflow execution across the entire process.

---
</details>



<details>
  <summary>2026-04-15</summary>

## Release Date: 2026-04-15
 
### Summary of Changes

- Enhanced the content with updated screenshots reflecting the new Microsoft Foundry experience, along with refined instructions to improve overall clarity, usability, and understanding.

### Infrastructure Changes

N/A

### Content Changes

- **Minor updates**: 

    - Updated instructions in Lab 1 Exercise 1 to align with the new Microsoft Foundry experience.

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots in Lab 1 Exercise 1 to align with the new Microsoft Foundry experience.
      
### Testing Notes

- **Testing Date**: 2026-04-15

### Testing Scope 

- Completed comprehensive end-to-end testing, validating all steps for accuracy, functionality, and seamless workflow execution across the entire process.

---
</details>


<details>
  <summary>2026-03-23</summary>

## Release Date: 2026-03-23
 
### Summary of Changes

- Content updates, including clearer UI screenshots and refined instructions to improve understanding and clarity.   

### Infrastructure Changes

N/A

### Content Changes

- **Minor updates**: 

    -Updated few instructions to align with latest flow of the lab 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots to align with latest UI of Azure portal and Foundry
      
### Testing Notes

- **Testing Date**: 2026-03-23

### Testing Scope 

- Completed end to end testing and validated all the steps

- Reviewed the lab guide and rendering as well and also reviewed Rbac and custom policy on template level

---
</details>

<details>
  <summary>2026-02-26</summary>

## Release Date: 2026-02-26

### Summary of Changes

The lab has been successfully tested, and the lab content along with validations have been reviewed and updated. UI and content has been updated to reflect the latest version of foundry portal, Azure and Visual Studio.
### Infrastructure Changes

N/A

### Content Changes

- Added detailed instructions verifying and updating the UI to match the latest Foundry portal, Visual Studio, and Azure portal.
- Enhanced navigation instructions within the portals to ease user experience while performing the lab.
- Replaced the model reference to align with currently available modles with tokens.

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated screenshots to align with latest version of Foundry portal, Visual Studio and Azure portal.
      
### Testing Notes

- **Testing Date**: 2026-02-26

### Testing Scope 

- Performed end-to-end testing of the lab and validated all functionality.
- Verified that the UI is updated and matches with the latest platform.
- Reviewed and confirmed that all content is updated and accurate.
- Validated all lab guide steps and ensured proper functionality across all modules.

---
</details>

<details>
  <summary>2026-02-02</summary>

## Release Date: 2026-02-02

### Summary of Changes

Content updates, including clearer UI screenshots and refined instructions to improve understanding and clarity.    

### Infrastructure Changes

N/A

### Content Changes

Updated the instructions and content for the lab as per the latest UI.

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated the blurred screenshots to align with testing checklist.
      
### Testing Notes

- **Testing Date**: 2026-02-02

### Testing Scope 

 Performed end-to-end testing of the lab, updated the lab guide with clear instructions by adding notes, and updated the blurred images.

---
</details>

<details>
  <summary>2026-01-14</summary>

## Release Date : 2026-01-14

### Summary of Changes

Updated pyproject.toml file to pin the Agent Framework version and align it with the OpenAI SDK. Removed semantic-kernel==1.35.0, which was not required for this lab and caused conflicts within the OpenAI client stack. The updates reflect the latest changes from the Microsoft repository.
- Added an __init__.py file to tell Python that a directory should be treated as a package. Without __init__.py, Python may not recognize the folder as an importable package.

The lab has been successfully tested.

### Infrastructure Changes

  N/A

### Content Changes

 N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: NA
    - **Instruction Refinements**: NA

### Testing Notes

- **Testing Date**: 2026-01-14

### Testing Scope 

Conducted end-to-end testing, validated the lab guide steps, enhanced the labguide with new latest screenshots and added instructions for better clarity.

---
</details>





<details>
  <summary>2025-12-22</summary>

## Release Date: 2025-12-22

### Summary of Changes

Minor updates, including clearer UI screenshots and refined instructions for improved clarity.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: Few screenshots were updated and also made few minor instruction changes accordingly.
      
### Testing Notes

- **Testing Date**: 2025-12-22

### Testing Scope 

- Performed end to end lab testing. Updated lab guide for better clarity.

</details>
