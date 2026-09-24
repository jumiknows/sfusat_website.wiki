# Getting Started

Welcome to the SFUSAT website team.

This guide will help you get the website running on your computer and make your first contribution.

## 1. Get access

Ask the website team lead for access to the repository:

https://github.com/jumiknows/sfusat_website

You will also need a GitHub account and access to the SFUSAT Website project board.

## 2. Install the tools

Install these tools on your computer:

- Git: https://git-scm.com/downloads
- Node.js 20: https://nodejs.org/
- Visual Studio Code: https://code.visualstudio.com/

After installing them, open a terminal and check that Git, Node.js, and npm are available.

```bash
git --version
node --version
npm --version
```

## 3. Download the website

Open a terminal and run:

```bash
git clone https://github.com/jumiknows/sfusat_website.git
cd sfusat_website
```

If you already downloaded the repository, open its folder instead of cloning it again.

## 4. Run the website

Install the project dependencies:

```bash
npm ci
```

Start the local development server:

```bash
npm start
```

Open the local address shown in your terminal, usually http://localhost:3000.

You should now see the website running on your computer.

## 5. Find your first task

Open the [website issues](https://github.com/jumiknows/sfusat_website/issues).

Choose a small issue, read its requirements, and let the team know you are working on it.

Check the SFUSAT Website project board to see what is ready to start.

## 6. Make your changes

Create a branch for your task:

```bash
git switch main
git pull
git switch -c fix/short-task-name
```

Make and test your changes locally.

Before submitting your work, run:

```bash
npm run check
```

Fix any reported errors before continuing.

## 7. Submit a pull request

Commit and push your changes:

```bash
git add .
git commit -m "Describe your change"
git push -u origin fix/short-task-name
```

Open the repository on GitHub and create a pull request into `main`.

Link the issue you worked on and explain how you tested the change.

Wait for the required checks and review before merging.

## Need help?

Read the [Contributing guide](https://github.com/jumiknows/sfusat_website/blob/main/CONTRIBUTING.md) for the current development workflow.

If setup fails, share the command you ran and the error message with the website team. Do not share passwords or access tokens.

[Return to Home](Home)