# Contributing (Internal)

This repository is owned by EvoVeo Tech and intended for in-house use and
approved client showcases. Contributions are handled through internal processes.

## Quick Start

### Instructions

Add `.instructions.md` files in `instructions/` directory:

- Use lowercase filenames with hyphens (e.g., `python-testing.instructions.md`)
- Include front matter with `applyTo` property
- Provide specific guidance for Cursor

### Prompts

Add `.prompt.md` files in `prompts/` directory:

- Use descriptive names with `.prompt.md` extension
- Include front matter with description
- Structure with clear goals and instructions

### Chat Modes

Add `.chatmode.md` files in `chatmodes/` directory:

- Follow existing patterns
- Include front matter with description

## Internal Contribution Process

1. Create a branch in the internal repo
2. Add your file(s) following the guidelines above
3. Run `node scripts/regenerate-readme.js` if the README needs updates
4. Request review from the EvoVeo Tech QA Enablement team

## Guidelines

- Be specific and actionable
- Test with Cursor
- Use consistent formatting
- Keep each file focused on one topic

## License

Contributions are licensed under the MIT License and remain under EvoVeo Tech
control for internal use and approved client showcases.

