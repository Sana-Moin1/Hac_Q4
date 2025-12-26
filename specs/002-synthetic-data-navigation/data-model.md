# Data Model: Synthetic Data Navigation System

## Entities

### SyntheticEnvironment
- **Attributes**:
  - id: string (unique identifier)
  - dimensions: (width: float, height: float)
  - obstacles: list of Obstacle objects
  - robot_start_position: (x: float, y: float)
  - goal_position: (x: float, y: float)
  - metadata: dict (environment parameters, generation timestamp)
- **Relationships**:
  - Contains many Obstacle objects
  - Associated with many TrainingEpisode objects
- **Validation Rules**:
  - Dimensions must be positive values
  - Robot start position must be within environment bounds
  - Goal position must be within environment bounds
  - Robot start and goal positions must not be obstructed

### Obstacle
- **Attributes**:
  - id: string (unique identifier)
  - type: enum (static, dynamic)
  - position: (x: float, y: float)
  - size: (width: float, height: float)
  - movement_pattern: dict (for dynamic obstacles, defines path/velocity)
  - is_active: boolean (whether currently in the environment)
- **Relationships**:
  - Belongs to one SyntheticEnvironment
- **Validation Rules**:
  - Position must be within environment bounds
  - Size must be positive values
  - Movement pattern must be defined for dynamic obstacles

### NavigationAgent
- **Attributes**:
  - id: string (unique identifier)
  - algorithm_type: enum (PPO, SAC, DQN, etc.)
  - model_path: string (path to saved model)
  - hyperparameters: dict (learning rate, network architecture, etc.)
  - training_progress: dict (episodes completed, performance metrics)
- **Relationships**:
  - Associated with many TrainingEpisode objects
- **Validation Rules**:
  - Model path must exist when loaded
  - Hyperparameters must be valid for the algorithm type

### TrainingEpisode
- **Attributes**:
  - id: string (unique identifier)
  - environment_id: string (reference to SyntheticEnvironment)
  - agent_id: string (reference to NavigationAgent)
  - start_time: datetime
  - end_time: datetime
  - total_steps: int
  - cumulative_reward: float
  - success: boolean (whether goal was reached)
  - metrics: dict (detailed performance metrics)
- **Relationships**:
  - Belongs to one SyntheticEnvironment
  - Belongs to one NavigationAgent
- **Validation Rules**:
  - Start time must be before end time
  - Total steps must be non-negative
  - Cumulative reward must be a valid float

### PathPlan
- **Attributes**:
  - id: string (unique identifier)
  - start_position: (x: float, y: float)
  - goal_position: (x: float, y: float)
  - waypoints: list of (x: float, y: float) tuples
  - computed_time: datetime
  - path_length: float (total distance)
  - estimated_time: float (estimated time to traverse)
- **Relationships**:
  - Associated with one SyntheticEnvironment
  - Associated with one NavigationAgent (optional, for execution)
- **Validation Rules**:
  - Waypoints must be within environment bounds
  - Path length must be non-negative
  - Waypoints must form a connected path

## State Transitions

### Obstacle State Transitions
- inactive → active (when obstacle enters environment)
- active → inactive (when obstacle leaves environment)
- active → moving (when dynamic obstacle starts moving)
- moving → active (when dynamic obstacle stops moving)

### TrainingEpisode State Transitions
- initialized → running (when training starts)
- running → paused (when training is temporarily stopped)
- running → completed (when episode ends normally)
- running → failed (when episode ends due to error)
- paused → running (when training resumes)
- paused → completed (when training is manually stopped)

## Relationships Summary
- SyntheticEnvironment 1 --- * Obstacle
- SyntheticEnvironment 1 --- * TrainingEpisode
- NavigationAgent 1 --- * TrainingEpisode
- SyntheticEnvironment 1 --- * PathPlan
- NavigationAgent 0..1 --- * PathPlan