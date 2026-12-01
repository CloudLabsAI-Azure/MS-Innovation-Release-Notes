# Migrate and Modernise SQL Servers to Azure
Welcome to the **Migrate and Modernise SQL Servers to Azure** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
 <summary>2026-11-30</summary>

## Release Date: 2026-11-30

### Summary of Changes

- Updated the lab content to reflect the rename of Azure Migrate to Azure Catalyst in the Azure portal.

### Infrastructure Changes

- N/A

### Content Changes

- All lab guides, Getting Started page, and presentation: Updated Azure Migrate to Azure Catalyst for portal references. Appliance references remain as Azure Migrate.
- Hands-on Lab 1 – Part A – Exercise 1 – Task 1 – Step 14: Added troubleshooting steps for the appliance VM start error.
- Hands-on Lab 1: Updated the appliance VM name to AzureMigrateAppliance_v25.26.08.18.

### Screenshot Updates

- **Getting Started Page**
 
  - Updated the architecture diagram to show Azure Catalyst.

- **Hands-on Lab 1 – Part A , Task 1 :**

  - Updated all Azure portal screenshots to show Azure Catalyst instead of Azure Migrate.
  - Step 14: Added new screenshots for the appliance VM troubleshooting steps.

- **Hands-on Lab 1 – Part B , Task 1 :** 

  - Updated all Azure portal screenshots to match the new Azure Catalyst UI
  
- **Hands-on Lab 1 – Part C ,  Tasks 1 to 5**

  - Updated all Azure portal screenshots to match the new Azure Catalyst UI, including the updated Execute migration workflow (Specify intent, Workloads, Target settings, and Compute tabs).

- **Hands-on Lab 2 ,  Task 2**

  - Updated the screenshots to match the latest SQL Server Management Studio 22 (SSMS) UI, including the sign-in screen, Import User Settings pop-up, and Connect dialog.

### Testing Notes

- **Testing Date**: 2026-11-30

### Testing Scope

- Azure Catalyst naming in the Azure portal steps across all lab guides, the Getting Started page, and the presentation.
- Azure Migrate appliance steps, including the updated appliance VM name and the new troubleshooting steps for the VM start error.
- Updated Azure portal screenshots in Hands-on Lab 1 (Parts A, B, and C) against the new Azure Catalyst UI.
- Updated SSMS 22 screenshots in Hands-on Lab 2 – Task 2.
- Step numbering, inject keys, and code block rendering across all lab guides.
- Updated architecture diagram, presentation slides, and speaker notes.

---
</details>

<details>
  <summary>2026-10-27</summary>

## Release Date: 2026-10-27

### Summary of Changes

- Updated the hands-on lab instructions and screenshots to improve consistency, accuracy, and the overall learner experience.

### Infrastructure Changes

- Updated the SKU for HostVM from D8s v3 to D8s V5.

### Content Changes

- Hands-on Lab 1 – Exercise 1 – Task 1 – Step 31: Updated the instructions to match the corresponding screenshot.
- Hands-on Lab 3 – Exercise 1 – Task 6 – Step 5: Added the appropriate inject key to select the region based on the HI deployment.

### Screenshot Updates

- Added the next screenshot at the bottom of page 4 to improve visual guidance and maintain continuity in the lab instructions.

### Validation

- N/A

### Testing Notes

- **Testing Date**: 2026-10-27

### Testing Scope

- Updated lab instructions and screenshot consistency.
- Region selection logic based on HI deployment.
- Placement and continuity of the newly added screenshot.


---
</details>


<details>
  <summary>2026-09-29</summary>

## Release Date: 2026-09-29

### Summary of Changes

The lab guide has been reviewed and updated to improve clarity, consistency, and overall quality. The instructions were rewritten in formal language, with corrections to grammar, punctuation, spelling, and sentence structure. Several screenshots were updated to reflect the latest Azure portal and tool UI changes, and the corresponding lab guide instructions were revised to match. Some screenshots and instructions were also refined for better understanding, so learners can follow each step more easily and accurately.

