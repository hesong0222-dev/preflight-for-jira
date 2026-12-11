# Preflight for Jira - Support

Preflight adds a readiness check (pass, warn or block, with evidence links) to Jira work items, to a Rovo agent and to MCP tools.

## Getting help
Open an issue in this repository's Issues tab and include:
- what you did (panel, Rovo agent or MCP tool),
- the result you expected and the result you got,
- the finding id shown, if any (for example `blockers-open`).

Do not include confidential work item content.

## Common questions
- A check shows `unknown`: a Teamwork Graph query failed, often because of a rate limit. Wait a few seconds and select Re-check.
- A recent comment is not counted: new activity reaches the Teamwork Graph after two to three minutes.
- Results look empty: confirm that all Teamwork Graph scopes were approved when the app was installed.
