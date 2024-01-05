GitNap is a modular, Bash-based automation toolkit designed to simplify interactions with various Git hosting platforms. Its architecture emphasizes the Unix philosophy: "Do one thing and do it well," using small, composable scripts to handle complex Git workflows.

## Architectural Layers
The project follows a layered architecture that promotes scalability and separation of concerns:

### A. Adapters Layer 
This layer contains platform-specific scripts that interact directly with the respective APIs. ( `src/github/`, `src/gitlab/`, `src/bitbucket/` )
- **Consistency**: All scripts follow a strict naming convention: `{prefix}-{entity}-{action}.sh` (e.g., `gh-repo-create.sh`, `gl-pr-merge.sh`).
- **Isolation**: Each provider is isolated in its own directory, making it easy to add new platforms without affecting existing ones.

### B. Orchestration Layer 
This layer provides high-level workflows that may abstract the underlying provider or combine multiple platform actions. ( `src/gitnap/` )
- **Goal**: Provide a unified interface for common tasks like initializing a local repository and linking it to a remote.

### C. Utilities Layer 
Shared logic used across all scripts to avoid code duplication (DRY principle). ( `src/utils/` )
- **`auth.sh`**: Manages authentication tokens and credentials.
- **`endpoints.sh`**: Centralizes API URL construction for all supported platforms.
- **`settings.sh`**: Handles global configurations and environment variables.
- **`format_pullrequest.sh`**: Standardizes PR descriptions and titles.

## Core Principles

- **Modular & Idempotent**: Scripts are designed to be run multiple times safely, checking for existing states before acting.
- **Fail-Fast**: Scripts use `set -euo pipefail` to ensure execution stops immediately on errors or undefined variables.
- **Environment Driven**: Configuration is primarily managed via environment variables, allowing for easy integration into CI/CD pipelines.
- **ShellCheck Compliant**: All code is validated against ShellCheck to ensure high-quality, idiomatic Bash.

## Data Flow

**User Invocation**: A user runs a specific script (e.g., `./src/github/gh-repo-create.sh my-new-repo`).
**Setup**: The script sources `utils/settings.sh` and `utils/endpoints.sh` to initialize the environment.
**Endpoint Resolution**: The script calls `build_{provider}_endpoint` to get the correct API URL.
**API Interaction**: Using `curl`, the script performs the requested action (POST, GET, DELETE, etc.) using tokens from `auth.sh`.
**Output**: The script outputs the result (often JSON or a success message) and exits with a proper status code.

## Future Roadmap

- **Unified CLI Entrypoint**: Developing a single `gitnap` command to route requests to the appropriate sub-scripts.
- **Expanded Provider Support**: Adding more Git hosting services (e.g., Gitea, AWS CodeCommit).
- **Advanced PR Workflows**: Enhanced support for automated code reviews and multi-stage merges.
