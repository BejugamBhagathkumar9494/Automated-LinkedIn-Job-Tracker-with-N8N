# Automated LinkedIn Job Tracker with n8n

An AI-powered job tracking automation built using n8n, Google Gemini, and Google Sheets.

This workflow automatically fetches job postings from a LinkedIn RSS feed, analyzes job descriptions using AI, extracts technical skills, generates personalized cover letters, and stores everything in Google Sheets for easy tracking.

## Features

- Automated scheduled job monitoring
- Fetches latest job postings from RSS feeds
- AI-powered job description analysis
- Extracts required technical skills
- Generates personalized cover letters
- Stores results in Google Sheets
- No manual job tracking required

## Workflow Overview

1. Schedule Trigger runs automatically.
2. RSS Feed Reader fetches new job postings.
3. Google Gemini analyzes the job description.
4. Structured Output Parser converts AI output into JSON.
5. Technical skills are extracted.
6. Personalized cover letter is generated.
7. Results are saved to Google Sheets.

## Tech Stack

- n8n
- Google Gemini 2.5 Flash
- Google Sheets API
- RSS Feed Integration
- AI Structured Output Parser

## Use Cases

- Job seekers tracking multiple openings
- Faster application preparation
- Resume and cover letter customization
- Automated career management

## Workflow Architecture

Schedule Trigger
↓
RSS Feed Reader
↓
Google Gemini AI
↓
Structured Output Parser
↓
Google Sheets Database

## Sample Output

| Title | Skills | Cover Letter |
|---------|----------|-------------|
| Frontend Developer | React, JavaScript, CSS | AI-generated personalized cover letter |

## Future Enhancements

- Email notifications
- Resume matching score
- ATS compatibility analysis
- Multi-job platform support
- Auto-apply integration


Built with n8n and Google Gemini AI.
