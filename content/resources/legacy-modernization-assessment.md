---
title: Legacy Modernization Assessment Checklist
description: >-
  Prepare a modernization brief with system dependencies, business priorities, data risks and acceptance
  checks before choosing an upgrade or rebuild.
draft: false
sections:
  - title: Define the problem and its owner
    text: >-
      Record the workflow that needs improvement, who uses it and the impact of its current limitations. Name
      the person who can make product decisions and accept the change.
  - title: Inventory the application and dependencies
    text: >-
      List runtime and framework versions, databases, scheduled jobs, files, integrations and deployment
      environments. Identify access restrictions and components owned by other teams.
  - title: Describe the data and recovery requirements
    text: >-
      Identify data owners, sensitive fields, volumes, retention requirements and backup and restoration
      procedures. Define acceptable data loss and recovery expectations with the business.
  - title: Compare the available approaches
    text: >-
      Consider a dependency upgrade, targeted refactoring, module replacement or a rebuild. For each option,
      document assumptions, compatibility concerns and the work required to validate it.
  - title: Agree validation and cutover
    text: >-
      Define representative user journeys, data checks, release ownership and rollback conditions. Identify
      what must happen to new writes while data is being transferred.
  - title: Plan ongoing ownership
    text: >-
      Agree documentation, repository access, monitoring, support responsibilities and how unresolved
      dependencies will be tracked after release.
---

## Information to gather

| Area | Evidence to prepare |
| --- | --- |
| Business workflow | Current steps, pain points and required behaviour |
| Application | Architecture overview, versions and dependency list |
| Data | Ownership, mapping needs and validation criteria |
| Operations | Deployment steps, incident history and restore procedures |
| Delivery | Decision makers, constraints and acceptance checks |

Keep credentials and personal records out of an initial brief. Arrange secure access only after the handling process is agreed.

## Turn the checklist into a scoped assessment

Separate confirmed facts from open questions. An assessment should produce options, dependencies and a recommended first step, rather than assuming the whole application must be replaced.

[Discuss legacy modernization](/solutions/digital-transformation/legacy-modernization), compare [cloud migration](/services/cloud-devops/migration), or read our [project discovery guide](/resources/guides/project-discovery).
