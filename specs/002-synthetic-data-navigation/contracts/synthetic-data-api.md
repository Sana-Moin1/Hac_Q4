# API Contract: Synthetic Data Generation Service

## Overview
This contract defines the API endpoints for generating synthetic navigation environments with configurable parameters.

## Base URL
`/api/v1/synthetic-data`

## Endpoints

### Generate Environments
**POST** `/generate`

Generates a batch of synthetic navigation environments based on specified parameters.

#### Request
```json
{
  "dimensions": {
    "width": 10.0,
    "height": 10.0
  },
  "obstacle_params": {
    "density": 0.2,
    "min_size": 0.5,
    "max_size": 2.0,
    "static_ratio": 0.7
  },
  "robot_params": {
    "start_area": {"x_min": 0.5, "x_max": 2.0, "y_min": 0.5, "y_max": 2.0},
    "goal_area": {"x_min": 8.0, "x_max": 9.5, "y_min": 8.0, "y_max": 9.5}
  },
  "num_environments": 100,
  "output_path": "data/synthetic_datasets/batch_001.h5"
}
```

#### Response
```json
{
  "status": "success",
  "job_id": "gen_12345",
  "num_generated": 100,
  "output_path": "data/synthetic_datasets/batch_001.h5",
  "generation_time": 120.5,
  "validation_results": {
    "transferability_score": 0.87,
    "diversity_score": 0.92,
    "fidelity_score": 0.89
  }
}
```

#### Error Response
```json
{
  "status": "error",
  "error_code": "INVALID_PARAMS",
  "message": "Invalid obstacle density value. Must be between 0.0 and 1.0"
}
```

### Validate Synthetic Data
**POST** `/validate`

Validates the quality of synthetic data based on transferability, diversity, and fidelity metrics.

#### Request
```json
{
  "dataset_path": "data/synthetic_datasets/batch_001.h5",
  "validation_params": {
    "transferability_threshold": 0.85,
    "diversity_threshold": 0.80,
    "fidelity_threshold": 0.80
  }
}
```

#### Response
```json
{
  "status": "success",
  "dataset_path": "data/synthetic_datasets/batch_001.h5",
  "validation_results": {
    "transferability_score": 0.87,
    "diversity_score": 0.92,
    "fidelity_score": 0.89,
    "is_valid": true
  }
}
```

### Get Generation Status
**GET** `/status/{job_id}`

Retrieves the status of a synthetic data generation job.

#### Response
```json
{
  "job_id": "gen_12345",
  "status": "completed",
  "progress": 100,
  "generated_count": 100,
  "total_count": 100,
  "start_time": "2025-12-24T10:30:00Z",
  "end_time": "2025-12-24T10:32:00Z",
  "output_path": "data/synthetic_datasets/batch_001.h5"
}
```

## Common Error Codes
- `INVALID_PARAMS`: Request parameters are invalid
- `DATASET_NOT_FOUND`: Dataset path does not exist
- `VALIDATION_FAILED`: Dataset does not meet quality requirements
- `JOB_NOT_FOUND`: Generation job ID does not exist
- `INTERNAL_ERROR`: Internal system error occurred

## Authentication
All endpoints require a valid API key in the `Authorization` header:
`Authorization: Bearer <api_key>`