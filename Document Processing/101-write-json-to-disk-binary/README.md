# Write JSON data to disk

This example creates a small JSON object, converts it into binary data, and
writes the resulting file to the n8n host's filesystem.

## Requirements and setup

- An n8n instance with the Function and Write Binary File nodes used by this
  workflow.
- Import `workflow.json`.
- Ensure the n8n process is allowed to write to the configured path. The sample
  filename is `test.json`; use an absolute path if required by your
  installation.

## Usage

Run the workflow manually. The example data is created, serialized as
indented JSON, and written by the file node. Change the data in **Create
Example Data** and the destination in **Write Binary File** as needed.

## Example use cases

- Save a generated report or configuration object as a JSON file.
- Create a file for a later workflow step or a process on the n8n host.

## Additional notes

This workflow uses legacy Function and Write Binary File nodes. Check the
available file nodes and filesystem restrictions in your n8n version before
importing or running it, especially on hosted n8n services.
