# Lambda infrastructure as code recommendation (#247, Task E)

## Recommendation

Use Terraform for a future import-first management of the existing Lambda and
API Gateway estate, subject to maintainer and DevSecOps review. The public
`saayam-for-all/infrastructure` repository is an existing HCL/Terraform
precedent, but its visible activity dates to 2023; confirm it is still the
organization's intended IaC home before adopting its conventions. The current
AI repository deploy workflow uses AWS CLI commands to publish code and can
also set a Lambda timeout. This recommendation does not implement IaC, change
AWS resources, or claim that Terraform is the currently approved deployment
owner.

## Import-first migration outline

1. Agree on the owning repository, AWS account/environment boundaries, state
   backend, reviewers, and deployment ownership with maintainers and
   DevSecOps.
2. Inventory and export the five functions, execution roles/policies, relevant
   environment configuration, layers, concurrency settings, tags, and API
   Gateway routes/integrations. Reconcile this inventory with Task D's live
   configuration table first.
3. Write Terraform resources to describe the existing objects, then import
   them into state. Preserve physical names and existing IAM behavior. Review
   plans for replacement, permission expansion, deleted routes, or other
   unexpected changes; the initial reviewed plan should not replace resources.
4. Keep application package/code delivery separate from infrastructure
   ownership. Once Terraform owns a setting such as timeout, remove the
   corresponding mutation from the deployment workflow as a separately
   reviewed change, so two tools do not compete to own it.
5. Store state remotely with encryption, locking, versioning, and least-
   privilege access. Require pull-request formatting, validation, security
   checks, and a saved plan review; limit apply rights to an approved
   environment workflow or operators.
6. Roll out environment by environment with a reviewed plan, rollback path,
   and post-apply verification owned by the operators. Do not couple this
   migration to the documentation/audit issue unless maintainers explicitly
   expand its scope.

## Decisions to settle before implementation

- Is `saayam-for-all/infrastructure` still active and the intended home, or
  should the current DevSecOps repository own the configuration?
- Which AWS account(s), environments, and state backend are in scope?
- Who approves plans and who can apply them?
- Which tags and values are approved for cost allocation and ownership? Do not
  invent tag values to satisfy the issue's reported missing tags.
- Should function code deployment remain in the AI repository while
  infrastructure settings move to Terraform?

This is a recommendation only. No Terraform resources, templates, state, or
AWS modifications are part of this issue implementation.

