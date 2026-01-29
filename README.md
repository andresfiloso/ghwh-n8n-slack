# GitHub → n8n PR Notifications

This repository is used to test and validate a GitHub webhook integration with **n8n**.

## Purpose

The goal is to trigger workflows when Pull Requests change state (opened, ready for review, labeled, merged) and send notifications to external systems (e.g. Slack, Jira).

## How it works (initial scope)

- GitHub sends **Pull Request events** via webhook
- n8n receives and processes the payload
- Only non-draft PRs are considered
- Notifications are sent downstream (Slack in later steps)

## Usage

1. Create a new branch
2. Open a Pull Request (non-draft)
3. Observe the webhook event being received by n8n

This README exists mainly to enable PR creation and iteration.

This change is committed to test the GitHub → n8n integration.
