# AWS Customer Support AI Assistant — Prompt Engineering Bonus Assignment

> **AIP-C01 Task 1.6:** Implement prompt engineering strategies and governance for FM interactions.

## Overview

Build a **customer support AI assistant** that helps users troubleshoot AWS service issues, implementing proper prompt engineering strategies and governance controls.

This bonus assignment is part of the [AWS Certified AI Practitioner (AIP-C01)](https://aws.amazon.com/certification/certified-ai-practitioner/) exam preparation.

---

## Project Components

### 1. Model Instruction Framework
- Configure **Amazon Bedrock Prompt Management** with standardized templates enforcing role definitions and behavioral constraints
- Implement **Amazon Bedrock Guardrails** with content filtering policies and severity thresholds
- Design **JSON Schema response format templates** for consistent FM outputs
- Develop **system prompts** establishing model persona, response constraints, and behavioral guidelines

### 2. Prompt Management and Governance
- Design **parameterized templates** with variables for dynamic content insertion at runtime
- Configure **approval workflows** with distinct roles (authors, reviewers, administrators)
- Set up **AWS CloudTrail** logging for comprehensive audit trails of prompt usage
- Implement **Amazon CloudWatch Logs** for monitoring FM interactions

### 3. Quality Assurance System
- Create **Lambda functions** to validate FM outputs against expected response patterns
- Design **Step Functions workflows** to test prompts against edge cases and boundary conditions
- Configure **CloudWatch metrics and alarms** for KPIs (response quality scores, latency, error rates)
- Implement **regression testing** comparing model responses between prompt versions

### 4. Iterative Prompt Enhancement
- Design **structured input components** breaking complex queries into well-defined fields
- Implement **output format specifications** (JSON/XML templates) for consistent responses
- Incorporate **chain-of-thought (CoT) instruction patterns** for step-by-step reasoning
- Design **feedback loops** capturing user interactions and satisfaction metrics

### 5. Complex Prompt System Design
- Create **multi-step prompt chains** using Amazon Bedrock Prompt Flows
- Implement **conditional branching** based on model responses
- Design **reusable prompt components** for consistency across applications
- Configure **pre-processing and post-processing steps** in Prompt Flows

---

## Implementation Steps

### Phase 1: Architecture Design
- Define the overall system architecture
- Identify AWS services for each component
- Design the Step Functions workflow (see example below)
- Plan DynamoDB schema for conversation history

### Phase 2: Development
- Implement the Step Functions workflow
- Configure Bedrock Prompt Management templates
- Set up Guardrails policies
- Build Lambda functions for intent detection and response validation

### Phase 3: Testing
- Test against edge cases and boundary conditions
- Validate guardrails enforcement
- Verify prompt governance and audit logging
- Run regression tests across prompt versions

### Phase 4: Refinement
- Analyze feedback loop data
- Optimize prompt templates based on quality metrics
- Refine CoT patterns for improved reasoning accuracy
- Document lessons learned

---

## Step Functions Workflow Example

```json
{
  "Comment": "Customer Support AI Assistant Workflow",
  "StartAt": "CaptureUserQuery",
  "States": {
    "CaptureUserQuery": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "captureQueryFunction",
        "Payload": {
          "query.$": "$.query"
        }
      },
      "Next": "DetectIntent"
    },
    "DetectIntent": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "comprehendIntentFunction",
        "Payload": {
          "query.$": "$.query"
        }
      },
      "Next": "CheckIntentClarity"
    },
    "CheckIntentClarity": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.intentConfidence",
          "NumericLessThan": 0.7,
          "Next": "ClarifyIntent"
        }
      ],
      "Default": "RetrieveContext"
    },
    "ClarifyIntent": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "clarificationFunction",
        "Payload": {
          "query.$": "$.query",
          "intent.$": "$.detectedIntent"
        }
      },
      "Next": "DetectIntent"
    },
    "RetrieveContext": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "contextRetrievalFunction",
        "Payload": {
          "intent.$": "$.detectedIntent",
          "sessionId.$": "$.sessionId"
        }
      },
      "Next": "GenerateResponse"
    },
    "GenerateResponse": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Parameters": {
        "ModelId": "anthropic.claude-3-sonnet-20240229-v1:0",
        "Body": {
          "prompt.$": "$.enrichedPrompt",
          "max_tokens": 1000
        }
      },
      "Next": "ValidateResponse"
    },
    "ValidateResponse": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "responseValidationFunction",
        "Payload": {
          "response.$": "$.modelResponse",
          "intent.$": "$.detectedIntent"
        }
      },
      "Next": "StoreAndReturn"
    },
    "StoreAndReturn": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Parameters": {
        "TableName": "ConversationHistory",
        "Item": {
          "sessionId": { "S.$": "$.sessionId" },
          "timestamp": { "S.$": "$$.State.EnteredTime" },
          "query": { "S.$": "$.query" },
          "response": { "S.$": "$.validatedResponse" }
        }
      },
      "End": true
    }
  }
}
```

---

## AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon Bedrock** | Foundation model inference and prompt management |
| **Amazon Bedrock Guardrails** | Content filtering and responsible AI enforcement |
| **Amazon Bedrock Prompt Flows** | Multi-step prompt chains with conditional branching |
| **AWS Step Functions** | Workflow orchestration and clarification loops |
| **Amazon Comprehend** | Intent recognition and custom classification |
| **Amazon DynamoDB** | Conversation history with TTL and GSIs |
| **AWS Lambda** | Response validation and custom processing |
| **Amazon S3** | Template repository storage |
| **AWS CloudTrail** | API audit logging |
| **Amazon CloudWatch** | Metrics, alarms, and log monitoring |

---

## Deliverables

- [ ] Working customer support AI assistant with governance controls
- [ ] Documentation of prompt templates and governance mechanisms
- [ ] Test results showing prompt effectiveness
- [ ] Analysis of iterative improvements made during development

---

## Advanced Challenge

1. Start with a prototype focusing on a single support scenario
2. Build your prompt library with templates for common issues
3. Implement basic guardrails before expanding functionality
4. Create your testing framework early in development
5. Establish metrics to measure assistant effectiveness

---

## Share Your Work

Share your bonus assignment with the AWS community:
- Write a short blog post explaining your learnings
- Link to your project on GitHub
- Tag **#awsexamprep** for the AWS Exam Prep team to review

---

## ⚠️ Disclaimer

This project is for educational purposes only and might lead to AWS service charges. You are responsible for any costs associated with your AWS account.

**Remember to:**
- Monitor your usage limits
- Set up billing alerts to avoid unexpected charges
- Clean up any test environments after completion

---

## Related Resources

- [Task 1.5 Bonus: RAG Pipeline Assignment](https://github.com/abel30567/aws-rag-bonus-assignment)
- [AIP-C01 Practice Test Questions](https://github.com/abel30567/aws-ai-gen-practice-test)
