# Self-hosted URL shortener with an analytics dashboard

This workflow exposes webhooks to create a short URL, redirect visitors to the
stored destination while counting clicks, and display basic link statistics.
It stores URL mappings and click counts in Airtable.

## Requirements and setup

- An n8n instance reachable at the public URL you intend to use for the
  webhooks.
- An Airtable credential, base, and table with the fields expected by the
  workflow, including the generated ID, short URL, long URL, and click count.
- Import `workflow.json`, replace `YOUR BASE ID` and `YOUR TABLE NAME` in every
  Airtable node, and review the webhook paths (`sh`, `/go`, and `/dashboard`).
- Update the short-link domain or URL construction to match your deployment.

## Usage

Activate the workflow and use the production webhook URL to submit a long URL.
Open the generated short link to redirect and record a click; visit the
dashboard webhook to see the summary.

## Example use cases

- Create campaign links and track click totals.
- Share short links from a self-hosted domain and review basic usage metrics.

## Additional notes

The sample webhooks do not show authentication. Restrict access or add
appropriate validation before exposing them publicly, especially the link
creation and dashboard endpoints. Use HTTPS and verify the Airtable field
schema and webhook response behavior in your n8n version.
