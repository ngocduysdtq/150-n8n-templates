# Create, update, and retrieve a Bubble object

This workflow creates a Bubble data object, updates its `Name` property, and
retrieves the object again.

## Requirements and setup

- A Bubble application with the `Doc` data type and a `Name` field (or update
  the workflow to match your data type and fields).
- A Bubble API credential configured in n8n with access to the application's
  Data API.
- Import `workflow.json` and assign the credential to all three Bubble nodes.

## Usage

Run the workflow manually. The first node creates an object, the next uses its
returned ID to update it, and the final node retrieves it. Replace the sample
values with the fields required by your application.

## Example use cases

- Create a record and immediately enrich it with values from another system.
- Verify that an update to a Bubble record was saved.

## Additional notes

Grant the API key only the permissions needed for the data type. The sample
workflow writes data to Bubble when executed.
