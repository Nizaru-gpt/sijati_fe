# SIJATI Frontend

Frontend application for **SIJATI — Sistem Informasi Jakarta Timur**, a public information chatbot developed for Suku Dinas Komunikasi, Informatika dan Statistik Kota Administrasi Jakarta Timur.

SIJATI provides a conversational interface for accessing institutional information while also providing administrative tools for managing FAQ content, documents, chat activity, feedback, users, and login records.

## Deployment Context

SIJATI was released through the official Sudin Kominfotik Jakarta Timur website:

https://kominfotikjt.jakarta.go.id/

This repository contains the frontend application used to support the SIJATI workflow.

## Key Features

### Public Interface
- Chatbot interface for public information queries
- FAQ browsing
- Responsive landing page
- User authentication and account flows

### Administrative Interface
- FAQ management
- Document upload and document detail views
- Chat history
- Chatbot usage statistics
- Feedback history
- User management
- Login log monitoring

## Technology Stack

- React
- JavaScript
- React Router
- Axios
- Firebase
- Tailwind CSS
- Framer Motion
- Recharts
- SweetAlert2

## Main Pages

```text
src/pages/
├── Chatbot.jsx
├── FAQUser.jsx
├── FAQManagement.jsx
├── UploadDokumen.jsx
├── DokumenDetail.jsx
├── ChatHistory.jsx
├── StatistikChatbot.jsx
├── FeedbackHistory.jsx
├── ManagementUser.jsx
├── LoginLogs.jsx
├── LoginPage.jsx
├── RegisterPage.jsx
└── ResetPasswordPage.jsx
```

## Related Backend

Backend repository:

https://github.com/Nizaru-gpt/sijati_be

The frontend communicates with the SIJATI backend through HTTP APIs.

## Environment Variables

Create a local `.env` file based on `.env.example`.

```env
REACT_APP_BASE_URL_BACKEND=http://localhost:2000
REACT_APP_OPENROUTER_API_KEY=
```

Do not commit secrets or production credentials.

## Getting Started

```bash
git clone https://github.com/Nizaru-gpt/sijati_fe.git
cd sijati_fe
npm install
npm start
```

The development server uses the configuration provided by Create React App.

## Build

```bash
npm run build
```

The production build is generated in the `build/` directory.

## Project Context

This project was developed during a Web Developer internship at Sudin Kominfotik Jakarta Timur as part of the SIJATI public information service.

## Author

Nizar Qulubi  
GitHub: https://github.com/Nizaru-gpt  
LinkedIn: https://www.linkedin.com/in/nizar-qulubi
