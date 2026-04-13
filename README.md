# Azure DevOps On-Prem POC Guide

This document defines a practical, trainer-led Proof of Concept (POC) to validate Azure DevOps readiness in an on-premises environment using one .NET application.

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Scope](#2-scope)
- [3. Objectives and Success Criteria](#3-objectives-and-success-criteria)
- [4. Target Architecture and Delivery Flow](#4-target-architecture-and-delivery-flow)
- [5. Assumptions, Constraints, and Risks](#5-assumptions-constraints-and-risks)
- [6. Prerequisites Checklist](#6-prerequisites-checklist)
- [7. Deliverables](#7-deliverables)
- [8. Implementation Plan (Activities)](#8-implementation-plan-activities)
- [9. Step-by-Step Lab Runbook](#9-step-by-step-lab-runbook)
- [10. Quality Gates and Validation Evidence](#10-quality-gates-and-validation-evidence)
- [11. Recommended Demo Sequence](#11-recommended-demo-sequence)
- [12. Training Readiness Output](#12-training-readiness-output)

---

## 1. Executive Summary

The POC confirms that the client can run a complete Azure DevOps workflow inside its own infrastructure:

- Migrate source code from an existing internal repository to Azure Repos
- Build and test a .NET application using a self-hosted Azure Pipelines agent
- Publish artifacts and deploy to an on-premises target server
- Demonstrate an auditable, repeatable code-to-deployment flow

This is a pre-training validation exercise and should produce both technical evidence and readiness observations.

---

## 2. Scope

### In Scope

- One .NET application
- One Azure Repos repository
- One CI pipeline (YAML preferred)
- One CD pipeline (classic release or multi-stage YAML)
- One self-hosted agent pool
- One on-premises deployment target

### Out of Scope

- Multi-application onboarding
- Production hardening (HA/DR, full zero-downtime strategy, advanced secrets architecture)
- Enterprise governance rollout across all teams

---

## 3. Objectives and Success Criteria

### Objectives

- Validate Azure DevOps access, permissions, and network readiness
- Validate repository migration strategy (history/branches/tags as needed)
- Validate self-hosted agent installation and execution
- Implement and run CI for restore, build, test, and publish
- Implement and run CD deployment to on-prem target
- Capture gaps and recommendations for training and phased rollout

### Success Criteria

The POC is successful when all items below are true:

- .NET repo is migrated to Azure Repos and can be cloned successfully
- CI pipeline passes and publishes deployment-ready artifacts
- CD pipeline deploys successfully to target environment
- Deployed application is validated functionally
- Findings and readiness actions are documented and agreed

---

## 4. Target Architecture and Delivery Flow

### Components

- Azure DevOps Server or Azure DevOps Services (as implemented by client)
- Azure Repos
- Azure Pipelines
- Self-hosted Windows build/deploy agent
- On-premises Windows/IIS target server
- Existing internal source repository

### End-to-End Flow

1. Migrate application source to Azure Repos
2. Commit change to tracked branch
3. CI pipeline triggers and executes restore/build/test
4. Pipeline publishes versioned artifact
5. CD pipeline deploys artifact to on-prem target
6. Post-deployment validation confirms application behavior

---

## 5. Assumptions, Constraints, and Risks

### Assumptions

- Client has active Azure DevOps access and required licensing
- Agent installation is permitted in the client network
- Service account credentials are available for pipeline operations
- Required firewall rules and DNS reachability exist

### Constraints

- POC runs fully in client-managed environment
- Scope is limited to one application and one target path

### Key Risks and Mitigations

- **Insufficient permissions**: validate role assignments before build/deploy
- **Agent connectivity issues**: pre-check DNS, proxy, TLS, and service account rights
- **Deployment lock/permission failures**: define stop/start and file access procedure early
- **Unstable branch strategy**: align branch and trigger model before demos

---

## 6. Prerequisites Checklist

Use this checklist before Day 1 execution.

### Infrastructure

- Azure DevOps endpoint reachable from user and agent machines
- Self-hosted agent machine prepared
- Deployment target server prepared
- Agent-to-target network path verified

### Software

- Git installed
- Supported .NET SDK installed
- PowerShell available and execution policy aligned
- IIS installed (if web deployment model is used)
- Build tools/NuGet dependencies available

### Access

- Project create/admin access
- Repos create/import/contribute access
- Pipelines create/edit/queue access
- Agent pool admin/use permissions
- Deployment target admin or delegated deployment rights

### Quick Validation Commands

```bash
git --version
dotnet --version
powershell -Command "$PSVersionTable.PSVersion"
```

---

## 7. Deliverables

- Migrated repository in Azure Repos
- CI pipeline definition and successful run evidence
- CD pipeline definition and successful deployment evidence
- Validation checklist with pass/fail status
- Observations log (issues, blockers, decisions)
- Training readiness recommendations

---

## 8. Implementation Plan (Activities)

### Activity 1: Environment Readiness Validation

Validate:

- Azure DevOps login and project access
- Repository and pipeline permissions
- Agent registration capability
- Agent-to-target connectivity
- Required toolchain availability

Output: readiness confirmation and blockers list

### Activity 2: Repository Migration

Migrate one .NET repository from internal source control to Azure Repos.

Validate:

- commit history preserved
- required branches preserved
- required tags preserved
- successful clean clone from Azure Repos

Output: migrated repository ready for CI

### Activity 3: CI Pipeline Implementation

Implement CI to:

- restore packages
- build solution
- run tests
- publish build artifact

Output: successful CI run with retained artifact

### Activity 4: CD Pipeline Implementation

Implement deployment pipeline to on-prem target server.

Deployment options (choose one for pilot):

- IIS deployment
- Windows service deployment
- file copy deployment

Output: successful deployment to target

### Activity 5: End-to-End Validation and Review

Validate:

- trigger behavior
- artifact traceability
- deployment repeatability
- post-deployment application health

Output: POC validation report

---

## 9. Step-by-Step Lab Runbook

## Lab 1: Validate Environment Readiness

Objective: Confirm technical readiness for migration and CI/CD execution.

Steps:

1. Log in to Azure DevOps and confirm access to Repos, Pipelines, and Project Settings
2. Identify self-hosted agent machine and deployment target
3. Run toolchain validation commands on agent machine
4. Validate target server readiness (folder/IIS/permissions/connectivity)

Expected result: environment is approved for execution

## Lab 2: Create and Baseline the Pilot Project

Objective: Prepare a clean Azure DevOps project structure.

Steps:

1. Create project (example: `DotNet-POC-Pilot`)
2. Confirm sections: Boards, Repos, Pipelines, Project Settings
3. Define naming standards:
   - repo: `dotnet-poc-app`
   - CI pipeline: `dotnet-poc-ci`
   - CD pipeline: `dotnet-poc-cd`
   - agent pool: `OnPrem-Pilot-Agents`

Expected result: project governance baseline established

## Lab 3: Migrate .NET Repository to Azure Repos

Objective: Move one internal repository while retaining history.

Steps:

1. Create empty target repo in Azure Repos
2. Run migration:

```bash
git clone --mirror <old-repository-url>
cd <repo-name>.git
git push --mirror <azure-devops-repo-url>
```

3. Validate history, branches, and tags
4. Perform clean clone test:

```bash
git clone <azure-devops-repo-url>
```

Expected result: repository is migrated and usable

## Lab 4: Install and Configure Self-Hosted Agent

Objective: Prepare an on-premises agent for pipeline execution.

Steps:

1. Create/use agent pool (`OnPrem-Pilot-Agents`)
2. Download and extract agent (example path: `C:\azagent`)
3. Configure:

```powershell
.\config.cmd
```

4. Run as Windows service
5. Validate agent is online in Azure DevOps

Expected result: agent is healthy and ready

## Lab 5: Validate Manual Build on Agent

Objective: Confirm the app builds before pipeline automation.

Steps:

1. Clone migrated repo
2. Validate solution and projects
3. Run:

```bash
dotnet restore
dotnet build --configuration Release
dotnet test --configuration Release
dotnet publish --configuration Release --output ./publish
```

Expected result: manual restore/build/test/publish succeeds

## Lab 6: Implement CI Pipeline

Objective: Automate build and artifact publication.

Baseline YAML:

```yaml
trigger:
- main

pool:
  name: OnPrem-Pilot-Agents

variables:
  buildConfiguration: Release

steps:
- task: UseDotNet@2
  inputs:
    packageType: sdk
    version: 8.x

- script: dotnet restore
  displayName: Restore Packages

- script: dotnet build --configuration $(buildConfiguration)
  displayName: Build Solution

- script: dotnet test --configuration $(buildConfiguration)
  displayName: Run Unit Tests

- script: dotnet publish --configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)\publish
  displayName: Publish Application

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: $(Build.ArtifactStagingDirectory)\publish
    ArtifactName: drop
    publishLocation: Container
```

Validation:

- CI runs successfully from `main` trigger
- artifact `drop` is published

Expected result: deployment-ready artifact is produced by CI

## Lab 7: Prepare Deployment Target

Objective: Ensure target server can receive and run deployment.

Steps:

1. Create target folder (example: `C:\Deploy\DotNetPOC`)
2. If IIS-based, configure site/app pool/permissions
3. Validate agent-to-target connectivity and credentials

Expected result: deployment path is ready

## Lab 8: Implement CD Pipeline

Objective: Deploy CI artifact to on-prem target.

Steps:

1. Choose deployment method (file copy / PowerShell / IIS)
2. Configure release or multi-stage YAML with artifact source from CI
3. Deploy to stage `Dev-OnPrem`
4. Add controlled stop/copy/start sequence
5. Validate deployment outcome

Expected result: target environment updated successfully

## Lab 9: Validate Full Flow

Objective: Verify commit-to-deploy behavior.

Steps:

1. Make small change in application
2. Commit and push to `main`
3. Verify CI trigger and artifact publication
4. Trigger or auto-trigger CD
5. Validate change in deployed application

Expected result: end-to-end DevOps cycle demonstrated

## Lab 10: Capture Findings and Training Inputs

Objective: Produce a clear readiness summary for training.

Document:

- technical blockers and resolutions
- process and governance gaps
- skills/training needs (Git, YAML, agent ops, troubleshooting)
- prioritized recommendations

Expected result: signed-off readiness notes for training execution

---

## 10. Quality Gates and Validation Evidence

Collect evidence for each gate:

1. **Migration gate**: commit history and branch integrity verified
2. **Build gate**: CI run successful with test results and artifact
3. **Deploy gate**: CD run successful with deployment logs
4. **Functional gate**: application smoke test passed

Recommended evidence artifacts:

- pipeline run IDs and URLs
- deployment logs/screenshots
- validation checklist with date/time and owner

---

## 11. Recommended Demo Sequence

For the client-facing walkthrough, use this order:

1. Project and repository structure
2. Migrated codebase and branch model
3. Self-hosted agent status
4. CI run and artifact output
5. CD run and deployment logs
6. Application verification on target server
7. Findings, risks, and readiness actions

---

## 12. Training Readiness Output

At completion, provide:

- what was successfully demonstrated
- what needs remediation before scale-out
- ownership and timeline for each gap
- final recommendation for training kickoff

This POC should be treated as both a technical validation and a readiness checkpoint for the full Azure DevOps enablement plan.
