# CONTRIBUTING.md

# Contributing to ShopFlow

Welcome to the ShopFlow engineering team.

This document defines the common development workflow and collaboration standards followed by all developers.

## 1. Team Principles

- Work on assigned Jira issues or approved team tasks.
- Keep code changes small and reviewable.
- Communicate blockers early.
- Document important technical decisions.
- Give constructive code reviews.
- Never commit passwords, API keys, tokens, private keys or real customer data.

## 2. Before Starting Development

1. Confirm your Jira issue and acceptance criteria.
2. Make sure the task is assigned to you.
3. Pull the latest `main` branch.
4. Create a feature branch.
5. Discuss API contracts with other developers if your change affects multiple services.

## 3. Branch Naming Convention

Use the following naming conventions:

| Type | Example |
|---|---|
| Feature | `feature/SHOP-123-product-search` |
| Bug fix | `bugfix/SHOP-124-fix-order-total` |
| Documentation | `docs/SHOP-125-api-guide` |
| Maintenance | `chore/SHOP-126-update-dependencies` |

Before Jira is configured, descriptive branch names without issue keys are acceptable.

Never commit feature work directly to `main`.

## 4. Commit Message Convention

Follow Conventional Commits:

- `feat:` New functionality
- `fix:` Bug fixes
- `test:` Adding or updating tests
- `refactor:` Code restructuring
- `docs:` Documentation changes
- `chore:` Maintenance work

Examples:

```text
feat: add product creation API
fix: correct order total calculation
test: add product service unit tests
refactor: improve order validation
docs: update API documentation
```

When Jira is available, include the ticket ID:

```text
feat(SHOP-123): add product search API
```

## 5. Development and Testing

Every developer must:

- Follow existing project coding conventions.
- Write unit tests for new functionality.
- Update existing tests when behaviour changes.
- Run relevant tests before opening a PR.
- Run the build locally.
- Explain any tests that could not be executed.

Use the setup and test commands documented in each repository's README.

## 6. Pull Request Process

Every change must follow this workflow:

1. Create a feature branch.
2. Implement the assigned task.
3. Write and execute tests.
4. Commit and push changes.
5. Open a Pull Request targeting `main`.
6. Include the Jira ticket ID when available.
7. Request at least one review.
8. Address review comments.
9. Resolve all review conversations.
10. Obtain fresh approval after new reviewable changes.
11. Merge after all required checks pass.

**Rules:**

- No direct pushes to `main`.
- Developers must not approve their own PRs.
- PR authors are responsible for addressing review feedback.
- Never merge unresolved review discussions.

## 7. Code Review Responsibilities

Reviewers should check:

- Business logic correctness.
- Code readability and maintainability.
- Proper exception handling.
- Input validation.
- Security and authorization.
- Unit and integration tests.
- API compatibility.
- Database query efficiency.
- Unnecessary code duplication.

Code reviews should be constructive and technically justified.

## 8. Definition of Done

A Jira task can be marked Done only when:

- Acceptance criteria are satisfied.
- Implementation is complete.
- Relevant tests pass.
- Code review is approved.
- Review conversations are resolved.
- Required CI checks pass, when configured.
- Documentation is updated where necessary.
- No credentials or secrets are committed.
- Changes are merged into the target branch.
- Jira status is updated.

## 9. Security Guidelines

- Never hardcode passwords or API secrets.
- Use environment variables for local configuration.
- Keep real `.env` files out of Git.
- Maintain safe `.env.example` files.
- Never expose production credentials.
- Report suspected credential leaks immediately.
- Rotate any exposed credentials.

## 10. Cross-Service Development

When a feature involves multiple microservices:

1. Identify all affected repositories.
2. Discuss API contracts.
3. Agree on request and response structures.
4. Coordinate implementation between developers.
5. Create linked Jira tasks where necessary.
6. Agree on integration and testing order.
7. Validate the complete end-to-end flow.

## 11. Team Communication

Our communication tools:

- WhatsApp: Daily coordination and quick updates.
- Google Meet: Technical discussions and team meetings.
- GitHub: Code discussions and reviews.
- Jira: Tasks, requirements, bugs and sprint tracking.

Every developer should communicate:

- What was completed yesterday.
- What they plan to do today.
- Whether they have blockers.

Important technical decisions should be documented in Jira or GitHub rather than remaining only in WhatsApp messages.

---

**Remember:** We are building ShopFlow as a professional engineering team. Quality, collaboration, accountability and continuous learning are everyone's responsibility.