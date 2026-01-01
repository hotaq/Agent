# AI Agent Self-Learning Environment

A Git-based multi-environment system where AI agents (Claude Code instances) can autonomously learn and evolve behaviors through environment feedback.

## Overview

This project enables Claude Code agents to learn from their experiences by:
- Creating isolated learning environments using Git worktrees
- Storing behaviors as JSON files with evolution history
- Providing feedback mechanisms (binary, reward-based, state observations)
- Tracking behavior evolution with automatic retention policies
- Supporting multiple concurrent environments for parallel learning

## Quick Start

See [Quickstart Guide](specs/001-agent-learning-env/quickstart.md) for detailed setup and usage instructions.

### Prerequisites

- Git (for environment versioning)
- Python 3.8+ (for core libraries)
- PowerShell 5.1+ (Windows) or Bash 4.0+ (Linux/macOS)
- Claude Code CLI (the learning agent)

### Installation

1. Clone this repository
2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Create Your First Learning Environment

**Windows (PowerShell):**
```powershell
.\src\scripts\powershell\Initialize-Environment.ps1 -Path ".\my-env" -Name "MyAgent"
```

**Linux/macOS (Bash):**
```bash
./src/scripts/bash/initialize-environment.sh --path "./my-env" --name "MyAgent"
```

### Start an Agent

**Windows (PowerShell):**
```powershell
.\src\scripts\powershell\Start-Agent.ps1 -EnvironmentPath ".\my-env"
```

**Linux/macOS (Bash):**
```bash
./src/scripts/bash/start-agent.sh --environment-path "./my-env"
```

## Architecture

- **Environments**: Git-based isolated workspaces for agents to learn
- **Behaviors**: JSON files storing agent capabilities with evolution history
- **Feedback**: Configurable mechanisms (binary, reward, state) for learning signals
- **Hooks**: Claude Code lifecycle hooks for automatic behavior evolution
- **Write Queue**: Serial processing to prevent concurrent write corruption

## Documentation

- [Feature Specification](specs/001-agent-learning-env/spec.md)
- [Implementation Plan](specs/001-agent-learning-env/plan.md)
- [Data Model](specs/001-agent-learning-env/data-model.md)
- [API Contracts](specs/001-agent-learning-env/contracts/)
- [Research Notes](specs/001-agent-learning-env/research.md)

## Development

### Project Structure

```
├── src/
│   ├── lib/              # Python core libraries
│   ├── scripts/          # Cross-platform CLI scripts
│   └── templates/        # Environment and behavior templates
├── tests/                # Integration tests (Pester, Bats, pytest)
├── docs/                 # Architecture and setup documentation
└── environments/         # Generated learning environments (gitignored)
```

### Running Tests

**Windows (PowerShell + Pester):**
```powershell
Invoke-Pester -Path tests\powershell\integration\
```

**Linux/macOS (Bash + Bats):**
```bash
bats tests/bash/integration/*.bats
```

**Python (pytest):**
```bash
pytest tests/python/integration/
```

## Feature Status

- ✅ **User Story 1 (P1)**: Initialize Learning Environment - MVP
- ✅ **User Story 2 (P1)**: Agent Learns and Evolves Behaviors - MVP
- ⚠️ **User Story 3 (P2)**: Track Behavior Evolution History
- ⚠️ **User Story 4 (P2)**: Environment Feedback Mechanisms
- ⏸️ **User Story 5 (P3)**: Multi-Environment Support

## Contributing

This project follows a constitution-driven development approach. See [CLAUDE.md](CLAUDE.md) for development guidelines.

## License

[Specify your license here]

## Acknowledgments

Built with [Speckit](https://github.com/anthropics/specify) specification-driven development workflow.
# Agent
