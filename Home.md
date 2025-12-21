Welcome to the pi-log wiki!
# pi-log — Shell Environment Troubleshooting Summary  
(macOS → VS Code → pyenv → pre-commit)

## Overview
This document summarizes the investigation and resolution of issues involving VS Code launching the wrong shell, pyenv not initializing, and pre-commit failing to locate Python 3.10 for the ansible-lint hook.

## 1. Initial Symptoms
- VS Code terminals were launching `bash` instead of `zsh`.
- pyenv initialization was not occurring inside VS Code.
- `python3.10` was not discoverable in VS Code, even though it worked in Terminal.app.
- pre-commit failed to build the ansible-lint hook environment due to missing Python 3.10.

## 2. Root Causes Identified

### 2.1 VS Code Shell Mismatch
- VS Code was ignoring the user-level setting:
  ```
  "terminal.integrated.defaultProfile.osx": "zsh"
  ```
- VS Code continued launching `/bin/bash` due to cached profile state.

### 2.2 pyenv Not Loading
- Because VS Code was launching bash, `.zshrc` was never sourced.
- pyenv shims were not added to `$PATH`.

### 2.3 pre-commit Interpreter Discovery Failure
- pre-commit attempted to create a Python 3.10 environment for ansible-lint.
- VS Code’s bash shell could not locate `python3.10`, causing hook installation failure.

## 3. Corrective Actions

### 3.1 Verified macOS Login Shell
Checked the system shell:
```
dscl . -read /Users/$USER UserShell
```
Output:
```
UserShell: /bin/zsh
```

### 3.2 Forced VS Code to Use zsh
- Used `Terminal: Select Default Profile` to explicitly select `zsh`.
- Cleared VS Code’s cached terminal state.
- Fully restarted VS Code.

### 3.3 Ensured pyenv Initialization in `.zshrc`
Added:
```
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

### 3.4 Verified pyenv in VS Code
Confirmed:
```
which python3.10
```
Output:
```
/Users/jebbaugh/.pyenv/shims/python3.10
```

## 4. pre-commit Resolution

### 4.1 Removed Conflicting ansible-lint Overrides
The previous configuration attempted to install:
- `ansible-lint==23.12.2` (manual pin)
- `ansible-lint 0.1.dev1` (from the hook repo)

This caused pip dependency resolution failure.

### 4.2 Updated `.pre-commit-config.yaml`
Replaced the hook with:
```
default_language_version:
  python: python3.10

repos:
  - repo: https://github.com/ansible/ansible-lint
    rev: v24.2.0
    hooks:
      - id: ansible-lint
        name: ansible-lint (pi-log)
        files: ^ansible/
```

### 4.3 Rebuilt Hook Environments
```
pre-commit clean
pre-commit install
pre-commit run --all-files
```

Result: all hooks passed successfully.

## 5. Final State
- VS Code now launches `zsh` consistently.
- pyenv initializes correctly inside VS Code.
- `python3.10` is available to pre-commit.
- ansible-lint installs without version conflicts.
- The development environment is stable and reproducible.
