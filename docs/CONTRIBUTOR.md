# Contributor Guide

This document describes the rules and conventions that all contributors must read and follow when contributing to this repository for the BumpIndoor project.

## 1. Branch Management Policy

The project uses a branch management system to avoid conflicts. The main branch contains the project in its most up-to-date version. To work on an issue, contributors should create a new branch from the latest version of the main branch.

### Branch Naming Conventions

Every branch should follow the same naming convention:

- The name of the branch should be in English.
- The name of the branch should ONLY contain the issue being developped in the branch.

Branches should be created in the project repository or in a fork of a contributor.

## 2. Pull Requests and Merging Policy

All changes to the project must be submitted through Pull Requests.

Contributors should NOT commit changes directly to the main branch, and should only commit changes to the appropriate branch.

A branch can be merged into the main branch only when the following conditions are met:

- The implementation is complete.
- All relevant tests pass.
- The Sonar Cloud analysis of the Github Actions is a success.
- At least one other member of the project has approved the Pull Requests.
- All merging conflicts have been resolved.


## 3. Commit Message Conventions

The project follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) convention regarding the names of commits.
Commits should be structured in the following way:

[type][optional scope]: [description]

[optional body]

[optional footer]


Contributors should mainly use the following types of commits, but are allowed to use other types when needed:

- feat: Add a new feature.
- fix: Fix a bug.
- test: Add or update tests.
- docs: Update documentation.

Commit messages should be concise and describe plainly the actual changes. Contributors are encouraged to read the official documentation of the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) convention for more informations.

## 4. Code Conventions

All contributors should follow the coding conventions as written below:

### Naming Conventions

- Classes should be named using the PascalCase pattern (e.g. PlayerController).
- Functions and variables should be named using the camelCase pattern (e.g. calculateScore).
- Constants should be named using the UPPER_SNAKE_CASE pattern (e.g. MAX_SCORE).

### Code Formatting

- Keep functions reasonably short and focused. A function should only do one thing.
- Avoid duplicates, and delete unused code.
- Use meaningful and evocative variable and function names.
- Comments should be used only when they improve code readability, and to describe functions.

### Code Quality and AI Policy

Contributors should avoid introducing bugs, security vulnerabilities and maintainability issues. Each contributor is responsible for the code they introduce in the project.

Contributors have the freedom to use Generative AI to help contribute to this project, and can also choose not to use it if they'd prefer. ALL uses of Generative AI must respect the following rules:

- **Disclose AI use explicitly.** If AI tools contributed meaningfully to your PR (code, tests, or description), say so in the PR description. 
- **Review all AI-generated output before submitting.** You are responsible for all code or other material you submit, including its quality and appropriateness for contribution.
- **Understand the code you are submitting.** You must be able to explain what the proposed changes do and why they are correct. If a reviewer asks about your implementation and your honest answer is "I'm not sure, the AI did it," the PR is not ready, and your PR will automatically be closed.

## 5. Release Policy

The project should follow the [Semantic Versioning](https://semver.org/) convention. The format used is MAJOR.MINOR.PATCH where:
- **MAJOR:** Introduces incompatible changes.
- **MINOR:** Introduces new backward-compatible features.
- **PATCH:** Introduces backward-compatible bug fixes.

### Release Pattern

Releases of the project will be published through GitHub. Each release must include a version tag (as described in the Semantic Versioning convention), a short description of the change, and a summary of new features and bug fixes. 

### Release Frequency

New versions of the project will not follow a specific time schedule, and instead should be released on specific conditions, such as reaching an important project milestones, at the end of significant development phases, and when a stable version is ready for delivery. A release should only be published after the relevant tests and quality checks have passed.


--- 

All contributors should follow these guidelines to maintain code quality, consistency and collaboration throughout the project.