### Infrastructure Changes

- N/A

### Content Changes

- Updated lab guide instructions based on testing observations.
- Improved wording and guidance in relevant steps for better user understanding.
- Made minor content refinements to align with the lab flow and expected outcomes.

### Screenshot Updates

- Lab 1 (Part-A), Task 1 , Step 32 : Updated the screenshots to align with the latest UI changes.
- Lab 1 (Part-C), Task 2 , Step 11 : Updated the screenshots to align with the latest UI changes.
- Lab 1, Task 3 , Step 1,4 : Updated the screenshots to align with the latest UI changes.
- Lab 1, Task 4 , Step 1,5 : Updated the screenshots to align with the latest UI changes.
- Lab 3, Task 3 , Step 2 : Updated the screenshots as per requirement of the lab guide.
- Lab 3, Task 6 , Step 7 : Updated the screenshots for additional step added.

### Validation

- N/A

### Testing Notes

- **Testing Date**: 2026-08-03

### Testing Scope

- Performed end-to-end testing of the lab.
- Verified the migration workflow and lab instructions for accuracy and consistency.
- Confirmed that all exercises function as expected with the latest Azure Migrate experience.

---
</details>

<details>
  <summary>2026-09-03</summary>

## Release Date: 2026-09-03

### Summary of Changes

Performed end-to-end validation and content updates for the **Migrate and Modernize SQL Servers to Azure** lab to replace tooling retired by Microsoft - **Data Migration Assistant (DMA)** and **Azure Data Studio (Azure SQL Migration extension)** - with the currently supported flow using **SQL Server Management Studio (SSMS)** and the **Azure Portal-based Azure Database Migration Service (DMS)**. Updates include revised migration workflows, a new Azure Blob Storage upload step, and corrected task sequencing, naming, and architecture diagrams.

### Infrastructure Changes

- Migrated the Azure SQL Managed Instance online migration from the retired **Azure Data Studio (Azure SQL Migration extension)** to the **Azure Portal-based Azure Database Migration Service (DMS)**, which is now used to create, run, and monitor the online migration.

- Standardized the lab to use the latest SQL Server Management Studio 22 (SSMS) for database assessment and migration, replacing the earlier SSMS 20 version.

- Introduced an **Azure Blob Storage-based backup flow** for the Managed Instance migration, where the database and transaction log backups are uploaded to a Blob Storage container and consumed by DMS during the online migration and cutover.

### Content Changes

- **Getting Started Page**: Removed references to the retired Data Migration Assistant (DMA) and updated the Lab 2 and Lab 3 descriptions to reflect the new SSMS and Azure Portal-based DMS workflows.
- **Lab 02 - Task 02**: Replaced the DMA-based database assessment with an SSMS-based assessment and standardized the tooling to SQL Server Management Studio 22 (SSMS).
- **Lab 02 - Task 04**: Replaced the DMA schema migration with the SSMS Generate Scripts wizard to migrate the database schema to Azure SQL Database.
- **Lab 02**: Reordered the tasks so connection information is retrieved before the schema migration, and removed all remaining DMA references.
- **Lab 03 - Task 05 (New)**: Added a new task to upload the database backup to Azure Blob Storage and assign the Storage Blob Data Reader permission required for the migration.
- **Lab 03 - Task 06**: Replaced the Azure Data Studio migration project with the Azure Portal-based Azure Database Migration Service (DMS) online migration wizard.
- **Lab 03 - Task 07**: Updated the cutover steps to use SSMS and Azure Blob Storage for the transaction log backup, with a clear explanation of the migration status progression.
- **Lab 03**: Corrected the task numbering and naming, and removed all remaining DMA and Azure Data Studio references from the lab.

### Screenshot Updates

- Refreshed screenshots across the lab to match the updated workflows.
- Added new screenshots for the SSMS Generate Scripts wizard, Azure SQL Database connection, and schema verification (**Lab 02**).
- Added new screenshots for Blob Storage container creation, backup upload, role assignment, and the Azure Portal-based DMS online migration wizard (**Lab 03**).
- Updated the Architecture Diagram to remove DMA and reflect the SSMS schema migration and the new Azure Blob Storage upload step in the Lab 3 flow.

