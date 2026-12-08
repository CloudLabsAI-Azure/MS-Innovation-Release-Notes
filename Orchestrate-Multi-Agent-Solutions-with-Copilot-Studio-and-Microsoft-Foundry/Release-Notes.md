# Orchestrate Multi-Agent Solutions with Copilot Studio and Microsoft Foundry

Welcome to the **Orchestrate Multi-Agent Solutions with Copilot Studio and Microsoft Foundry** release notes. This page documents changes from the last testing cycle, including infrastructure, content, screenshots, and other relevant lab updates.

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
  <summary>2026-12-07</summary>

## Release Date: 2026-12-07

## Summary
- Completed the onboarding of the Orchestrate Multi-Agent Solutions with Copilot Studio and Microsoft Foundry lab. Prepared and reviewed the lab environment, deployment configuration, and lab content to ensure smooth provisioning and execution.

## Infrastructure

* Onboarded the lab deployment template: Microsoft Foundry resource and project, Foundry IQ (Azure AI Search), Azure Storage, Azure Container Registry, Azure Container Apps environment and a lab VM.
* The lab VM starts from a prepared Azure Compute Gallery image with all tools and lab apps already installed.
* At first logon, the VM creates the rag index, the MCP server and the Foundry agent Contoso Customer Care automatically.
* Added the Azure policy that limits the deployment to the lab image and VM size.

## Content

* Prepared the lab guide, which walks users through four exercises: Specialist agent: answers grounded in enterprise data; Tool-use agents and workflows on Microsoft Foundry; Supervisor agent: one front door across Copilot Studio and Foundry; and Workflow agent with a human in the loop.
* The Getting Started page includes the lab scenario, overview, objectives, an architecture diagram, an explanation of components, and sign-in steps.
* Exercise 1 guides users to build a specialist agent in Microsoft Copilot Studio that answers only from the Microsoft FY2025 earnings documents and declines what the documents do not cover.
* Exercise 2 guides users to run tool-using agents and workflows on GPT-5 in Microsoft Foundry, with Model Context Protocol (MCP) tools for billing, promotions and account security.
* Exercise 3 guides users to put one front-door agent in front of a Copilot Studio specialist and a Foundry agent, and publish it to Microsoft Teams.
* Exercise 4 guides users to run a fraud workflow that pauses for a person's approval before it locks an account.
* Prepared the Microsoft FY2025 earnings documents (eight PDFs) and the lab files for the lab environment.


## Validation

* Verified the lab deployment.
* Confirmed that the required configurations and lab files are present in the lab environment.
* Tested the lab end-to-end from a user's perspective and verified that the lab can be completed successfully.

## Testing Scope

* Tested and validated the lab end-to-end successfully.

</details>
