# Microsoft Foundry Agents: Hands-On Workshop

Welcome to the **Microsoft Foundry Agents** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This **page contains** detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
<summary>2026-12-09</summary>

### Release Date: 2026-12-09

### Summary of Changes
Updated the lab guides for the Microsoft Foundry Agents Hands-On Workshop to align with the latest Azure portal and Microsoft Foundry UI. Improved navigation instructions, simplified role assignments, corrected step numbering and formatting, and optimized screenshots to enhance the overall learner experience.

### Infrastructure Changes
- N/A

### Content Changes
- Updated the Getting Started sign-in instructions to reflect the current Azure sign-in experience, including Temporary Access Pass authentication.
- Clarified Microsoft Foundry navigation steps in Labs 01 and 03 to align with the latest portal UI.
- Simplified role assignments in Lab 01 by removing unnecessary roles and updating the role assignment instructions.
- Updated the Jupyter kernel restart note in Lab 01 to provide clearer guidance.
- Corrected step numbering, removed unnecessary note blocks, and improved formatting across the updated lab guides.
- Removed outdated pop-up instructions to ensure the content matches the current Microsoft Foundry experience.

### Screenshot Updates
- Updated screenshot references and numbered callouts to align with the current sign-in and portal navigation steps.
- Optimized screenshots to reduce file size and improve loading performance.
- Corrected screenshot indentation and spacing for consistent rendering.

### Testing Scope
**Testing Date:** 2026-12-09
- Verified that the updated instructions match the current Azure portal and Microsoft Foundry UI.
- Validated step sequencing, numbering, and formatting across the updated lab guides.
- Reviewed the content and screenshots for consistency and rendering issues.

</details>
<details>
<summary>2026-12-01</summary>

### Release Date: 2026-12-01

## Summary of Changes

Updated the lab guide and notebooks to match the current Microsoft Foundry and Foundry IQ (Azure AI Search) experience. 

## Infrastructure Changes

- Updated the Python notebooks to reflect the latest Foundry IQ terminology.
- Added a custom policy that limits Foundry model deployments in the lab resource group to gpt-5.4 and text-embedding-3-large, with a capacity cap of 50K TPM

## Content Changes

- Updated all lab exercises to the current product names, including Foundry IQ (Azure AI Search), Microsoft Foundry, and Microsoft Entra ID.
- Removed the outdated reference to enabling the new portal in the Microsoft Foundry portal.
- Updated the text in the Python notebooks to match the lab guide and what the code does. No code changes.

## Screenshot Updates

- Updated the screenshots to match the latest UI changes for all exercises.
- Updated the Lab architecture diagrams. 

## Testing Scope

**Testing Date:** 2026-12-01

- Validated the end-to-end lab flow and instructions across all labs against the current Microsoft Foundry and Foundry IQ (Azure AI Search) experience.

</details>

<details>
<summary>2026-11-06</summary>

### Release Date: 2026-11-06

## Summary of Changes

Updated the lab guide with updated screenshots, and updated the instructor presentation deck to align with the current lab flow and Microsoft documentation.

## Infrastructure Changes

- No Azure infrastructure or deployment template changes.

## Content Changes

- Updated the lab guide with latest UI changes and refreshed screenshots.
- Corrected product names, spelling, and grammar across all the lab exercises.

## Screenshot Updates

- Updated the screenshots to match the latest UI changes for all exercises.

## Validation

- Verified the updated screenshot references across all exercises.
- Confirmed that the changes do not introduce modifications to the existing lab workflow or deployed resources.

## Testing Scope

**Testing Date:** 2026-11-06

- Validated the end-to-end lab flow and instructions across all labs against the current Microsoft Foundry and AI Search (Foundry IQ) experience. All validations succeeded.

</details>

<details>
<summary>2026-09-29</summary>

### Release Date: 2026-09-29

## Summary of Changes

Added a validation note for the AI Search (Foundry IQ) index name in Lab 3, streamlined the related notebook screenshots, and updated the instructor presentation deck to align with the current lab flow and Microsoft documentation.

## Infrastructure Changes

- No Azure infrastructure or deployment template changes.

## Content Changes

