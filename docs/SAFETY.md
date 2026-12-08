# Working safely with Hermida on GitHub

## Before you post

> [!WARNING]
> Public repositories can be read, copied, and indexed. A later edit does not guarantee that an earlier version disappears.

Check screenshots and attachments for passwords, API tokens, cookies, recovery codes, personal contact details, invoices, customer names, and private URLs. Use a small synthetic example instead of exporting client data.

## Verify the destination

Start from [hermida.app](https://hermida.app) and the links in this repository. Check the hostname before signing in or sharing files. A logo, familiar display name, or GitHub avatar alone is not proof of identity.

Never post a password or recovery code in an issue. Treat unexpected requests to install software, authorize an app, or change a payment destination as something to verify through an established private contact.

## Download and code tips

Review what a command does before running it. Avoid pasting access tokens into terminal commands, chat messages, or URLs. Inspect pull requests and dependency changes before merging them. Keep secrets outside Git and use the hosting platform's secret storage when a real project needs credentials.

## When something goes wrong

| Situation | First step |
| --- | --- |
| A secret was committed | Revoke or rotate it at its issuer; contact the maintainer privately |
| A screenshot exposed client information | Remove the public attachment and coordinate a private incident review |
| You suspect a vulnerability | Follow [private reporting guidance](../SECURITY.md) |
| A service appears unavailable | Check [status](https://hermida.app/status) and contact [Care](https://hermida.app/care) |
| You find a misleading or broken public link | Open a sanitized repository issue |

Security alerts are signals to investigate. A green check does not establish that every system is safe.
