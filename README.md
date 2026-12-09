# 🚀 ActionSync
### AI-Powered Meeting Intelligence Platform

**From meeting recordings to reviewed decisions, action items, and open questions.**

![DEPI Project](https://img.shields.io/badge/DEPI-Graduation%20Project-6C63FF?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-2.0-blue?style=for-the-badge)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange?style=for-the-badge&logo=amazonaws)
![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini)

---

## 📌 Table of Contents

- [🌟 Overview](#-overview)
- [⚠️ The Problem](#️-the-problem)
- [💡 Our Solution](#-our-solution)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#️-system-architecture)
- [⚙️ How It Works](#️-how-it-works)
- [🛠️ Technology Stack](#️-technology-stack)
- [🛡️ The Trust Principle](#️-the-trust-principle-do-not-invent)
- [🖥️ Screenshots](#️-screenshots)
- [🔧 Backend Workflow](#-backend-workflow)
- [🎬 Demo Videos](#-demo-videos)
- [🧪 Testing and Validation](#-testing-and-validation)
- [🚧 Challenges and Solutions](#-challenges-and-solutions)
- [📁 Project Structure](#-project-structure)
- [👥 Team Members](#-team-members)
- [🔮 Future Enhancements](#-future-enhancements)
- [⚖️ Limitations](#️-limitations)
- [📚 Documentation](#-documentation)

---

## 🌟 Overview

**ActionSync** is an AI-powered web application designed to transform meeting recordings and written transcripts into structured, reviewable meeting intelligence.

It helps teams capture what happened during a meeting, identify what was agreed upon, understand who is responsible for each task, and keep track of questions that remain unresolved.

Using **Amazon Web Services (AWS)**, **Amazon Transcribe**, **Google Gemini API**, and **Amazon Comprehend**, ActionSync processes meeting content through an asynchronous serverless pipeline and presents the results through an interactive web interface.

The platform extracts:

- 📝 Meeting summaries
- 🎯 Important decisions
- ✅ Action items
- ❓ Open questions
- 🔑 Key phrases
- 👥 Named entities
- 💬 Meeting sentiment

Every extracted item carries an evidence quote from the original transcript, allowing users to review the information before exporting it.

---

## ⚠️ The Problem

Meetings often generate important decisions and tasks, but the information can easily become scattered or forgotten.

Common challenges include:

- Important decisions getting lost after meetings.
- Unclear task ownership and deadlines.
- Incomplete or inconsistent manual meeting notes.
- Difficulty identifying unresolved questions.
- AI-generated summaries that may introduce information that was never mentioned.

ActionSync addresses these challenges by turning meeting content into structured information that can be checked against its original source.

---

## 💡 Our Solution

ActionSync provides an automated workflow that converts meeting recordings or written transcripts into organized meeting insights.

Instead of relying only on a generated summary, the platform combines:

- AI-powered information extraction.
- Evidence verification against the original transcript.
- Meeting analytics.
- Human review before exporting results.

**Our goal is simple:**

Make meeting outcomes easier to understand, verify, review, and act upon.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎙️ Audio Upload | Upload meeting recordings through the web application. |
| 📄 Transcript Input | Submit an existing written transcript for analysis. |
| 🗣️ Speech-to-Text | Convert uploaded recordings into text using Amazon Transcribe. |
| 🧠 AI Meeting Analysis | Generate structured meeting insights using Google Gemini. |
| 🎯 Decision Extraction | Identify important decisions made during the meeting. |
| ✅ Action Item Extraction | Extract tasks, owners, and due values when explicitly stated. |
| ❓ Open Questions | Identify unresolved or tentative discussion points. |
| 🔍 Evidence Verification | Verify extracted quotes against the original transcript. |
| 📊 Meeting Analytics | Analyze key phrases, entities, and sentiment using Amazon Comprehend. |
| 👤 Human Review | Approve, edit, reject, or flag extracted items. |
| 📤 Data Export | Export reviewed results in JSON and CSV formats. |
| 🔐 Authentication | Provide sign-in through Amazon Cognito. |
| ☁️ Serverless Processing | Process meeting analysis asynchronously using AWS services. |

---

## 🏗️ System Architecture

ActionSync follows a **serverless and asynchronous architecture** deployed on AWS in the `us-east-1` region, with Google Gemini API as an external AI provider.

### Architecture Diagram

```mermaid
flowchart TD
    A["🎙️ User uploads meeting audio"] --> B["Amazon S3 - uploads/"]
    B --> C["Amazon Transcribe"]
    C --> D["Amazon S3 - transcribe-output/"]
    D --> E["Amazon EventBridge"]
    E --> F["AWS Lambda - Analysis Function"]

    F --> G["Google Gemini API"]
    F --> H["Amazon Comprehend"]

    G --> I["Structured Meeting Analysis"]
    H --> I

    I --> J["Amazon S3 - meeting-analysis/"]

    J --> K["Amazon API Gateway"]
    L["Amazon DynamoDB - Meeting Records"] --> K
    M["Amazon Cognito - Authentication"] --> N["ActionSync Frontend"]

    K --> N
    N --> O["📊 Meeting Insights and Review"]
    O --> P["📤 JSON / CSV Export"]
```

### Main Architecture Components

| Component | Responsibility |
|---|---|
| Amazon S3 | Stores uploaded audio, transcription output, and meeting analysis. |
| Amazon Transcribe | Converts audio recordings into text. |
| Amazon EventBridge | Detects completed transcription output and triggers analysis. |
| AWS Lambda | Coordinates AI analysis, quote verification, and storage. |
| Google Gemini API | Generates meeting summaries, decisions, action items, and open questions. |
| Amazon Comprehend | Extracts key phrases, entities, and sentiment analytics. |
| Amazon API Gateway | Provides the API endpoint used to retrieve stored analysis. |
| Amazon DynamoDB | Stores meeting records. |
| Amazon Cognito | Provides user sign-in and authentication. |

---

## ⚙️ How It Works

The ActionSync workflow consists of the following stages:

### 1. 🎙️ Meeting Upload

The user uploads a meeting recording through the frontend.

The audio file is stored in Amazon S3 under:

```text
/uploads/
```

The application also supports a written transcript input path.

### 2. 🗣️ Audio Transcription

Amazon Transcribe processes the uploaded recording and converts speech into text.

The resulting transcript is stored in:

```text
/transcribe-output/
```

### 3. ⚡ Automatic Event Trigger

Amazon EventBridge detects the completed transcription output and triggers the AWS Lambda analysis function.

This allows the analysis process to run independently of the browser request.

### 4. 🧠 AI-Powered Analysis

The Lambda function reads the transcript and sends it to the analysis services.

**Google Gemini API:**

- Meeting summary
- Important decisions
- Action items
- Open questions

**Amazon Comprehend:**

- Key phrases
- Named entities
- Sentiment analysis

The Gemini model documented for this version is:

```text
gemini-3.5-flash-lite
```

### 5. 🔍 Evidence Verification

The analysis function checks that each extracted item's evidence quote exists verbatim in the original transcript.

Items whose quotes cannot be verified are not accepted as valid.

Missing owners and due dates remain blank rather than being invented.

### 6. 💾 Analysis Storage

The structured analysis is stored in Amazon S3 under:

```text
/meeting-analysis/
```

### 7. 🌐 Retrieving Meeting Insights

The frontend retrieves the stored analysis through Amazon API Gateway using:

```http
GET /api/meetings/{id}/analysis
```

The application also reads meeting records from Amazon DynamoDB.

### 8. 👤 Human Review

Users can review every extracted item and choose one of four actions:

- Approve
- Edit
- Reject
- Flag

### 9. 📤 Export

Users can export reviewed results in:

- JSON
- CSV

---

## 🛠️ Technology Stack

### ☁️ Cloud Infrastructure

- **Amazon Web Services (AWS)**
- Amazon S3
- AWS Lambda
- Amazon EventBridge
- Amazon API Gateway
- Amazon DynamoDB
- Amazon Cognito

### 🤖 Artificial Intelligence and Machine Learning

- Google Gemini API
- Gemini `gemini-3.5-flash-lite`
- Amazon Transcribe
- Amazon Comprehend

### 🔄 Processing and Integration

- Asynchronous event-driven processing
- REST API
- Structured JSON analysis
- Verbatim evidence verification

---

## 🛡️ The Trust Principle: Do Not Invent

One of ActionSync's most important design principles is:

**AI should extract what was actually said, not create information that sounds reasonable.**

To support this principle, the system applies several safeguards:

1. Every extracted item includes an evidence quote.
2. The quote is checked against the original transcript in code.
3. Missing owners remain unassigned.
4. Missing due dates remain empty.
5. Relative date expressions such as "Thursday" are kept as written.
6. Tentative statements are classified as open questions rather than confirmed decisions.
7. Human review is required before exporting reviewed results.

This approach makes the analysis more transparent and easier to verify.

---

## 🖥️ Screenshots

Explore the ActionSync user interface and its main application screens.

### Application Screenshots

**Screenshot 1**

![ActionSync Screenshot 1](screenshots/screenshot1.jpeg)

**Screenshot 2**

![ActionSync Screenshot 2](screenshots/screenshot2.jpeg)

**Screenshot 3**

![ActionSync Screenshot 3](screenshots/screenshot3.jpeg)

**Screenshot 4**

![ActionSync Screenshot 4](screenshots/screenshot4.jpeg)

**Screenshot 5**

![ActionSync Screenshot 5](screenshots/screenshot5.jpeg)

**Screenshot 6**

![ActionSync Screenshot 6](screenshots/screenshot6.jpeg)

**Screenshot 7**

![ActionSync Screenshot 7](screenshots/screenshot7.jpeg)

---

## 🔧 Backend Workflow

The following diagram illustrates the backend workflow and the interaction between the major processing components.

![ActionSync Backend Workflow](screenshots/Backend%20Workflow.jpeg)

---

## 🎨 Project Infographic

An overview of the ActionSync platform, its main features, and workflow.

![ActionSync Infographic](infographic/Infographic.jpeg)

---

## 🎬 Demo Videos

Watch the project demonstrations:

| Demo | Description |
|---|---|
| 🎬 Before ActionSync | Demonstration of the initial meeting experience before using ActionSync. |
| 🚀 After ActionSync | Demonstration of the experience after using the ActionSync platform. |
| ▶️ Final Demo Video | Final project demonstration. |

### Video Files

- [🎬 Before ActionSync](demo-videos/Before%20ActionSync.mp4)
- [🚀 After ActionSync](demo-videos/After%20ActionSync.mp4)
- [▶️ Final Demo Video](demo-videos/Final%20Demo%20Video.mp4)

---

## 🧪 Testing and Validation

The project documentation defines functional testing scenarios covering the main requirements and workflow.

### Testing Scenarios

| Test | Scenario |
|---|---|
| T1 | Extract a meeting summary from a transcript. |
| T2 | Extract an action item with a named owner. |
| T3 | Keep a missing owner or due date empty. |
| T4 | Classify tentative statements as open questions. |
| T5 | Preserve a relative date as originally stated. |
| T6 | Reject or flag an item whose quote cannot be verified. |
| T7 | Verify Approve, Edit, Reject, and Flag review actions. |
| T8 | Verify JSON and CSV exports contain reviewed items only. |
| T9 | Upload a recording to S3 and start the transcription workflow. |
| T10 | Trigger the analysis Lambda after transcription completes. |
| T11 | Retrieve stored analysis through the API endpoint. |

### One Completed End-to-End Run

The documentation records one completed end-to-end run using:

- **Recording:** `sample_board-meeting-sample.mp3`
- **Date:** December 8, 2026
- **Duration:** 6 minutes and 20 seconds
- **Speakers:** 5
- **Status:** Completed
- **Key phrases:** 30
- **Entities:** 40

The run demonstrated the audio-to-analysis workflow, meeting insights, action items with evidence quotes, analytics, and speaker-labelled transcript.

**Testing note:** This documented run used a sample recording. It is not a measured accuracy benchmark or proof that every test scenario passed. The documentation explicitly identifies further testing on real team meetings as remaining work.

---

## 🚧 Challenges and Solutions

During development, the team faced several technical and project-management challenges.

### 1. Amazon Bedrock Model Access

**Challenge:**

The initial implementation used Amazon Bedrock with the Nova 2 Lite model. However, model invocation was refused with a `ValidationException` and the message `Operation not allowed`.

**Solution:**

The team migrated the extraction step to the Google Gemini API using `gemini-3.5-flash-lite`.

### 2. Long-Running AI Requests

**Challenge:**

An external AI model call can take longer than a browser request should wait.

**Solution:**

The pipeline was rebuilt around asynchronous processing through Amazon S3 and EventBridge, allowing the frontend to retrieve the completed analysis later.

### 3. Trustworthiness of AI Output

**Challenge:**

AI-generated content may contain unsupported names, dates, or paraphrased evidence.

**Solution:**

The team implemented quote verification in code and retained a human review stage.

### 4. Adding Audio Processing

**Challenge:**

Supporting audio recordings introduced additional storage, transcription, and event-triggering requirements.

**Solution:**

Amazon S3, Amazon Transcribe, and EventBridge were integrated into the workflow, while written transcript input remained available as a fallback.

### 5. Limited Development Time

**Challenge:**

The project had a six-week schedule and a planned budget of 120 team hours.

**Solution:**

The team divided responsibilities across requirements, AI extraction, AWS deployment, frontend development, testing, and documentation.

### 6. Working Across One Shared AWS Account

**Challenge:**

AWS resources were hosted in one team member's account, limiting who could directly inspect and modify them.

**Solution:**

AWS work was handled by the account owner, while screenshots and logs were shared to support debugging and collaboration.

---

## 📁 Project Structure

The repository is organized into the following main directories:

```text
ActionSync/
│
├── source-code/
│   ├── MeetingAnalysisExtract-f9b0a305-f73e-467a-878b-2570c29c58e5.zip
│   └── MeetingPlatform-Api-GenerateAnalysisFunctionF8277E-E7f8zAuKXy0j-8fa4baa7-4d5e-4bb8-a73f-0ed76dce56ee.zip
│
├── documentation/
│   └── ActionSync_Documentation.pdf
│
├── presentation/
│   └── ActionSync_Presentation.pptx
│
├── infographic/
│   └── Infographic.jpeg
│
├── screenshots/
│   ├── Backend Workflow.jpeg
│   ├── screenshot1.jpeg
│   ├── screenshot2.jpeg
│   ├── screenshot3.jpeg
│   ├── screenshot4.jpeg
│   ├── screenshot5.jpeg
│   ├── screenshot6.jpeg
│   └── screenshot7.jpeg
│
├── demo-videos/
│   ├── Before ActionSync.mp4
│   ├── After ActionSync.mp4
│   └── Final Demo Video.mp4
│
├── ActionSync-Gemini-Work/
├── actionsync-Frontend-Demo/
├── sample-genai-meeting-analysis-main/
│
└── README.md
```

---

## 👥 Team Members

Developed as a graduation project for the **Digital Egypt Pioneers Initiative (DEPI), Round 5**, under the AWS Machine Learning track.

| Team Member | Main Responsibility |
|---|---|
| Rawda Abokhalil | Requirements, project tracking, risks, and documentation |
| Belal Ahmed | AI extraction, prompt engineering, and quote verification |
| Fares Sameh | AWS infrastructure, deployment, audio processing, and Transcribe |
| Islam Essam | Frontend development and review interface |

### Project Information

- **Programme:** Digital Egypt Pioneers Initiative (DEPI), Round 5
- **Course:** AWS Machine Learning
- **Institution:** Ministry of Communications and Information Technology (MCIT)
- **Group Code:** `ONL5_AIS8_S3`
- **Project Duration:** Six weeks
- **Planned Team Effort:** 120 hours
- **Version:** 2.0

---

## 🔮 Future Enhancements

Potential improvements identified in the project documentation include:

- 📈 Measure extraction quality using a larger set of real meetings with labelled answers.
- 🔁 Add a fallback AI provider.
- ⏳ Show per-meeting processing status in the frontend.
- 📅 Add optional date-resolution suggestions that require reviewer confirmation.
- 👥 Improve speaker labels and owner suggestions.
- 🔐 Introduce per-user history, sharing, and retention controls.
- 🔗 Integrate with external task-management tools and calendars after review.
- 🌍 Expand language support, including Arabic meetings.

---

## ⚖️ Limitations

The current documented version has several known limitations:

- The completed run uses a sample recording, not a real team meeting.
- No measured AI extraction accuracy is claimed.
- Transcription errors may affect downstream analysis.
- A verified quote proves that the quote exists, but does not guarantee that its classification or interpretation is correct.
- Relative dates are not automatically resolved.
- The system depends on the availability and rate limits of the external Gemini API.
- Meeting transcripts are processed by Google through the Gemini API.
- Speaker attribution depends on the output provided by Amazon Transcribe.
- Security hardening of the read endpoint is limited as described in the project documentation.
- The model name is fixed in the Lambda configuration rather than selected by the user.

---

## 📚 Documentation

Additional project resources are available in this repository:

- 📄 [Project Documentation](documentation/ActionSync_Documentation.pdf)
- 📊 [Project Presentation](presentation/ActionSync_Presentation.pptx)
- 🎨 [Project Infographic](infographic/Infographic.jpeg)
- 💻 [Source Code Archives](source-code/)

---

## ⭐ Project Vision

**ActionSync is more than a meeting summarizer.**

It is designed to help teams turn conversations into clear, reviewable outcomes while keeping every extracted decision and task connected to what was actually said.

**Less forgotten information. More accountable decisions. Better team collaboration.**

---

### 🚀 ActionSync — Turn Every Meeting Into Action.

Built with ☁️ AWS, 🤖 AI, and 💡 Innovation.
