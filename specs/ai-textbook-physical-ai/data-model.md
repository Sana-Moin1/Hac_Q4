# Data Model: AI-Native Textbook for Physical AI & Humanoid Robotics

**Feature**: AI-Native Textbook for Physical AI & Humanoid Robotics
**Date**: 2025-12-18
**Input**: spec.md, plan.md

## Core Entities

### User
- **id**: string (UUID)
- **email**: string (unique, required)
- **name**: string (required)
- **skillLevel**: "beginner" | "intermediate" | "advanced"
- **learningGoals**: string[] (e.g., ["kinematics", "control", "ethics"])
- **languagePreference**: "en" | "ur"
- **createdAt**: timestamp
- **lastActive**: timestamp
- **learningHistory**: UserLearningHistory[] (relations)

### Content
- **id**: string (UUID)
- **title**: string (required)
- **slug**: string (unique, URL-friendly)
- **content**: string (markdown content)
- **language**: "en" | "ur"
- **contentType**: "chapter" | "section" | "summary" | "quiz"
- **level**: "beginner" | "intermediate" | "advanced"
- **relatedTopics**: string[] (references to other content IDs)
- **createdAt**: timestamp
- **updatedAt**: timestamp

### Quiz
- **id**: string (UUID)
- **title**: string (required)
- **contentId**: string (reference to Content)
- **questions**: Question[] (embedded)
- **difficulty**: "beginner" | "intermediate" | "advanced"
- **createdAt**: timestamp
- **updatedAt**: timestamp

### Question
- **id**: string (UUID)
- **text**: string (required)
- **type**: "multiple-choice" | "true-false" | "short-answer"
- **options**: string[] (for multiple-choice)
- **correctAnswer**: string
- **explanation**: string (explanation of correct answer)

### UserLearningHistory
- **id**: string (UUID)
- **userId**: string (reference to User)
- **contentId**: string (reference to Content)
- **quizId**: string (reference to Quiz, optional)
- **score**: number (0-100, for quizzes)
- **completedAt**: timestamp
- **timeSpent**: number (in seconds)
- **progress**: number (0-100)

### VectorData
- **id**: string (UUID)
- **contentId**: string (reference to Content)
- **text**: string (the text that was embedded)
- **embedding**: number[] (vector representation)
- **metadata**: object (additional metadata for retrieval)

## Relationships

1. **User** → **UserLearningHistory** (one-to-many)
2. **Content** → **UserLearningHistory** (one-to-many)
3. **Quiz** → **UserLearningHistory** (one-to-many)
4. **Content** → **Quiz** (one-to-one, optional)

## Indexes

- User.email (unique)
- Content.slug (unique per language)
- Content.language + Content.contentType
- UserLearningHistory.userId + UserLearningHistory.contentId (unique combination)
- VectorData.contentId

## Schema Evolution Notes

- Add new fields as optional initially
- Use migration scripts for breaking changes
- Maintain backward compatibility during transitions
- Log schema changes for audit trail