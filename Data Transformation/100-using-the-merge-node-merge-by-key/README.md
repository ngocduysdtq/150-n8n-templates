# Merge workflow items by key

This example converts two different input shapes into n8n items and joins them
by matching an interviewer ID to an employee ID. It uses sample data and does
not connect to an external service.

## Requirements and setup

- An n8n instance that supports the Function and Merge nodes used in this
  workflow.
- Import `workflow.json`. The Function nodes contain example data; replace it
  with the output from your own upstream nodes.
- Confirm that `interviewers[0].id` and `fields.eid` refer to the same kind of
  identifier in your data.

## Usage

Run the workflow manually. The two data branches are converted into items and
the Merge node joins them using the configured key paths. Inspect the Merge
output to confirm the matching records.

## Example use cases

Enrich interview records with employee details by matching an interviewer ID
to an employee record.

## Additional notes

The sample Function nodes use legacy n8n syntax. If your n8n version no longer
supports the Function node, replace it with Code nodes and adapt the code to
your version.