### Validation

- N/A

### Testing Notes

- **Testing Date**: 2026-09-29

### Testing Scope

- Performed end-to-end testing of the lab.
- Verified the migration workflow and lab instructions for accuracy and consistency.
- Confirmed that all exercises function as expected with the latest Azure Migrate experience.

---
</details>

<details>
  <summary>2026-08-03</summary>

## Release Date: 2026-08-03

### Summary of Changes

Performed end-to-end testing of the **Migrate and Modernize SQL Servers** to Azure lab to validate the complete migration workflow against the latest Azure Migrate experience and ensure the accuracy and consistency of the lab instructions.

### Infrastructure Changes

- N/A

### Content Changes

- N/A

### Screenshot Updates

- N/A

### Validation

- N/A

### Testing Notes

- **Testing Date**: 2026-08-03

### Testing Scope

- Performed end-to-end testing of the lab.
- Verified the migration workflow and lab instructions for accuracy and consistency.
- Confirmed that all exercises function as expected with the latest Azure Migrate experience.

---
</details>

<details>
  <summary>2026-06-09</summary>

## Release Date: 2026-06-09

### Summary of Changes

Performed end-to-end validation and content updates for the **Migrate and Modernize SQL Servers to Azure** lab to align with the latest Azure Migrate experience, improve instruction clarity, and ensure consistency throughout the migration workflow. Updates include UI refreshes, refined guidance, migration flow improvements, SQL Server version updates, screenshot enhancements, and formatting corrections.

### Infrastructure Changes

N/A

### Content Changes

- **Getting Started Page**: Updated the environment screenshots to align with the latest lab environment UI.
- **Lab 01 - Exercise 01**: Updated Azure Migrate screenshots to match the latest UI and refined the instructions for improved clarity.
- **Lab 01 - Exercise 02**: Refined instructions and updated the assessment workflow to align with the latest Azure Migrate experience.
- **Lab 01 - Exercise 03**: Updated storage account creation screenshots and revised the migration workflow to reflect the latest Azure portal UI.
- **Lab 02 - Exercises 01 & 02**: Updated references from SQL Server 2008 to SQL Server 2022, refined instructions to align with the current workflow, masked sensitive information, and corrected numbering and formatting issues.

### Screenshot Updates

- Updated screenshots across the **Getting Started Page**, **Lab 01**, and **Lab 02** to align with the latest Azure portal and Azure Migrate UI.
- Updated assessment, storage account creation, and migration workflow screenshots.
- Masked sensitive information in applicable screenshots.

### Validation

- N/A

### Testing Notes

- **Testing Date**: 2026-06-09

### Testing Scope

- Completed end-to-end validation of the lab.
- Verified the updated Azure Migrate assessment and migration workflows.
- Validated all revised instructions, numbering, and formatting changes.
- Confirmed screenshots align with the latest Azure portal experience.
- Ensured consistency, readability, and accuracy across all exercises.

---
</details>

<details>
  <summary>2026-05-20</summary>

## Release Date: 2026-05-20

### Summary of Changes

Performed end-to-end validation and content updates for the **Migrate and Modernize SQL Servers to Azure** lab to improve clarity, consistency, and learner experience. Updates include refined step instructions, addition of missing task descriptions, standardized completion messaging, and enhanced screenshots aligned with the latest Azure lab environment.

### Infrastructure Changes

N/A

### Content Changes

