# GitHub Copilot Innovation Workshop - Mastering GitHub Copilot Across the SDLC

Welcome to the **GitHub Copilot Innovation Workshop - Mastering GitHub Copilot Across the SDLC** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
  <summary>2026-12-30</summary>

## Release Date: 2026-12-30

### Summary of Changes

Added two new labs, **Lab 8: Skills** and **Lab 9: Custom Agents**, and updated all existing labs to match the current GitHub Copilot experience in VS Code and on GitHub. All 9 labs were tested end-to-end. This release also solves the failing `npm run lint` command and redesigns the lab environment section in Lab 1.

### Infrastructure Changes

N/A

### Content Changes

**New labs**

- **Lab 8 (Skills):** Learners create two reusable Skills, `dev-qa` for unit testing and `dev-front` for frontend development, and apply them to the same component.
- **Lab 9 (Custom Agents):** Learners create two Custom Agents, `dev-front-ag` and `dev-qa-ag`, that use these Skills. The frontend agent implements a change and delegates the testing to the QA agent.

**Updates to existing labs**

- **Lab 1:** Replaced "Logging into the Lab Environment" with "Lab environment at a glance", which has three short animated tours.
- **Lab 2:** Updated the steps for agent selection, agent modes, and the model picker.
- **Lab 3:** Updated the permission steps (**Manual permissions**, **Allow all**) and corrected the step numbering.
- **Lab 4:** Clarified the plan review steps. Added a step to create the ESLint configuration file that is missing from the template repository, so that `npm run lint` works.
- **Lab 5:** Moved the GitHub CLI sign-in before the step where Copilot creates the issue. Updated the Agents tab steps.
- **Lab 6:** Rewrote the setup of the GitHub and Microsoft Learn MCP Servers, because the previous steps no longer worked in Copilot sessions.
- **Lab 7:** Replaced the removed **Generate With AI** steps with `/init` and prompts. Added the steps to convert a prompt file to a Skill.

### Screenshot Updates

- Replaced outdated screenshots in Labs 1 to 7 to show the current Copilot Chat, permissions, MCP, and GitHub pages.
- Added screenshots for the new Labs 8 and 9, captured at a higher resolution so that the text and code are easy to read.
- Added animated tours of the VM toolbar, the guide options, and the Environment and Help tabs in Lab 1.
- Updated the page navigation images to show all 9 pages.
- Matched the numbered callouts to the steps, and blurred deployment IDs and usernames.

### Testing Notes

- **Testing Date:** 2026-12-29
- **Testing Scope:** Ran Labs 1 to 9 in a live environment, including the optional tasks. After the guide updates, all labs could be completed.
---
</details>


<details>
  <summary>2026-12-04</summary>

## Release Date: 2026-12-04

### Summary of Changes

Updated the lab guide to match the current GitHub Copilot Chat UI in VS Code and the GitHub Agents page. Mode-switching steps now use the agent picker, permission levels reflect the current options (**Default permissions**, **Allow all**, **Autopilot (Preview)**), and terminal steps follow the current menu path. Step wording was clarified across all exercises and outdated screenshots were replaced with new captures.

### Infrastructure Changes

N/A

### Content Changes

- Updated mode-switching steps (Ask, Agent, Plan, custom agents) to use the agent picker.
- Updated permission levels to match the current UI and refreshed the related notes.
- Updated the terminal steps to the current menu path.
- Updated the GitHub Agents page steps and terminology (for example, **Active Tasks** is now **Sessions**).
- Rewrote the MCP introduction to explain MCP as an open standard.
- Fixed minor typos and clarified step wording across all exercises.

### Screenshot Updates

Replaced outdated screenshots across Labs 1–7 with 53 new captures reflecting the current VS Code and GitHub Agents UI. All images are referenced in the lab guides and resolve correctly.

### Testing Notes

- **Testing Date:** 2026-12-04
- **Testing Scope:** Verified that the instructions match the current UI, that steps are in order, that callouts match the new screenshots, and that all image paths resolve.

---
</details>

<details>
  <summary>2026-11-26</summary>

## Release Date: 2026-11-26

### Summary of Changes

Updated the lab guide to match the current GitHub Copilot Chat UI in VS Code and the GitHub Agents page. Mode-switching steps now use the agent picker, the permission levels now match **Default permissions**, **Allow all** and **Autopilot (Preview)**, and the terminal steps follow the current menu path. Also clarified step wording across all exercises and replaced outdated screenshots with 53 new captures.

### Infrastructure Changes

N/A

### Content Changes

**Exercise 1 – Getting Started**
- Fixed a formatting typo in the repository creation step ("selections :" → "selections:").

**Exercise 2 – Understanding the Project**
- Clarified how to find the **components** folder (**eCommApp (1)** → **src (2)**).
- Added a check that the **components** folder appears in the chat input before learners submit the prompt.
- Updated the "open a terminal" hint to the current menu path: **ellipse (...) (1)** → **Terminal (2)** → **New Terminal (3)**.

**Exercise 3 – Code Editing**
- Updated the Ask mode step to use the **agent picker**.
- Updated the terminal step to the **ellipse (...)** → **Terminal** → **New Terminal** menu path.
- Rewrote the permission levels table to match the current UI: **Default permissions** (recommended), **Allow all** and **Autopilot (Preview)**. These replace **Manual**, **Assisted** and **Allow all**.
- Replaced the Autopilot note to explain that **Autopilot (Preview)** appears as a permission level in the Local harness, unlike the Copilot harness.
- Updated the permissions step: select **Default permissions** at the bottom of the Chat view and keep it selected for the exercise.
- Simplified the test review step to **Agent (1)** → **Ask (2)**.
- Clarified the Ask → Agent switch and the **Default permissions** → **Allow all** step.
- Moved the generated tests screenshot inside the solution section.