- **Lab 3:**
    - Task 1, Step 17: Added a note instructing learners to enter the Object name prefix exactly as **health-plan** instead of keeping the default name, so that the task validation succeeds.
- **Instructor Presentation Deck:**
    - Updated the Hands-on Lab Exercises and Lab Objectives slides to match the current lab structure, including the pre-deployed models and revised task titles.
    - Updated the Foundry Models, Role-based access control, Foundry Agent Service, and Summary slides to reflect current Microsoft documentation.
    - Corrected product names, spelling, and grammar across multiple slides, and replaced placeholder image alt text for accessibility.

## Screenshot Updates

- Lab 3, Task 2: Updated the screenshots from the step that retrieves the AI Search connection and connects to the index.

## Validation

- Verified the updated screenshot references and image paths in Lab 3.
- Verified that the Lab 3 Task 1 validation succeeds when the index is created with the **health-plan** Object name prefix.
- Confirmed that the changes do not introduce modifications to the existing lab workflow or deployed resources.

## Testing Scope

**Testing Date:** 2026-09-29

- Validated the end-to-end lab flow and instructions across Labs 1–4 against the current Microsoft Foundry and AI Search (Foundry IQ) experience. All validations succeeded.

</details>


<details>
<summary>2026-09-16</summary>

### Release Date: 2026-09-16

## Summary of Changes

Updated the lab content to align with the current Microsoft Foundry experience, refreshed screenshots across multiple labs, improved instructional clarity, and standardized learner-facing references to AI Search (Foundry IQ) where applicable.

## Infrastructure Changes

- Updated lab dependencies to the latest supported Microsoft Foundry SDK versions.
- Updated `requirements.txt` to ensure compatibility with the latest Azure AI packages.
- No Azure infrastructure or deployment template changes. 

## Content Changes

- **Lab 1:**
    - Updated Microsoft Foundry setup instructions for improved clarity.
    - Standardized formatting for the AI Search service name.
    - Updated the VS Code extension instruction to reference Jupyter/Python extensions instead of only Python.
- **Lab 2:**
    - Updated notebook kernel-selection and agent-output references to use refreshed screenshots.
- **Lab 3:**
    - Updated AI Search configuration and connected-resource instructions with refreshed screenshots.
    - Updated learner-facing references from Azure AI Search to AI Search (Foundry IQ) in the lab summary.
    - Retained the existing RAG workflow for retrieving health plan information through the configured search index.
- **Lab 4:**
    - Updated the reference section to use AI Search (Foundry IQ) terminology instead of Azure AI Search.

## Screenshot Updates

- Refreshed screenshots across Labs 1–4 to align with the current Microsoft Foundry, AI Search, VS Code, notebook, and agent experiences.
- Standardized several screenshot file names to follow the lab/task/step naming convention.
- Replaced outdated screenshots used for role assignment, AI Search creation, environment configuration, kernel selection, RAG configuration, and agent workflows.

## Validation

- Verified updated screenshot references and image paths.
Reviewed modified instructions for consistency with the refreshed screenshots.
- Verified AI Search (Foundry IQ) terminology updates across affected lab content.
- Confirmed that the changes do not introduce modifications to the existing lab workflow or deployed resources.

## Testing Scope

**Testing Date:** 2026-09-15

- Validated the lab flow and instructions against the latest Microsoft Foundry SDK behaviour and service updates. All validations succeeded.

</details>

<details>
<summary>2026-07-27</summary>

### Release Date: 2026-07-27

## Summary of Changes

This release updates the Microsoft Foundry labs to align with the latest Azure platform experience, SDK versions, and service behaviour. The changes include refreshed Azure AI terminology, updated learner instructions, latest notebook and dependency files, revised screenshots, and improved reference links to ensure the labs remain compatible with current Azure AI services and provide a smoother learner experience.

## Infrastructure Changes

- Updated lab dependencies to the latest supported Microsoft Foundry SDK versions.
- Updated `requirements.txt` to ensure compatibility with the latest Azure AI packages.
- No Azure infrastructure or deployment template changes. 

## Content Changes

