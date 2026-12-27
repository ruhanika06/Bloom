# Bloom — Grow a Little Every Day

> A personalized academic, career development, productivity, and personal growth workspace designed for engineering students.

![Version](https://img.shields.io/badge/Version-1.0.0-849B80)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Integrated-FFCA28?logo=firebase&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-Supported-5A0FC8)
![AI](https://img.shields.io/badge/AI-Optional-412991)
![Status](https://img.shields.io/badge/Status-Release%20Candidate-blue)

---

## Table of Contents

- [About the Project](#about-the-project)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Academic Subjects](#academic-subjects)
- [Career Development Roadmaps](#career-development-roadmaps)
- [Bloom AI Mentor](#bloom-ai-mentor)
- [Design Philosophy](#design-philosophy)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Firebase Configuration](#firebase-configuration)
- [Optional AI Configuration](#optional-ai-configuration)
- [Offline Functionality](#offline-functionality)
- [Deployment](#deployment)
- [Security and Privacy](#security-and-privacy)
- [Testing](#testing)
- [Current Limitations](#current-limitations)
- [Future Enhancements](#future-enhancements)
- [Version History](#version-history)
- [Contributing](#contributing)
- [Author](#author)
- [Acknowledgements](#acknowledgements)

---

## About the Project

**Bloom** is an all-in-one personal productivity and learning management web application designed to help engineering students organize their academic responsibilities, develop technical skills, prepare for placements, manage projects, and maintain consistent personal growth.

Unlike traditional task management applications that primarily focus on to-do lists, Bloom combines academic syllabus tracking, structured career development roadmaps, intelligent study planning, revision management, project tracking, productivity analytics, and optional AI-powered learning assistance within a single unified platform.

The application follows a calm, minimal, and personalized design philosophy, encouraging sustainable productivity rather than overwhelming users with unrealistic goals.

Bloom is designed to function independently of paid AI services. Its core features remain accessible without an AI API key, while Firebase integration enables account-based cloud storage and synchronization across devices.

---

## Problem Statement

Engineering students are often required to manage multiple responsibilities simultaneously, including:

- Academic coursework and examinations.
- Laboratory assignments and submissions.
- Data Structures and Algorithms preparation.
- Technical skill development.
- Personal and academic projects.
- Internship and placement preparation.
- Daily productivity and time management.
- Revision and long-term knowledge retention.
- Personal habits and well-being.

Managing these activities through separate applications, spreadsheets, notebooks, and online platforms creates fragmented workflows and makes it difficult to evaluate overall progress.

Traditional productivity applications also lack engineering-specific learning roadmaps, detailed academic syllabus tracking, and integrated career preparation tools.

Bloom addresses this problem by providing a centralized, customizable, and progress-oriented workspace that connects academic learning, technical development, career preparation, and personal productivity.

---

## Project Objectives

- Centralize academic and career-related activities within a single platform.
- Provide structured, topic-level syllabus tracking.
- Track theoretical understanding, practical preparation, revision, and confidence independently.
- Encourage consistent Data Structures and Algorithms practice.
- Provide organized technical learning roadmaps.
- Support realistic daily and weekly study planning.
- Improve knowledge retention through spaced revision.
- Provide meaningful analytics based on actual user activity.
- Support capstone project management and placement preparation.
- Enable secure, account-based cloud storage and synchronization.
- Provide offline access to supported features.
- Offer optional AI-powered educational assistance.
- Promote sustainable productivity and continuous personal growth.

---

## Key Features

### 1. Personalized Dashboard

The dashboard provides a centralized overview of academic progress, career development, daily responsibilities, and productivity.

Features include:

- Overall academic progress.
- Subject-wise completion indicators.
- Daily task overview.
- DSA daily targets.
- Upcoming deadlines.
- Revision reminders.
- Career development progress.
- Study activity statistics.
- Customizable dashboard widget arrangement.
- Drag-and-drop widget reordering.
- Dashboard layout persistence.
- Light and dark themes.
- Responsive layouts for desktop and mobile devices.

### 2. Advanced Academic Syllabus Tracker

Bloom provides a structured academic tracking system that organizes subjects into units, topics, and subtopics.

Instead of relying exclusively on a completed/not-completed checklist, the application tracks different aspects of preparation.

| Tracking Parameter | Description |
|---|---|
| Theory | Completion of theoretical concepts |
| Practice | Numerical and practical preparation |
| Revision | Revision status |
| PYQs | Previous-year question preparation |
| Confidence | Self-assessed understanding |
| Priority | Importance of the topic |
| Exam Category | MST or EST classification |
| Notes | Additional topic-specific information |

Users can manage syllabus topics, monitor subject-wise progress, identify weak areas, and prioritize pending work.

The academic tracker is customizable, allowing additional topics and subjects to be incorporated according to individual requirements.

### 3. Data Structures and Algorithms Tracker

A dedicated DSA workspace encourages consistent coding and technical interview preparation.

The default daily target is 90 minutes, aligned with a recommended study commitment of 60–90 minutes per day.

Features include:

- Structured DSA roadmap.
- Daily coding practice tracking.
- Study duration logging.
- Problem-solving records.
- Topic-wise progress.
- Coding consistency monitoring.
- Practice question records.
- Progress analytics.

### 4. Web Development Roadmap

A structured learning roadmap covering frontend development, backend development, databases, APIs, security, testing, and deployment.

Users can track individual skills, identify knowledge gaps, and organize their learning progress according to their existing experience.

### 5. System Design Roadmap

A dedicated workspace for learning Low-Level Design and High-Level Design concepts.

The roadmap introduces software design principles, architectural patterns, scalability, distributed systems, databases, caching, networking, and system design interview preparation.

### 6. Engineering Skills Tracker

Bloom includes additional technical learning tracks that complement academic coursework and software engineering preparation.

These include Git, Linux, SQL, operating systems, computer networks, cloud computing, DevOps, software testing, cybersecurity, and AI engineering.

### 7. Capstone Project Management

A dedicated project workspace supports the organization and monitoring of capstone project activities.

Features include:

- Project milestones.
- Task and deliverable tracking.
- Project progress records.
- Research and resource organization.
- Documentation tracking.
- Development and testing activities.
- Project-related notes and records.

The suggested milestones can be adapted to individual project requirements.

### 8. Placement Preparation

The placement workspace helps students organize internship and recruitment preparation.

Areas of preparation include:

- Technical interview preparation.
- Core computer science fundamentals.
- Coding practice.
- Aptitude preparation.
- Resume development.
- Portfolio development.
- Behavioural interview preparation.
- Company application tracking.
- Interview records and feedback.

### 9. Smart Daily Planner

Bloom provides an adaptive planning system that combines structured recommendations with manual control.

Features include:

- Daily task creation.
- Task prioritization.
- Study duration estimation.
- Suggested study targets.
- Task completion tracking.
- Pending task rescheduling.
- Academic and career task organization.
- Daily workload management.
- Deadline-based planning.

The planner is designed to help users maintain realistic schedules while allowing them to modify their priorities whenever required.

### 10. Interactive Calendar

The calendar provides a visual overview of scheduled responsibilities.

Users can organize:

- Examination dates.
- Assignment deadlines.
- Laboratory submissions.
- Study sessions.
- Project milestones.
- Revision sessions.
- Personal tasks.
- Career development activities.

### 11. Revision Centre

The revision system supports long-term knowledge retention through spaced revision scheduling.

Features include:

- Revision date tracking.
- Upcoming revision reminders.
- Identification of topics requiring attention.
- Confidence-based topic review.
- Revision completion monitoring.

### 12. SGPA and CGPA Calculator

The academic performance calculator helps students estimate their semester and cumulative academic performance.

Features include:

- Subject credit tracking.
- Subject-wise grade entry.
- SGPA calculation.
- Projected CGPA calculation.
- Assessment and marks records.

SGPA is calculated using the credit-weighted grade point formula:

```text
SGPA = Sum of (Subject Credits × Grade Points)
       ---------------------------------------
                Total Semester Credits
```

### 13. Focus Room

A distraction-free environment designed to support focused learning sessions.

Features include:

- Study timer.
- Focus session tracking.
- Study duration recording.
- Integration with productivity records.

### 14. Productivity Analytics

Bloom generates analytics using recorded user activity rather than prefilled progress statistics.

Analytics include:

- Total study duration.
- Daily and weekly study activity.
- Subject-wise progress.
- Career roadmap progress.
- DSA consistency.
- Task completion statistics.
- Study time distribution.
- Activity heatmap.
- Date-based analytics filters.
- Weekly performance summaries.

### 15. Habit Tracker

A customizable habit management workspace that encourages consistency.

Users can track habits related to:

- Daily coding practice.
- Study routines.
- Reading.
- Meditation.
- Exercise.
- Personal productivity.
- Morning and evening routines.
- Other customizable activities.

### 16. Personal Growth Workspace

Optional personal growth features help users maintain a balance between academic responsibilities and personal well-being.

Features include:

- Sleep tracking.
- Mood tracking.
- Energy tracking.
- Personal reflections.
- Wellness records.
- Custom personal goals.

Personal growth modules can be enabled or disabled according to user preferences.

### 17. Personal Journal

A dedicated space for recording personal thoughts, daily reflections, accomplishments, challenges, and learning experiences.

### 18. Resource Management

A centralized resource library for organizing learning materials.

Users can maintain references to:

- Lecture notes.
- Online courses.
- Documentation.
- Educational videos.
- Research papers.
- Question papers.
- Technical resources.
- Useful websites.

### 19. Weekly Reset

The Weekly Reset feature provides a summary of recorded activity and helps users identify priorities for the upcoming week.

The review includes:

- Total weekly study hours.
- Productive days.
- DSA goal completion.
- Task completion rate.
- Pending revisions.
- Weak academic topics.
- Suggested learning priorities.

This feature works without requiring an AI API key.

### 20. Cloud Synchronization

Firebase integration provides account-based cloud storage for personal workspace data.

Features include:

- Email and password authentication.
- Google sign-in.
- Email verification.
- Password reset.
- Cloud Firestore integration.
- Automatic cloud synchronization.
- Manual cloud upload and download.
- Synchronization after reconnecting to the internet.
- Cloud conflict detection.
- User-specific database access rules.

Cloud features require Firebase configuration.

### 21. Data Backup and Restore

Users can export their workspace data in JSON format and restore it when required.

This provides additional protection against accidental data loss and simplifies migration between application versions or devices.

---

## Academic Subjects

Bloom comes with eight preconfigured engineering subjects.

| Course Code | Subject | Credits |
|---|---|---:|
| UCS701 | Theory of Computation | 3.5 |
| UMA071 | Numerical Optimization | 4.0 |
| UTA025 | Innovation and Entrepreneurship | 3.0 |
| UCS797 | Capstone Project | 8.0 |
| UCS654 | Predictive Analytics Using Statistics | 3.0 |
| UCS761 | Deep Learning | 3.0 |
| To be updated | Domain Specific Applications for Engineering Graduates | TBD |
| To be updated | Campus 2 Corporate | TBD |

**Total confirmed credits: 24.5**

The first six subjects are organized using the supplied university syllabus. Capstone activities are represented through suggested project milestones.

The remaining two subjects contain editable placeholders until their detailed syllabi are available.

### Theory of Computation

- Alphabets and languages.
- Regular expressions.
- Finite automata.
- Deterministic and non-deterministic finite automata.
- Regular grammar.
- Thompson's construction.
- Subset construction algorithm.
- DFA minimization.
- Moore and Mealy machines.
- Properties of regular languages.
- Pumping lemma.
- Context-free grammar.
- Derivation trees and ambiguity.
- Chomsky and Greibach normal forms.
- CKY algorithm.
- Pushdown automata.
- Turing machines.
- Chomsky hierarchy.
- Post correspondence problem.
- Halting problem.
- Decidability.

### Numerical Optimization

- Introduction to optimization.
- Linear and nonlinear optimization.
- Constrained and unconstrained optimization.
- Linear programming.
- Basic feasible solutions.
- Simplex method.
- Duality.
- Integer linear programming.
- Branch and bound method.
- Definiteness of matrices.
- Convex functions.
- Quadratic functions.
- Least squares approximation.
- Steepest descent method.
- Conjugate gradient method.
- Newton and Quasi-Newton methods.
- Fletcher-Reeves method.
- Davidon-Fletcher-Powell method.
- KKT conditions.
- Frank-Wolfe method.
- Gradient projection.
- Penalty and barrier functions.
- Support vector machine optimization.

### Innovation and Entrepreneurship

- Entrepreneurial characteristics.
- Entrepreneurial opportunities.
- Opportunity identification.
- Entrepreneurial ecosystems.
- Ideation and innovation.
- Decision-making approaches.
- Effectuation and causation.
- Business models.
- Value propositions.
- Business Model Canvas.
- Lean startups.
- Business pitching.
- Organizational structures.
- Entrepreneurial finance.
- Venture financing.

### Predictive Analytics Using Statistics

- Probability and conditional probability.
- Random variables.
- Probability distributions.
- Statistical independence.
- Variance and covariance.
- Correlation.
- Bayes' theorem.
- Central limit theorem.
- Sampling distributions.
- Parameter estimation.
- Hypothesis testing.
- ANOVA.
- Regression models.
- Maximum likelihood estimation.
- Bias and variance.
- Overfitting and underfitting.
- Neural networks.
- Regularization.
- Parameter optimization.
- Autoencoders.
- Generative networks.
- Transformers.

### Deep Learning

- Artificial neural networks.
- Single-layer and multilayer perceptrons.
- Learning algorithms.
- Gradient descent.
- Momentum-based optimization.
- Activation functions.
- Backpropagation.
- Convolutional neural networks.
- Convolution and pooling.
- Dropout and batch normalization.
- CNN architectures.
- AlexNet, ZFNet, VGG, GoogLeNet, ResNet and MobileNet.
- Recurrent neural networks.
- Backpropagation through time.
- Vanishing and exploding gradients.
- GRU and LSTM.
- Attention mechanisms.
- Transformers.
- Autoencoders.
- Variational autoencoders.
- Generative adversarial networks.
- TensorFlow and Keras laboratory work.

---

## Career Development Roadmaps

### Data Structures and Algorithms

The DSA roadmap covers the following learning areas:

| Phase | Topics |
|---|---|
| 1 | Time and Space Complexity |
| 2 | Arrays and Strings |
| 3 | Searching and Sorting |
| 4 | Hashing |
| 5 | Two Pointers and Sliding Window |
| 6 | Linked Lists |
| 7 | Stacks and Queues |
| 8 | Recursion and Backtracking |
| 9 | Trees and Binary Search Trees |
| 10 | Heaps and Priority Queues |
| 11 | Greedy Algorithms |
| 12 | Graphs |
| 13 | Dynamic Programming |
| 14 | Tries |
| 15 | Bit Manipulation |
| 16 | Advanced Problem Solving |

### Web Development

The web development learning track covers:

- HTML and CSS.
- JavaScript.
- Modern JavaScript concepts.
- TypeScript.
- React.
- Next.js.
- Node.js.
- Express.js.
- Spring Boot.
- REST APIs.
- HTTP fundamentals.
- SQL and NoSQL databases.
- Authentication and authorization.
- Application security.
- Software testing.
- Deployment.
- Logging and monitoring.

### System Design

#### Low-Level Design

- Object-oriented programming.
- SOLID principles.
- DRY and KISS principles.
- Design patterns.
- UML diagrams.
- Class and sequence diagrams.
- Object-oriented system design.

#### High-Level Design

- Scalability.
- Availability.
- Reliability.
- Load balancing.
- Caching.
- Database replication.
- Database sharding.
- Database indexing.
- Monolithic architecture.
- Microservices architecture.
- Distributed systems.
- CAP theorem.
- Message queues.
- Content delivery networks.
- Rate limiting.
- Object storage.

### Essential Engineering Skills

| Skill | Learning Areas |
|---|---|
| Git and GitHub | Version control, branching, merging, pull requests |
| Linux | Terminal, permissions, processes, SSH |
| SQL | Joins, subqueries, CTEs, window functions |
| DBMS | Normalization, transactions, indexing, ACID |
| Operating Systems | Processes, threads, memory, deadlocks |
| Computer Networks | OSI, TCP/IP, DNS, HTTP |
| Cloud Computing | AWS, EC2, S3, Lambda, IAM |
| Docker | Containers, images, volumes, Docker Compose |
| CI/CD | Automated testing and deployment |
| Software Testing | Unit, integration and end-to-end testing |
| Cybersecurity | Secure coding and application security |
| AI Engineering | LLMs, embeddings, RAG and vector databases |
| Kubernetes | Container orchestration fundamentals |
| Debugging | Error analysis, logging and troubleshooting |
| Communication | Documentation, presentations and interviews |

These roadmaps serve as customizable learning guides rather than mandatory academic requirements.

---

## Bloom AI Mentor

Bloom includes an optional AI-powered learning assistant integrated through the OpenAI API.

The AI module is designed to complement the existing tracking system without making the application's core functionality dependent on external AI services.

| Feature | Description |
|---|---|
| AI Study Assistant | Explains academic and technical concepts |
| AI Quiz Generator | Generates practice questions and answers |
| AI Syllabus Extractor | Extracts syllabus topics from supported images and PDFs |
| AI Career Mentor | Suggests technical learning priorities |
| AI Interview Assistant | Generates interview questions and evaluation guidance |
| AI Study Planner | Suggests personalized study schedules |
| Natural Language Tasks | Converts written instructions into editable tasks |
| AI Weekly Review | Analyses selected productivity summaries |

### Supported Syllabus Attachments

- PNG images.
- JPEG images.
- WebP images.
- PDF documents.

The maximum supported attachment size is 5 MB.

Extracted syllabus topics can be reviewed before being imported into the academic tracker.

AI-generated content should always be reviewed for accuracy before being used or imported.

### AI Independence

The following features do not require an AI API key:

- Academic syllabus tracking.
- Career development roadmaps.
- DSA tracking.
- Daily planning.
- Calendar.
- Revision scheduling.
- Productivity analytics.
- Weekly Reset.
- Habit tracking.
- Personal journal.
- Firebase synchronization.
- Data backup and restore.

AI functionality is entirely optional.

---

## Design Philosophy

Bloom follows a hybrid design approach combining:

- Minimal, content-focused interfaces.
- Premium productivity dashboards.
- Personal and aesthetic study planning.
- Calm and distraction-free layouts.
- Consistent visual hierarchy.
- Responsive design.
- Minimal iconography.
- Modular functionality.

The application promotes gentle productivity, sustainable learning habits, and progress at an individual pace.

### Colour Palette

| Colour | Hex Code | Usage |
|---|---|---|
| Warm Ivory | `#F8F7F2` | Main background |
| Soft Sage | `#DCE5D8` | Secondary backgrounds |
| Muted Sage | `#849B80` | Primary accents |
| Forest Green | `#34483B` | Headings and navigation |
| Warm White | `#FFFFFF` | Content panels |
| Muted Terracotta | `#C98C7C` | Alerts and overdue tasks |
| Soft Gold | `#D5BC83` | Priorities and deadlines |

### Design Principles

- Functionality before decoration.
- Minimal visual clutter.
- Customizable user experience.
- Meaningful progress indicators.
- Sustainable productivity.
- Consistent and accessible navigation.
- User control over optional modules.

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript ES6+ | Application logic and interactivity |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Local application server |
| Node.js HTTP Module | HTTP request handling |
| Node.js File System Module | Serving application assets |
| Fetch API | Communication with external services |

### Database and Authentication

| Technology | Purpose |
|---|---|
| Firebase Authentication | User registration and login |
| Cloud Firestore | Cloud-based workspace storage |
| Firebase Web SDK | Client-side Firebase integration |
| Firestore Security Rules | User-specific database access control |

### Offline Storage

| Technology | Purpose |
|---|---|
| localStorage | Browser-based data persistence |
| Service Workers | Offline application asset caching |
| Web App Manifest | Progressive Web App configuration |
| JSON | Data export and restore |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| OpenAI API | Optional AI-powered assistance |
| OpenAI Responses API | Text and supported attachment processing |

### Deployment and Development Tools

| Technology | Purpose |
|---|---|
| Firebase Hosting | Static frontend deployment |
| Firebase CLI | Hosting and security rules deployment |
| Git | Version control |
| GitHub | Source code management |
| VS Code | Development environment |

Bloom uses vanilla JavaScript and native Node.js modules to minimize dependencies and simplify local execution.

No external npm dependencies are required for the core local application.

---

## System Architecture

Bloom follows a client-oriented architecture with optional cloud services and a local AI backend.

```mermaid
flowchart TD
    U[User] --> UI[Bloom Web Application]

    UI --> AC[Academic Tracker]
    UI --> CR[Career Roadmaps]
    UI --> PL[Daily Planner]
    UI --> PG[Personal Growth]
    UI --> AN[Analytics]

    AC --> STATE[Application State]
    CR --> STATE
    PL --> STATE
    PG --> STATE
    AN --> STATE

    STATE --> LS[Browser Local Storage]
    STATE --> SYNC[Firebase Synchronization]

    SYNC --> AUTH[Firebase Authentication]
    SYNC --> DB[Cloud Firestore]

    UI --> SW[Service Worker]
    SW --> CACHE[Offline Asset Cache]

    UI --> SERVER[Local Node.js Server]
    SERVER --> AI[Optional OpenAI API]
```

### Application Data Flow

1. The user interacts with the application through the browser.
2. Application modules update the local workspace state.
3. Workspace data is persisted using browser localStorage.
4. Analytics are calculated using recorded activity.
5. When Firebase is configured and the user is authenticated, workspace data can synchronize with Cloud Firestore.
6. Offline changes remain available locally and can synchronize after connectivity is restored.
7. Conflicting cloud and local versions require user-directed resolution.
8. Optional AI requests are processed through the local Node.js server.
9. AI-generated responses are returned to the frontend for review.

---

## Project Structure

```text
Bloom/
│
├── index.html
├── style.css
├── app.js
├── data.js
├── upgrade.js
├── cloud.js
├── mentor.js
│
├── server.cjs
├── prepare.cjs
├── package.json
│
├── firebase.json
├── firestore.rules
│
├── manifest.json
├── sw.js
├── icon.svg
│
├── public/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── data.js
│   ├── upgrade.js
│   ├── cloud.js
│   ├── mentor.js
│   ├── manifest.json
│   ├── sw.js
│   └── icon.svg
│
└── README.md
```

### File Description

| File | Responsibility |
|---|---|
| `index.html` | Main application entry point |
| `style.css` | Application styling and responsive layouts |
| `app.js` | Core application logic and user interactions |
| `data.js` | Initial syllabus and learning roadmap data |
| `upgrade.js` | Additional dashboard, calendar and academic features |
| `cloud.js` | Firebase authentication and synchronization |
| `mentor.js` | AI Mentor and Weekly Reset functionality |
| `server.cjs` | Local Node.js server and optional AI endpoint |
| `prepare.cjs` | Preparation of Firebase Hosting assets |
| `package.json` | Project metadata and execution scripts |
| `firebase.json` | Firebase deployment configuration |
| `firestore.rules` | Firestore database access rules |
| `manifest.json` | Progressive Web App metadata |
| `sw.js` | Service worker and offline caching |
| `icon.svg` | Application icon |
| `public/` | Static assets prepared for Firebase Hosting |

---

## Getting Started

### Prerequisites

Ensure the following software is installed:

- Node.js version 18 or above.
- npm.
- Git.
- A modern web browser.
- VS Code or another code editor.

Firebase and OpenAI accounts are optional for local usage.

### Step 1: Clone the Repository

```bash
git clone https://github.com/ruhanika06/Bloom.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Bloom
```

### Step 3: Start the Application

```bash
npm run dev
```

The application does not require external npm dependencies for its core functionality.

### Step 4: Open the Application

Open the following URL in your browser:

```text
http://localhost:3000
```

Bloom can now be used locally.

### Available npm Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the local application server |
| `npm start` | Start the application |
| `npm test` | Run JavaScript syntax validation |
| `npm run prepare:hosting` | Prepare static Firebase Hosting assets |

### Running on a Different Port

If port 3000 is already occupied, use the following command.

#### Windows PowerShell

```powershell
$env:PORT=3001
npm run dev
```

#### macOS or Linux

```bash
PORT=3001 npm run dev
```

Then open:

```text
http://localhost:3001
```

---

## Firebase Configuration

Firebase is optional for local usage but required for account-based cloud synchronization.

### Step 1: Create a Firebase Project

1. Visit the [Firebase Console](https://console.firebase.google.com/).
2. Click Create a Project.
3. Enter a project name.
4. Complete the project creation process.

### Step 2: Register a Web Application

1. Open Project Overview.
2. Select the Web application icon.
3. Enter an application nickname.
4. Register the application.
5. Copy the Firebase Web SDK configuration.

### Step 3: Enable Authentication

Navigate to:

```text
Firebase Console → Build → Authentication
```

1. Click Get Started.
2. Open the Sign-in Method tab.
3. Enable Email/Password authentication.
4. Optionally enable Google authentication.
5. Configure a project support email if required.

### Step 4: Configure Authorized Domains

Navigate to:

```text
Authentication → Settings → Authorized Domains
```

Add the following domain for local development:

```text
localhost
```

Add the deployed application domain if required.

### Step 5: Create a Firestore Database

Navigate to:

```text
Firebase Console → Build → Firestore Database
```

1. Click Create Database.
2. Select the Standard edition if prompted.
3. Use the default database ID.
4. Select an appropriate database region.
5. Choose Production Mode.
6. Create the database.

### Step 6: Configure Firestore Security Rules

1. Open the `firestore.rules` file included in the repository.
2. Copy its contents.
3. Navigate to Firestore Database → Rules.
4. Replace the existing rules.
5. Publish the updated rules.

The provided rules are designed to restrict workspace access to the authenticated owner.

Do not use unrestricted public read and write permissions.

### Step 7: Connect Firebase to Bloom

Start Bloom and navigate to:

```text
Settings → Firebase Account & Synchronization
```

Paste the Firebase Web SDK configuration in JSON format.

```json
{
  "apiKey": "YOUR_FIREBASE_API_KEY",
  "authDomain": "YOUR_PROJECT_ID.firebaseapp.com",
  "projectId": "YOUR_PROJECT_ID",
  "storageBucket": "YOUR_STORAGE_BUCKET",
  "messagingSenderId": "YOUR_MESSAGING_SENDER_ID",
  "appId": "YOUR_APP_ID",
  "measurementId": "YOUR_MEASUREMENT_ID"
}
```

Replace the placeholder values with your actual Firebase web configuration.

Save the configuration and register or sign in to your account.

### Step 8: Synchronize Workspace Data

For the first device:

1. Sign in to your account.
2. Upload your existing local workspace.
3. Verify the data in Cloud Firestore.

For additional devices:

1. Configure the same Firebase project.
2. Sign in using the same account.
3. Download the existing cloud workspace.
4. Verify that the data has synchronized correctly.

Always export a backup before replacing existing local or cloud data.

---

## Optional AI Configuration

Bloom's AI Mentor requires an OpenAI API key.

### Step 1: Obtain an API Key

Visit:

[OpenAI API Keys](https://platform.openai.com/api-keys)

Create an API key for your own account.

### Step 2: Configure Environment Variables

#### Windows PowerShell

```powershell
$env:OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
$env:BLOOM_AI_MODEL="gpt-4.1-mini"

npm run dev
```

#### Windows Command Prompt

```cmd
set OPENAI_API_KEY=YOUR_OPENAI_API_KEY
set BLOOM_AI_MODEL=gpt-4.1-mini

npm run dev
```

#### macOS or Linux

```bash
export OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
export BLOOM_AI_MODEL="gpt-4.1-mini"

npm run dev
```

### Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Local server port, defaults to 3000 |
| `OPENAI_API_KEY` | Only for AI | OpenAI API authentication key |
| `BLOOM_AI_MODEL` | No | Configurable AI model identifier |

### Step 3: Open Bloom Mentor

Navigate to the Bloom Mentor section inside the application.

Select the required AI functionality and enter your prompt or supported attachment.

### Important AI Notes

- AI integration is optional.
- OpenAI API usage may incur additional charges.
- API billing is separate from ChatGPT subscriptions.
- Model availability depends on the configured API account.
- Never expose an OpenAI API key in frontend JavaScript.
- Never commit API keys to GitHub.
- Prompts, selected attachments, and selected review summaries are sent to the AI provider when using AI features.
- Review AI-generated information before importing it.
- The AI backend runs on the local Node.js server.
- Static Firebase Hosting does not execute the Node.js AI backend.

A publicly deployed AI backend would require additional authentication, authorization, rate limiting, and security controls.

---

## Offline Functionality

Bloom supports offline access through browser-based data persistence and service worker caching.

### Offline-Supported Features

- Viewing locally stored syllabus data.
- Updating academic progress.
- Updating learning roadmap progress.
- Managing locally stored tasks.
- Recording habits.
- Writing journal entries.
- Viewing locally available analytics.
- Exporting workspace backups.

### Synchronization Workflow

```mermaid
flowchart TD
    A[User Updates Workspace] --> B[Save to Local Storage]
    B --> C{Internet Available?}
    C -->|No| D[Retain Changes Locally]
    D --> E[Internet Restored]
    E --> F[Check Cloud Workspace]
    C -->|Yes| F
    F --> G{Conflict Detected?}
    G -->|No| H[Synchronize Workspace]
    G -->|Yes| I[Manual Conflict Resolution]
    I --> H
```

Offline functionality currently relies on localStorage and cached application assets rather than native Firestore IndexedDB persistence.

Initial application loading and Firebase authentication may require an internet connection.

### Progressive Web App

Bloom includes a web app manifest and service worker configuration.

On supported browsers, users can install the application for a more app-like experience.

Installation availability depends on browser support and deployment configuration.

---

## Deployment

Bloom's static frontend can be deployed using Firebase Hosting.

### Step 1: Install Firebase CLI

```bash
npm install -g firebase-tools
```

### Step 2: Authenticate with Firebase

```bash
firebase login
```

### Step 3: Prepare Hosting Assets

```bash
npm run prepare:hosting
```

This command prepares the static application assets inside the `public/` directory.

### Step 4: Deploy the Application

```bash
firebase deploy --project YOUR_PROJECT_ID --only hosting,firestore:rules
```

Replace `YOUR_PROJECT_ID` with your actual Firebase project ID.

### Step 5: Access the Deployed Website

After successful deployment, Firebase provides a hosting URL similar to:

```text
https://YOUR_PROJECT_ID.web.app
```

### Deployment Architecture

```mermaid
flowchart LR
    A[GitHub Repository] --> B[Local Development]
    B --> C[Prepare Hosting Assets]
    C --> D[Firebase Hosting]
    D --> E[Desktop Browser]
    D --> F[Mobile Browser]
    D --> G[Tablet Browser]
    E --> H[Firebase Authentication]
    F --> H
    G --> H
    H --> I[Cloud Firestore]
```

The static application can be accessed across supported devices after deployment.

Optional AI functionality requires a separately running compatible backend and is not included in static Firebase Hosting execution.

---

## Security and Privacy

Bloom incorporates the following security and privacy considerations:

- Firebase-based user authentication.
- User-specific Firestore access rules.
- Authenticated cloud workspace access.
- Password reset and email verification support.
- Local data backup and restore.
- Server-side storage of optional AI API credentials.
- Restricted local server asset access.
- Cross-origin checks for the local AI endpoint.
- Cloud conflict detection.
- Configurable personal growth modules.

### Firebase Configuration Security

Firebase Web SDK configuration is intended for client-side application initialization.

Database protection must be enforced through Firebase Authentication, Firestore Security Rules, and appropriate project configuration.

Firebase Admin SDK service account keys must never be included in the frontend or committed to a public repository.

### Local Data Privacy

Browser localStorage is not encrypted by the application.

Signing out of Firebase does not automatically remove locally stored workspace data.

Users should avoid storing sensitive information on shared devices and use separate browser profiles where appropriate.

### AI Security

The OpenAI API key is accessed through server-side environment variables.

The local AI server should not be exposed publicly without additional authentication, rate limiting, and production security controls.

---

## Testing

Run the available syntax validation checks using:

```bash
npm test
```

The project includes JavaScript syntax validation for:

- Core application logic.
- Syllabus and roadmap data.
- Service worker.
- Additional application features.
- Firebase integration.
- AI Mentor.
- Local Node.js server.

### Testing Status

| Test | Status |
|---|---|
| JavaScript syntax validation | Passed during release preparation |
| ZIP archive integrity | Passed |
| Hosting asset preparation | Passed |
| Comprehensive browser testing | Pending |
| Live Firebase authentication testing | Requires configured project |
| Live Firestore synchronization testing | Requires configured project |
| Live AI integration testing | Requires API credentials |
| Production deployment verification | Pending |

### Recommended Functional Testing

- Create and update syllabus topics.
- Verify progress calculations.
- Record DSA study sessions.
- Create, edit, and complete planner tasks.
- Test calendar interactions.
- Verify revision records.
- Test SGPA and CGPA calculations.
- Reorder dashboard widgets.
- Refresh the application and verify data persistence.
- Export and restore workspace data.
- Register and authenticate a Firebase user.
- Verify Firestore access rules.
- Test synchronization between two devices.
- Test offline editing and reconnection.
- Test optional AI functionality with valid credentials.

---

## Current Limitations

Bloom v1.0 is a cumulative release candidate and has not yet undergone complete production-level verification.

Current limitations include:

- Native Firestore IndexedDB persistence is not implemented.
- Offline workspace data is stored using localStorage.
- Concurrent cloud changes require manual conflict resolution.
- The current cloud workspace payload is limited to approximately 850 KB.
- Comprehensive browser and cross-device testing remains pending.
- Live Firebase and OpenAI integrations require verification.
- Automatic syllabus extraction requires optional AI configuration.
- Two academic subjects require their detailed syllabi.
- Advanced Kanban project management remains simplified.
- Full semester archiving is not implemented.
- Advanced skill dependency graphs are not implemented.
- Static Firebase Hosting does not support the local AI backend.
- Local workspace data is not encrypted.

These limitations represent opportunities for continued development.

---

## Future Enhancements

Planned improvements include:

- Native IndexedDB-based offline persistence.
- Automatic cloud conflict merging.
- Granular Firestore document storage.
- Improved synchronization performance.
- Advanced academic semester archiving.
- Multiple semester management.
- Google Calendar integration.
- Push notifications and deadline reminders.
- LeetCode activity integration.
- GitHub contribution integration.
- Advanced skill dependency visualization.
- Interactive system design practice.
- Enhanced capstone Kanban boards.
- Collaborative project management.
- Advanced academic performance forecasting.
- Personalized career recommendations.
- More detailed productivity analytics.
- Enhanced accessibility.
- Automated unit and integration testing.
- End-to-end browser testing.
- Secure cloud deployment of the AI backend.
- Additional AI provider support.
- Advanced data encryption and privacy controls.
- Improved mobile and PWA experience.

---

## Version History

| Version | Major Improvements |
|---|---|
| v0.1 | Core dashboard, academic tracker, career roadmaps, planner and productivity tools |
| v0.2 | Calendar, SGPA/CGPA calculator, dashboard customization and analytics filters |
| v0.3 | Initial cloud integration using Supabase |
| v0.4 | Migration from Supabase to Firebase Authentication and Cloud Firestore |
| v1.0 | Optional AI Mentor, syllabus extraction, Weekly Reset and deployment preparation |

---

## Contributing

Suggestions, bug reports, and feature improvements are welcome.

To contribute:

1. Fork the repository.
2. Clone your fork.
3. Create a new feature branch.

```bash
git checkout -b feature/your-feature-name
```

4. Implement your changes.
5. Run the available validation checks.

```bash
npm test
```

6. Commit your changes.

```bash
git add .
git commit -m "Add: description of your feature"
```

7. Push your branch.

```bash
git push origin feature/your-feature-name
```

8. Open a pull request describing the changes.

Please avoid committing personal workspace data, private credentials, service account keys, or AI API keys.

---

## Author

**Ruhanika**

Computer Engineering Student

GitHub: [@ruhanika06](https://github.com/ruhanika06)

Bloom was developed as a personal engineering productivity workspace to bridge the gap between academic learning, technical skill development, career preparation, and sustainable personal growth.

---

## Acknowledgements

- Firebase for authentication, cloud database, and hosting services.
- OpenAI for optional AI-powered learning assistance.
- Node.js for the local application runtime.
- MDN Web Docs for web development references.
- The open-source developer community for educational resources and inspiration.

---

<div align="center">

## Bloom

**Learn. Build. Grow.**

*Small steps today create meaningful progress tomorrow.*

If you find this project useful, consider giving the repository a star.

**Made for continuous learning and personal growth.**

</div>
