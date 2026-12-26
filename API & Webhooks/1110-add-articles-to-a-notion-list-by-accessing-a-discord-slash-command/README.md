# Save links to Notion from a Discord slash command

This workflow receives a Discord interaction at an n8n webhook, extracts the
title from the submitted URL, creates a page in a Notion database, and prepares
a confirmation response for Discord.

## Requirements and setup

- A Discord application with a slash command configured to send interaction
  requests to the active n8n webhook URL.
- A Notion API credential in n8n, shared with the destination database.
- Import `workflow.json` and replace the sample Notion database ID. Confirm
  that the database has a title property and URL property matching the node
  configuration.
- Verify the interaction response format and endpoint URL against your Discord
  application configuration before enabling the command.

## Usage

Deploy the workflow, configure the Discord command to accept a URL, and submit
a test link. Confirm that the page appears in Notion and Discord receives the
expected acknowledgement.

## Example use cases

- Save links shared in a Discord community to a reading list.
- Collect references from a chat into a searchable Notion database.

## Additional notes

The webhook accepts incoming requests; verify Discord request signatures
before processing them, using this workflow or a trusted gateway, and avoid
exposing an unprotected endpoint. The page title extraction depends on the
target website returning HTML with a `<title>` element.
