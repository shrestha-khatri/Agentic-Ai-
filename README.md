# Medical-Pre-Authorization Agent


## Overview

The Medical Pre-Authorization Agent is an intelligent, automated workflow designed to streamline the medical pre-authorization process on Google Cloud. It leverages a multi-agent system to efficiently process a patient's request, from initial document submission to final report generation.

## How It Works
The workflow is orchestrated by a primary Insurance Agent, built with Vertex AI Agent Builder and the ADK framework, which manages the end-to-end logic.

1. Request Initiation: A patient submits a pre-authorization request, along with their medical records and insurance details, which triggers a Cloud Run service.

2. Orchestration: The Cloud Run service invokes the main Insurance Agent, which takes control of the workflow.

3. Task Delegation: The Insurance Agent delegates specialized tasks to two sub-agents:

information_extraction Agent: Parses the submitted documents using LLM capabilities to extract relevant medical and insurance data.

data_analyst Agent: Analyzes the extracted information, makes a decision on the pre-auth request and generates a comprehensive summary.

Final Output: The system consolidates the analysis into a final PDF report and stores it in Cloud Storage for user access.

This automated solution transforms the complex pre-authorization process, leveraging AI to deliver efficient and accurate results.


## Agent Details

The key features of the Medical Pre-Authorization Agent include:

| Feature | Description |
| --- | --- |
| **Interaction Type** | Conversational |
| **Complexity**  | Medium |
| **Agent Type**  | Multi Agent |
| **Components**  | Tools, AgentTools|
| **Vertical**  | Healthcare |


### Agent architecture:

This diagram shows the detailed architecture of the agents and tools used
to implement this workflow.
<img src="pre-auth-ai-agent-architrecture.png" alt="Medical Pre-Authurization Agent" width="800"/>


