# Azure Virtual Machine and Compute 

Welcome to the **Azure Virtual Machine and Compute** workshop release notes. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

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

Moved the lab guide source from the **main** branch to the **ms-innovation** branch and re-registered the validation steps in Labs 01–06, so each Validation Check now shows the name of the task it validates. Retook 15 screenshots in Labs 01–06 to match the current Azure portal, corrected the Virtual network search term in Lab 01, updated the VM size in the Lab 03 note, and added a note in Lab 06 to open the IIS page over `http://`.

### Infrastructure Changes

In **Lab 03, Task 1, Step 3**, we will now use the **Standard_D4s_v5** VM size instead of **Standard_D4s_v3**.

## Content Changes

- **masterdoc.json**: all nine guide pages (intro.md, 0.md–6.md and conclusion.md) now load from the **ms-innovation** branch instead of **main**.
- Lab 01, Task 1, Step 1: changed the portal search term and result from **Virtual networks** to **Virtual network**.
- Lab 03, Task 1, Step 3: the note for when the VM size isn't in the list now says to select **Standard_D4s_v5** (previously **Standard_D4s_v3**).
- Lab 06, Task 4, Step 2: added a note to use **`http://`** instead of **`https://`** when opening the VM's public IP address, to avoid an error loading the IIS page.
- Lab 05, Task 1, Step 3 and Task 3, Step 2: indented the screenshots so they render inside their steps.
- Removed the trailing newline at the end of the lab files (no visible change).

### Screenshot Updates

- Updated 15 screenshots to match the current Azure portal. New images use the `nov26-virtual-machine-compute-N.png` naming.
- Lab 01, Task 1, Step 1: updated the screenshot (portal search for **Virtual network**).
- Lab 01, Task 1, Step 2: updated the screenshot (**Virtual networks** page, **+ Create**).
- Lab 01, Task 1, Step 3: updated the screenshot (**Create virtual network** Basics tab).
- Lab 02, Task 1, Step 1: updated the screenshot (portal search for **Availability sets**).
- Lab 02, Task 1, Step 2: updated the screenshot (**Availability sets** page, **+ Create**).
- Lab 03, Task 1, Step 1: updated the screenshot (portal search for **Virtual machines**).
- Lab 03, Task 1, Step 2: updated the screenshot (**+ Create** > **Azure virtual machine**).
- Lab 03, Task 1, Step 3: updated three screenshots (**Security type**, **Configure VM generation** set to Generation 1, and VM **Size**).
- Lab 03, Task 1, Step 4: updated the screenshot (**Disks** tab, **Next : Networking**).
- Lab 04, Task 1, Step 4: updated the screenshot (**Create Recovery Services vault** Basics tab).
- Lab 04, Task 2, Step 3: updated the screenshot (VM **Backup** blade, **Enable backup**).
- Lab 05, Task 2, Step 3: updated the screenshot (VM **Overview**).
- Lab 06, Task 1, Step 3: updated the screenshot (**Add inbound security rule**).

### Testing Notes

- **Testing Date**: 2026-11-30

### Testing Scope

Performed end-to-end validation of the Getting Started page, Labs 01–07 and the Conclusion on the updated guide loaded from the **ms-innovation** branch, confirming that all pages and the updated screenshots render correctly, that the six re-registered validation steps in Labs 01–06 return success with their new task-based labels, and that the Lab 01 search term, the Lab 03 **Standard_D4s_v5** size note and the Lab 06 `http://` note work as described.

---
</details>

<details>
  <summary>2026-10-16</summary>

## Release Date: 2026-10-16

### Summary of Changes

Performed content and formatting updates. Fixed broken screenshot references, corrected formatting and numbering issues, and verified all screenshot references load correctly.

### Infrastructure Changes

Updated the virtual machine SKU from **Standard_D2s_v3** to **Standard_D2s_v5** to align with current infrastructure requirements and ensure compatibility with the lab environment.

### Content Changes

- Fixed image paths in Lab 01 (0.md), Lab 02 (1.md), and Lab 03 (2.md) to ensure screenshots display correctly.
- Fixed copy-text formatting issues in Lab 05 (4.md).
- Corrected step numbering and aligned screenshots and notes with the appropriate steps in Lab 05 (4.md).

### Screenshot Updates

