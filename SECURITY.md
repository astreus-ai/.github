# Security Policy

This policy applies to every repository under [astreus-ai](https://github.com/astreus-ai) that does not ship its own `SECURITY.md`.

## Reporting a vulnerability

Please do not report security vulnerabilities through public issues, discussions, or pull requests.

Report them privately through GitHub instead:

1. Open the affected repository on GitHub.
2. Go to the **Security** tab.
3. Click **Report a vulnerability**.

The form lives at `https://github.com/astreus-ai/<repository>/security/advisories/new`. Your report stays visible only to you and the maintainers until an advisory is published.

## What to include

A useful report usually contains:

- The affected repository and the package version, release, or commit you tested.
- The type of issue (for example API key or credential exposure, prompt injection that leads to unintended tool or MCP calls, command or path injection, unsafe deserialization, or a vulnerable dependency).
- Step-by-step instructions to reproduce it, plus any proof-of-concept code, agent configuration, or prompts.
- The impact you expect an attacker could achieve.
- Any suggested fix or mitigation, if you have one.

Please only test against your own accounts, API keys, and local deployments. Do not access other people's data or disrupt services you do not own.

## Pre-1.0 software

Astreus is pre-1.0 and its APIs can still change between releases. It has not been independently audited. Review what your agents are allowed to do, such as which tools and MCP servers they can call, before running them against production data or systems.

## What happens next

This is a small, independently maintained project, so there are no guaranteed response times. Reports are read and handled on a best-effort basis:

- The report is reviewed and you may be asked follow-up questions in the private advisory.
- If the issue is confirmed, a fix is prepared, and the advisory is published once a fix or mitigation is available.
- With your permission, you are credited in the published advisory.

## Supported versions

Unless a repository states otherwise, only the latest release or the current default branch receives security fixes.
