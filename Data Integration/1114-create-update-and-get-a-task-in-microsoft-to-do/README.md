# Create, Update, and Get a Microsoft To Do Task

Creates a high-priority task in Microsoft To Do, changes its status to in progress, and retrieves the updated task.

## Requirements

- An n8n instance with the Microsoft To Do node.
- A Microsoft account that can access the target task list.
- Microsoft OAuth2 credentials configured in n8n.

## Setup

1. Import `workflow.json` into n8n.
2. Create Microsoft OAuth2 credentials and assign them to all three Microsoft To Do nodes.
3. Replace `YOUR_MICROSOFT_TO_DO_LIST_ID` with the ID of the target task list.
4. Update the example task title and importance if needed.
5. Keep the workflow inactive until testing is complete.

## Usage

Run the workflow manually. It creates the task, updates its status, and returns the updated task data through the workflow output.

## Example use cases

- Create a standard task template for a personal or team workflow.
- Demonstrate Microsoft To Do create-update-read operations.
- Add task creation as the first step of a larger automation.

## Known limitations

- The example uses a fixed task title and list ID.
- OAuth permissions and the selected Microsoft account determine which lists are available.
- The workflow does not delete the created task or handle duplicate task names.
