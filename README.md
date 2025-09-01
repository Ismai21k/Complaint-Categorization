# Complaint Categorization and Routing Workflow

This document describes a workflow for a chatbot that handles user complaints, categorizes them, and routes them to the appropriate team via email.

## Workflow

The workflow is initiated when a user submits a complaint through a web-based chatbot interface. The user's message is then processed to determine the nature of the complaint. Based on this analysis, the system categorizes the complaint and forwards it to the relevant department, such as Billing or Technical Support, by sending an email.

This automated process ensures that customer complaints are efficiently managed and directed to the correct team for resolution.

### Visual Representation of the Workflow

The following diagram provides a high-level overview of the complaint handling process:

![Workflow](workflow.png)

## Chatbot Interface

The user interacts with the system through a clean and simple chat interface. The chatbot welcomes the user and prompts them to enter their complaint.

![Chatbot Interface](chatbot.png)

## Core Components

### 1. Message Analysis

Once a user submits a message, it is analyzed by a message model to understand the content and intent of the complaint. This is a crucial step for accurate categorization.

![Message Model](message-model.png)

### 2. Complaint Routing

Based on the analysis, the workflow identifies the appropriate team to handle the complaint. For example, if the user's message is about a billing issue, the system will route the complaint to the billing department.

![Send Email to Right Team](send%20email%20to%20right%20team.png)

### 3. Email Notification

The system then automatically sends an email to the designated team, containing the details of the user's complaint. This ensures that the complaint is promptly brought to the attention of the relevant personnel.

![Sending to Billing Team](sending%20to%20billing%20team.png)

### 4. Workflow Execution

The entire process is logged and can be monitored to ensure that all complaints are handled correctly and in a timely manner.

![Workflow Executed](workflow%20executed.png)

## HTML Interface

The frontend of the chatbot is a single HTML file that provides the user interface for submitting complaints.