**Exercise 4 – Agent Mode**
- Updated the Plan mode step to **Agent (1)** → **Plan (2)**.
- Added guidance to stay in the same chat when switching from Plan to Agent, so the agent can see the plan.
- Clarified the Autopilot step: **Allow all (1)** → **Autopilot (Preview) (2)**.
- Updated the pre-push step: confirm **Autopilot (Preview)** is selected, then switch to **Allow all** so Copilot can run Git commands without asking for approval.
- Updated a reflection question to refer to "Autopilot".

**Exercise 5 – Agentic Coding**
- Split the GitHub issue content into separate **Add a title** and **Add a description** blocks.
- Added the repository's **Agents** tab as another way to monitor cloud agent sessions.
- Updated the Agents page steps: pick the repository through **Chat (Personal)** → **Work in a repository**.
- Renamed **Active Tasks** to **Sessions** to match the current Agents page.
- Moved the `gh auth login` screenshot below its command block.

**Exercise 6 – MCP Servers**
- Rewrote the MCP introduction to explain that MCP is an open standard, that MCP servers expose tools, and that GitHub Copilot (the MCP client) calls those tools in Agent mode.
- Updated the mode-switch step to **Ask (1)** → **Agent (2)**.

**Exercise 7 – Customizing Copilot**
- Updated the Agent mode step to check that **Agent** is selected, and to switch to it from the dropdown if not.
- Updated the Plan mode step to **Agent (1)** → **Plan (2)**.
- Updated the custom agent step to **Agent (1)** → **Security Reviewer (2)**.

Removed the old **+** → **Agent** menu steps throughout and refined instructions across all exercises for clarity.

### Screenshot Updates

Added 53 new screenshots under `media/` to replace outdated images across Labs 1–7. Every new screenshot is referenced in the lab guides, and every image path resolves to an existing file.

**Lab 1 – Getting Started**
- `resize.png`: Slider between the Virtual Machine and Lab Guide panes, used to adjust the layout (replaces `new/resize-vm-guide.png`).
- `h.png`: GitHub homepage after signing in (replaces `new/e1-homepage-3.png`).
- `1.png`: **Use this template** button on the repository (moved from `new/1.png`).
- `gsnew.png`: VS Code color theme pop-up with **Get Started** (replaces `gs.png`).
- `gcr.png`: **Clone Git Repository...** under **Start** in VS Code (replaces `new/Image_6.png`).
- `n.png`: Pasting the repository URL and selecting **Clone from URL** (replaces `new/8-n.png`).

**Lab 2 – Understanding the Project**
- `mp.png`: **Model Picker** at the bottom of Copilot Chat showing the available AI models (replaces `switch-model1-2707-1-new.png`).
- `ds.png`: **Delegate session** set to **Local** (replaces `delegate-session.png`).
- `ms.png`: Choosing a different model to compare responses (replaces `models-selector1.png`).
- `sa.png`: **Set Agent (1)** → **Ask (2)** (replaces `askmode-n.png`).
- `c1.png`: Dragging the **components** folder into the Chat input as context (replaces `E2T2S2-2707.png`).
- `c2.png`: Copilot's response to "Explain the contents of this folder" (replaces `E2T2S3-2707.png`).
- `c3new.png`: Copilot's response to "Explain what this file contains" (replaces `E2T2S5-2707.png`).
- `fp1.png`: Copilot's response to "Explain these lines of code" (replaces `E2T2S6-2707.png`).
- `a7.png`: **ellipse (...)** → **Terminal** → **New Terminal** menu path in the hint (replaces `new/a7-n.png`).

**Lab 3 – Code Editing**
- `a7.png`: **ellipse (...)** → **Terminal** → **New Terminal** before running the tests (replaces `new/a7-n.png`).
- `npm.png`: Output of `npm test` (replaces `E3S1S4-2707.png`).
- `cc.png`: Code coverage report with the statements, branches, functions and lines metrics (replaces `code-coverage.png`).
- `a10.png`: Running `npm test` after the first generated test (moved from `new/a10.png`).
- `cp.png`: Using the `@CartPage.tsx` file reference in the prompt (replaces `E3S3S2-2707-1.png`). Also used in the agent mode prompt step (replaces `agent-mode.png`).
- `am.png`: Switching from **Ask (1)** to **Agent (2)** mode (replaces `agent-mode-1-n.png`). Also added to the step that switches to Agent mode to apply the review suggestions.
- `dp.png`: **Default permissions** menu showing the available permission levels (replaces `perm-2-new.png`).
- `gr.png`: Generated CartPage unit tests, shown in the solution section (replaces `new/E3S3S3.png`).
- `sa.png`: **Agent (1)** → **Ask (2)** to review the unit tests (replaces `switch-model2-2707-2.png` and `E7S3S11-n.png`).
- `pp.png`: Testing best practices review prompt (replaces `exc3-best-practices-prompt.png`).
- `aa.png`: **Default permissions (1)** → **Allow all (2)** (replaces `new/allow-1.png`).

**Lab 4 – Agent Mode**
- `npt.png`: **New:** baseline output of `npm run test:coverage` before delegating to the agent.
- `plan.png`: **Agent (1)** → **Plan (2)** to switch to Plan mode (replaces `switch-model2-2707-2.png` and `E4S2S1-2707-n.png`).
- `crp.png`: Implementation plan generated by Copilot for the code coverage improvement (replaces `E4S2S2-2707.png`).
- `auto.png`: **Allow all (1)** → **Autopilot (Preview) (2)** (replaces `new/auto-1.png`).
- `cov.png`: Coverage report after the agent's changes, showing the 80% goal (replaces `coverage-80-perc-2707.png`).
- `a2a.png`: **New:** switching from **Autopilot (Preview)** to **Allow all** before running the Git commands.
- `gp.png`: Commit and push of the changes (replaces `git-push-2707.png`).

