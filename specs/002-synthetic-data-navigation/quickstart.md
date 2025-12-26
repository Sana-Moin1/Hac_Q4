# Quickstart Guide: Synthetic Data Navigation System

## Prerequisites

- Python 3.11 or higher
- pip package manager
- Git (for cloning the repository)

## Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-name>
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install the package in development mode**
   ```bash
   pip install -e .
   ```

## Generate Synthetic Data

1. **Generate a basic environment dataset**
   ```bash
   python -m src.cli generate-data --config config/default_config.yaml --output data/synthetic_datasets/basic_envs.h5
   ```

2. **Generate environments with specific parameters**
   ```bash
   python -m src.cli generate-data --obstacle-density 0.3 --num-environments 1000 --output data/synthetic_datasets/custom_envs.h5
   ```

## Train a Navigation Agent

1. **Train a new agent from scratch**
   ```bash
   python -m src.cli train --algorithm PPO --env-data data/synthetic_datasets/basic_envs.h5 --output models/ppo_navigation_agent.zip
   ```

2. **Continue training an existing agent**
   ```bash
   python -m src.cli train --model-path models/ppo_navigation_agent.zip --env-data data/synthetic_datasets/basic_envs.h5 --output models/ppo_navigation_agent_v2.zip
   ```

## Run Navigation in an Environment

1. **Run navigation with a trained agent**
   ```bash
   python -m src.cli navigate --model-path models/ppo_navigation_agent.zip --env-path data/synthetic_datasets/basic_envs.h5 --episode-count 10
   ```

2. **Run navigation with dynamic obstacles**
   ```bash
   python -m src.cli navigate --model-path models/ppo_navigation_agent.zip --env-path data/synthetic_datasets/basic_envs.h5 --dynamic-obstacles --render
   ```

## Evaluate Performance

1. **Evaluate agent performance metrics**
   ```bash
   python -m src.cli evaluate --model-path models/ppo_navigation_agent.zip --env-data data/synthetic_datasets/basic_envs.h5 --episodes 100
   ```

## Configuration

The system uses a configuration file (default: `config/default_config.yaml`) to control parameters. Key parameters include:

- `environment.dimensions`: Size of the navigation environment
- `obstacles.density`: Density of obstacles in generated environments
- `training.timesteps`: Number of timesteps to train the agent
- `agent.algorithm`: RL algorithm to use (PPO, SAC, etc.)

## Example Workflow

1. Generate synthetic environments:
   ```bash
   python -m src.cli generate-data --num-environments 500 --output data/synthetic_datasets/training_envs.h5
   ```

2. Train an agent:
   ```bash
   python -m src.cli train --algorithm PPO --env-data data/synthetic_datasets/training_envs.h5 --timesteps 100000 --output models/navigation_agent.zip
   ```

3. Evaluate performance:
   ```bash
   python -m src.cli evaluate --model-path models/navigation_agent.zip --env-data data/synthetic_datasets/training_envs.h5 --episodes 50
   ```

4. Test in new environments:
   ```bash
   python -m src.cli generate-data --num-environments 100 --output data/synthetic_datasets/test_envs.h5
   python -m src.cli navigate --model-path models/navigation_agent.zip --env-path data/synthetic_datasets/test_envs.h5 --render
   ```