# Security Policy

## 1. Overview

Security is a priority for Secure Login for Websites on Windows.

We appreciate responsible security research and encourage the private reporting of vulnerabilities that may affect the project, its users, or its dependencies.

## 2. Supported Versions

Until an official support matrix is published, security support should be considered subject to maintainer confirmation.

| Version | Security Support |
|---|---|
| Latest stable release | Intended support; confirm with maintainers |
| Previous releases | Case-by-case |
| Development builds | Best effort |

Maintainers should update this table when formal release support is established.

## 3. Reporting a Vulnerability

Please do not publicly disclose an unpatched security vulnerability.

Use GitHub's private vulnerability reporting feature if enabled for this repository.

Repository:

https://github.com/PlanetCliq/secureloginforwebsitesonwindows

If private vulnerability reporting is unavailable, contact the repository owner through a verified private contact channel.

Do not assume that a public issue is an appropriate place for sensitive security details.

## 4. Information to Include

A useful security report should include:

- Vulnerability title.
- Affected version or commit.
- Affected component.
- Vulnerability classification, if known.
- Security impact.
- Preconditions.
- Safe reproduction description.
- Relevant logs with secrets removed.
- Suggested mitigation, if available.

Never include real passwords, authentication tokens, private keys, or personal data in a report.

## 5. Potential Security Issues

Examples include:

- Authentication bypass.
- Authorization failures.
- Credential disclosure.
- Insecure credential storage.
- Session management weaknesses.
- Insecure communication.
- Improper input validation.
- Sensitive information leakage.
- Dependency vulnerabilities.
- Unsafe local privilege assumptions.
- Insecure configuration defaults.
- Unexpected external network communication.

## 6. Responsible Disclosure

We request that researchers:

- Report findings privately.
- Avoid accessing or modifying other users' information.
- Avoid destructive testing.
- Avoid service disruption.
- Avoid social engineering.
- Avoid persistence or unnecessary data collection.
- Allow maintainers reasonable time to investigate.
- Coordinate public disclosure with maintainers.

## 7. Response Process

The intended process is:

1. Receive the report.
2. Acknowledge receipt when practical.
3. Assess severity and impact.
4. Verify the issue.
5. Identify affected versions.
6. Develop a mitigation or correction.
7. Test the correction.
8. Prepare an advisory where appropriate.
9. Coordinate disclosure.
10. Publish a fix and security notice.

Response timelines depend on severity, reproducibility, and maintainer availability.

## 8. Security Best Practices

Users should:

- Obtain software from the official repository.
- Verify release integrity when verification metadata is provided.
- Keep their Windows environment updated.
- Avoid sharing credentials.
- Use strong authentication practices.
- Avoid running untrusted builds.
- Review security notices.
- Use trusted dependencies.

## 9. Secrets and Sensitive Information

Project contributors must never commit:

- Passwords.
- Access tokens.
- API secrets.
- Private keys.
- Personal authentication data.
- Production session information.
- Sensitive configuration files.

If a secret is accidentally committed, removing it from the latest commit is not sufficient. The affected credential should be revoked or rotated.

## 10. Security Advisories

Verified vulnerabilities may be documented through GitHub Security Advisories.

Advisories should accurately describe:

- Affected versions.
- Impact.
- Severity.
- Mitigation.
- Fixed versions.
- Disclosure status.

## 11. Scope Limitations

This policy applies to security issues affecting the repository and its maintained software.

Third-party services, websites, operating systems, and external applications remain subject to their respective security reporting policies.

## 12. Contact

Security contact: Repository owner's verified private security reporting channel.

Maintainers should ensure that a working private reporting method is available before announcing this policy as fully operational.

Thank you for helping protect the project and its users.