**Lab 5 – Agentic Coding**
- `c7.png`: Copilot's `👀` reaction on the assigned issue (moved from `new/c7.png`).
- `pr.png`: Pull Request link in the **Development** section of the issue sidebar (replaces `new/E5S2S2-2707.png`).
- `pr1.png`: Draft Pull Request with the description Copilot generated (replaces `new/E5S2S3-2707.png`).
- `vs.png`: **View Session** button in the Pull Request timeline (replaces `new/E5S2S4-2707.png`).
- `np.png`: Agent mode pulling the latest changes into the local repository (replaces `new/pull-2707.png`).
- `ra.png`: Running the application with the new Contact Us page (replaces `new/E5S2S10a-2707.png`).
- `ngh.png`: Creating the FAQ page GitHub issue from VS Code and assigning it to the cloud agent (replaces `new/gh-issue1-2707.png`).
- `gha.png`: GitHub Agents page at `github.com/copilot/agents` (replaces `e5-agent-page-new.png`).
- `gha2.png`: **Chat (Personal) (1)** → repository under **Work in a repository (2)** (replaces `new/e5-copilot-agent.png`).
- `gha3.png`: Task description text box (replaces `new/e5-copilot-agent2.png`).
- `gha4.png`: Submitting the "Add a search bar" task (replaces `new/e5-copilot-agent3.png`).
- `gha5.png`: Task in progress in the **Sessions** section (replaces `new/e5-copilot-agent4.png`).
- `gha6.png`: Completed task with changes ready for a pull request (replaces `new/agents2-2707.png`).

**Lab 6 – MCP Servers**
- `e5.png`: GitHub MCP registry at `github.com/mcp` (moved from `new/e5.png`).
- `q6.png`: GitHub server **Install (1)** → **Install in VS Code (2)** (moved from `new/q6.png`).
- `am.png`: Switching from **Ask (1)** to **Agent (2)** mode (replaces `switch-model2-2707-2.png`).

**Lab 7 – Customizing Copilot**
- `agent.png`: **Agent** selected as the chat mode (replaces `switch-model2-2707-2.png`).
- `ins.png`: **Open customization** → **Instructions** → **Generate** (replaces `new/create-instructions.png`).
- `plan.png`: **Agent (1)** → **Plan (2)** (replaces `switch-model2-2707-2.png` and `E4S2S1-2707-n.png`).
- `pl1.png`: Plan for the favorite products feature (replaces `new/E7S3S1a-2707.png`).
- `pro.png`: **Open customization** → **Prompts** → **Generate with AI** (replaces `new/create-prompt-2707.png`).
- `ca.png`: **Open customization** → **Agents** → **Generate With AI** (replaces `new/create-agent-1-2707.png`).
- `sm.png`: **Agent (1)** → **Security Reviewer (2)** custom agent (replaces `switch-model2-2707-2.png` and `secreview.png`).
- `sec.png`: Security Reviewer's vulnerability review of the application (replaces `security-audit-2707-new.png`).

### Testing Notes

- **Testing Date:** 2026-11-26
- **Testing Scope:** Checked that the updated instructions match the current VS Code GitHub Copilot Chat and GitHub Agents page UI. Confirmed the steps are in the correct order and their numbered callouts match the new screenshots. Verified that every image path in Labs 1–7 points to an existing file and that all new screenshots are referenced. Checked the formatting and terminology for consistency across all labs.

---
</details>

<details>
  <summary>2026-11-04</summary>

## Release Date: 2026-11-04

### Summary of Changes

Reviewed and updated the lab guide to align with the latest GitHub Copilot experience, including the move to usage-based billing (GitHub AI Credits), current VS Code Copilot Chat UI, and updated GitHub MCP server tools. Updated outdated facts, links, terminology, and screenshots, and added learner guidance notes for common sign-in issues.

### Infrastructure Changes

N/A

### Content Changes

**Exercise 1 – Getting Started**
- Added icons to section headings for better readability.
- Added an important note on GitHub SSO sign-in, clarifying that learners must enter the GitHub username (not the email address) and use **Sign in with your identity provider**.
- Added a note for learners who are already signed in to GitHub Copilot and do not see the **Use AI Features** option.
- Updated the billing section to reflect usage-based billing with GitHub AI Credits, effective June 1, 2026.

**Exercise 2 – Understanding the Project**
- Updated the GitHub Copilot billing and AI Credits information and the pricing documentation link.
- Updated the model selection steps and the Ask mode steps to match the numbered screenshots.
- Updated the auto model selection and supported models documentation links.

**Exercise 3 – Code Editing**
- Removed the **Bypass Approvals** option, as it is no longer available in the VS Code UI.
- Updated the VS Code Copilot Chat context documentation link.
- Updated Next Steps section to align with Exercise 4.

**Exercise 4 – Agent Mode**
- Updated the content to reflect current GitHub Copilot billing with AI Credits.
- Updated the VS Code agents documentation link.

**Exercise 5 – Agentic Coding**
- Removed the **Bypass Approvals** option, as it is no longer available in the VS Code UI.
- Added TypeScript to the GitHub Code Quality supported languages.
- Updated the Custom Agents section to reflect that custom agents are now available in VS Code.
- Updated the Azure DevOps section to reflect that Azure Boards work items can be assigned directly to the Copilot coding agent.
- Added a note on copying the one-time code from the terminal when signing in with `gh auth login`.
- Updated a reflection question to reference Copilot code review.
- Updated the coding agent, code review, security campaigns, and Copilot Autofix documentation links.

**Exercise 6 – MCP Servers**
- Updated the GitHub MCP server tool name from `get_issue` to `issue_read`.
- Updated "Azure AD" to "Microsoft Entra ID".
- Updated the Slack and Azure MCP server documentation links.

**Exercise 7 – Customizing Copilot**
- Updated the GitHub MCP server tool name from `create_issue` to `issue_write`.
- Updated "chat modes" to "custom agents" to match current VS Code naming.
- Aligned the custom instructions steps to refer to the same file location.
- Updated the path-specific custom instructions documentation link.

