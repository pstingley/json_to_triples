# json_to_triples

**Author:** Patrick Stingley

## Overview

**json_to_triples** helps automate the process of creating a proper GitHub repository for projects saved locally, with several additional utilities especially useful for data and Python-based projects.

This utility streamlines setting up a new GitHub repository, handling GitHub CLI authentication, large-file management (with warnings/auto-ignoring problematic files), automated README generation (using OpenAI GPT-4), and the entire sequence of Git-branching and initial push.

## What This Does

- **Initializes your local directory as a Git repository** (if needed).
- **Handles large files**: warns about files ≥50MB, and auto-adds files ≥100MB to `.gitignore` to prevent GitHub push failures.
- **Generates a professional README.md** using OpenAI GPT-4, summarizing your actual code files and explaining the repository.
- **Authenticates with GitHub CLI** and prompts login if not configured.
- **Creates a new GitHub repo** (public or private per your choice), or links to an existing remote.
- **Performs initial commit and pushes to GitHub**.
- Provides a quick and tidy way to publish local projects, ensuring best practices with minimal manual setup.

> **Note:** Despite the repo name, the present code is a generalized GitHub helper (rather than a JSON-to-triples converter). The included code automates repo setup, large-file handling, and README creation. Actual data-triple conversion scripts are not part of the listed files.

## Usage (Typical Workflow)

1. Place `create_github_repo.py` in the root of your working/project folder.
2. In terminal/command prompt, run:
   ```bash
   python create_github_repo.py
   ```
3. Follow prompts for:
    - GitHub repository name
    - Public/private selection

4. The script will:
    - Install the `openai` Python package if not present.
    - Check GitHub CLI (`gh`) install and login status.
    - Warn/ignore large files as appropriate and update `.gitignore`.
    - Auto-generate a README.md using GPT-4, summarizing the code files in the directory.
    - Initialize and configure Git repository if not already present.
    - Create or link to a GitHub remote repo.
    - Add, commit, and push all files to the remote repository on the `main` branch.

## Example Use Case

- Quickly publish a data science or Python project to GitHub, including large notebooks/data and a coherent README without hand-writing it.
- Avoid failed pushes due to large files via automated checks.
- Ensure your project always contains a meaningful, readable README.

## Summary of Files

### create_github_repo.py

- **Main script for all automation**
- **Key functionalities:**
    - Checks and installs `openai` package if needed.
    - Verifies presence/version of GitHub CLI; runs `gh auth login` if not authenticated.
    - Scans the directory for large files, warns for files ≥ 50MB, auto-ignores files ≥ 100MB by updating `.gitignore`.
    - Summarizes Python files in the directory (up to 8,000 characters each) and queries OpenAI GPT-4 to write a professional README.md based on the code and project context.
    - Sets up Git locally if needed, adds files, commits, manages branches.
    - Creates or links to the target GitHub repo (public or private).
    - Pushes all code to GitHub and provides the repository URL at the end.
- **User prompts:** for repository name and public/private status.

---

## Requirements

- **Python 3.7+**
- **GitHub CLI (`gh` command):** [Installation Instructions](https://cli.github.com/)
- **Git**
- **OpenAI API key** (Must be available in your environment for the OpenAI package to work)

## Notes

- The script assumes the GitHub username/repo will be under `pstingley/`, but you can modify this as needed.
- Modify or expand the core logic for further automation (e.g., supporting additional file types for README summary).

---

## License

MIT License (c) Patrick Stingley

---

**Created with ❤️ by Patrick Stingley**