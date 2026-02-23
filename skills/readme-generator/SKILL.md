---
name: readme-generator
description: |
  Use when user asks to create, generate, write, or improve a GitHub README.md file.
  Also use when user wants to analyze a repository and produce documentation.
  Includes converting messy notes to professional README, writing for different audiences
  (beginner, research/academic, production), generating usage examples, adding badges,
  and optimizing for GitHub visibility.
---

# README Generator Skill

This skill helps generate professional GitHub README files from code repositories.

## Workflow

### Step 1: Gather Repository Information

Run these commands to understand the codebase:

```bash
# Get directory structure
tree -L 3

# List all files
ls -la

# Read key files based on project type
# Python: requirements.txt, pyproject.toml, setup.py
# Node: package.json
# General: main.py, cli.py, src/
```

### Step 2: Analyze Code to Extract

- **Purpose**: What does the project do? Extract from main files, docstrings
- **Dependencies**: From requirements.txt, pyproject.toml, package.json
- **Usage**: From CLI files, main.py, __main__.py
- **Features**: From function names, documentation, test files
- **Structure**: From directory organization

### Step 3: Determine Audience

Ask user or infer from context:

- **Beginner-friendly**: Explain concepts simply, step-by-step
- **Research-level**: Include model architecture, dataset details, training procedure, results (for CVPR/workshop)
- **Production-level**: Badges, installation, config, troubleshooting

### Step 4: Generate README Structure

Modern README structure:

```markdown
# Project Name

## Overview

## Features

## Demo

## Installation

## Usage

## Project Structure

## Configuration

## Training (if applicable)

## Evaluation (if applicable)

## Results (if applicable)

## Roadmap

## Contributing

## License
```

### Step 5: Generate Content

#### For AI/CV/Drone Projects (common use cases):

Include these sections:
- Dataset description
- Model architecture
- Training procedure
- Evaluation metrics
- Results

#### For CLI Tools:

Generate usage examples from code:
```bash
python train.py --dataset turbine --model vit
python infer.py --image sample.jpg
```

#### Convert Messy Notes → Professional

Input: "this project uses yolo and drone images to detect turbine damage, run python detect.py"

Output:
```markdown
## Overview
This project uses YOLO-based object detection to identify wind turbine surface damage from drone imagery.

## Usage
Run inference:
```bash
python detect.py --image path/to/image.jpg
```
```

### Step 6: Add Badges

Generate relevant badges:
- Python version
- License
- Build status
- Code style
- Coverage

### Step 7: Add Diagrams (Optional)

Generate Mermaid architecture diagrams:
```mermaid
graph LR
Drone --> Camera --> Model --> Damage Detection
```

## Prompt Templates

### Basic Professional README

```
Act as senior open-source engineer.

Analyze this repository and write a professional README.md.

Include:
- Clear project description
- Features list
- Installation instructions
- Usage examples
- Project structure explanation
- Requirements
- Training and inference instructions (if applicable)
- License placeholder

Make it suitable for GitHub open-source release.
```

### Research/Academic README

```
Write README suitable for academic AI project (CVPR workshop submission).

Include:
- Dataset description
- Model architecture details
- Training procedure
- Experiment results
- Citation info

Make it credible for research repository.
```

### Beginner-Friendly README

```
Write README for beginners unfamiliar with [domain, e.g., computer vision].
Explain concepts simply with step-by-step instructions.
```

### GitHub Stars Optimization

```
Write README optimized for GitHub visibility and attracting contributors.
Include compelling demo, clear value proposition, and contribution guidelines.
```

## Common Project Types

### Computer Vision / AI Project

```markdown
# Project Name

## Overview
[1-2 sentence description of what the project does]

## Features
- Feature 1
- Feature 2

## Demo
[Include example images or GIFs if applicable]

## Installation
```bash
pip install -r requirements.txt
```

## Usage
```bash
python infer.py --image path/to/image.jpg
```

## Model Architecture
[Describe the model, e.g., Vision Transformer, YOLO, etc.]

## Dataset
[Describe dataset used]

## Training
```bash
python train.py --dataset [dataset_name]
```

## Results
[Include metrics, tables, or references]

## Citation
```

### CLI Tool

```markdown
# Project Name

## Overview
[Brief description]

## Installation
```bash
pip install project-name
```

## Usage
```bash
project-name [command] [options]
```

## Commands
- `command1`: Description
- `command2`: Description

## Configuration
```

## Tips

1. Always infer structure from actual code, don't assume
2. Extract real usage examples from CLI/main files
3. Use appropriate badges for the ecosystem
4. Include troubleshooting for common issues
5. Add contribution guidelines for open-source
6. Research papers should include dataset, model, training details
