# Security policy

Do not publish credentials, API keys, passwords, private keys, tokens, certificates, device identifiers, or personal data in issues, pull requests, or commits.

Report suspected vulnerabilities privately to the repository maintainer through GitHub's private vulnerability reporting feature, if enabled. Do not include exploit details or sensitive data in a public issue. If a secret may have been exposed, revoke or rotate it immediately; removing it from the latest commit does not remove it from Git history.

This repository runs automated secret scanning on pushes and pull requests. Use environment variables, an OS credential store, or a managed secret service for runtime credentials.
