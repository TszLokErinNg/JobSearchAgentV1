# AI Automation - Job Search Agent V1

## 📌 Project Summary

This system mainly helps candidates to create a high quality job applications. Before sending out applications, this system also allows users to filter out jobs boards with given parameters as well as easily finding out company information so that users can personally reach out to companies to excel their application. It also helps users to tailor their resumes and cover letter towards their desired field, the system consist of two AI agents where one helps to evaluate the uploaded resume and another one generates a cover letter.

## ‼️ Important Note

This system is a early established system so there could be possible running errors during the workflow, it has went over 100 testing iterations so the rate of failure is fairly minimal. Additionally, this is not the final AI Agent model as I am currently working on a new workflow that runs faster, gives better capabilities and generates more accurate results, please stay tune for the next version!

## Workflow Design

*[Workflow diagram would be displayed here in the original document]*

## Workflow Explanation

*[Workflow explanation diagram would be displayed here in the original document]*

## ❓ What the agent does (end-to-end)

1. Collects structured user input via a custom form
2. Uploads, stores, extracts, and cleans resume data
3. Dynamically builds LinkedIn job search URLs
4. Scrapes and parses job postings at scale
5. Loops with rate-limiting safeguards
6. Uses LLM agents to:
   - Score job–resume fit
   - Generate actionable feedback
   - Write tailored cover letters
7. Persists structured data into Google Sheets
8. Produces human-readable reports in Google Docs
9. Uses human-in-the-loop approvals via Telegram
10. Manages file lifecycle (create → move → delete)
11. Controls workflow continuation logic (next job vs end search)

## 🚀 Quick Start Guide

1. Import JSON file into n8n
2. Fill in the following APIs:
   - Google drive
   - Google sheet
   - Google docs
   - Telegram
   - AI model (here I used OpenRouter)
3. Create a google drive
4. Create a google sheet to store entries and generated results (template), please also have a cover letter template ready
5. Upload both files to your own google drive
6. Please refer to the instructions in the workflow for file routing
7. You're all set! feel free to fire it up 🔥

**Note:** Please run the workflow with a tunneling service (e.g. ngrok), it will not work if you are running the workflow locally 😓

## 📁 Attachments

- Job search agent.json
- Workflow Explanation