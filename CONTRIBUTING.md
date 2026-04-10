<!-- omit in toc -->
# Contributing

Thank you for contributing! This document outlines our conventions for commits and pull requests (PRs) to keep our Git history clean and maintainable.

- [Commits](#commits)
  - [Format](#format)
  - [Examples](#examples)
- [Pull Requests](#pull-requests)
  - [Format](#format-1)
  - [Example](#example)

## Commits

We use the **conventional commit** style for all commit messages.

### Format
```
<type>(<scope>): <short description>

(<longer description>)
```
- **type**: The kind of change (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`)
- **scope**: Optional, e.g., `live`, `modules`, `helm-charts`, `helm-live`, `tooling`
- **short description**: Concise summary (≤72 characters)
- **longer description**: Optional, for more details (separated by a blank line)

### Examples

| Task                                              | Type       | Scope        | Example Commit Message                                                                                                   |
| ------------------------------------------------- | ---------- | ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Update live environment (Terraform/Terragrunt)**| `feat`     | `live`       | feat(live): Add new S3 bucket for QA<br><br>This bucket will store temporary logs for QA environment. Ensures proper encryption and tagging. |
| **Fix Terraform module**                          | `fix`      | `modules`    | fix(modules): Correct VPC CIDR output<br><br>Previous CIDR output caused subnet overlaps. Updated to use calculated values from parent module. |
| **Refactor live environment code**                | `refactor` | `live`       | refactor(live): Reorganize network modules for QA<br><br>Split network module into smaller reusable components. No functional changes, only improved structure and readability. |
| **Update common Helm chart**                      | `feat`     | `helm-charts`| feat(helm-charts): Correct default replica count<br><br>Default replica count was too low for high availability. Updated values.yaml accordingly. |
| **Fix deployed Helm apps / env-specific values**  | `fix`      | `helm-live`  | fix(helm-live): Add QA-specific ingress values<br><br>Configure ingress rules for QA environment to allow external access for testing. |
| **Refactor CI/CD workflows**                      | `refactor` | `tooling`         | refactor(tooling): Split PR validation workflow into separate jobs<br><br>Separated terragrunt plan and format checks into independent steps for better error visibility and caching. |
| **Documentation update**                          | `docs`     | optional     | docs: Update README with fmt targets<br><br>Add examples for make fmt-<env>, fmt-modules, and fmt-check targets. |
| **Routine maintenance / tooling**                 | `chore`    | optional     | chore: Add manual deployment workflow |

## Pull Requests

### Format

- **PR titles** must follow the same conventional commit format as above.
- **PR descriptions** should provide context, validation steps, and reference related issues.
  - When you open a pull request, a description template will be provided. Please fill out all relevant sections (context, validation, related issues) to help reviewers understand your changes.
- **Squash merge** is required for all PRs to keep the main branch history clean.

### Example

**Title:**  
feat(terraform): add QA VPC module

**Description:**  
Adds a new VPC module for QA environment.

Validation:
- Reviewed terragrunt plan output
- Verified subnets and tagging

Related Issues:  
Closes #123

**Squash merge result:**  
- The PR title becomes the commit title.
- The PR description becomes the commit body.