Refined instructions across all exercises for better clarity.

### Screenshot Updates

- Updated the GitHub homepage and model selector screenshots in Labs 1 and 2 to reflect the latest UI.
- Added a new screenshot in Lab 1 showing the Copilot status menu when already signed in.
- Added a new screenshot in Lab 5 showing the **Authorize your device** page for `gh auth login`.
- Replaced the GitHub MCP tool documentation screenshot in Lab 7 with the current `issue_write` tool.
- Updated screenshots in Lab 7 to match the current VS Code customization UI.

### Testing Notes

- **Testing Date:** 2026-11-04
- **Testing Scope:** Reviewed all lab content against current GitHub and VS Code documentation, validated billing and model references, verified all documentation links and image paths, checked screenshot accuracy against the current UI, and confirmed consistency of instructions and terminology across all labs.

---
</details>

<details>
  <summary>2026-10-19</summary>

## Release Date: 2026-10-19

### Summary of Changes
Reviewed and refreshed the lab guide to align with the current GitHub Copilot experience across VS Code, Copilot Chat, Agent mode, and Coding Agent workflows. This update includes revised content, refreshed image references, updated model, and improved learner guidance throughout the labs.

### Infrastructure Changes

N/A

### Content Changes

- Refreshed the Lab 3 content to align with the current VS Code terminal navigation, testing workflow, and coverage reporting steps.
- Updated Lab 3 instructions for permission terminology and approval settings to reflect the current UI labels and behavior.
- Revised Lab 4 content to update Ask mode vs Agent mode guidance, permission settings, and the implementation plan workflow.
- Updated Lab 5 instructions for the current Coding Agent and GitHub issue creation experience.
- Refreshed Lab 6 and Lab 7 instructions to match the latest MCP server setup, custom instructions, and custom agent workflow guidance.
- Improved phrasing and terminology across labs for clarity, consistency, and alignment with the current GitHub Copilot product experience.

### Screenshot Updates

- Added/updated the Lab 2 screenshot set (l1–l9) to match the new GitHub Copilot and VS Code experience. These screenshots replace older lab visuals and reflect the current model selection, Ask mode, file context, and terminal navigation flow:
  - **l1:** Added/updated screenshot for model selector in the Auto model state; replaces older switch-model image.
  - **l2:** Added/updated screenshot for different model selection options in Copilot Chat; replaces older model selector screen.
  - **l3:** Added/updated screenshot for Ask mode usage; reflects the current interface for conversational prompting.
  - **l4:** Added/updated screenshot for folder explanation workflow; replaces legacy folder analysis screenshots.
  - **l5:** Added/updated screenshot showing the file opened in the editor and automatically added to Copilot context.
  - **l6:** Added/updated screenshot for file analysis in chat after opening the file.
  - **l7:** Added/updated screenshot for highlighted code explanation workflow.
  - **l8:** Added/updated screenshot for opening a terminal from the updated VS Code menu flow.
  - **l9:** Added/updated screenshot for the sample prompts area in the project review workflow.
- Added/updated the Lab 3 screenshot set (m1–m12) to reflect current testing, coverage, and permission flows:
  - **m1:** Added/updated screenshot for the test coverage guidance step; replaces older E2S1S3 reference.
  - **m2:** Added/updated screenshot for opening a terminal using the updated ellipsis menu flow; replaces older terminal launch screenshot.
  - **m4:** Added/updated screenshot for the code coverage report view.
  - **m6:** Added/updated screenshot for generated test validation output.
  - **m8:** Added/updated screenshot for selecting file context and switching to Agent mode when prompting for tests.
  - **m9:** Added/updated screenshot for Manual Permissions / approval mode settings.
  - **m10:** Added/updated screenshot for Ask mode reviewing unit tests and suggestions.
  - **m11:** Added/updated screenshot for test quality best-practices prompt example.
  - **m12:** Added/updated screenshot for the Allow all / approval configuration step.
- Added/updated the Lab 4 screenshot set (g1–g10) to reflect the latest Ask/Agent workflow and current GitHub Copilot UX:
  - **g1:** Added/updated screenshot for switching to Ask mode to generate an implementation plan.
  - **g2:** Added/updated screenshot for reviewing the implementation plan output.
  - **g3:** Added/updated screenshot for switching from Ask mode to Agent mode.
  - **g5:** Added/updated screenshot for permission mode configuration.
  - **g10:** Added/updated screenshot for the Git push and repo sync flow after implementing changes.
- Added/updated the Lab 5 screenshot set (a1–a15) to reflect the current Coding Agent and GitHub issue creation experience:
  - **a1:** Added/updated screenshot for creating a GitHub issue from the lab flow.
  - **a2:** Added/updated screenshot for validating the implemented Contact Us page in the running app.
  - **a8:** Added/updated screenshot for selecting Agent mode in GitHub Copilot Chat.
  - **a10:** Added/updated screenshot for switching to Agent mode in the custom workflow steps.
  - **a12:** Added/updated screenshot for prompting GitHub Copilot to generate custom instructions.
  - **a13:** Added/updated screenshot for review of the generated instructions.
  - **a15:** Added/updated screenshot for creating a custom agent.
- Added/updated the Lab 6 and Lab 7 screenshot set (n1, n3, n5) to align with the latest MCP and custom agent workflows:
  - **n1:** Added/updated screenshot for prompt creation flow.
  - **n3:** Added/updated screenshot for custom agent review in the lab.
  - **n5:** Added/updated screenshot for the security audit workflow and Copilot output review.


### Testing Notes

- **Testing Date:** 2026-10-19
- **Testing Scope:** Reviewed updated content and screenshots, validated model and permission terminology, checked flow consistency across labs, confirmed screenshot references match current UI, and verified the updated content is aligned with the latest GitHub Copilot experience.

---
</details>