- **Getting Started:** Updated Azure AI terminology throughout the guide to align with the latest Microsoft recommendations.
- **Lab 01 - Task 1**: Updated instructions to match the latest Azure AI Foundry portal UI and added guidance notes to accommodate frequent UI changes.
- **Lab 01 - Task 4**: Updated the IPYNB notebook code block screenshots to reflect the latest implementation.
- **Lab 02:** Updated **Create A Simple AI Agent.ipynb** IPYNB notebook code block screenshots to reflect the latest implementation.
- **Lab 03:** Updated **Create A RAG Agent.ipynb** IPYNB notebook code block screenshots to reflect the latest implementation.
- **Lab 04:** Updated **Develop A Mult-Agent System.ipynb** IPYNB notebook code block screenshots to reflect the latest implementation.
- Updated reference links to use the latest Azure AI terminology.

## Screenshot Updates
- Refreshed screenshots throughout the labs to reflect:
   1. Latest Azure AI Foundry portal UI.
   2. Updated notebook code blocks.
   3. Current VS Code experience.

- Verified that screenshots align with the current learner workflow.

## Validation

- Validated the lab flow and instructions against the latest Microsoft Foundry SDK behaviour and service updates. All validations succeeded.

## Testing Scope

**Testing Date:** 2026-07-24

- Validated the lab flow and instructions against the latest Microsoft Foundry SDK behaviour and service updates. All validations succeeded.

</details>

<details>
<summary>2026-07-13</summary>

### Release Date: 2026-07-13

## Summary of Changes

Updated the lab guide to align with the **GPT-5.4** model and the latest Microsoft Foundry experience. Refined the instructions, enhanced learner guidance by adding Azure role descriptions, refreshed screenshots, and updated the overall lab flow to provide a more consistent learning experience.

## Infrastructure Changes

- Updated the lab to use **GPT-5.4** instead of **GPT-4.1**.
- Updated the Validation in the lab01-task2 to validate the deployed foundry models. 

## Content Changes

- Updated the lab guide to align with the **GPT-5.4** model, including revised instructions and supporting content.
- Added brief descriptions of the required Azure roles before users create them to improve the overall learning experience.
- Updated the lab overview to reflect the latest workflow and learning objectives.

#### Lab 03 - Build a RAG Agent

- **Task 2 - Create the Search Agent (Points 4-9):**
  - Updated the instructions to align with the latest implementation.

#### Lab 04 - Develop a Multi-Agent System

- **Points 3-8 and 10-16:**
  - Updated the instructions to align with the GPT-5.4 implementation and latest SDK workflow.

## Screenshot Updates

### Lab 01 - Project Setup

- **Task 2**
  - Updated the GPT deployment screenshots to reflect the **GPT-5.4** model.
  - Updated the Microsoft Foundry UI screenshots.
  - Added the validation to validate the deployed foundry models. 

- **Task 4**
  - Updated the **.env** file screenshot with the new model deployment.
  - Updated the VS Code code snippet screenshots from **Lab 1 - Project Setup.ipynb**.

### Lab 02 - Build a Simple AI Agent

- **Task 1**
  - Updated the code snippet screenshots with the latest implementation.

### Lab 03 - Build a RAG Agent

- **Task 1**
  - **Point 2:** Updated the Azure Storage account screenshot to reflect the latest Azure icon.
  - **Points 12-13:** Updated the **Import Data** screenshots.
  - **Points 24-25:** Updated the **Create Connection** screenshots.

- **Task 2 - Create the Search Agent**
  - **Points 4-9:** Updated the code snippet screenshots.

### Lab 04 - Develop a Multi-Agent System

- **Points 3-8 and 10-16**
  - Updated the Python code snippet screenshots to reflect the GPT-5.4 implementation.

## Validation

- Updated the validation guidance to align with the GPT-5.4 model deployment requirements.

## Testing Scope

- Executed end-to-end testing of the updated lab.
- Verified GPT-5.4 deployment and configuration steps.
- Validated all updated instructions, screenshots, code snippets, and navigation paths.
- Confirmed the updated Microsoft Foundry UI experience throughout the lab.
- Verified the overall learner workflow and task completion experience.

</details>

<details>
  <summary>2026-06-11</summary>

### Release Date: 2026-06-11

## Summary of Changes

