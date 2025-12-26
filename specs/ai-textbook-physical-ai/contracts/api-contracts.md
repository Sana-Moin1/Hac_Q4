# API Contracts: AI-Native Textbook for Physical AI & Humanoid Robotics

**Feature**: AI-Native Textbook for Physical AI & Humanoid Robotics
**Date**: 2025-12-18
**Input**: spec.md, plan.md, data-model.md

## Authentication Endpoints

### POST /api/auth/register
**Description**: Register a new user account
**Request**:
```json
{
  "email": "string",
  "name": "string",
  "password": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur"
}
```
**Response**:
```json
{
  "id": "string",
  "email": "string",
  "name": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur",
  "createdAt": "timestamp",
  "token": "string"
}
```

### POST /api/auth/login
**Description**: Authenticate user and return token
**Request**:
```json
{
  "email": "string",
  "password": "string"
}
```
**Response**:
```json
{
  "id": "string",
  "email": "string",
  "name": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur",
  "token": "string"
}
```

## User Profile Endpoints

### GET /api/user/profile
**Description**: Get current user profile
**Headers**: Authorization: Bearer {token}
**Response**:
```json
{
  "id": "string",
  "email": "string",
  "name": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur",
  "createdAt": "timestamp",
  "lastActive": "timestamp"
}
```

### PUT /api/user/profile
**Description**: Update user profile
**Headers**: Authorization: Bearer {token}
**Request**:
```json
{
  "name": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur"
}
```
**Response**:
```json
{
  "id": "string",
  "email": "string",
  "name": "string",
  "skillLevel": "beginner | intermediate | advanced",
  "learningGoals": ["string"],
  "languagePreference": "en | ur",
  "updatedAt": "timestamp"
}
```

## Content Endpoints

### GET /api/content
**Description**: Get list of available content
**Params**:
- language: "en | ur" (default: "en")
- contentType: "chapter | section | summary | quiz" (optional)
- level: "beginner | intermediate | advanced" (optional)
- limit: number (default: 10)
- offset: number (default: 0)
**Response**:
```json
{
  "items": [
    {
      "id": "string",
      "title": "string",
      "slug": "string",
      "language": "en | ur",
      "contentType": "chapter | section | summary | quiz",
      "level": "beginner | intermediate | advanced",
      "createdAt": "timestamp",
      "updatedAt": "timestamp"
    }
  ],
  "total": number,
  "limit": number,
  "offset": number
}
```

### GET /api/content/:slug
**Description**: Get specific content by slug
**Params**:
- language: "en | ur" (default: user's preference)
**Response**:
```json
{
  "id": "string",
  "title": "string",
  "slug": "string",
  "content": "string",
  "language": "en | ur",
  "contentType": "chapter | section | summary | quiz",
  "level": "beginner | intermediate | advanced",
  "relatedTopics": ["string"],
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

## RAG Chatbot Endpoints

### POST /api/chat/query
**Description**: Submit a query to the RAG system
**Headers**: Authorization: Bearer {token} (optional)
**Request**:
```json
{
  "query": "string",
  "language": "en | ur" (default: user's preference)
}
```
**Response**:
```json
{
  "response": "string",
  "sources": [
    {
      "contentId": "string",
      "title": "string",
      "slug": "string",
      "text": "string",
      "similarity": "number"
    }
  ],
  "queryId": "string"
}
```

## Quiz Endpoints

### GET /api/quiz/:contentId
**Description**: Get quiz for specific content
**Headers**: Authorization: Bearer {token}
**Response**:
```json
{
  "id": "string",
  "title": "string",
  "contentId": "string",
  "difficulty": "beginner | intermediate | advanced",
  "questions": [
    {
      "id": "string",
      "text": "string",
      "type": "multiple-choice | true-false | short-answer",
      "options": ["string"],
      "explanation": "string"
    }
  ],
  "createdAt": "timestamp"
}
```

### POST /api/quiz/:quizId/submit
**Description**: Submit quiz answers for grading
**Headers**: Authorization: Bearer {token}
**Request**:
```json
{
  "answers": [
    {
      "questionId": "string",
      "answer": "string"
    }
  ]
}
```
**Response**:
```json
{
  "quizId": "string",
  "score": "number",
  "totalQuestions": "number",
  "correctAnswers": "number",
  "feedback": [
    {
      "questionId": "string",
      "correct": "boolean",
      "explanation": "string",
      "userAnswer": "string",
      "correctAnswer": "string"
    }
  ],
  "completedAt": "timestamp"
}
```

## Learning History Endpoints

### GET /api/user/history
**Description**: Get user's learning history
**Headers**: Authorization: Bearer {token}
**Params**:
- limit: number (default: 10)
- offset: number (default: 0)
**Response**:
```json
{
  "items": [
    {
      "id": "string",
      "contentId": "string",
      "quizId": "string",
      "score": "number",
      "completedAt": "timestamp",
      "timeSpent": "number",
      "progress": "number"
    }
  ],
  "total": number,
  "limit": number,
  "offset": number
}
```

### POST /api/user/history
**Description**: Update user's learning history (progress)
**Headers**: Authorization: Bearer {token}
**Request**:
```json
{
  "contentId": "string",
  "progress": "number" (0-100),
  "timeSpent": "number" (in seconds)
}
```
**Response**:
```json
{
  "id": "string",
  "userId": "string",
  "contentId": "string",
  "progress": "number",
  "timeSpent": "number",
  "updatedAt": "timestamp"
}
```

## Translation Endpoints

### GET /api/translation/available
**Description**: Get list of available languages
**Response**:
```json
{
  "languages": [
    {
      "code": "string",
      "name": "string",
      "contentAvailable": "number" (count of available content in this language)
    }
  ]
}
```

## Error Responses

All endpoints follow the same error response format:
```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": "object" (optional)
  }
}
```

Common error codes:
- 400: Bad Request - Invalid input parameters
- 401: Unauthorized - Missing or invalid authentication token
- 403: Forbidden - Insufficient permissions
- 404: Not Found - Requested resource does not exist
- 500: Internal Server Error - Unexpected server error