# Add a Check Condition to an n8n Loop

Demonstrates conditional loop control with a manual trigger and a fixed execution-count check before posting a Twitter/X message.

## Requirements

- An n8n instance with the Twitter/X node.
- Twitter/X OAuth1 credentials for the account that should receive the post.

## Setup

1. Import `workflow.json` into n8n.
2. Create Twitter/X OAuth1 credentials and assign them to the Twitter node.
3. Replace the example text with the desired message.
4. Adjust the IF node's execution-index comparison if a different iteration is required.
5. Keep the workflow inactive until testing is complete.

## Usage

Run the workflow manually. The IF node checks the current run index and routes execution to the Twitter node or a no-op node according to the configured condition.

## Example use cases

- Limit an action to a selected iteration.
- Demonstrate loop-control or run-index logic.
- Prevent an external post from repeating too frequently.

## Known limitations

- This workflow can publish to Twitter/X and should be tested with a non-production account.
- The run-index behavior depends on n8n loop semantics and may need adjustment for different node versions.
- API quota, account, and platform restrictions apply.
