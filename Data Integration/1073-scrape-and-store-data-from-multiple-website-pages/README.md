# Scrape SWIFT directory data into MongoDB

This workflow iterates through country and result pages, extracts SWIFT code
and bank details from HTML, normalizes country names with uProc, and inserts
records into MongoDB. It also uses local files while processing the pages.

## Requirements and setup

- An n8n self-hosted instance with the HTTP Request, HTML Extract, MongoDB,
  uProc, and filesystem/command nodes used in the workflow.
- MongoDB credentials and a database/collection matching the configured
  `swifts.meetup` collection.
- A uProc API credential, plus filesystem permissions for the configured
  `/home/node/.cache/scrapper/` directory.
- Review the source website URLs and CSS selectors in the HTTP and HTML Extract
  nodes; update them if the site's markup has changed.

## Usage

Import `workflow.json`, configure MongoDB and uProc credentials, and verify the
database and local paths. Run it manually against a small test, then inspect
the inserted records and adjust the selectors or paging behavior as needed.

## Example use cases

- Populate a searchable database from a public directory.
- Periodically refresh normalized records collected from paginated pages.

## Additional notes

The workflow makes repeated requests to an external website and depends on its
availability, terms, and page structure. Check permission to collect the
data, use appropriate request rates, and avoid running it against production
data until the destination schema is confirmed.
