# AI Photo Search

This repository contains the code for a cloud-based photo search application built for Cloud Computing Homework 3. The app lets users upload images to S3, index detected labels with AWS Rekognition, and search photos through API Gateway, Lambda, Lex, and OpenSearch.

## Project Structure

- [frontend/](frontend) - Static web app for searching and uploading photos
- [backend/](backend) - AWS Lambda functions for indexing and searching
- [other/](other) - CloudFormation template and CodeBuild build specs

## How It Works

1. A user uploads a photo from the frontend.
2. API Gateway stores the image in the photos S3 bucket.
3. The S3 upload event triggers the indexing Lambda.
4. The indexing Lambda calls Rekognition, merges any custom labels, and stores the result in OpenSearch.
5. A search request goes through the search Lambda, which can use Lex to extract keywords and then queries OpenSearch.
6. The frontend renders the matching photos returned by the API.

## Key Files

- [frontend/index.html](frontend/index.html) - Main page markup
- [frontend/app.js](frontend/app.js) - Frontend behavior and API calls
- [frontend/styles.css](frontend/styles.css) - Page styling
- [backend/index_photo.py](backend/index_photo.py) - Lambda that indexes uploaded photos
- [backend/search_photo.py](backend/search_photo.py) - Lambda that handles searches
- [other/template.yaml](other/template.yaml) - CloudFormation stack for the AWS resources
- [other/buildspec-frontend.yml](other/buildspec-frontend.yml) - Frontend deployment build spec
- [other/buildspec-index.yml](other/buildspec-index.yml) - Index Lambda deployment build spec
- [other/buildspec-search.yml](other/buildspec-search.yml) - Search Lambda deployment build spec

## Local Development

The frontend is plain HTML, CSS, and JavaScript, so you can open it directly in a browser or serve it with any static file server. The backend Lambda code depends on AWS services and is intended to run in AWS, not locally.

If you want to experiment with the frontend locally, update the API endpoint and API key in [frontend/app.js](frontend/app.js) to point at your deployed stack.

## Deployment

The recommended deployment path is the CloudFormation template in [other/template.yaml](other/template.yaml). It provisions:

- An S3 bucket for the frontend site
- An S3 bucket for uploaded photos
- Lambda functions for indexing and search
- API Gateway resources for upload and search endpoints
- IAM roles and permissions for the workflow

The build specs in [other/](other) can be used with CodeBuild or a similar pipeline to package and upload the frontend and Lambda artifacts.

## Requirements

- AWS account with permissions for S3, Lambda, API Gateway, Rekognition, OpenSearch, Lex, and IAM
- Python 3.12 for the Lambda functions
- A configured OpenSearch domain
- A Lex V2 bot and alias if you want natural language keyword extraction

## Notes

- The frontend is search-result driven and does not show mock gallery items on load.
- Uploaded images are not rendered directly in the gallery until they are indexed and searchable.
- The repository currently contains the project source only; deployment-specific values should be supplied through your AWS stack and environment configuration.