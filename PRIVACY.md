# Preflight for Jira - Privacy Policy

Last updated: December 12, 2026

Preflight is a Forge app that checks whether a Jira work item is ready to ship.

## What the app reads
When you open the Preflight panel, ask the Preflight Rovo agent, or call a Preflight MCP tool, the app reads the following as the current user, limited to what that user is already allowed to see:
- Jira work item fields, links, child work items, due dates, fix versions and the assignee's count of unfinished work items.
- Teamwork Graph data related to the work item: recent comments, linked goals, linked pull requests, linked deployments, and the teams and team members of the assignee or reporter.

## What the app stores
Nothing. The app has no storage module and keeps no database. Each check is computed on request and returned to the user.

## What leaves Atlassian
Nothing. The app runs on Atlassian Forge, makes no calls to external services and uses no language model of its own.

## Logs
Forge application logs may contain the work item key and an error message when a check fails. They contain no work item content.

## Changes and contact
Changes to this policy are published on this page. For questions, use the support page linked from the app listing.
