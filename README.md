# Backend Software Engineer - Security Assignment

## Assignment Overview

You are tasked with building a security analysis tool that processes AWS logs to understand access patterns in a cloud environment. This assignment evaluates your ability to parse structured data, build relationships between entities, and create meaningful visualizations.

## Problem Statement

In modern cloud environments, security teams need to quickly understand "who accessed what" across different types of logs. Your task is to build a tool that:

1. **Parses AWS CloudTrail events** to understand API access patterns
2. **Correlates the data** to build a comprehensive access graph linking Kubernetes deployments to AWS resources
3. **Visualizes the results** in a meaningful way

## Data Files Provided

You have been given three data files representing a typical AWS environment:

### `ct_events.json` - CloudTrail Events

AWS API call logs in JSON format. Each event contains:

- `eventName`: The API action (GetObject, PutItem, etc.)
- `eventSource`: AWS service (s3.amazonaws.com, dynamodb.amazonaws.com)
- `userIdentity`: Who made the call (IAM roles, users) - includes the role name used to make the call
- `resource`: Target AWS resource with ARN

### `aws_resources.json` - AWS Resource Metadata

Contains AWS resource information in a flat array structure:

```json
{
  "resources": [
    {
      "arn": "arn:aws:s3:::app-data-bucket-1",
      "name": "app-data-bucket-1",
      "type": "S3::Bucket",
      "service": "s3"
    },
    {
      "arn": "arn:aws:dynamodb:us-east-1:123456789012:table/app2-table",
      "name": "app2-table",
      "type": "DynamoDB::Table",
      "service": "dynamodb"
    }
  ]
}
```

### `kubernetes.json` - Deployment and Pod Information

Contains Kubernetes deployment and pod metadata:

```json
{
  "deployments": [
    {
      "name": "app1-deployment",
      "labels": {
        "app": "app1",
        "version": "v1.2.3",
        "environment": "production"
      }
    }
  ],
  "pods": [
    {
      "name": "app1-pod",
      "labelSelector": {
        "app": "app1"
      },
      "serviceAccount": "app1-role"
    }
  ]
}
```

## Correlation Logic

The key to building the access graph is matching CloudTrail events to Kubernetes deployments via service accounts:

1. Each CloudTrail event has a `userIdentity` that contains the IAM role name (e.g., `app1-role`)
   // session context


2. Each Kubernetes pod has a `serviceAccount` field that maps to an IAM role, and a `labelSelector` that matches deployment labels

// pods -> label selector ( app): app1 -> deployemnenst
3. Match pod `labelSelector` to deployment `labels` to link pods to deployments, then link deployments to the AWS resources they access

## Requirements

### Expected Output

Your tool should produce:

1. **JSON export** (`access_graph.json`) containing the graph edges
2. [Optional] **Visualization** (text-based, HTML, or image) of the access graph

## Sample Expected Relationships

Based on the provided data, you should discover relationships like:


// kuber
- `app1-deployment` →(s3:GetObject)→ `app-data-bucket-1`
- `app2-deployment` →(dynamodb:PutItem)→ `app2-table`
- `bob` →(s3:PutObject)→ `app-logs-bucket` (IAM user, not a deployment)

## Evaluation Criteria

You will be assessed on:

- Producing a valid access graph and visualizing it
- Code quality and readability

## Time Expectation

This assignment should take approximately 1 hour to complete.

You can use ChatGPT/Claude/etc. to assist you. However, do not copy-paste the entire solution from AI or use an agent to write the code for you. Instead, use it to help you understand the problem and guide your coding process.

## Questions?

If you need clarification on any requirements or encounter issues with the data format, please don't hesitate to ask. Good luck!