- Corrected broken screenshot references in Lab 01 (0.md), Lab 02 (1.md), and Lab 03 (2.md).
- Reviewed and verified all 107 screenshot references to ensure they load correctly.

### Testing Notes

- **Testing Date**: 2026-10-16

### Testing Scope

Validated content updates, formatting corrections, step numbering, screenshot references, and screenshot alignment across the lab guides. Verified that all 107 screenshot references load successfully and that the updated content displays as expected.

---

</details>

<details>
  <summary>2026-08-21</summary>
  
## Release Date: 2026-08-21

### Summary of Changes

Performed end-to-end lab validation for Lab 03 (Deploy a Virtual Machine) and updated content to align with the latest Azure Portal UI changes. Updates included handling the new preview Create-VM experience, a deprecated Disks tab option, and a subnet configuration correction to prevent validation failures.

### Infrastructure Changes

N/A

### Content Changes

  - Added a note in the Basics tab instructing users to click "Click here to access the previous experience" if the Create-VM page opens in the new preview experience, as the Availability set and scale set options are hidden in preview mode and are required to select demolabavaset1.
  - Updated the Disks tab instruction to replace the deprecated "Use managed disks" checkbox with a step to verify Ephemeral OS disk is set to None (the default), and revised the accompanying note to explain managed disks are now applied automatically.
  - Emphasized the Networking tab Subnet step to explicitly select demolabsubnet (10.2.0.0/26) instead of the default subnet, since an incorrect subnet causes lab validation to fail.
   
### Screenshot Updates

  - Updated the Disks tab screenshot to reflect the new Advanced section showing Ephemeral OS disk (None) in place of the deprecated "Use managed disks" checkbox, with re-numbered callouts.
  - Added a Basics tab screenshot highlighting the "Click here to access the previous experience" link in the preview banner.
  - Reviewed and verified all remaining screenshots for accuracy and consistency with the latest Azure Portal UI.
    
### Testing Notes

- **Testing Date**: 2026-08-21
  
### Testing Scope 

Validation included end-to-end lab execution, verification of the updated Create-VM workflow, step sequencing, content accuracy, and alignment of screenshots with the current Azure Portal experience. Identified and documented three issues (preview Create-VM experience hiding Availability set options, deprecated "Use managed disks" reference, and subnet misconfiguration causing validation failure) and updated the guide accordingly.

---
</details>

<details>
  <summary>2026-05-05</summary>
  
## Release Date: 2026-05-05

### Summary of Changes

Performed end-to-end lab validation and updated content to align with the latest Azure Portal UI changes which included terminology updates, workflow adjustments, and improved screenshot standards for a better learner experience.

### Infrastructure Changes

N/A

### Content Changes

  - Updated lab instructions across Lab 01, Lab 03, Lab 04, Lab 05, and Lab 06 to reflect latest Azure UI terminology and workflow changes.
  - Incorporated service/UI updates such as changes in VNet creation terminology and backup configuration behavior (subscription field visibility).
  - Improved step clarity and corrected minor inconsistencies identified during internal QA testing.

### Screenshot Updates

  - Replaced outdated and non-standard screenshots across Lab 01, Lab 03, Lab 04 (Task 1 & Task 2), Lab 05, and Lab 06.
  - Updated screenshots to reflect latest Azure Portal UI and standardized visuals by removing environment-specific details (e.g., subscription names).

### Testing Notes

- **Testing Date**: 2026-05-01

### Testing Scope 

Validation included end-to-end lab execution, verification of updated UI workflows, step sequencing, content accuracy, and alignment of screenshots with the current Azure Portal experience.

---
</details>

<details>
  <summary>2026-03-04</summary>
  
## Release Date: 2026-03-04

### Summary of Changes

End-to-end lab testing was performed. No updates to screenshots and made few instructions made in the lab guide.

### Infrastructure Changes

N/A

### Content Changes

I have made a few minor updates to the lab guide. Specifically, I added steps to handle the ‘Private Offers are now here’ pop-up (click Close to dismiss it) and the Microsoft Edge browser prompts such as ‘Start without your data’ and ‘Continue without Google data’. The overall content was good; I only added these details to help users handle the pop-ups that appear during the lab.

### Screenshot Updates

Reviewed and verified all screenshots to ensure they are accurate and consistent with the latest UI.

### Testing Notes

