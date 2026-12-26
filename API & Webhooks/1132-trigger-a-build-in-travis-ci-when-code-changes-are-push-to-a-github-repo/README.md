# Trigger a Travis CI Build from GitHub Events

Receives GitHub push and pull-request events, then triggers a Travis CI build for matching repository changes.

## Requirements

- An n8n instance exposed to GitHub webhooks.
- GitHub OAuth2 credentials.
- A Travis CI API credential.
- A GitHub repository with Travis CI enabled.

## Setup

1. Import `workflow.json` into n8n.
2. Configure GitHub OAuth2 credentials and select them in the GitHub Trigger node.
3. Replace `YOUR_GITHUB_OWNER` and `YOUR_GITHUB_REPOSITORY` with the target repository.
4. Configure Travis CI API credentials in the TravisCI node.
5. Set the desired branch, such as `main`, or replace it with an expression.
6. Activate the workflow and add the resulting webhook to the GitHub repository.

## Usage

GitHub sends push or pull-request-opened events to the workflow. The IF node routes matching events to Travis CI and unmatched events to the no-op branch.

## Example use cases

- Start CI after code changes are pushed.
- Build a repository when a pull request is opened.
- Add a lightweight GitHub-to-Travis integration for a project.

## Known limitations

- The workflow must be activated before GitHub can deliver events.
- GitHub and Travis CI credentials and repository permissions must be configured separately.
- The webhook URL and credential IDs are intentionally absent from this repository version.
