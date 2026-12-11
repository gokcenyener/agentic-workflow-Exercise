---
name: copilot-smoke-test
description: Test Copilot CLI inference in GitHub Actions.
on:
  workflow_dispatch:
  push:
    branches:
      - debug-copilot-cli
permissions:
  contents: read
model-routing: false
engine:
  id: copilot
  copilot-sdk: false
safe-outputs:
  noop:
---

# Copilot Smoke Test

Respond with the word SUCCESS.
Do not modify any files.
Use noop to report successful completion.