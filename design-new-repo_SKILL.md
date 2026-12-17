---
name: design-new-repo
description: Optional follow-up to /analyze-repo. Designs a new repository from an existing <repo>-overview.md document. Run only when the user types /design-new-repo.
argument-hint: "[overview file] [target, e.g. ROSA Java | AWS Python] [extra requirements]"
disable-model-invocation: true
---

# Design a New Repository from an Analysis Overview

Instructions for this run: $ARGUMENTS

This command is optional. Use it only when a new repository has to be designed. It is meant to run in a new conversation, usually in a new, empty folder that contains only the overview document (and optionally a file with stakeholder answers to the open questions). It does not need access to the original repository.

## 1. Inputs

1. **Overview document.** Use the file named in the instructions above. If none is named, look in the current folder for a file ending in `-overview.md`. If there is none, or more than one, ask which file to use. Do not continue without it.
2. **Target platform.** Use the target named in the instructions (for example "ROSA Java" for Java with Spring Boot on Red Hat OpenShift Service on AWS, or "AWS Python" for AWS cloud-native Python). If none is named, ask. Do not assume one.
3. **Supporting notes.** If the folder contains answers to the overview's open questions (section 4.21), use them and say which answers changed the design.

Treat the overview document as the source of truth for the existing system's business capabilities, integrations, data and constraints. Treat its **Inferred** and **Not Verified** findings as assumptions, not facts.

## 2. Produce a Design Plan (no files yet)

Propose, with reasons:
1. Repository and module structure, with the purpose of each folder.
2. Technology stack with exact versions, and why each was chosen.
3. Capability mapping: each existing component or capability, its new equivalent, and notes (kept, changed, merged or retired).
4. API and integration design: interfaces carried over, changed or retired.
5. For **ROSA Java**: container image build (base image, non-root user); OpenShift deployment with Helm or Kustomize (Deployments, Services, Routes, ConfigMaps, Secrets handling, probes, resource limits, autoscaling).
6. For **AWS Python**: compute choice (Lambda, ECS/Fargate or a mix) based on the workloads; API Gateway or ALB; messaging (SQS, SNS, EventBridge); storage and data; Infrastructure as Code (recommend one of AWS CDK, SAM or Terraform); IAM least privilege.
7. Security: authentication, authorization, secrets management, encryption.
8. CI/CD pipeline: stages, tests, quality gates, security scanning, promotion between environments.
9. Observability and resiliency: logs, metrics, tracing, alarms, retries, dead-letter queues, idempotency.
10. How each **Critical** and **High** observation from the overview's section 4.20 is resolved.
11. Migration plan from the existing application: data, cut-over, rollback and parallel-run strategy.
12. Assumptions and open questions: every Inferred or Not Verified item the design depends on.

Present the plan and stop. Ask the user to approve or change it.

## 3. After Approval Only

- Create files only after the user explicitly approves the plan, and only inside the current folder.
- Save the approved plan as `docs/design/plan.md` first.
- Scaffold in small steps (project skeleton, then CI/CD, then infrastructure code), and pause for review after each step.
- Do not invent business rules that are not in the overview; list them as open questions instead.

## 4. Guardrails

- Never modify the original repository or any folder outside the current one.
- Do not create Git commits, push, or connect to remote systems unless the user asks.
- Do not install dependencies or run builds without approval.
- Never include secrets, credentials or customer data in any file.
