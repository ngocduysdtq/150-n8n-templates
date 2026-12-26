# Manage Changes Using the Git Node

Runs Git add, commit, and push operations from an n8n manual trigger.

## Requirements

- An n8n instance with Git support and access to a local repository.
- A Git identity configured for the n8n execution environment.
- A remote repository and authentication method that allows pushes.

## Setup

1. Import `workflow.json` into n8n.
2. Set the repository path used by the first Git node in the n8n editor.
3. Replace or confirm `README.md` as the file to stage.
4. Update the commit message if needed.
5. Configure remote credentials or SSH settings outside the workflow JSON.
6. Keep the workflow inactive until testing is complete.

## Usage

Run the workflow manually. It stages `README.md`, creates a commit, obtains repository details, and pushes the commit to the configured remote.

## Example use cases

- Push generated documentation updates.
- Commit a periodically updated file.
- Demonstrate Git operations in n8n.

## Known limitations

- The workflow assumes the repository is available on the n8n host and contains a tracked `README.md`.
- Git credentials are environment-specific and must not be stored in the workflow JSON.
- Push failures, merge conflicts, missing branches, and an already-clean working tree are not automatically handled.
