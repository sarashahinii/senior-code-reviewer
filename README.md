# Senior Code Reviewer

**Review beyond syntax. Think beyond the code.**

An evidence-driven AI code review skill designed for Cursor and Codex, built around real-world software engineering principles.

## Why I built this

I wanted an AI code reviewer that goes beyond syntax, formatting, and basic coding mistakes. Something that actually understands system behavior, identifies meaningful risks, and suggests practical solutions.

This project is my attempt to build that.

## What it reviews

- Software architecture & design patterns
- SOLID principles & clean code
- Security & sensitive data protection
- Business logic & system behavior
- Concurrency & race conditions
- Memory & resource management
- Performance & scalability
- Error handling & resilience
- Data integrity & API contracts
- Testing & regression risks
- Dependency management
- Build & release engineering
- Maintainability & extensibility

## Key features

- Language and framework agnostic
- Designed for Cursor and Codex
- Evidence-based findings with source references
- Risk-based issue prioritization (P0–P3)
- Behavioral analysis and failure scenarios
- Solution validation
- Measurable acceptance criteria
- Review coverage tracking
- Read-only by default
- Selective loading of specialized review guidelines

## Review modes

| Mode | Scope |
|---|---|
| Quick | Code changes and directly affected components |
| Standard | A specific feature or module |
| Deep | Complete repository and cross-system analysis |

## Installation

Clone this repository into your agent's supported skills directory.

For environments that support the shared `.agents/skills` directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/sarashahinii/senior-code-reviewer.git ~/.agents/skills/senior-code-reviewer
```

Restart your coding agent and select the `senior-code-reviewer` skill.

## Usage

Select the skill and try one of these prompts:

```text
Perform a complete code review of this project.
```

```text
Review the current changes for bugs and regression risks.
```

```text
Review the authentication and payment flows.
```

The skill does not modify your code without explicit approval.

## Evaluation

The skill has been iteratively tested on:

- Flutter mobile applications
- Python/Django backend applications
- Controlled benchmark projects
- Multiple AI models and coding environments

Preliminary qualitative evaluations of recent review reports range from approximately 80 to 88 out of 100.

These scores reflect report quality, not a statistically validated bug detection rate.

## Current limitations

- Results vary depending on the AI model and reasoning effort.
- Static analysis cannot replace runtime testing.
- Review coverage may vary between executions.
- Backend contracts may require additional verification.
- Human review is still necessary for critical decisions.

## Roadmap

- Improve consistency across AI models
- Strengthen behavioral review coverage
- Reduce false positives
- Improve token efficiency
- Expand benchmark testing
- Achieve more consistent review quality above 90/100

## Contributing

Feedback, suggestions, bug reports, and contributions are welcome.

If you try this skill on your own project, I'd love to hear about your experience.

## License

MIT License.

## Author

Sara Shahini

Built with curiosity, experimentation, and a passion for software engineering.