<details>
  <summary>2026-09-30</summary>

## Release Date: 2026-09-30

### Summary of Changes

Reviewed and refreshed the lab guide to align with the latest GitHub Copilot experience. Updated content, model references, instructional text, and supporting media assets to improve clarity, consistency, and learner guidance throughout the lab.

### Infrastructure Changes

N/A

### Content Changes

- Updated introductory content and copy across Lab 1 to improve readability and better explain the SDLC workflow and GitHub Copilot value proposition.
- Refreshed GitHub Copilot model references in Lab 2 to align with the current model catalog, including updated examples and model naming.
- Improved formatting and presentation of example content and image blocks for a more consistent learner experience.
- Refined instructions and terminology in Labs 3, 4, and 5, including updated descriptions for Agent Mode and Coding Agent concepts.
- Updated learning objectives and guidance in Labs 6 and 7 to improve clarity and align with current workflows.
- Revised Microsoft Learn MCP server installation instructions and enhanced custom instructions content related to GitHub Copilot usage scenarios.

### Screenshot Updates

- Updated screenshots and media assets across the lab to reflect the latest UI experience.
- Refreshed supporting images in the media folders to match current workflows and navigation.
- Improved image consistency throughout the guide to align with the updated lab flow.

### Testing Notes

- **Testing Date:** 2026-09-30
- **Testing Scope:** Reviewed all updated lab content, validated model references, verified instructional flow and terminology updates, checked screenshot accuracy, and confirmed consistency across the guide and supporting media assets.

---
</details>
<details>
  <summary>2026-09-21</summary>

## Release Date: 2026-09-21

### Summary of Changes

Reviewed and updated the lab guide to improve content accuracy, consistency, and readability. Corrected numbering issues, grammar errors, file path references, filename inconsistencies, and added supporting screenshots to enhance the learner experience.

### Infrastructure Changes

N/A

### Content Changes

- Fixed numbered-list sequencing issues, including duplicate, skipped, and out-of-order steps across Step 1, Step 2, and the Prompt Files section.
- Merged a sentence that was incorrectly split across two bullet points in the Custom Agents section to improve readability.
- Corrected grammar and language consistency issues throughout the guide.
- Resolved filename inconsistencies within the Prompt Files section to ensure accurate references.
- Updated Lab 7 content to align with the latest workflow and navigation experience.

### Screenshot Updates

- Added new screenshots for the Getting Started experience.
- Added new screenshots for the Custom Agents section to improve guidance and visual clarity.

### Testing Notes

- **Testing Date:** 2026-09-21
- **Testing Scope:** Validated numbering sequences, reviewed grammar and terminology corrections, verified file paths and filenames, confirmed screenshot placement, and ensured content consistency across all updated sections.

---
</details>

<details>
  <summary>2026-09-11</summary>

## Release Date: 2026-09-11

### Summary of Changes

Successfully reviewed and updated the lab guide to align with the latest GitHub Copilot user experience. Updated instructions, approval mode terminology, UI references, and lab completion guidance to improve accuracy and learner experience.

### Infrastructure Changes

N/A

### Content Changes

- Updated approval mode terminology from **Default Approvals** to **Default Permissions** in Lab 3.
- Updated Agent Mode instructions to reflect the latest approval and automation settings.
- Added guidance for enabling approval changes through the confirmation dialog.
- Updated navigation steps and UI references to match the current GitHub Copilot experience.
- Revised the Instructions settings workflow by replacing **Generate Instructions** with **Generate With AI**.
- Added completion guidance at the end of Labs 2 through 6 to provide a smoother transition between labs.

### Screenshot Updates

- Updated screenshots across Labs 2 to 7 to reflect the latest product interface and navigation experience.

### Testing Notes

- **Testing Date:** 2026-09-11

- **Testing Scope:** Validated all updated instructions, reviewed UI terminology changes, verified screenshot rendering and placement, confirmed Agent Mode workflow guidance, and tested navigation between labs to ensure content accuracy.

---
</details>

<details>
  <summary>2026-08-21</summary>

## Release Date: 2026-08-06

### Summary of Changes

Successfully tested the Lab end-to-end, Good with the steps, copilot prompts and screenshot.

### Infrastructure Changes

N/A

### Content Changes

- NA

### Screenshot Updates

- All screenshots are already updated.

### Testing Notes

- **Testing Date:** 2026-08-21
  
- **Testing Scope:** Verified screenshot rendering and placement; validated CLI authentication instruction (gh auth login) flow and added screenshot; exercised Agent Panel flows (select repo, start task, monitor active tasks) and confirmed guidance for task runtime.

---  
</details>

<details>
  <summary>2026-08-06</summary>

## Release Date: 2026-08-06

### Summary of Changes

Updated Lab 1 and Lab 5 with screenshot replacements and content additions to improve authentication guidance and agent task troubleshooting.

### Infrastructure Changes

N/A

### Content Changes

- Exercise 1 — Getting Started
  
  - Step: Login / "Start using Copilot" pop-up  
    - Change: Screenshot replaced 
  - Step: Post-login confirmation / GitHub homepage  
    - Change: Screenshot replaced

- Exercise 5 — Agentic Coding
  
  - Step: Authenticate / sign in for Copilot & create issues  
    - Change: Added CLI auth instruction and screenshot: gh auth login (content addition + new screenshot)  
  - Step: Agent Panel walkthrough (select repo / start task / active tasks)  
    - Change: Replaced multiple Agent Panel screenshots  
  - Step: Task runtime/troubleshooting guidance  
    - Change: Added notes about waiting for task completion and retrying steps if internal server error occurs (content addition)

### Screenshot Updates

- Replaced and added screenshots as listed above to align with current UI and CLI guidance.

### Testing Notes

- **Testing Date:** 2026-08-06
  
