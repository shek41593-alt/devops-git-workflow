# DevOps Git Workflow

## Project Overview

This project demonstrates the implementation of Git best practices for managing a DevOps project. It showcases a professional version control workflow using Git and GitHub, including repository initialization, branching strategies, pull requests, tagging, and project documentation.

The repository follows a structured branching model with dedicated **main**, **development**, and **feature** branches to simulate a collaborative software development environment. It also includes documentation files and Git configuration practices commonly used in modern DevOps teams.

---

## Objectives

* Implement Git version control best practices.
* Manage source code using a structured branching strategy.
* Practice feature-based development and code integration.
* Learn Pull Request (PR) based collaboration.
* Maintain proper project documentation using Markdown.
* Create versioned releases using Git tags.

---

## Technology Stack

| Technology | Purpose                                   |
| ---------- | ----------------------------------------- |
| Git        | Distributed Version Control System        |
| GitHub     | Remote Repository Hosting & Collaboration |
| Markdown   | Project Documentation                     |

---

## Project Structure

```text
devops-git-workflow/
│
├── README.md
├── .gitignore
├── CHANGELOG.md
├── LICENSE
├── docs/
│   ├── setup.md
│   ├── workflow.md
│   └── tasks.md
└── app/
    └── sample.txt
```

---

## Git Workflow

```text
Developer
    │
    ▼
Create Feature Branch
    │
    ▼
Develop Feature
    │
    ▼
Commit Changes
    │
    ▼
Push Feature Branch
    │
    ▼
Create Pull Request
    │
    ▼
Code Review
    │
    ▼
Merge into Dev
    │
    ▼
Testing
    │
    ▼
Merge into Main
    │
    ▼
Create Release Tag
```

---

## Branching Strategy

| Branch      | Purpose                        |
| ----------- | ------------------------------ |
| `main`      | Production-ready code          |
| `dev`       | Integration and testing branch |
| `feature/*` | Individual feature development |

---

## Git Commands Used

### Initialize Repository

```bash
git init
```

### Add Files

```bash
git add .
```

### Commit Changes

```bash
git commit -m "Initial commit"
```

### Create Development Branch

```bash
git checkout -b dev
```

### Create Feature Branch

```bash
git checkout -b feature/readme-update
```

### Push Branch

```bash
git push -u origin feature/readme-update
```

### Merge Branch

```bash
git checkout dev
git merge feature/readme-update
```

### Create Release Tag

```bash
git tag -a v1.0.0 -m "First stable release"
git push origin v1.0.0
```

---

## Repository Features

* Organized project structure
* Git branching strategy
* Feature-based development workflow
* Pull Request integration
* Release version tagging
* Markdown documentation
* Git ignore configuration
* Version-controlled project management

---

## Learning Outcomes

* Gained practical experience with Git and GitHub workflows.
* Implemented branching strategies for collaborative development.
* Managed project versions using Git tags.
* Applied Pull Request-based code review and merge processes.
* Improved repository organization through structured documentation.
* Learned industry-standard version control practices used in DevOps environments.

---

## Future Enhancements

* Integrate GitHub Actions for Continuous Integration (CI).
* Add automated testing workflows.
* Implement branch protection rules.
* Configure release automation.
* Integrate issue tracking and project boards.

---

## Author

**Abhishek K**

DevOps & Cloud Computing Enthusiast | Computer Science Engineering Student
