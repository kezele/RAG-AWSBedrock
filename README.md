AWS Bedrock RAG System

A Retrieval-Augmented Generation (RAG) system built using AWS Bedrock, Amazon OpenSearch Serverless, and Claude 3 Sonnet to enable accurate question-answering over uploaded PDF documents using semantic vector search.

Overview

This project implements an end-to-end RAG pipeline that:

Accepts uploaded PDF documents
Converts documents into vector embeddings
Stores embeddings in Amazon OpenSearch Serverless
Retrieves the most relevant document chunks using semantic search
Uses Claude 3 Sonnet through AWS Bedrock to generate grounded responses

The system improves response accuracy by providing the LLM with retrieved contextual information before generation, reducing hallucinations and improving factual consistency.

Features
AWS Bedrock integration
Claude 3 Sonnet LLM inference
Vector-based semantic retrieval
Amazon OpenSearch Serverless vector storage
Retrieval + generation pipeline
Citation-aware responses
PDF-based knowledge ingestion
Configurable top-k retrieval
Tech Stack
Python
AWS Bedrock
Claude 3 Sonnet
Amazon OpenSearch Serverless
Boto3
AWS Knowledge Bases for Bedrock
Architecture

User Query
→ Retrieve relevant chunks from OpenSearch vector database
→ Pass retrieved context into Claude 3 Sonnet
→ Generate grounded response
→ Return answer + citations

Project Structure
RAGproject_AWSBedrock.ipynb

Main components inside the notebook include:

AWS authentication setup
Bedrock client initialization
Knowledge Base configuration
Retrieve-and-generate pipeline
Query testing functions
Core Implementation
Bedrock Knowledge Base Configuration
REGION   = "us-east-1"
KB_ID    = "YOUR_KNOWLEDGE_BASE_ID"
MODEL_ID = "anthropic.claude-3-sonnet-20240229-v1:0"
Retrieve and Generate Pipeline

The system uses the bedrock-agent-runtime client to:

Retrieve semantically relevant document chunks
Inject the retrieved context into the LLM prompt
Generate grounded answers
Example Queries
RAGtester("Can you briefly explain how images are sampled and quantized?")
RAGtester("Are you sure that cornea is a transparent tissue?")
Key Learning Outcomes
Built an end-to-end RAG architecture using AWS-native services
Learned semantic retrieval workflows using vector databases
Evaluated retrieval quality through factual grounding and citation validation
Explored prompt-context injection for reducing hallucinations
Gained experience with Bedrock Knowledge Bases and Claude 3 Sonnet
Future Improvements
Add FastAPI backend deployment
Create a web-based chat interface
Implement chunk optimization strategies
Add streaming responses
Support multi-document querying
Add authentication and user sessions
Integrate evaluation metrics for retrieval accuracy
Installation
Clone Repository
git clone <your-repo-link>
cd <repo-name>
Install Dependencies
pip install boto3
Configure AWS Credentials

Set your AWS credentials securely using:

aws configure

or environment variables.

Security Note

AWS credentials should never be hardcoded in production systems.
Use IAM roles, AWS Secrets Manager, or environment variables instead.

Author

Katrina Kezele
Computer Engineering | AI/ML Infrastructure | Cloud & AI Systems
