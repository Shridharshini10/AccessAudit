# ♿ AccessAudit – AI-Powered Web Accessibility Auditor

**Making the Web More Accessible, One Audit at a Time.**

AccessAudit is an AI-powered web accessibility auditing platform designed to identify accessibility issues in websites, evaluate them against WCAG guidelines, and provide intelligent recommendations for improving accessibility.

The platform combines rule-based accessibility analysis with Google Gemini AI to help developers understand accessibility violations, identify their severity, and generate practical code-level solutions.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Installation and Setup](#-installation-and-setup)
- [Environment Configuration](#-environment-configuration)
- [Running the Application](#-running-the-application)
- [API Endpoints](#-api-endpoints)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Overview

Web accessibility ensures that websites can be accessed and used by everyone, including individuals with visual, auditory, cognitive, and physical disabilities.

However, many websites contain accessibility problems such as:
- Missing alternative text for images.
- Improper heading structures.
- Insufficient color contrast.
- Incorrect form labels.
- Poor semantic HTML structure.
- Inaccessible interactive elements.

**AccessAudit** addresses these challenges by providing an intelligent auditing solution.

Users can submit a website URL, initiate an accessibility audit, review detected issues, and receive AI-powered recommendations to improve the website's accessibility.

The platform follows Web Content Accessibility Guidelines (WCAG) to support more inclusive web development.

## 🎯 Problem Statement

Many websites fail to follow accessibility standards, making it difficult for people with disabilities to access digital information and services.

Traditional accessibility testing can require technical expertise and manual effort. Developers may also struggle to understand detected violations and identify appropriate solutions.

AccessAudit aims to simplify this process through automated accessibility analysis and AI-assisted recommendations.

## 🎯 Objectives

- Automate website accessibility auditing.
- Identify accessibility violations using WCAG guidelines.
- Analyze accessibility problems through rule-based detection.
- Use Generative AI to enhance audit reports.
- Provide understandable explanations of accessibility issues.
- Generate developer-friendly code improvement suggestions.
- Encourage inclusive and accessible web development.

## ✨ Key Features

### 1. Website Accessibility Scanning
- Enter a website URL to initiate an audit.
- Retrieve the target webpage HTML for analysis.
- Evaluate the webpage against selected WCAG standards.

### 2. WCAG-Based Evaluation
- Perform deterministic accessibility checks.
- Identify potential accessibility violations.
- Support WCAG-based evaluation, including the default WCAG 2.1 AA configuration.

### 3. AI-Powered Analysis
- Integrate Google Gemini AI for enhanced accessibility analysis.
- Generate AI-assisted explanations of detected issues.
- Provide an executive summary of the audit results.

### 4. Intelligent Code Fix Suggestions
- Generate AI-assisted solutions for identified accessibility issues.
- Provide framework-specific recommendations.
- Support developer queries for customized solutions.

### 5. Accessibility Audit Reports
- Present accessibility findings in an understandable format.
- Help developers identify areas that require improvement.
- Support PDF generation through the application's PDF library.

## ⚙️ How It Works

1. **Enter Website URL:** The user provides the URL of the website to be evaluated.
2. **Fetch Webpage:** The backend retrieves the webpage HTML.
3. **Run Accessibility Checks:** The auditing engine performs deterministic checks against the selected WCAG standard.
4. **AI Analysis:** Google Gemini AI enhances the findings with explanations and an executive summary.
5. **Display Results:** The generated audit report is returned to the application.
6. **Generate Fix Suggestions:** Developers can request AI-generated recommendations and code improvements.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Backend | Node.js, Express.js |
| AI Integration | Google Gemini API |
| Icons | Lucide React |
| PDF Generation | jsPDF |
| Development Tools | npm, Bun, VS Code |

## 🏗️ System Architecture

AccessAudit follows a frontend-backend architecture with AI integration.

```text
             USER
               |
               v
       React Frontend
               |
               v
       Express Backend
               |
               v
       Website URL Input
               |
               v
       Fetch Webpage HTML
               |
               v
    Deterministic Audit Engine
               |
               v
       WCAG Issue Detection
               |
               v
       Google Gemini AI
               |
       +-------+--------+
       |                |
       v                v
  AI Analysis      Code Fix
  & Summary       Suggestions
       |                |
       +-------+--------+
               |
               v
        Audit Results
               |
               v
        User Dashboard
```

## 💻 Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git
- Google Gemini API Key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Shridharshini10/AccessAudit.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AccessAudit
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env.local` file in the root directory and add your Gemini API key.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Replace `your_gemini_api_key` with your actual Google Gemini API key.

### Step 5: Start the Application

```bash
npm run dev
```

### Step 6: Open in Browser

```text
http://localhost:3000
```

The AccessAudit application should now be running locally.

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Checks backend server status |
| POST | `/api/audit/scan` | Initiates a website accessibility audit |
| POST | `/api/audit/generate-fix` | Generates AI-assisted accessibility fixes |

### Example: Website Audit Request

```json
{
  "url": "https://example.com",
  "standard": "WCAG2.1_AA"
}
```

### Example: AI Fix Request

```json
{
  "issue": {
    "description": "Missing alternative text for image"
  },
  "userQuery": "How can I fix this issue?",
  "framework": "React"
}
```

## 🔮 Future Enhancements

- Support for scanning multiple webpages within a website.
- Integration of additional accessibility testing tools.
- Advanced accessibility scoring and analytics.
- Before-and-after accessibility comparison.
- Automated accessibility regression testing.
- Detailed downloadable accessibility reports.
- Support for additional WCAG versions and conformance levels.
- Accessibility improvement tracking and scan history.

## 🌍 Impact

AccessAudit aims to contribute to a more inclusive digital environment by helping developers:

- Identify accessibility barriers.
- Understand WCAG requirements.
- Improve website usability.
- Reduce manual accessibility testing effort.
- Build websites that are accessible to a wider audience.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 👩‍💻 Author

**Shri Dharshini P**

GitHub: [@Shridharshini10](https://github.com/Shridharshini10)

Project: [AccessAudit](https://github.com/Shridharshini10/AccessAudit)

---

⭐ If you find AccessAudit useful, consider giving the repository a star!

**AccessAudit – Building a More Inclusive Web Through AI.**