Updated the lab guide to align with the latest Microsoft Foundry UI experience and improve learner navigation and validation workflows. Refreshed screenshots, refined instructions, added missing navigation guidance for Azure AI Search, enhanced validation steps, and masked sensitive information to ensure a consistent and user-friendly learning experience.

## Infrastructure Changes

N/A

## Content Changes

- **Lab 01 - Task 1 and Task 2**: Updated instructions to reflect the latest Microsoft Foundry UI and deployment experience.

- **Lab 03 - Task 1**: Added a step to navigate to the Azure portal and search for **Azure AI Search**. Refined instructions to improve clarity and overall task flow.

- **Validation Notes**: Added an additional validation step to provide better guidance during the verification process and improve learner success rates.

## Screenshot Updates

- **Lab 01 - Task 1 and Task 2**: Updated screenshots to reflect the latest Microsoft Foundry UI and navigation experience.

- **Lab 03 - Task 1**: Updated screenshots to align with the latest Azure portal and Azure AI Search experience.

- **Across the Lab**: Masked sensitive information in screenshots where applicable to improve security and consistency.

## Validation

- All validations succeeded.

## Testing Scope

- Executed end-to-end validation of the lab environment.
- Verified all updated instructions, screenshots, navigation paths, and validation steps.
- Confirmed screenshots align with the latest Microsoft Foundry and Azure portal experience.
- Verified sensitive information was appropriately masked.
- Validated overall learner flow and task completion experience.

</details>

<details>
  <summary>2026-06-03</summary>

### Release Date: 2026-06-03

## Summary of Changes

Updated the lab guide to align with the latest Microsoft Foundry and Azure AI Search (Foundry IQ) UI changes. Refreshed screenshots, updated navigation paths, corrected service naming, and revised instructions to ensure a seamless learner experience with the current Azure portal interface.

## Infrastructure Changes

N/A

## Content Changes

- **Lab 01 - Task 2 - Steps 1, 2, 4, 7, 8, and 10**: Updated instructions and screenshots to reflect the latest Microsoft Foundry deployment workflow, model selection experience, and deployment interface changes.

- **Lab 01 - Task 3 - Steps 1 and 19**: Updated instructions to reflect the service name change from **Azure AI Search** to **Azure AI Search (Foundry IQ)**.

- **Lab 01 - Task 3 - Step 6**: Updated instructions to reflect that the **Identity** option is now located under **Security + Networking**.

- **Lab 01 - Task 3 - Step 8**: Updated instructions to reflect that **Keys** are now available under **Security + Networking** in the left navigation pane.

## Screenshot Updates

- **Lab 01 - Task 1 - Step 9**: Updated the Add role assignment screenshot and blurred the unique identifier for consistency and security.

- **Lab 01 - Task 2 - Steps 1, 2, 4, 7, 8, and 10**: Updated screenshots to reflect the latest Microsoft Foundry UI, deployment workflow, model catalog, and deployment pages.

- **Lab 01 - Task 3 - Steps 1, 6, 8, 17, 19, and 38**: Updated screenshots to reflect Azure AI Search (Foundry IQ) branding, revised navigation paths, updated managed identity naming, and the latest Azure portal experience.

## Validation

- All validations succeeded.

## Testing Scope

- Executed thorough end-to-end validation of the lab environment and verified all updated instructions, screenshots, navigation paths, and lab validations.

</details>

<details>
  <summary>2026-05-19</summary>

### Release Date: 2026-05-19

## Summary of Changes

Updated the lab documentation with the latest screenshots and refined the instructions to improve clarity, simplify the user flow, and enhance the overall hands-on learning experience.

## Infrastructure Changes

N/A 

## Content Changes
 
- Added detailed lab scenarios across all labs.
- Updated the architecture diagram to better represent the end-to-end lab workflow.
- Enhanced instructions with additional guidance on assigned Azure roles and permissions.
- Updated Azure role names to align with the latest Azure terminology and releases, including **Foundry User** and **Foundry Project Manager** roles.
- Refined lab instructions and formatting for improved readability and consistency across the lab.

## Screenshot Updates

- Updated the architecture diagram to better represent the end-to-end lab workflow.
- Updated the screenshots to reflect the latest UI.

