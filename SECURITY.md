# Security and vulnerability reporting

## Report privately

If you suspect a security vulnerability in this repository, open its [Security advisories page]([https://github.com/RoboRocco/Hermida-Technologies/security/advisories](https://github.com/Hermida-Technologies/Hermida-Technologies/security/advisories)) and choose **Report a vulnerability**. Private vulnerability reporting is enabled.

For a concern about a hosted Hermida service, start with the [website security page](https://hermida.app/security) or [Hermida Care](https://hermida.app/care). Ask for a private reporting channel before sending sensitive evidence.

> [!WARNING]
> Do not disclose a vulnerability, credentials, client data, or exploit details in a public issue or pull request.

Include the affected URL or file, a clear description of the impact, minimal reproduction steps, and sanitized evidence. Use accounts and systems you are authorized to test. Stop if you encounter another person's data; report the location without downloading or redistributing it.

## If a credential is exposed

Revoke or rotate it through the issuing service immediately. Removing a line from the latest commit does not remove it from history. Notify the maintainer privately, then coordinate any history cleanup and downstream remediation.

## Scope and expectations

This repository contains company documentation and collaboration resources. It does not distribute the hosted platform's application source. There are no versioned software releases to support here at present. This policy does not establish a bounty, response-time guarantee, or authorization to test third-party systems.

## Repository controls

As checked December 7, 2026: private vulnerability reporting, dependency graph, Dependabot alerts, secret scanning, and push protection are enabled. These controls help detect specific risks; they are not a security certification or proof that the website or repository has no vulnerabilities. CodeQL needs eligible application code and has not been configured for this documentation repository.