- **Testing Scope:** Verified screenshot rendering and placement; validated CLI authentication instruction (gh auth login) flow and added screenshot; exercised Agent Panel flows (select repo, start task, monitor active tasks) and confirmed troubleshooting guidance for task runtime (including retries on internal server error).

---  
</details>

<details>
  <summary>2026-07-28</summary>

## Release Date: 2026-07-28

### Summary of Changes

Updated the GitHub Copilot workshop to reflect the latest GitHub Copilot and VS Code experience, streamline learner guidance, and modernize workflows throughout Exercises 1–7.

### Infrastructure Changes

N/A

### Content Updates

- **Exercise 1**
  - Updated the VS Code Workspace Trust workflow to the latest **Manage → Trust → Close** experience.

- **Exercise 2**
  - Added new task demonstrating **Folder**, **File**, and **Selected Code** context in GitHub Copilot Chat.
  - Added sample prompts and expected outputs for folder, file, and code selection analysis.

- **Exercise 3**
  - Added an Ask Mode exercise to discover project-specific test execution and code coverage commands before running tests.
  - Added screenshots for running tests and generating code coverage.
  - Clarified where learners should insert newly generated unit tests.
  - Added troubleshooting prompts for resolving unit test failures using GitHub Copilot.
  - Added explanations of **Default Approvals**, **Allow All (Bypass Approvals)**, and **Autopilot (Preview)** approval modes.
  - Added an Agent Mode workflow to automatically implement code review recommendations and validate the changes.

- **Exercise 4**
  - Introduced **Plan Mode** before Agent Mode for an implementation plan.
  - Added a planning prompt to generate an implementation strategy before code generation.
  - Updated Agent Mode workflow to implement the approved plan using **Autopilot (Preview)**.
  - Added a final Commit and Push workflow to synchronize all changes to GitHub before proceeding to Coding Agent.
  - Updated reflection questions and wrap-up to distinguish Plan Mode from Agent Mode.

- **Exercise 5**
  - Added steps to synchronize the local repository after merging the Coding Agent pull request.
  - Added steps to run the application locally and verify the new **Contact Us** page.
  - Added an optional workflow demonstrating how to create and assign GitHub Issues directly from GitHub Copilot Chat in Visual Studio Code.
  - Removed the outdated GitHub Pull Request extension workflow and replaced it with the latest GitHub Copilot Chat Coding Agent experience.

- **Exercise 6**
  - Renamed the optional section to **Explore Additional MCP Servers**.

- **Exercise 7**
  - Updated feature planning to use **Plan Mode** with a concrete feature planning prompt for implementing a **Favorite Products** feature.
  - Updated Prompt File YAML example to use `mode: 'agent'`.
  - Updated generated instruction and prompt file guidance to align with the latest GitHub Copilot behavior.
  - Replaced the Planning Agent scenario with a **Security Reviewer** custom agent workflow.
  - Updated the `/create-agent` prompt, walkthrough, example custom agent, validation steps, exercise wrap-up, and key takeaways to align with the Security Reviewer scenario.


### Screenshot Updates

- Refreshed screenshots throughout Exercises 1–7 to reflect:
  - Latest GitHub Copilot Chat interface.
  - Updated Plan Mode, Agent Mode, and Autopilot workflows.
  - Current Prompt Files, Custom Instructions, and Custom Agents experience.
  - Updated Coding Agent, MCP Server, and GitHub workflow.
  - Latest Workspace Trust and Visual Studio Code UI.

### Testing Notes

- **Testing Date:** 2026-07-28

### Testing Scope

- Validated the updated learner flow across Exercises 1–7.
- Confirmed Plan Mode, Agent Mode, Coding Agent, MCP, Prompt Files, and Custom Agents workflows align with the current GitHub Copilot experience.
- Verified updated screenshots match the latest Visual Studio Code and GitHub UI.
- Reviewed the lab guide for consistency, formatting, instructional flow, and learner experience.

</details>


<details>
  <summary>2026-07-16</summary>

## Release Date: 2026-07-16

### Summary of Changes

Updated the lab guide to align with the latest GitHub organization changes, refreshed screenshots to reflect the current GitHub UI, and refined instructions for improved learner clarity and workflow.

### Infrastructure Changes

N/A

### Content Updates

- Updated all references from the previous GitHub organization owner (**CloudLabs-Enterprises**) to **CL-Labs-04**.
- **Exercise 1**
  - Updated screenshots and instructions to use the new GitHub organization owner (**CL-Labs-04**).
  - Added a note instructing learners to close the pop-up dialog before proceeding.
- **Exercise 3**
  - **Task 1:** Refined Step 4 by adding the command to stop the test.
  - **Task 3:** Updated instructions and replaced the screenshot to reflect **Agent mode** instead of **Ask mode**.
  - Added a step instructing learners to **Allow** when prompted for Agent permissions.
  - **Task 4:** Added instructions to switch back to **Ask mode**.
- **Exercise 5**
  - Updated multiple screenshots to display the new GitHub organization owner (**CL-Labs-04**).
  - **Task 2 (Combining the powers of GHAS and GitHub Copilot):**
    - Updated instructions to match the latest option selection flow.
    - Replaced screenshots to reflect the current GitHub UI.
- **Exercises 6 & 7**
  - Refined few instructions to improve clarity and readability.

### Screenshot Updates

- Refreshed screenshots throughout the lab guide to:
  - Replace the previous GitHub organization owner with **CL-Labs-04**.
  - Reflect the latest GitHub Copilot and GitHub Advanced Security UI.
  - Show the correct Agent mode workflow and updated option selection screens.

### Testing Notes

- **Testing Date:** 2026-07-16

### Testing Scope

- Verified the updated instructions align with the current GitHub UI.
- Validated the revised workflow for Agent mode and Ask mode transitions.
- Confirmed screenshots accurately match the latest lab experience.
- Reviewed the lab guide for consistency, formatting, and instructional clarity.

</details>

<details>
  <summary>2026-06-30</summary>

