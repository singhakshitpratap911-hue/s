# APEX GitHub Profile — Setup

This repository adapts the supplied animated GitHub profile-card project for **Akshit Pratap Singh (APEX)**.

## Before publishing
- Replace `YOUR_GITHUB_USERNAME` with the exact GitHub username in the README, `profile/render.py`, `gen_terminal.py`, and workflow files.
- Add your public LinkedIn URL and email in `README.md`.
- Review the generated cards for any remaining sample metrics or project-specific details before enabling scheduled workflows.
- Keep `GITHUB_TOKEN` configured in repository Actions secrets if the renderer needs authenticated GitHub API access.

## Current profile positioning
CSE student focused on AI/ML, cybersecurity, Python, and practical software projects. Featured projects are based on the project details previously shared; revise them if their names or status have changed.

## Local rendering
Install the dependencies used by the original project, then run:
```bash
python profile/render.py
```
