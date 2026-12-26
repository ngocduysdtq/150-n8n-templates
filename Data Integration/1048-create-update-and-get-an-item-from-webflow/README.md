# Create, update, and retrieve a Webflow collection item

This workflow creates a collection item in Webflow, updates it with sample
field values, and retrieves the item.

## Requirements and setup

- A Webflow site with a collection whose fields match those configured in the
  workflow.
- A Webflow API credential in n8n that can create, update, and read collection
  items.
- Import `workflow.json`, select the credential on each Webflow node, and
  replace the sample site and collection IDs with your own.

## Usage

Run the workflow manually. It creates an item, uses the returned item ID for
the update and retrieval steps, then returns the retrieved item. Adjust the
field IDs and values to match your collection schema.

## Example use cases

- Add a CMS item and then enrich it with additional data.
- Check that an update to a collection item is reflected by Webflow.

## Additional notes

This workflow writes to your Webflow site when run. Use a test collection
first, and verify that the configured field IDs are valid for your collection.
