# Create Transcription Jobs Using AWS Transcribe

Lists media objects in an Amazon S3 bucket and submits each object to AWS Transcribe for speech-to-text processing.

## Requirements

- An n8n instance with the AWS S3 and AWS Transcribe nodes.
- AWS credentials with permission to list objects in the source S3 bucket and create transcription jobs.
- An S3 bucket containing supported audio or video objects.

## Setup

1. Import `workflow.json` into n8n.
2. Create or select AWS credentials for the **AWS S3** and **AWS Transcribe** nodes.
3. Replace `YOUR_S3_BUCKET` with the source bucket name.
4. Confirm the AWS region and IAM permissions used by both credential configurations.
5. Keep the workflow inactive until testing is complete.

## Usage

Run the workflow manually. It lists objects in the configured bucket and starts a transcription job for each key. Transcription jobs and output locations are managed by AWS Transcribe; review AWS billing and job settings before processing a large bucket.

## Example use cases

- Transcribe archived meeting recordings.
- Generate searchable text from podcast episodes.
- Create source text for subtitles or content indexing.

## Known limitations

- The workflow starts transcription jobs but does not download or store the generated transcript.
- It may submit files unsupported by AWS Transcribe or existing jobs with the same generated name.
- AWS service quotas, supported media formats, regional availability, and costs apply.