## Release Date: 2026-06-30

### Summary of Changes

Performed full lab verification following the VS Code UI updates, validating the revised instructions, workflow continuity, and overall user experience.

### Infrastructure Changes

N/A

### Content Updates

- Added and refined lab instructions to improve the overall learning experience.
- Updated guidance for GitHub Copilot model selection and agent workflows.
- Included additional notes to streamline setup and usage of custom agents.
  
### Screenshot Updates

- Refreshed screenshots across multiple labs to reflect the latest UI changes.
- Added new visuals for setup, configuration, GitHub settings, agent workflows, and custom agent experiences to improve clarity andalign with the current product interface.
 

### Testing Notes

- **Testing Date**: 2026-06-30

### Testing Scope 

* Validated the complete lab workflow after recent updates, confirming the accuracy of instructions and expected outcomes.
* Refreshed documentation and screenshots to align with the latest UI changes and improve overall content quality.

</details>

<details>
  <summary>2026-06-15</summary>

## Release Date: 2026-06-15

### Summary of Changes

Performed full lab verification following the VS Code UI updates, validating the revised instructions, workflow continuity, and overall user experience.

### Infrastructure Changes

N/A

### Content Changes

* Updated the **Getting Started** page, including the **Creating Your Repository** section.
* **Getting Started > Setting Up IDE > Step 13** – Updated the instructions to align with the latest UI changes.
* **Lab 2, Exercise 2, Step 4** – Updated the steps to reflect the latest UI changes.
* **Lab 3, Exercise 3, Step 1** – Updated the step based on recent UI updates.
* **Lab 4, Exercise 4, Step 2** – Updated the step to align with the latest UI changes.
* **Lab 5, Exercise 5 (Instructions)** – Updated the content to reflect the current UI experience.
* **Lab 5, Exercise 5, Step 7** – Updated the step based on UI changes.
* **Lab 6, Exercise 6, Step 2 (Instructions)** – Updated the content to align with the latest UI changes.
* **Lab 7, Exercise 7, Step 1 (Instructions)** – Updated the content based on recent UI updates.
* **Lab 7, Exercise 7 > Custom Agents > Step 7** – Added a note to provide additional guidance for users.

### Screenshot Updates

* Updated the **Getting Started > Creating Your Repository** screenshot in **Step 4** to reflect the latest UI.
* **Getting Started > Setting Up IDE > Steps 6 and 13** – Updated screenshots to align with the latest UI changes.
* **Lab 2, Exercise 2, Step 4** – Updated the screenshot based on the latest UI updates.
* **Lab 3, Exercise 3, Step 1** – Updated the screenshot to reflect recent UI changes.
* **Lab 4, Exercise 4, Step 2** – Updated the screenshot to align with the latest UI experience.
* **Lab 5, Exercise 5, Step 1 and Instructions** – Updated screenshots to reflect the current UI.
* **Lab 6, Exercise 6, Steps 2 and 7** – Updated screenshots based on recent UI changes.
* **Lab 7, Exercise 7, Steps 1 and 3, and Instructions** – Updated screenshots to align with the latest UI updates.
* **Lab 7, Exercise 7 > Custom Agents > Step 7** – Updated the screenshot to reflect the latest UI changes.

### Testing Notes

- **Testing Date**: 2026-06-15

### Testing Scope 

* Validated the complete lab workflow after recent updates, confirming the accuracy of instructions and expected outcomes.
* Refreshed documentation and screenshots to align with the latest UI changes and improve overall content quality.

</details>

<details>
  <summary>2026-06-03</summary>

## Release Date: 2026-06-03

### Summary of Changes

Performed end-to-end functioning of the lab after incorporating updates required for the latest VS Code UI changes and revised instruction flow.

### Infrastructure Changes

N/A

### Content Changes

- In Exercise 1 - Getting Started page - Updated the main VS Code page to reflect the new UI, where the copilot sign in prompt now appeaars before accessing AI features instead of after

### Screenshot Updates

- In Exercise 2 - UI Update while choosing the copilot chat model.

### Testing Notes

- **Testing Date**: 2026-06-03

### Testing Scope 

* Conducted comprehensive validation of the lab environment against the latest platform UI and workflows, ensuring all steps and expected behaviors functioned correctly.
* Reviewed and refined the lab documentation for accuracy and consistency, including updating outdated screenshots and aligning content with the current user experience.

</details>

<details>
  <summary>2026-05-19</summary>

## Release Date: 2026-05-19

### Summary of Changes

Performed end-to-end validation of the lab after incorporating updates required for the latest VS Code UI changes and revised instruction flow.

### Infrastructure Changes

N/A

### Content Changes

- E1 - Getting Started page - Corrected a typographical error.
- In Exercises 2, 3, 4, 5, 6 - Resolved the rendering issue.
- In E7, S3 - Added the missing word to align with the lab guide.
- E7, Instructions section - Added step numbering to align with the lab guide.

### Screenshot Updates

- In E7, Instructions section - Updated the screenshot to match the latest UI.

### Testing Notes

- **Testing Date**: 2026-05-19

### Testing Scope 

* Conducted comprehensive validation of the lab environment against the latest platform UI and workflows, ensuring all steps and expected behaviors functioned correctly.
* Reviewed and refined the lab documentation for accuracy and consistency, including updating outdated screenshots and aligning content with the current user experience.

</details>


<details>
  <summary>2026-04-23</summary>

## Release Date: 2026-04-23

### Summary of Changes

Tested the lab E2E by updating the lab instructions with new VS Code UI releases.

### Infrastructure Changes

N/A

### Content Changes

- Updated the lab instructions to reflect the VS Code UI release.

### Screenshot Updates

- Updated the screenshots for the lab instructions to reflect the VS Code UI release.

### Testing Notes

- **Testing Date**: 2026-04-23

### Testing Scope 

- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI. 
- Verified the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
  <summary>2026-04-16</summary>

