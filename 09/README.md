# GitHub Actions Demo

## Setup

This lab uses [uv](https://docs.astral.sh/uv/) to manage the Python environment and dependencies.

Install uv if it is not already installed:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Create the virtual environment and install dependencies:

```bash
uv sync
```

Run the app:

```bash
uv run streamlit run main.py
```

## Review the workflow 
```bash
cat .github/workflows/integrate.yml
```

## Create repostiory
Create a github repository in your personal account.

## Clone repository
```bash
git clone your-repo-url
```

## Copy the content
Copy the content of the current directory to your new repository
```bash
cp -rf . path/to/my-new-repo
```

## Commit and push
Commit and push the new content to github
```bash
git add .
git commit -m "Add initial content"
git push
```
