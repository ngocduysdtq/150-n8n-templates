# Send ISS location updates to Amazon SQS

On a one-minute schedule, this workflow requests the current International
Space Station position from the public Where the ISS at API, selects its
latitude, longitude, timestamp, and name, and sends the result to an Amazon
SQS queue.

## Requirements and setup

- An n8n instance with outbound access to `api.wheretheiss.at` and AWS.
- An AWS account, an SQS queue, and an AWS credential in n8n with permission to
  send messages to that queue.
- Import `workflow.json`, select the AWS credential on the SQS node, and set
  that node's queue to your queue.

## Usage

Activate the workflow to run it every minute, or execute it manually while
testing. Check the SQS queue for messages containing the selected position
fields.

## Example use cases

- Feed a location stream into an analytics or visualization pipeline.
- Test an SQS consumer with regularly arriving sample messages.

## Additional notes

The workflow sends a message every minute while active. Consider AWS costs,
queue retention, and downstream message handling before production use. The
position endpoint and response shape are external dependencies.