## Release Date: 2026-04-16

### Summary of Changes

Tested the lab E2E there are no changes, verified the flow of lab it is working with out any issues.

### Infrastructure Changes

N/A

### Content Changes

NA

### Screenshot Updates

- **Minor updates**: NA, screenshots are intact.

### Testing Notes

- **Testing Date**: 2026-04-16  

### Testing Scope 

- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI. 
- Verified the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
  <summary>2026-03-28</summary>

## Release Date: 2026-03-28

### Summary of Changes

Minor updates were implemented across the guide, including clearer and more accurate UI screenshots. Several instructions were refined to improve clarity, align with the latest interface changes, and enhance the overall user experience for learners. Step-level guidance has been improved in multiple tasks to reduce ambiguity and ensure smoother navigation during the lab.

### Infrastructure Changes

N/A

### Content Changes

* **Lab 1 – Managing roles and governance via enterprise teams:** Corrected spelling from “governence” to “governance.”
* **Lab 1 – Creating your Repository – Instruction 3:** Repositioned “Create repository (5)” to the correct place.
* **Lab 1 – Creating your Repository – Instruction 4:** Added a step to copy the repository URL after creation and updated the screenshot.
* **Lab 1 – Setting up IDE – Instruction 4:** Clarified that the URL can be copied either from the browser or from the saved Notepad.
* **Lab 1 – Setting up IDE – Instruction 12:** Corrected spelling from “propmted” to “prompted.”
* **Lab 2 – Experimenting with Different Models:** Corrected the model name to “Sonnet.”
* **Lab 6 – Step 1 – Instruction 1:** Corrected spelling from “corener” to “corner.”
* **Lab 6 – Step 1 – Instruction 3:** Updated the description to better match the UI.
* **Lab 6 – Step 1 – Instruction 4:** Added an additional UI screenshot for clarity.
* **Lab 6 – Step 1 – GitHub MCP Server Setup – Instruction 1:** Added the MCP Registry link for easy copy-paste access.
* **Lab 7 – Step 2 – Instruction 2:** Corrected spelling from “instrutcions” to “instructions.”
* **Lab 7 – Step 3 – Instructions 1 & 2:** Reordered prompts to improve clarity and reduce errors.
* **Lab 7 – Custom Agents – Instruction 3:** Updated the UI screenshot to match the latest interface.

### Screenshot Updates

- **Minor updates**: A few screenshots were refreshed to reflect the latest UI changes. Corresponding instruction text was reviewed and adjusted to match the updated visuals, ensuring consistency between steps and images.

### Testing Notes

- **Testing Date**: 2026-03-28  
  Testing activities were carried out on the same date to validate the content, screenshots, and feature behavior.

### Testing Scope 

- Performed complete end-to-end lab testing. Verified all instructions, interactions, and user flows with the latest UI. 
- Updated the lab guide content and screenshots where necessary to ensure full compatibility with current platform behavior.

</details>

<details>
  <summary>2026-03-06</summary>

## Release Date: 2026-03-06

### Summary of Changes

Updated the screenshots to reflect the new GitHub Copilot Chat UI.

### Infrastructure Changes

NA

### Content Changes

Updated the recent UI changes in Lab 07 along with new screenshots reflecting the changes.

### Screenshot Updates

- **Minor updates**: 

    - **Updated Screenshots**: Along with Lab 07 updated the screenshots wherever necessary from Getting Started page to Lab 06 so that it look more clearer in the lab guide.

### Testing Notes

- **Testing Date**: 2026-03-03

### Testing Scope 

- Performed end to end lab testing. Updated the lab guide for better clarity.

---
</details>
<details>
  <summary>2026-02-13</summary>

## Release Date: 2026-02-13

### Summary of Changes

Updated the screenshots to reflect the new GitHub Copilot Chat UI. Also updated the custom script to install the latest version of VS Code.

### Infrastructure Changes

 Updated the custom script to install the latest version of VS Code, as the previously installed version had a compatibility issue with the GitHub Copilot Chat extension.

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated Screenshots**: Updated the screenshots to reflect the new GitHub Copilot Chat UI.

### Testing Notes

- **Testing Date**: 2026-02-13

### Testing Scope 

- Performed end to end lab testing. Updated the lab guide for better clarity.

---
</details>

<details>
  <summary>2026-01-29</summary>

## Release Date: 2026-01-29

### Summary of Changes

Custom script updated to deploy Docker Desktop in the VM, and Ex 6 steps updated accordingly.

### Infrastructure Changes

We have updated the Custom script extension to deploy the Docker desktop application in the VM, as it is now required to perform Ex 6. 

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated Screenshots**: Enhanced the user experience by updating screenshots and improving instructional clarity.

### Testing Notes

- **Testing Date**: 2026-01-28

### Testing Scope 

- Performed end to end lab testing. Updated the lab guide for better clarity.

---
</details>


<details>
  <summary>2026-01-08</summary>

## Release Date: 2026-01-08

### Summary of Changes

Updated UI screenshots and instructions to improve clarity and accuracy.

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated Screenshots**: Enhanced the user experience by updating screenshots and improving instructional clarity.

### Testing Notes

- **Testing Date**: 2026-01-08

### Testing Scope 

- Performed end to end lab testing. Updated the lab guide for better clarity.

---
</details>

<details>
  <summary>2025-12-11</summary>

## Release Date: 2025-12-11

### Summary of Changes

Minor updates, including clearer UI screenshots and refined instructions for improved clarity and accuracy.   

### Infrastructure Changes

N/A

### Content Changes

N/A

### Screenshot Updates

- **Minor updates**: 

    - **Updated UI Screenshots**: Replaced screenshots to match the latest user interface.

### Testing Notes

- **Testing Date**: 2025-12-11

### Testing Scope 

- Performed end to end lab testing, and all validations were successful. Updated the lab guide for better clarity.

---
</details>



