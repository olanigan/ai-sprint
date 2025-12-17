# ai-sprint CLI

A command-line tool for standardizing sprint lifecycle management and `.sprint` directory organization patterns.

## Installation

```bash
pip install ai-sprint
```

## Usage

### Initialize a new sprint
Creates a new sprint directory with standard structure:
- `README.md`: Sprint goal and description
- `planning/tasks.md`: Task breakdown
- `TODO.md`: Sprint priorities and backlog
- `RETRO.md`: Retrospective template
- `logs/`: For logging sprint activities
- `context/`: For storing relevant context files

```bash
ai-sprint init "my-feature-development"
```

### Start working on a task
```bash
ai-sprint start "Implement user authentication"
```

### Check sprint status
Shows all sprints with their current status (Active/Closed).
```bash
ai-sprint status
```

### Finish current task
```bash
ai-sprint finish
```

### Update existing sprint
Add missing files/templates to an existing sprint directory.
```bash
ai-sprint update "001-my-sprint"
```

### Close a sprint
Validates completion criteria and marks sprint as closed:
- No uncommitted git changes
- All TODO items completed
- RETRO.md filled out

```bash
ai-sprint close "001-my-sprint"
```

## Sprint Directory Structure

```
.sprint/
├── 001-my-sprint/
│   ├── README.md
│   ├── planning/
│   │   └── tasks.md
│   ├── TODO.md
│   ├── RETRO.md
│   ├── logs/
│   └── context/
└── .status (created when closed)
```

## Development

Built with Click and Rich for beautiful CLI output.
