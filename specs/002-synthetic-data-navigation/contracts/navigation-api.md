# API Contract: Navigation and RL Training Service

## Overview
This contract defines the API endpoints for reinforcement learning-based navigation, training, and evaluation.

## Base URL
`/api/v1/navigation`

## Endpoints

### Train Navigation Agent
**POST** `/train`

Trains a reinforcement learning agent for navigation using synthetic or real data.

#### Request
```json
{
  "algorithm": "PPO",
  "env_data_path": "data/synthetic_datasets/training_envs.h5",
  "timesteps": 100000,
  "hyperparameters": {
    "learning_rate": 0.0003,
    "n_steps": 2048,
    "batch_size": 64,
    "n_epochs": 10,
    "gamma": 0.99,
    "gae_lambda": 0.95,
    "clip_range": 0.2
  },
  "output_path": "models/navigation_agent.zip",
  "eval_freq": 10000,
  "eval_episodes": 20
}
```

#### Response
```json
{
  "status": "success",
  "job_id": "train_67890",
  "algorithm": "PPO",
  "timesteps_trained": 100000,
  "output_path": "models/navigation_agent.zip",
  "training_time": 3600.5,
  "final_metrics": {
    "mean_reward": 120.5,
    "success_rate": 0.85,
    "mean_path_efficiency": 0.78
  }
}
```

#### Error Response
```json
{
  "status": "error",
  "error_code": "TRAINING_FAILED",
  "message": "Training failed due to NaN values in loss function"
}
```

### Evaluate Agent
**POST** `/evaluate`

Evaluates a trained agent's performance on a dataset of environments.

#### Request
```json
{
  "model_path": "models/navigation_agent.zip",
  "env_data_path": "data/synthetic_datasets/test_envs.h5",
  "episodes": 50,
  "deterministic": true
}
```

#### Response
```json
{
  "status": "success",
  "model_path": "models/navigation_agent.zip",
  "episodes_run": 50,
  "evaluation_results": {
    "success_rate": 0.86,
    "mean_episode_reward": 115.2,
    "mean_episode_length": 85.3,
    "mean_path_efficiency": 0.79,
    "collision_rate": 0.05
  }
}
```

### Run Navigation
**POST** `/navigate`

Runs the navigation agent in a specific environment to reach a goal.

#### Request
```json
{
  "model_path": "models/navigation_agent.zip",
  "environment_path": "data/synthetic_datasets/test_envs.h5",
  "episode_count": 10,
  "render": true,
  "dynamic_obstacles": true
}
```

#### Response
```json
{
  "status": "success",
  "model_path": "models/navigation_agent.zip",
  "episode_count": 10,
  "results": [
    {
      "episode_id": "nav_001",
      "success": true,
      "path_length": 12.5,
      "time_taken": 45.2,
      "collisions": 0,
      "replanning_count": 3
    }
  ],
  "aggregate_metrics": {
    "success_rate": 0.9,
    "avg_path_length": 11.8,
    "avg_time_taken": 42.1,
    "avg_replanning_count": 2.3
  }
}
```

### Get Training Status
**GET** `/status/{job_id}`

Retrieves the status of a training job.

#### Response
```json
{
  "job_id": "train_67890",
  "status": "completed",
  "progress": 100,
  "timesteps_trained": 100000,
  "total_timesteps": 100000,
  "start_time": "2025-12-24T10:00:00Z",
  "end_time": "2025-12-24T11:00:00Z",
  "current_metrics": {
    "mean_reward": 120.5,
    "episode_count": 500
  },
  "output_path": "models/navigation_agent.zip"
}
```

### Load Trained Agent
**POST** `/load-agent`

Loads a trained agent for immediate use.

#### Request
```json
{
  "model_path": "models/navigation_agent.zip",
  "algorithm": "PPO"
}
```

#### Response
```json
{
  "status": "success",
  "agent_id": "agent_54321",
  "model_path": "models/navigation_agent.zip",
  "algorithm": "PPO",
  "loaded_at": "2025-12-24T11:30:00Z"
}
```

## Common Error Codes
- `INVALID_PARAMS`: Request parameters are invalid
- `MODEL_NOT_FOUND`: Model path does not exist
- `TRAINING_FAILED`: Training process failed
- `EVALUATION_FAILED`: Evaluation process failed
- `JOB_NOT_FOUND`: Training job ID does not exist
- `AGENT_NOT_LOADED`: Agent not properly loaded
- `INTERNAL_ERROR`: Internal system error occurred

## Authentication
All endpoints require a valid API key in the `Authorization` header:
`Authorization: Bearer <api_key>`