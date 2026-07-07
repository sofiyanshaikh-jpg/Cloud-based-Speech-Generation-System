# Cloud-based-Speech-Generation-System

A serverless cloud-based **Text-to-Speech (TTS)** application built with **Amazon Polly**, **AWS Lambda**, and **Amazon S3**. The application converts text into natural-sounding speech, securely stores the generated audio in Amazon S3, and leverages AWS IAM for secure access management, following cloud security and scalability best practices.

## Features

* Convert text into realistic speech using Amazon Polly
* Serverless processing with AWS Lambda
* Secure audio storage using Amazon S3
* IAM-based authentication and access control
* Scalable, reliable, and cost-effective architecture
* Easy integration with web or mobile applications

## Tech Stack

* Amazon Polly
* AWS Lambda
* Amazon S3
* AWS IAM
* Python
* AWS Cloud Services

## Architecture

```text
User Input
     │
     ▼
AWS Lambda
     │
     ▼
Amazon Polly
     │
     ▼
Generate Speech (MP3)
     │
     ▼
Amazon S3
     │
     ▼
Download / Play Audio
```

## Project Structure

```text
AWS-Text-to-Speech/
├── lambda_function.py
├── requirements.txt
├── README.md
├── architecture.png
└── sample_output/
```

## Security

* Least-privilege IAM roles and policies
* Secure storage with Amazon S3
* No hardcoded AWS credentials
* Serverless architecture for improved scalability and reduced operational overhead


