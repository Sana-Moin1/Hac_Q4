# Quickstart Guide: AI-Native Textbook for Physical AI & Humanoid Robotics

**Feature**: AI-Native Textbook for Physical AI & Humanoid Robotics
**Date**: 2025-12-18
**Input**: spec.md, plan.md, data-model.md, research.md

## Overview

This quickstart guide provides the minimal steps needed to get the AI-Native Textbook for Physical AI & Humanoid Robotics up and running locally for development and testing.

## Prerequisites

- Node.js v20+ (with npm)
- Git
- Text editor (VS Code recommended)
- Docker (for local Qdrant instance)
- A code terminal (bash, zsh, or PowerShell)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd my-website
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Copy the example environment file and update values as needed:

```bash
cp .env.example .env.local
```

Update the following values:
- `QDRANT_URL` - URL for Qdrant vector database
- `DATABASE_URL` - Connection string for Neon PostgreSQL database
- `OLLAMA_URL` - URL for Ollama service (if using)

### 4. Set Up Vector Database (Qdrant)

Run Qdrant locally with Docker:

```bash
docker run -d --name qdrant -p 6333:6333 qdrant/qdrant
```

For production, configure with a hosted Qdrant instance.

### 5. Set Up Database (Neon/PostgreSQL)

1. Create a new project on Neon
2. Set the `DATABASE_URL` in your `.env.local` file
3. Run the database migrations:

```bash
npx prisma db push
```

### 6. Initialize Content

The textbook content is stored in `docs/` directory with both English and Urdu versions:

```text
docs/
├── en/
│   ├── intro.md
│   ├── kinematics.md
│   └── ...
└── ur/
    ├── intro.md
    ├── kinematics.md
    └── ...
```

### 7. Run the Development Server

```bash
npm run start
```

The application will be available at http://localhost:3000

## Testing the Core Features

### 1. RAG Chatbot

1. Navigate to any textbook page
2. Use the chat interface to ask a question about Physical AI or Humanoid Robotics
3. Verify that the response is grounded in the textbook content and contains no hallucinations

### 2. Personalization Features

1. Create a user account or log in
2. Set your skill level and learning goals
3. Browse content and verify that recommendations match your profile

### 3. Multilingual Support

1. Switch language to Urdu
2. Verify that content appears in accurate Urdu translation
3. Test the RAG chatbot in Urdu

### 4. Quizzes and Summaries

1. Navigate to a chapter with quizzes
2. Take a quiz and verify adaptive behavior
3. Check the chapter summary for accuracy

## Deployment

### Local Build

```bash
npm run build
```

### Production Deployment

The site is designed to be deployed on platforms that support Docusaurus (GitHub Pages, Vercel, Netlify, etc.):

```bash
# For GitHub Pages
GIT_USER=<Your GitHub username> npm run deploy
```

## Troubleshooting

### Common Issues

**Issue**: RAG responses take too long
- **Solution**: Verify Qdrant is running and configured correctly
- **Solution**: Check that content embeddings have been generated

**Issue**: Content doesn't appear in Urdu
- **Solution**: Verify Urdu translation files exist in `docs/ur/`
- **Solution**: Check that translation files have the same slugs as English content

**Issue**: Personalization isn't working
- **Solution**: Verify database connection and that user data is being stored
- **Solution**: Check that user session is properly maintained

### Performance on Low-End Devices

- If experiencing slow performance, reduce the page size by implementing dynamic imports
- Optimize images and assets
- Consider enabling browser caching
- Monitor network requests for unnecessary loading

## Next Steps

1. Add more content to the textbook
2. Enhance the RAG system with more sophisticated retrieval
3. Improve personalization algorithms
4. Expand language support beyond English and Urdu
5. Add more interactive elements and visualizations

## Support

For additional help, refer to:
- Docusaurus documentation
- Qdrant documentation
- Project README.md
- Issue tracker for known problems