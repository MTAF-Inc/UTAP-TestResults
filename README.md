# UTAP – Azure Pipeline Test Results (Intelion Solutions)

This repository integrates **Intelion Solutions UTAP** with **Azure DevOps Pipelines** to trigger test bot execution and publish JUnit test results.

## Structure

```
├── azure-pipelines.yml        # Pipeline definition
└── test-results/
    └── junit-report.xml       # JUnit report from the latest UTAP test run
```

## Pipeline Overview

The pipeline (`azure-pipelines.yml`) does two things:

1. **Triggers the UTAP Test Bot** using the `runTestBot` Azure DevOps extension
2. **Publishes JUnit results** to Azure DevOps Test Plans via `PublishTestResults@2`

## Prerequisites

### 1. Install the runTestBot Extension

Install from the Azure DevOps Marketplace:
[https://marketplace.visualstudio.com/items?itemName=TestBots.runTestBot](https://marketplace.visualstudio.com/items?itemName=TestBots.runTestBot)

### 2. Create a Variable Group named `TestBotSecrets`

Navigate to **Pipelines → Library → Variable Groups** and create a group called `TestBotSecrets` with:

| Variable | Description | Secret |
|---|---|---|
| `JWT_TOKEN` | JWT token generated from Intelion Solutions → Administration → API Tokens | ✅ Yes |
| `TESTBOT_CONFIGURATION` | JSON config copied from the Test Bot Run panel in UTAP | ✅ Yes |

### 3. Self-Hosted Agent

The pipeline targets the `LENOVO-LOQ-Windows` agent. Update the `demands` in `azure-pipelines.yml` to match your agent name if different.

## Test Run Details

| Field | Value |
|---|---|
| Organization | Intelion Solutions |
| Project | UTAP |
| Test Bot | Daily Regression Run |
| Test Run | UTAP Execution – Test Env – Web – TestingBot – Chrome |
| Environment | Test |
| Browser | Chrome / Windows 11 |
| Total Tests | 120 |
| Passed | 107 |
| Failed | 8 |
| Skipped | 5 |

## Reference

Integration guide: [MTAF-Inc/Azure-TestBot-Demo](https://github.com/MTAF-Inc/Azure-TestBot-Demo)
