# Contributing to Secure Login for Websites on Windows

Thank you for your interest in contributing to Secure Login for Websites on Windows.

This project welcomes meaningful contributions that improve reliability, usability, maintainability, documentation, compatibility, and security.

**Repository:** https://github.com/PlanetCliq/secureloginforwebsitesonwindows

## 1. Contribution Principles

All contributions should prioritize:

- Security and privacy.
- Reliable authentication-related behavior.
- Windows compatibility.
- Clear and maintainable implementation.
- Appropriate error handling.
- Accurate documentation.
- Backward compatibility where practical.
- Responsible handling of credentials and sensitive information.

Contributors must not introduce undocumented data collection, credential exposure, unauthorized access functionality, or insecure authentication shortcuts.

## 2. Before Contributing

Before beginning work:

1. Read the README.
2. Review existing project documentation.
3. Check existing issues and pull requests.
4. Search for existing implementations of the proposed change.
5. Identify potential security or compatibility implications.

For substantial changes, open an issue first to discuss the proposed implementation.

## 3. Types of Contributions

We welcome:

- Bug fixes.
- Security improvements.
- Windows compatibility improvements.
- Authentication workflow improvements.
- Performance optimizations.
- Documentation improvements.
- Test coverage improvements.
- Accessibility improvements.
- Dependency updates.
- Build and development tooling improvements.

## 4. Development Environment

Use a supported Windows development environment.

Before submitting changes, identify the actual runtime, compiler, framework, SDK, and dependency requirements from the repository.

Do not introduce a new framework or dependency without explaining why it is necessary.

## 5. Coding Standards

Contributions should:

- Follow existing project conventions.
- Use descriptive variable and function names.
- Keep functions focused.
- Avoid unnecessary complexity.
- Validate external input.
- Handle failures explicitly.
- Avoid logging passwords, tokens, session identifiers, or other secrets.
- Use secure storage mechanisms when applicable.
- Minimize permissions and privileges.
- Avoid hardcoded credentials and private keys.

## 6. Security Requirements

Security-sensitive changes require additional care.

Never:

- Commit real credentials.
- Commit API keys or access tokens.
- Include private certificates or signing keys.
- Store plaintext passwords unnecessarily.
- Disable security validation to simplify testing.
- Add undocumented network communication.
- Bypass authentication or authorization checks.
- Expose sensitive information through logs.

Use synthetic test accounts and test data.

## 7. Testing

Run all applicable tests before submitting a pull request.

Testing should cover:

- Normal usage.
- Invalid input.
- Missing configuration.
- Unexpected failures.
- Relevant Windows versions.
- Authentication-related edge cases.
- Security-sensitive behavior.
- Regression scenarios.

Document tests that cannot be executed in your environment.

Do not claim that tests passed unless they were actually executed.

## 8. Pull Request Requirements

A pull request should include:

- A clear title.
- A concise description.
- The reason for the change.
- Related issue references.
- Testing performed.
- Compatibility implications.
- Security implications where applicable.
- Screenshots when visual changes require them.

Keep changes focused and avoid unrelated modifications.

## 9. Commit Messages

Use descriptive commit messages.

Examples:

- `docs: improve installation instructions`
- `fix: handle invalid configuration`
- `test: expand authentication coverage`
- `security: improve sensitive-data handling`
- `refactor: simplify login workflow`

## 10. Dependency Changes

Before adding or upgrading dependencies:

- Evaluate maintenance status.
- Review licensing.
- Check known vulnerabilities.
- Avoid unnecessary packages.
- Document significant version changes.
- Test compatibility with the supported environment.

## 11. Documentation

Documentation contributions should be accurate, understandable, and consistent with the implementation.

Do not document features that do not exist.

## 12. Review Process

Maintainers may request:

- Additional tests.
- Code changes.
- Documentation changes.
- Security review.
- Compatibility verification.

A pull request may be declined if it introduces unacceptable security risks or does not align with project objectives.

## 13. Reporting Problems

Use GitHub Issues for ordinary bugs and feature requests.

Do not publish exploitable security vulnerabilities in public issues. Follow [SECURITY.md](SECURITY.md) instead.

## 14. Code of Conduct

All contributors must follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## 15. License and Ownership

By submitting a contribution, you agree that:

- You have the legal right to submit it.
- Your contribution does not knowingly violate third-party rights.
- You identify relevant third-party code and licenses.
- You accept the repository's applicable contribution and licensing terms.

No additional copyright assignment is implied by submitting a pull request.

Thank you for helping improve the project.
