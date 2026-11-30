## Automated LinkedIn Job Tracker
An AI-powered job tracking automation built using n8n, Google Gemini AI, LinkedIn RSS Feeds, and Google Sheets to simplify job discovery and automate job information extraction.

## Introduction
The Automated LinkedIn Job Tracker is an intelligent workflow automation project designed to streamline the job search process. It automatically fetches job postings from LinkedIn RSS feeds, processes job information using Google Gemini AI, extracts relevant details, and stores the structured results in Google Sheets.

The project reduces manual effort involved in searching, organizing, and tracking job opportunities.

## Features
Automated Job Fetching: Retrieves job postings through LinkedIn RSS feeds.

Scheduled Execution: Runs automatically at configured intervals.

AI-Powered Processing: Uses Google Gemini AI to analyze job descriptions.

Structured Data Extraction: Extracts relevant job information into a structured format.

Job Tracking: Stores extracted job details in Google Sheets.

Cover Letter Generation: Generates AI-assisted cover letters based on job information.

## Screenshots 
<img width="1866" height="760" alt="Complete Workflow - Automated LinkedIn Job Tracker" src="https://github.com/user-attachments/assets/38fceeee-5776-4c2e-b1d3-fe6621db75c0" />
<img width="1917" height="737" alt="Google Sheet Output - Automated LinkedIn Job Tracker" src="https://github.com/user-attachments/assets/95a06ca7-f485-4871-8a84-d842d9a2f507" />
<img width="1861" height="862" alt="Successful Execution - Automated LinkedIn Job Tracker" src="https://github.com/user-attachments/assets/9f8a5692-7ab1-4572-9b8e-880ede977bf7" />

## Tech Stack

| Technology | Description |
|---|---|
| **n8n** | Workflow automation and orchestration |
| **LinkedIn RSS Feed** | Fetching job postings and updates |
| **Google Gemini AI** | AI-powered job description analysis and information extraction |
| **Google Sheets** | Storing and organizing extracted job details |
| **Basic LLM Chain** | Connecting the language model to the automation workflow |
| **Structured Output Parser** | Converting AI responses into structured data |
| **Google Gemini API** | Integrating Gemini AI with n8n |
| **Google Sheets API / OAuth2** | Connecting n8n with Google Sheets |




## Workflow Architecture 
The automation follows this sequence:

1.Schedule Trigger: Initiates the workflow automatically at the configured time.

2.LinkedIn RSS Feed: Fetches available job postings.

3.Basic LLM Chain: Processes job information using Google Gemini AI.

4.Structured Output Parser: Converts AI-generated responses into structured data.

5.Google Sheets: Stores the extracted job information for easy tracking. 

## Installation 
Clone this repository:

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git

Open your n8n workspace.

Import the downloaded workflow JSON file.

Configure the required credentials:

Google Gemini API

Google Sheets OAuth2

Configure the RSS feed sources.

Activate the workflow.


## Usage / Examples 
Import the workflow into n8n.

Configure the required API credentials.

Set the desired schedule for automated execution.

Execute or activate the workflow.

The workflow fetches job postings and processes them using Gemini AI.

Extracted job information is automatically stored in Google Sheets.

## Roadmap
Add more job sources.

Implement skill-based job filtering.

Introduce automated email notifications.

Add job application status tracking.

Improve AI-powered job matching.

## Author

Vaibhav Sorte

B.Tech Computer Science Engineering | AI & ML

GitHub: https://github.com/vaibhavsorte26-source

LinkedIn: https://www.linkedin.com/in/vaibhav-sorte-8753b6350
