# Security and vulnerability reporting

## Report privately

For a suspected vulnerability in this repository, open the [Security advisories page](https://github.com/Hermida-Technologies/Hermida-Technologies/security/advisories) and choose **Report a vulnerability**. Private vulnerability reporting is enabled.

For a concern about a hosted Hermida service, start with the [website security page](https://hermida.app/security) or [Hermida Care](https://hermida.app/care). Ask for a private reporting channel before sending sensitive evidence.

> [!WARNING]
> Do not disclose vulnerability evidence, credentials, or client data in a public issue or pull request.

Include the affected URL or file, likely impact, minimal reproduction steps, and sanitized evidence. Use only accounts and systems you are authorized to test. Stop if you encounter another person’s data; report its location without downloading or redistributing it.

## If a credential is exposed

Revoke or rotate it at its issuing service immediately. Removing a line from the latest commit does not remove it from history. Notify the maintainer privately, then coordinate cleanup and downstream remediation.

## Scope and expectations

This repository contains public company documentation and collaboration resources. It does not distribute the hosted platform’s application source, and there are no versioned software releases to support here at present. This guidance does not establish a bounty, response-time guarantee, or authorization to test third-party systems.

## Repository controls

Private vulnerability reporting, dependency visibility, dependency alerts, secret scanning, and push protection help identify specific risks. Their current state is shown in the repository Security tab. They do not certify the website or establish that the repository has no vulnerabilities. CodeQL is not configured for this documentation repository.