## Validation

  - All Validation Succeeded.

## Testing Scope

 - Executed thorough end-to-end validation of the lab environment, systematically verifying lab validations.

</details>

<details>
  <summary>2026-04-21</summary>

### Release Date: 2026-04-21

## Summary of Changes

Updated the documentation for AI Search deployment instructions and optimized the instructions to enhance clarity, streamline user flow, and improve overall learning experience.

## Infrastructure Changes

N/A 

## Content Changes
 
- **Lab 1 - Task 3- Step 3: Standard Pricing Tier is unavailable to select due to high demand for AI Search.page, hence added a note in the instructions.

## Screenshot Updates

- **Lab 1 - Task 3- Step 3: Standard Pricing Tier is unavailable to select due to high demand for AI Search.page, hence added a note to select another region and updated screenshot.

## Validation

  - All Validation Succeeded.

## Testing Scope

 - Executed thorough end-to-end validation of the lab environment, systematically verifying lab validations.

</details>

<details>
  <summary>2026-03-26</summary>

### Release Date: 2026-03-26

## Summary of Changes

Updated the documentation with latest screenshots in _Microsoft Foundry_ and optimized the instructions to enhance clarity, streamline user flow, and improve overall learning experience.

## Infrastructure Changes

N/A 

## Content Changes
 
- **Lab 1 - Task 1- Step 12/13**: Within the New Foundry portal location/terminology of the API key has changed, and the location of the Project Endpoint has changed. Updated instructions to close the pop-up once transformed to New Foundry UI.

- **Lab 3 - Task 1- Step 10**: Updated screenshot and instruction as per the latest UI of AI search service

## Screenshot Updates

- **Lab 1 - Task 2- Step 1/7/10**: There are other custom blades added to the Model overview page, hence updated screenshot.
 
- **Lab 2 - Task 2- Step 2**: Updated the screenshot to align with standards.

- **Lab 3 - Task 1- Step 22**: The location of the **Add Connection** button is located down UI has changed hence update the screenshot.

## Validation

  - All Validation Succeeded.

## Testing Scope

 - Executed thorough end-to-end validation of the lab environment, systematically verifying lab validations.

</details>

<details>
  <summary>2026-02-27</summary>

### Release Date: 2026-02-27

## Summary of Changes

Updated the documentation with latest screenshots and optimized the instructions to enhance clarity, streamline user flow, and improve overall learning experience.

## Infrastructure Changes

N/A 

## Content Changes
 
  - Lab 3, Task 1, Step 14:
    - Updated the instructions for 'Create the Azure AI Search Index' as per the UI change.

## Screenshot Updates

  - Lab 3, Task 1, Step 14:
    - Updated the screenshots for 'Create the Azure AI Search Index' as per the UI change.

## Validation

  - All Validation Succeeded.

## Testing Scope

 - Executed thorough end-to-end validation of the lab environment, systematically verifying lab validations.

</details>

<details>
  <summary>2026-02-03</summary>

## Release Date: 2026-02-03

### Summary of Changes

Updates have been made to the lab, including UI changes, refreshed screenshots, and refined instructions to improve clarity, accuracy, and alignment with the latest platform experience.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Updated Screenshots**: Updated screenshots and instructions to align with the new content flow, UI changes, and the latest portal experience.
      
### Testing Notes

- **Testing Date**: 2026-002-03

### Testing Scope 

Conducted end-to-end testing, validated all lab guide steps, refreshed the lab guide with the latest screenshots, and enhanced instructions for better clarity and usability.

---
</details>
<details>
  <summary>2026-01-19</summary>

## Release Date: 2026-01-19

### Summary of Changes

Updates have been made to the lab, including UI changes, refreshed screenshots, and refined instructions to improve clarity, accuracy, and alignment with the latest platform experience.

### Infrastructure Changes

N/A

### Content Changes

- **Updated Provisioning Flow**: Removed the creation of Hub; the lab now follows a Foundry-centric design with required supporting Azure services.

### Screenshot Updates

- **Updated Screenshots**: Updated screenshots and instructions to align with the new content flow, UI changes, and the latest portal experience.
      
### Testing Notes

- **Testing Date**: 2026-01-19

