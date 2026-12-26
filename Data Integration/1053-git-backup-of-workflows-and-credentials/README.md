# Back up n8n workflows and credentials to Git

This workflow exports n8n workflows and credentials into a local Git working
tree, commits the changes, and pushes them to the configured remote. It can be
run manually or on its configured schedule.

## Requirements and setup

- A self-hosted n8n instance with the Execute Command node enabled and `npx`,
  Git, and the n8n CLI available to the n8n process.
- A Git repository at the path referenced by the commands (`repo/` in the
  workflow), with its remote and authentication configured for the n8n host.
- Review and update the export paths and Git commands before enabling the
  workflow. The schedule is configured for four runs per day.

## Usage

Import `workflow.json`, verify each Execute Command node, and test the manual
trigger against a private test repository. Then activate the workflow if the
configured schedule is appropriate.

## Example use cases

- Keep a versioned backup of an n8n instance's workflows.
- Track configuration changes and support recovery after a deployment issue.

## Additional notes

This workflow executes shell commands and pushes files to a remote repository.
Use it only on a trusted self-hosted instance. Credential exports may contain
sensitive data: ensure they remain encrypted with the instance's encryption
key, restrict repository access, and never commit decrypted credentials.
Protect the Git remote credentials and review all commands before execution.
