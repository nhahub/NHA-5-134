# 🚀 ActionSync
### AI-Powered Meeting Intelligence

![ActionSync Infographic](infographic/Infographic.jpeg)

**From meeting recording to reviewed decisions, action items and open questions.**

![DEPI](https://img.shields.io/badge/DEPI-Round%205-6C63FF?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-2.0-blue?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-Cloud%20Infrastructure-orange?style=for-the-badge&logo=amazonaws)
![Gemini](https://img.shields.io/badge/Google-Gemini%20API-4285F4?style=for-the-badge)

---

## 📑 Table of Contents

- [1. Introduction](#1-introduction)
- [2. Problem Statement](#2-problem-statement)
- [3. Scope and Objectives](#3-scope-and-objectives)
- [4. System Architecture](#4-system-architecture)
- [5. Data Flow](#5-data-flow)
- [6. Design Principle: Do Not Invent](#6-design-principle-do-not-invent)
- [7. Implementation by Component](#7-implementation-by-component)
- [8. AWS Deployment](#8-aws-deployment)
- [9. Testing and Completed Run](#9-testing-and-completed-run)
- [10. Application Screenshots](#10-application-screenshots)
- [11. Demo Videos](#11-demo-videos)
- [12. Source Code](#12-source-code)
- [13. Team and Responsibilities](#13-team-and-responsibilities)
- [14. Challenges and Solutions](#14-challenges-and-solutions)
- [15. Remaining Limitations](#15-remaining-limitations)
- [16. Future Work](#16-future-work)
- [17. Project Resources](#17-project-resources)

---

## 1. Introduction

**ActionSync** is a web application that transforms meeting recordings or written transcripts into structured meeting information.

The application produces:

- 📝 Meeting Summary
- 🎯 Important Decisions
- ✅ Action Items
- ❓ Open Questions
- 🔑 Key Phrases
- 👥 Entities
- 📊 Sentiment

A person reviews every extracted item before it is exported.

The system is built around one central rule: **It must never invent anything.**

Each extracted item carries a verbatim quote from the transcript, and a missing owner or date stays blank.

### 📌 Project Information

| Item | Details |
|---|---|
| Programme | Digital Egypt Pioneers Initiative (DEPI), Round 5 |
| Course | AWS Machine Learning |
| Institution | Ministry of Communications and Information Technology (MCIT) |
| Group Code | `ONL5_AIS8_S3` |
| Version | 2.0 |
| Duration | Six weeks |
| Planned Team Effort | 120 hours |

---

## 2. Problem Statement

Teams spend hours in meetings and often leave without a shared, reliable record of:

- What was decided.
- Who will do what.
- What is still undecided.

Manual notes can be incomplete, and information may be remembered differently by different people.

Generic AI summaries can also introduce unsupported names, dates, or commitments, and may treat tentative statements as confirmed decisions.

ActionSync addresses this problem by producing structured meeting information that can be checked against the original transcript before being exported.

---

## 3. Scope and Objectives

### 🎯 Project Scope

The project delivers a web application with the following capabilities:

- Upload a meeting recording from the frontend.
- Store the recording in Amazon S3.
- Transcribe the recording using Amazon Transcribe.
- Accept a written transcript as an alternative input.
- Start analysis automatically after transcription completes.
- Extract meeting information using Google Gemini API.
- Verify evidence quotes against the transcript.
- Store the analysis in Amazon S3.
- Retrieve the stored analysis through Amazon API Gateway.
- Review extracted items before export.
- Export reviewed results as JSON and CSV.
- Sign in through Amazon Cognito.

### Main Objectives

| Objective | Description |
|---|---|
| O1 | Extract decisions, action items, and open questions from a transcript. |
| O2 | Ensure every item has a quote that exists verbatim in the transcript. |
| O3 | Keep missing owners and dates blank. |
| O4 | Classify tentative statements as open questions, not decisions. |
| O5 | Require a person to review every item before export. |
| O6 | Run analysis asynchronously without holding a browser request open. |
| O7 | Deploy the pipeline on AWS and serve the analysis to the frontend. |

### 🚫 Out of Scope

The documented version does not include:

- Resolving relative dates such as "Thursday" into calendar dates.
- Guessing owners from context or speaker identity.
- Live transcription during a meeting.
- Sending tasks to third-party calendars or project trackers.
- Per-user separation of meetings and sharing between accounts.
- User-selectable AI models.

---

## 4. System Architecture

### 🔄 Backend Workflow

The following diagram illustrates the backend workflow before the detailed explanation of the frontend and backend components.

![ActionSync Backend Workflow](screenshots/Backend%20Workflow.jpeg)

### Architecture Overview

ActionSync is a serverless application deployed on AWS in the `us-east-1` region, with Google Gemini API as an external dependency.

The pipeline is asynchronous:

1. The frontend uploads a recording to Amazon S3.
2. Amazon Transcribe converts the recording into text.
3. Amazon EventBridge detects the completed transcription.
4. AWS Lambda processes the transcript.
5. Amazon Comprehend provides meeting analytics.
6. Google Gemini API generates the summary and extracted items.
7. The analysis is stored in Amazon S3.
8. Amazon API Gateway provides the read endpoint.
9. The frontend displays the stored analysis for review.

### 🖥️ Frontend

The ActionSync web application is responsible for:

- Uploading a meeting recording.
- Displaying the meeting analysis.
- Showing extracted items and their evidence quotes.
- Allowing the reviewer to Approve, Edit, Reject, or Flag items.
- Exporting reviewed results.

### ⚙️ Backend

The backend coordinates the processing pipeline through AWS services and the Gemini API.

| Component | Responsibility |
|---|---|
| Amazon S3 – `/uploads/` | Stores raw audio in a private bucket. |
| Amazon Transcribe | Converts uploaded recordings into text. |
| Amazon S3 – `/transcribe-output/` | Stores transcription output. |
| Amazon EventBridge | Starts the analysis Lambda when transcription completes. |
| AWS Lambda | Builds the prompt, calls Gemini, verifies quotes, and writes the analysis. |
| Google Gemini API | Produces the meeting summary and extracted items. |
| Amazon Comprehend | Provides key phrases, entities, and sentiment analytics. |
| Amazon S3 – `/meeting-analysis/` | Stores analysis objects. |
| Amazon API Gateway | Provides the analysis read endpoint. |
| Amazon DynamoDB | Stores meeting records read by the frontend. |
| Amazon Cognito | Provides sign-in for the web application. |

### 🏗️ Architecture Design Choices

- **Serverless:** No server needs to be maintained by the team.
- **Asynchronous Processing:** Transcription and analysis run independently of the browser request.
- **Stored Analysis:** Results are stored as objects and retrieved using a meeting ID.
- **Evidence Verification:** Quotes are checked in code rather than trusted solely to the AI model.

---

## 5. Data Flow

### Step 1 – Recording Upload

The user uploads a meeting recording through the frontend.

The audio is stored in Amazon S3 under:

`/uploads/`

The bucket has public access blocked.

### Step 2 – Audio Transcription

Amazon Transcribe converts the uploaded recording into text.

The transcript is written to:

`/transcribe-output/`

### Step 3 – Event Trigger

Amazon EventBridge watches the transcription output.

When a transcription completes, the EventBridge rule invokes the analysis Lambda with the transcript location.

### Step 4 – Meeting Analysis

The Lambda function reads the transcript and calls:

**Google Gemini API**

- Meeting summary
- Important decisions
- Action items
- Open questions

**Amazon Comprehend**

- Key phrases
- Entities
- Sentiment

The documented Gemini model is:

`gemini-3.5-flash-lite`

### Step 5 – Evidence Verification

The Lambda function checks each extracted evidence quote against the original transcript.

Items whose quotes cannot be found are not accepted as valid.

Missing owners and due dates remain blank.

### Step 6 – Analysis Storage

The structured analysis is written to Amazon S3 under:

`/meeting-analysis/`

### Step 7 – Frontend Retrieval

The frontend reads the stored analysis through:

`GET /api/meetings/{id}/analysis`

Amazon API Gateway provides the read endpoint.

### Step 8 – Human Review and Export

The reviewer can:

- Approve an item.
- Edit an item.
- Reject an item.
- Flag an item.

Reviewed results can be exported as JSON and CSV.

---

## 6. Design Principle: Do Not Invent

The central design principle of ActionSync is:

**Every extracted item must be traceable to the original meeting transcript.**

The system follows these rules:

1. Every extracted item carries an exact quote from the transcript.
2. The quote is verified in code against the original transcript.
3. An owner is not guessed if the transcript does not name one.
4. A due date is not invented if it was not stated.
5. Relative time expressions such as "Thursday" remain as written.
6. Tentative statements are classified as open questions rather than confirmed decisions.
7. A person reviews every item before export.

A verbatim quote check confirms that the quote exists in the transcript; the reviewer is still responsible for checking whether the item's meaning and classification are correct.

---

## 7. Implementation by Component

### 🖥️ Frontend – ActionSync Web Application

The frontend provides the user-facing workflow:

- Recording upload.
- Meeting overview and analysis display.
- Review screen.
- Evidence quote display.
- Review actions.
- JSON and CSV export.

### 🎙️ Audio Processing – Amazon Transcribe

Amazon Transcribe converts uploaded meeting recordings into text.

The transcript is stored in the S3 transcription output prefix.

### 🤖 AI Extraction – Google Gemini API

The analysis Lambda calls the Gemini API using the documented model `gemini-3.5-flash-lite`.

Gemini produces the meeting summary, decisions, action items, and open questions.

### 📊 Meeting Analytics – Amazon Comprehend

Amazon Comprehend provides the analytics block:

- Key phrases.
- Entities.
- Sentiment.

### 🔍 Evidence Verification – AWS Lambda

The Lambda function builds the prompt, calls Gemini, checks evidence quotes against the transcript, and stores the resulting analysis.

### 📤 Review and Export

The frontend provides four review actions:

- Approve
- Edit
- Reject
- Flag

The application supports JSON and CSV export of reviewed results.

---

## 8. AWS Deployment

The project is deployed on the team's AWS account in:

`us-east-1`

### ☁️ AWS Services

| AWS Service | Project Role |
|---|---|
| Amazon S3 | Audio, transcript, and analysis storage. |
| Amazon Transcribe | Speech-to-text transcription. |
| Amazon EventBridge | Event-driven analysis trigger. |
| AWS Lambda | Analysis processing function. |
| Amazon API Gateway | Analysis read endpoint. |
| Amazon DynamoDB | Meeting records. |
| Amazon Cognito | User sign-in. |
| Amazon Comprehend | Meeting analytics. |

### Storage Prefixes

| S3 Prefix | Written By | Read By |
|---|---|---|
| `/uploads/` | Browser during upload | Transcription step |
| `/transcribe-output/` | Amazon Transcribe | EventBridge and analysis Lambda |
| `/meeting-analysis/` | Analysis Lambda | API route |

### External AI Provider

Google Gemini API is called over HTTPS from the analysis Lambda.

The Gemini API key is held in the Lambda configuration and is not placed in the frontend.

---

## 9. Testing and Completed Run

### 🧪 Testing Approach

The project documentation defines the following functional test scenarios:

| Test | Scenario |
|---|---|
| T1 | Extract a meeting summary from a transcript. |
| T2 | Extract an action item with a named owner. |
| T3 | Keep a missing owner or due date blank. |
| T4 | Classify tentative wording as an open question. |
| T5 | Preserve relative dates as originally stated. |
| T6 | Reject or flag an item whose quote cannot be verified. |
| T7 | Verify Approve, Edit, Reject, and Flag actions. |
| T8 | Verify JSON and CSV exports contain reviewed items only. |
| T9 | Upload a recording and start the Transcribe job. |
| T10 | Invoke the Lambda after transcription completes. |
| T11 | Retrieve stored analysis through the API endpoint. |

### ✅ One Completed End-to-End Run

The documentation records one completed run using a sample meeting recording.

| Item | Recorded Result |
|---|---|
| Recording | `sample_board-meeting-sample.mp3` |
| Upload Date | 8 December 2026 |
| Duration | 6 minutes 20 seconds |
| Speakers | 5 |
| Status | Completed |
| Key Phrases | 30 |
| Entities | 40 |

The completed run demonstrated:

- Audio upload and transcription.
- Event-triggered analysis.
- Stored analysis retrieved by the frontend.
- Meeting summary and action items.
- Evidence quotes.
- Key phrases, entities, and sentiment.
- Speaker-labelled transcript.

### What the Completed Run Does Not Prove

The documentation does not claim:

- That the recording was a real team meeting.
- A measured AI accuracy percentage.
- That every test scenario passed.
- That the review actions and exports were exercised in the screenshots.
- That the quote-check failure case was demonstrated in that run.

The completed run used a sample recording, and further testing on real meetings remains necessary.

---

## 10. Application Screenshots

The following screenshots show the ActionSync application in the order provided in the project repository.

### 📸 Screenshot 1

![ActionSync Screenshot 1](screenshots/screenshot1.jpeg)

### 📸 Screenshot 2

![ActionSync Screenshot 2](screenshots/screenshot2.jpeg)

### 📸 Screenshot 3

![ActionSync Screenshot 3](screenshots/screenshot3.jpeg)

### 📸 Screenshot 4

![ActionSync Screenshot 4](screenshots/screenshot4.jpeg)

### 📸 Screenshot 5

![ActionSync Screenshot 5](screenshots/screenshot5.jpeg)

### 📸 Screenshot 6

![ActionSync Screenshot 6](screenshots/screenshot6.jpeg)

### 📸 Screenshot 7

![ActionSync Screenshot 7](screenshots/screenshot7.jpeg)

---

## 11. 🎬 Demo Videos

Watch the ActionSync demonstrations in the following order:

### 1. Before ActionSync

[▶️ Watch Before ActionSync](https://drive.google.com/file/d/10UBH7ml53AM_t4Fplsg4O5yBAaHbHIHl/view?usp=sharing)

### 2. After ActionSync

[▶️ Watch After ActionSync](https://drive.google.com/file/d/15VrfYHC0_IRii4HR8owza-AWDmYTNUPq/view?usp=sharing)

### 3. Final Demo Video

[▶️ Watch Final Demo Video](https://drive.google.com/file/d/1NDk3sWj5unZ6IrtV0_ru4qQFMdKTkGvZ/view?usp=sharing)

---

## 12. 💻 Source Code

The ActionSync source code and project archives are available in the repository.

### 📂 Source Code Folder

- [🚀 ActionSync Gemini Work](source-code/ActionSync-Gemini-Work/)

### 📦 Source Code Archives

| Archive | Description |
|---|---|
| 📁 [Meeting Analysis Extract](source-code/MeetingAnalysisExtract-f9b0a305-f73e-467a-878b-2570c29c58e5.zip) | Meeting analysis source code archive. |
| 📁 [Meeting Platform API – Generate Analysis Function](source-code/MeetingPlatform-Api-GenerateAnalysisFunctionF8277E-E7f8zAuKXy0j-8fa4baa7-4d5e-4bb8-a73f-0ed76dce56ee.zip) | API and analysis function source code archive. |

### 📥 Access

Click a folder or archive name above to browse or download the corresponding project files.

---

## 13. 👥 Team and Responsibilities

The project was developed by a team of four members as part of the Digital Egypt Pioneers Initiative (DEPI), Round 5.

| Team Member | Responsibility |
|---|---|
| Rawda Abokhalil | Requirements, task and hours tracking, risks, and final report. |
| Belal Ahmed | AI extraction, prompt, and quote verification. |
| Fares Sameh | AWS setup, deployment, audio, and Transcribe. |
| Islam Essam | Application frontend and review screen. |

### Task Areas

| Task Area | Owner |
|---|---|
| Requirements and proposal | Rawda |
| Prompt and extraction logic | Belal |
| Quote verification | Belal |
| AWS setup | Fares |
| Audio and Transcribe | Fares |
| Migration to Gemini API | Belal and Fares |
| Frontend and review screen | Islam |
| Testing | Team |
| Documentation and presentation | Rawda |

### 📅 Project Timeline

| Week | Planned Focus |
|---|---|
| 1 | Requirements and proposal; model access and frontend hosting. |
| 2 | Extraction prompt, quote check, and review flow. |
| 3 | AWS setup: bucket, Lambda, and API Gateway. |
| 4 | Audio path: Transcribe, EventBridge trigger, and stored analysis. |
| 5 | Migration to Gemini API and asynchronous pipeline. |
| 6 | Testing, documentation, and presentation. |

---

## 14. ⚠️ Challenges and Solutions

### 14.1 Amazon Bedrock Model Access

**Challenge:**

The first design used Amazon Bedrock with the Nova 2 Lite model.

The extraction Lambda ran, but its Converse operation was refused with a `ValidationException` and the message:

`Operation not allowed`

The team checked account verification, requested model access, checked the Lambda role, and reran the test.

Model access could not be obtained on the team's AWS account.

**Solution:**

The team moved extraction to the Google Gemini API using `gemini-3.5-flash-lite`.

### 14.2 Long-Running AI Requests

**Challenge:**

An external model API call can take longer than a browser request should wait.

The earlier synchronous `POST /extract` design was fragile because the browser could give up while Lambda continued running.

**Solution:**

The pipeline was rebuilt asynchronously:

- Browser uploads the recording to S3.
- Transcribe writes the transcript.
- EventBridge triggers Lambda.
- Lambda writes the analysis to S3.
- Frontend retrieves the result using `GET /api/meetings/{id}/analysis`.

### 14.3 Audio Input Added to the Scope

**Challenge:**

Supporting audio added storage, transcription, event triggering, account-plan, and language-support requirements.

**Solution:**

The team created a private S3 bucket with public access blocked and configured CORS. Transcripts were written to a dedicated prefix watched by the trigger. Written transcript input remained available as an alternative.

### 14.4 Short Timeline and Fixed Hours Budget

**Challenge:**

The team had six weeks and 120 planned team hours, including both working code and project documentation.

**Solution:**

The team kept the API to one read route, built the quote check and review flow around saved model outputs, and tracked the work centrally.

### 14.5 Working Across One Shared AWS Account

**Challenge:**

AWS resources were hosted in one team member's account, so other members depended on shared screenshots and error messages to inspect deployed resources and debug issues.

**Solution:**

AWS work remained with the account owner, while console screenshots and logs were shared for debugging.

---

## 15. Remaining Limitations

The project documentation identifies the following limitations:

- The completed run used one sample recording, not a real team meeting.
- Extraction quality has not been measured on real meetings.
- Transcription errors can affect quotes and extracted items.
- A verbatim quote check does not guarantee that the item's type or meaning is correct.
- Relative dates are not automatically resolved.
- The system depends on an external provider's availability, rate limits, and model versions.
- Transcripts are processed by a third party.
- Speaker attribution depends on Amazon Transcribe output.
- Security hardening of the read endpoint is limited to the token sent by the frontend and the API CORS rule.
- The model name is fixed in configuration, so provider-side model changes require a deployment.

---

## 16. 🚀 Future Work

The project documentation identifies the following potential improvements:

- Measure extraction quality on a larger set of real meetings with a labelled answer key.
- Add a fallback provider.
- Show per-meeting processing status in the frontend.
- Add optional date-resolution suggestions that are never treated as facts.
- Improve speaker labels and owner suggestions, subject to reviewer confirmation.
- Add per-user history, sharing, and retention controls.
- Support export to task tools and calendars after review.
- Support more languages, including Arabic meetings.

---

## 17. 📚 Project Resources

| Resource | Link |
|---|---|
| 📄 Project Documentation | [ActionSync Documentation](documentation/ActionSync_Documentation.pdf) |
| 📊 Project Presentation | [ActionSync Presentation](presentation/ActionSync_Presentation.pptx) |
| 🖼️ Project Infographic | [ActionSync Infographic](infographic/Infographic.jpeg) |
| 🔄 Backend Workflow | [Backend Workflow](screenshots/Backend%20Workflow.jpeg) |
| 💻 Source Code | [Source Code Folder](source-code/) |
| 🎬 Demo Videos | [Before ActionSync](https://drive.google.com/file/d/10UBH7ml53AM_t4Fplsg4O5yBAaHbHIHl/view?usp=sharing) · [After ActionSync](https://drive.google.com/file/d/15VrfYHC0_IRii4HR8owza-AWDmYTNUPq/view?usp=sharing) · [Final Demo](https://drive.google.com/file/d/1NDk3sWj5unZ6IrtV0_ru4qQFMdKTkGvZ/view?usp=sharing) |

---

## ⭐ Conclusion

ActionSync addresses a common problem: meeting decisions, tasks, and questions can be lost or remembered differently after a meeting.

The project builds a serverless pipeline on AWS that transforms a recording into stored meeting analysis through Amazon Transcribe, Google Gemini API, quote verification, Amazon Comprehend analytics, and a human review step.

Its central idea is restraint:

- Every item carries a quote checked against the transcript.
- A missing owner stays blank.
- "Thursday" stays "Thursday".
- Tentative statements become open questions.

**ActionSync — From Meeting Recording to Reviewed Action.**

Developed as part of the Digital Egypt Pioneers Initiative (DEPI), Round 5.