### Testing Scope 

Conducted end-to-end testing, validated all lab guide steps, refreshed the lab guide with the latest screenshots, and enhanced instructions for better clarity and usability.

---
</details>

<details>
  <summary>2025-12-31</summary>

## Release Date: 2025-12-31

### Summary of Changes

- The lab has been successfully tested, and the lab content has been reviewed and validated.

### Testing Notes

- **Testing Date**: 2025-12-31

### Testing Scope 

- Performed end-to-end lab testing and validated.

</details>

<details>
  <summary>2025-12-19</summary>

## Release Date: 2025-12-19

### Summary of Changes

- Updated the lab with the latest and clearer UI screenshots to improve accuracy and provide a smoother learning experience.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Updated UI Screenshots**: Updated a few of the screenshots reflecting the new UI experience. 

### Testing Notes

- **Testing Date**: 2025-12-19

### Testing Scope

Completed full end-to-end testing and verified all prerequisites.

---

</details>


<details>
  <summary>2025-12-10</summary>

## Release Date: 2025-12-10

### Summary of Changes

- Updated the lab with the latest and clearer UI screenshots to improve accuracy and provide a smoother learning experience.
- A user reported that in **Lab 1 > Task 2 > Step 7**, we previously created an Azure OpenAI resource to host an embeddings model. This step is no longer required because AI Search now supports using model deployments directly from an AI Project. The lab guide has been updated accordingly and the step has been removed.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Updated UI Screenshots**: All outdated screenshots have been replaced to reflect the current interface.

### Testing Notes

- **Testing Date**: 2025-12-10

### Testing Scope

Completed full end-to-end testing and verified all prerequisites.

---

</details>


<details>
  <summary>2025-11-17</summary>

## Release Date: 2025-11-17

The internal testing is currently in progress, and the final pointers will be updated upon its completion.

</details>

<details>
  <summary>2025-10-27</summary>

## Release Date: 2025-10-27

### Summary of Changes

Implemented minor updates such as improved UI screenshots and revised instructions to ensure greater clarity and accuracy. 

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Revised and updated several screenshots to align with the recent updates.
      
### Testing Notes

- **Testing Date**: 2025-10-27

### Testing Scope 

Completed end-to-end testing of the lab and revised the guide to incorporate the most recent UI updates.

---
</details>

<details>
  <summary>2025-10-16</summary>

## Release Date: 2025-10-16

### Summary of Changes

The lab has been successfully tested, and the lab content has been reviewed and updated.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

**Minor Updates**: 
  **Updated**: A Few screenshots were updated.
    
### Testing Notes

- **Testing Date**: 2025-10-16

### Testing Scope 

- Performed end to end lab testing,with no issues. We are good with the lab.

---
</details>

<details>
  <summary>2025-10-10</summary>

## Release Date: 2025-10-10

### Summary of Changes

- The lab has been successfully tested, and the lab content along with validations have been reviewed and updated.

### Testing Notes

- **Testing Date**: 2025-10-10

### Testing Scope 

- Performed end to end lab testing and all validations were successful, updated lab guide for better clarity.

</details>

<details>
  <summary>2025-10-07</summary>

## Release Date: 2025-10-07

### Summary of Changes

- Minor updates in the lab guide were made.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

**Minor Updates**: 
  **Updated**: A Few screenshots were updated.

### Testing Notes

- **Testing Date**: 2025-09-16

### Testing Scope 

- End-to-end lab testing was performed with successful validation. Minor changes were made in lab guide.

</details>

<details>
  <summary>2025-09-16</summary>

## Release Date : 2025-09-16

### Summary of Changes

- Minor updates in lab guide were made.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

**Minor Updates**: 
  **Updated**: Few screenshots were updated.

### Testing Notes

- **Testing Date**: 2025-09-15

### Testing Scope 

- End-to-end lab testing was performed with successful validation. Minor changes were made in lab guide.

</details>

<details>
  <summary>2025-09-10</summary>

## Release Date: 2025-09-10

### Summary of Changes

- The lab has been successfully tested, and the lab content along with validations have been reviewed and updated.

### Testing Notes

- **Testing Date**: 2025-09-10

### Testing Scope 

