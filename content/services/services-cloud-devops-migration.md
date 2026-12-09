---
title: Cloud & Application Migration Services
description: >-
  Plan a cloud migration around application dependencies, data validation, cutover and rollback. Assess the
  current environment before choosing a migration approach.
route: services/cloud-devops/migration
pageTitle: Cloud & Application Migration Services
seoTitle: Cloud & Application Migration Services
pageDescription: >-
  Plan a cloud migration around application dependencies, data validation, cutover and rollback. Assess the
  current environment before choosing a migration approach.
scene: cloud
featured: false
draft: false
features:
  - title: Environment and dependency assessment
    description: Inventory application components, data stores, jobs, domains and external services.
  - title: Migration approach
    description: Compare moving the existing application with changes to its architecture or managed services.
  - title: Data transfer and validation
    description: Define transfer methods, consistency checks and the treatment of writes during cutover.
  - title: Operational handover
    description: Document access, monitoring, backups, restore procedures and responsibility for the new environment.
steps:
  - title: Discover the current environment
    description: Identify owners, usage patterns, constraints and dependencies that affect the move.
  - title: Design and rehearse
    description: Prepare the destination and test the migration using representative data and workflows.
  - title: Agree the cutover
    description: Set acceptance checks, a communication plan and conditions for stopping or rolling back.
  - title: Validate and stabilize
    description: >-
      Check application behaviour, errors, resource use and backup restoration before retiring the old
      environment.
children: []
questions:
  - question: Can a migration be completed without downtime?
    answer: >-
      That depends on data consistency, application design and infrastructure capabilities. We assess
      replication and staged-release options before agreeing any downtime target.
  - question: Will cloud hosting reduce our costs?
    answer: >-
      Not automatically. Compute, storage, network transfer, managed services and operational work all affect
      cost. Compare an estimated workload and review actual usage after the move.
  - question: Should we modernize the application during migration?
    answer: >-
      Separate the essential move from optional architecture changes where practical. Combining both can
      increase risk; a staged plan may make validation easier.
  - question: What information is needed for an assessment?
    answer: >-
      Provide an architecture overview, application versions, data volumes, access constraints and the
      required recovery expectations. Share credentials only through an agreed secure process.
technologies:
  - AWS
  - Azure
  - Google Cloud
relatedProjects: []
curatedWorkOnly: true
ctaText: Discuss your cloud migration
---

## Migration is a change to the whole operating environment

Moving a server is only one part of a cloud migration. Applications may depend on scheduled jobs, local files, DNS, email delivery, external APIs and access policies. Identify these relationships before selecting a destination or a cutover date.

## Choose an approach for each workload

| Approach | Reason to consider it | Main check |
| --- | --- | --- |
| Move the existing application | Minimize application changes during the move | Runtime and infrastructure compatibility |
| Adopt a managed service | Change how a component is operated | Feature compatibility, data transfer and cost |
| Change application architecture | Address a requirement the current design cannot meet | Additional development and regression testing |

## Prepare a cutover checklist

Record backups, configuration, transfer steps, validation queries and the person who approves the release. Define what happens to new writes during migration. Restoring application code does not necessarily reverse database changes, so rollback must cover both.

[Legacy modernization](/solutions/digital-transformation/legacy-modernization) addresses application maintainability. Our [modernization assessment checklist](/resources/guides/legacy-modernization-assessment) helps prepare the information needed to compare those changes with a hosting move.

## After migration

Review error trends, latency, resource consumption and access permissions. Confirm restore procedures and operational ownership before decommissioning the previous environment.
