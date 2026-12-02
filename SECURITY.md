# Security policy

## Supported code

Security fixes target the current `main` branch and the latest release. Older releases do not have a separate security maintenance commitment; a fix may require upgrading. Include the exact release tag or commit SHA in every report, because installer and package version numbers may differ.

## Report a vulnerability privately

Email [davisogega8@gmail.com](mailto:davisogega8@gmail.com) with the subject `Interview Agent security report`. Do not open a public issue or pull request containing vulnerability details.

If the repository offers a **Report a vulnerability** button on its [Security Advisories page](https://github.com/davytheprogrammer/interview-agent/security/advisories), you can use that private channel instead. It is available only when GitHub private vulnerability reporting is enabled.

Include:

- A description of the vulnerability and its likely impact.
- The affected release or commit, operating system, installation method, and relevant provider or model.
- Minimal reproduction steps or a proof of concept using synthetic data.
- Any access or configuration required to reproduce the issue.
- Redacted logs or screenshots, and a suggested fix if you have one.

Do not send live API keys, tokens, private recordings, transcripts, or other people's data. If a key has been exposed, revoke or rotate it with the provider.

## What happens next

The maintainer will review the report, request missing details, and coordinate a fix and disclosure through the private reporting channel. Response and fix times depend on severity, reproducibility, and maintainer availability; there is no guaranteed response window. Please coordinate public disclosure so affected users have a chance to update.

## Relevant security boundaries

Reports may concern credential handling, unintended audio or screen capture, failure to stop capture, unintended transmission to a provider, local history or export exposure, native command permissions, subprocess execution, or installer integrity.

Live transcription and AI requests use external providers. Use synthetic content when reproducing a problem. Provider-side vulnerabilities should also be reported to the provider through its security channel.

Window capture exclusion depends on the operating system and the screen-sharing application. It is not a guarantee of invisibility. Ordinary compatibility or device issues belong in the bug report form; use the private channel when unintended exposure or another security impact is involved.