- Performed end to end lab testing and all validations were successful, updated lab guide for better clarity.

</details>

<details>
  <summary>2025-08-18</summary>

## Release Date : 2025-08-18

### Summary of Changes

- End-to-end testing has been successfully completed. All screenshots and modules in the lab guide were reviewed and confirmed to be up to date, requiring no changes. And the lab was verified to ensure a consistent, improved user experience with no issues identified.

### Infrastructure Changes

N/A

### Content Changes

Incorporated two additional notes into the lab guide based on feedback, ensuring enhanced clarity, accuracy, and completeness.
  
### Screenshot Updates

N/A

### Testing Notes

- **Testing Date**: 2025-08-18

### Testing Scope 

- End-to-end testing has been successfully completed. All screenshots and modules in the lab guide were reviewed and confirmed to be up to date.

</details>


<details>
  <summary>2025-07-30</summary>

## Release Date : 2025-07-30

### Summary of Changes

Completed end-to-end testing incorporating updated UI changes, enhanced lab guide content, and revised resource naming conventions; all screenshots were refreshed for clarity and alignment, and the lab was verified to ensure a consistent, improved user experience with no issues identified.

### Infrastructure Changes

N/A

### Content Changes

- The latest round of testing has been successfully completed, incorporating both the updated UI changes and the enhancements made to the lab guide content. All modifications have been verified to ensure a consistent and improved user experience throughout the lab.
  
### Screenshot Updates

- The screenshots have been updated to align with the latest content, adhere to the revised resource naming conventions, and improve overall clarity and navigation.

### Testing Notes

- The lab has been thoroughly tested with all updated screenshots and content revisions, and no issues were identified during the testing process.

- **Testing Date**: 2025-07-30

### Testing Scope 

- Scope of testing included end-to-end lab execution, verification of updated UI elements, accuracy of revised screenshots, and validation of resource naming conventions.

------------

</details>

<details>
  <summary>2025-06-20</summary>
  
## Release Date : 2025-06-20

### Summary of Changes

- Successfully completed comprehensive testing of updated UI, lab content, and screenshots, confirming accuracy and a seamless user experience.

## Infrastructure Changes

N/A

## Content Changes

The latest round of testing has been successfully completed, incorporating both the updated UI changes and the enhancements made to the lab guide content. All modifications have been verified to ensure a consistent and improved user experience throughout the lab.
  
## Screenshot Updates

The screenshots have been updated to align with the latest content, adhere to the revised resource naming conventions, and improve overall clarity and navigation.

## Testing Notes

The lab has been thoroughly tested with all updated screenshots and content revisions, and no issues were identified during the testing process.

- **Testing Date**: 2025-06-20

</details>

<details>
  <summary>2025-06-10</summary>

## Infrastructure Changes

N/A

## Content Changes

As some of the resources such as **AI Hub, AI Project, Azure OpenAI, model deployments, and Managed Identity** have been automated as part of the lab along with their naming conventions, the lab guide has been updated by removing the steps where these resources were previously created manually and adding instructions to reflect these changes.
  
## Screenshot Updates

The screenshots have been updated to reflect the latest content, match the updated resource naming conventions, and ensure easier navigation.

## Testing Notes

The lab has been tested with all the updated screenshots and content changes, and no issues were found.

- **Testing Date**: 2025-06-10

</details>

<details>
  <summary>2025-05-30</summary>

## Infrastructure Changes

N/A

## Content Changes

  1. Enhancements have been made to improve the user experience, including updates to the instructions reflecting the latest UI changes in Azure AI Foundry Portal and Azure OpenAI.
  2. Added a step in Lab 3 to guide users on how to establish a connection to Azure AI Search.
  3. Included a step to install the required packages in Lab 1 to ensure smooth script execution.
  
## Screenshot Updates

- **Change**: 

    1. Images have been updated as per new UI changes.
    2. Getting started page has been updated as per the new UI changes in the CloudLabs

## Testing Notes

    1. Tested the lab and encountered some issues with the script execution. To resolve this, I installed the required packages and successfully established a connection to Azure AI Search, which addressed the problems and allowed the lab to proceed as expected.

- **Testing Date**: 2025-05-30

</details>