- **Testing Date**: 2026-02-04

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions and screenshots, ensuring they are accurate, up to date, and aligned with the latest UI changes. 

---
</details>

<details>
  <summary>2026-03-04</summary>
  
## Release Date: 2026-02-04

### Summary of Changes

End-to-end lab testing was performed. No updates to screenshots and instructions were made in the lab guide.

### Infrastructure Changes

N/A

### Content Changes

Content was good and having all the necessary instructions.

### Screenshot Updates

Reviewed and verified all screenshots to ensure they are accurate and consistent with the latest UI.

### Testing Notes

- **Testing Date**: 2026-02-04

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions and screenshots, ensuring they are accurate, up to date, and aligned with the latest UI changes. 

---
</details>

<details>
  <summary>2026-01-15</summary>

## Release Date : 2026-01-15

### Summary of Changes

The lab has been successfully tested. Few creenshots have been updated for better clarity, and the lab content and validations have been reviewed. 

### Infrastructure Changes

  N/A

### Content Changes

 N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated few screenshots for better clarity
    - **Instruction Refinements**: NA

### Testing Notes

- **Testing Date**: 2026-01-15

### Testing Scope 

End-to-end lab testing was performed. Minor updates to screenshots and instructions were made in the lab guide to enhance clarity and successful validation.

---
</details>

<details>
  <summary>2026-01-07</summary>

## Release Date : 2026-01-07

### Summary of Changes

The lab has been successfully tested. Few creenshots have been updated for better clarity, and the lab content and validations have been reviewed. 

### Infrastructure Changes

  N/A

### Content Changes

 N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Updated few screenshots for better clarity
    - **Instruction Refinements**: NA

### Testing Notes

- **Testing Date**: 2026-01-07

### Testing Scope 

End-to-end lab testing was performed. Minor updates to screenshots and instructions were made in the lab guide to enhance clarity and successful validation.

---
</details>

<details>
  <summary>2025-12-03</summary>

## Release Date : 2025-12-03

### Summary of Changes

The lab has been successfully tested, added screenshots according to new UI update. Lab content along with validations have been reviewed. 

### Infrastructure Changes

  N/A

### Content Changes

 N/A 

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Added screenshots related to new UI change
    - **Instruction Refinements**: NA

### Testing Notes

- **Testing Date**: 2025-12-03

### Testing Scope 

Conducted end-to-end testing, validated the lab guide steps, enhanced the labguide with new latest screenshots and added instructions for better clarity.

---
</details>

<details>
  <summary>2025-10-28</summary>

## Release Date: 2025-10-28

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

- **Testing Date**: 2025-10-28

### Testing Scope 

Completed end-to-end testing of the lab and revised the guide to incorporate the most recent UI updates.

---
</details>

<details>
  <summary>2025-09-22</summary>

## Release Date: 2025-09-22

### Summary of Changes 

-  Added explicit navigation steps in the lab guide and incorporated multiple screenshots to improve clarity and ensure correct environment access.

### Infrastructure Changes

- Updated OS disk SKU from Standard HDD to Standard SSD.

### Content Changes

- Included detailed navigation instructions to ensure users access the appropriate development environment.

### Screenshot Update

- Updated multiple screenshots to make the instructions clearer and improve the overall experience.
  
### Testing Notes

- **Testing Date**: 2025-09-22

### Testing Scope 

- Validation covered infrastructure compatibility, lab flow continuity, content accuracy, and screenshot alignment with the latest UI.

-------------

</details>

<details>
  <summary>2025-08-01</summary>

## Infrastructure Changes

NA

## Content Changes

  - **Change**: Revised the lab guide to incorporate the latest UI changes.
  
## Screenshot Updates

 - **Change**: Screenshots were added to enhance the overall user experience.

## Testing Notes

   - **Testing Date**: 2025-08-01
   - **Testing Scope**: UI Instructions/ screenshots, command accuracy

</details>
<details>
  <summary>2025-06-12</summary>

### Release Date: 2025-06-12

- **Testing Date**: 2025-06-12

## Infrastructure Changes

NA

## Content Changes

The instructions have been revised for greater clarity and accuracy.

## Screenshot Updates

Screenshots have been updated to reflect the latest UI changes and enhance the overall user experience.

## Validation

NA

## Testing Notes

- **Test Validation Summary**: Validated the lab guide steps.

---
</details>





