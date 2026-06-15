# GitHub Actions Workflows Assignment

## Overview

This repository contains GitHub Actions workflows that demonstrate job dependencies, workflow automation, and multi-platform execution using GitHub Actions.

---

## Workflow 1: Dependent Jobs Workflow

**File:** `.github/workflows/dependent-jobs.yml`

### Purpose

This workflow demonstrates how jobs can be executed in a specific sequence using dependencies.

### Trigger

The workflow runs whenever code is pushed to the `main` branch.

### Jobs

1. **build**

   * Simulates building an application.
   * Prints a build message and waits using a sleep command.

2. **test**

   * Depends on the successful completion of the build job.
   * Simulates running tests.

3. **deploy**

   * Depends on the successful completion of the test job.
   * Simulates deploying the application.

### Concepts Demonstrated

* Job dependencies using `needs`
* Sequential workflow execution
* Workflow automation on push events

---

## Workflow 2: Multi-Platform Workflow

**File:** `.github/workflows/multi-platform.yml`

### Purpose

This workflow demonstrates how GitHub Actions can run jobs on multiple operating systems simultaneously.

### Trigger

The workflow runs whenever a pull request is created against the `main` branch.

### Jobs

1. **ubuntu-job**

   * Runs on Ubuntu.
   * Displays Linux system information.
   * Creates and displays a text file.

2. **windows-job**

   * Runs on Windows.
   * Displays Windows system information.
   * Creates and displays a text file.

3. **macos-job**

   * Runs on macOS.
   * Displays macOS system information.
   * Creates and displays a text file.

### Concepts Demonstrated

* Parallel job execution
* Multi-platform testing
* Repository checkout using `actions/checkout@v4`
* Operating system specific commands

---

## Key GitHub Actions Concepts

### needs

The `needs` keyword creates dependencies between jobs. A job will only start after the jobs it depends on have completed successfully.

Example:

```yaml
test:
  needs: build
```

### runs-on

The `runs-on` keyword specifies the operating system used by the GitHub Actions runner.

Examples:

```yaml
runs-on: ubuntu-latest
runs-on: windows-latest
runs-on: macos-latest
```

### env

Environment variables can be defined at the workflow, job, or step level and reused throughout the workflow.

Example:

```yaml
env:
  APP_NAME: DemoApp
```

This helps avoid hardcoding values and improves workflow maintainability.

---

## Challenges Faced

### 1. Understanding Job Dependencies

Initially, it was unclear how to make jobs run in a specific order. This was resolved by using the `needs` keyword, which ensures that jobs only execute after their dependencies complete successfully.

### 2. Cross-Platform Commands

Different operating systems use different commands. For example:

* Ubuntu/macOS use `uname -a`
* Windows uses `systeminfo`

Using OS-specific commands allowed each job to demonstrate platform-specific behavior.

### 3. Verifying Parallel Execution

The multi-platform workflow jobs completed very quickly, making it difficult to observe parallel execution. This was resolved by monitoring the workflow in the GitHub Actions dashboard and observing all three jobs starting simultaneously.

---