- **Getting Started Page**: Updated environment screenshots to align with the latest Azure lab UI.  
- **Lab 01 - Exercise 01 Task 01**: Added task description, refined instructions for clarity, masked sensitive lab code in screenshots, and standardized completion message.  
- **Lab 01 - Exercise 02 Task 01**: Improved step clarity, corrected numbering inconsistencies, and updated completion messaging.  
- **Lab 01 - Exercise 03 Tasks**: Fixed image alignment, spacing, and numbering; added missing task descriptions to improve readability.  
- **Lab 02 - Exercise 01**: Added task descriptions and restructured steps with clear numbering for better flow.  
- **Lab 02 - Exercise 02**: Enhanced screenshot clarity and masked sensitive details (Tenant ID/DID) across steps.  
- **Lab 02 - Conclusion**: Added a structured conclusion section and improved overall exercise continuity.  
- **All Labs**: Standardized completion message across exercises for consistency in learner experience.  

### Screenshot Updates

- Updated and improved screenshots across **Getting Started Page, Lab 01, and Lab 02** for clarity and consistency.
- Added image borders, spacing adjustments, and formatting improvements for better readability.
- Masked sensitive information (Lab codes, Tenant IDs, DID values) in screenshots.

### Validation
- NA

### Testing Notes

- **Testing Date**: 2026-05-20

### Testing Scope 

- Completed full end-to-end testing of the lab.
- Validated all steps, numbering, and instructions for accuracy.
- Verified screenshots align with the current Azure lab environment.
- Ensured improved readability, consistency, and security compliance across the lab guide.

---
</details>

<details>
  <summary>2026-05-15</summary>

### Release Date: 2026-05-15
  
- **Testing Date**: 2026-05-15

## Infrastructure Changes
- NA

## Content Changes
- **Getting Started Page**: Added Lab Scenario and updated Task 6 content.
- **Exercise 1–6**: Refined instructions, improved navigation, fixed numbering, added notes, and aligned steps with latest UI.
- Reorganized steps and improved task flow for better learner experience.
- Applied confidentiality adjustments where needed.

## Screenshot Updates
- Updated screenshots across **Getting Started Page and Exercises 1–6** to match latest UI.
- Replaced unclear images and added better visual guidance.

## Validation
- All exercises validated successfully with no blocking issues.

## Testing Notes
- Completed end-to-end testing and ensured accuracy, consistency, and improved usability.

---
</details>

<details>
  <summary>2026-01-29</summary>

### Release Date: 2025-09-08
  
- **Testing Date**: 2026-01-28

## Infrastructure Changes

 - NA

## Content Changes

  - **Azure Migrate** service UI has completely rolled out to new UI and navigation steps are changed. Checked all the labs and updated the instructions as per the new UI along with updated screenshots for better clarity and precision.

## Screenshot Updates

   - **Updated UI Screenshots**: Screenshots have been replaced to align with the latest updates in the user interface.

## Validation

   We have validation issue in Exercise 2 due to recent UI changes, after checking with engineering team we have removed the validation in Exercise 2 for time being as we are working with MS support team and engineering team to fix it. Once fixed the validation will be re-added.

## Testing Notes

- Completed end-to-end lab testing with all validations passing successfully. The lab guide was subsequently updated to enhance clarity and usability.

---
</details>

<details>
  <summary>2025-09-08</summary>

### Release Date: 2025-09-08
  
- **Testing Date**: 2025-09-08

## Infrastructure Changes

 - Updated the image of Appliance VM. Updated ip configurations to static.

## Content Changes

  - HOL 1 Exercise 3 Task 4 was incomplete, added it.

## Screenshot Updates

  - **Change**: Updated almost all the screenshots for the whole lab for enhancement.

## Validation

   NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps, updated the screenshots for enhancement.

---
</details>

<details>
  <summary>2025-05-26</summary>

### Release Date: 2025-05-26
  
- **Testing Date**: 2025-05-26

## Infrastructure Changes

   NA

## Content Changes

  - There has been a UI update in Microsoft Azure for the Migration Wizard. Therefore, the lab guide for **Module 3** has been updated accordingly.

## Screenshot Updates

  - **Change**: Updated almost all the screenshots for the whole lab to reflect the latest UI changes in the Environment and also the Azure portal.

## Validation

   NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps, updated the content to reflect the latest UI changes, and reorganized exercises for better alignment with the overall lab flow.

---
</details>
