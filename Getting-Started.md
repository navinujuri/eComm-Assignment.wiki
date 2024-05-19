# Getting Started

## Prerequisites
Before starting, ensure you have the following installed:
- Node.js (>= 14.x)
- MongoDB
- AWS account (for using AWS S3)

## Installation
Follow these steps to set up the project locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/navinujuri/eComm-Assignment
   cd eComm-Assignment

2. Install dependencies:
   ```bash
    npm i
   ```

3.Set up environment variables:
Create a .env file in the root directory and add the following:

```bash
MONGODB_URL=mongodb://<username>:<password>@<host>:<port>/<database>
PORT=5000
accessKeyId=<your-access-key-id>
secretAccessKey=<your-secret-access-key>
bucketname=<your-bucket-name>
AwsBaseUrl=<your-s3-base-url>
```

## Running Server

```bash
npm start
```
