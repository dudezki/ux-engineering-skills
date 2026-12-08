# Contributing to UX Engineering Skills

Thanks for helping improve this skill. The goal is short, practical, production-tested UI/UX guidance that AI coding agents (Claude Code, Codex, Cursor) can apply correctly.

## Ways to contribute

- **Propose a method:** open a [New method proposal](../../issues/new?template=new-method.md) issue first.
- **Improve a method:** fix unclear guidance, add an example, or tighten an audit checklist.
- **Report a problem:** wrong or outdated advice, broken links, or unsafe recommendations.
- **Share a real case:** tell us how a method worked (or failed) in a real product.

Good first issues are labelled [`good first issue`](../../labels/good%20first%20issue).

## Before you start

1. Search existing issues and pull requests to avoid duplicates.
2. For anything bigger than a typo, open an issue and wait for a maintainer reply before writing a lot of code or text.

## Method standards

Each method lives in `ux-engineering/references/<method-name>.md` and follows the same structure as the existing files:

- **Use when:** the concrete situation where the method applies.
- **Principles:** short, testable rules.
- **Implementation requirements:** what must be true in code or design.
- **Audit checks:** questions a reviewer can answer yes or no.

Every method must:

- Be specific enough to verify. "Make it accessible" is not a principle; "Status is announced to assistive technology" is.
- Name what it does not cover or when not to use it.
- Keep payments, deletion, and permissions server-enforced. Do not present them as UI-only choices.
- Avoid brand names, paid products, or copied text from third-party sources. Write original guidance and cite standards (for example WCAG) where relevant.

When you add a method:

1. Use the next free ID (M010, M011, ...). Do not reuse retired IDs.
2. Add a row to the method index in `ux-engineering/SKILL.md`.
3. Add an entry under **Unreleased** in `CHANGELOG.md`.

## Pull request checklist

- [ ] Linked to an issue (or explained why not needed)
- [ ] Method IDs and index updated if a method was added or renamed
- [ ] Principles are testable and examples are original
- [ ] `CHANGELOG.md` updated under **Unreleased**
- [ ] No secrets, personal data, or proprietary material

## Review process

- Maintainers review pull requests, usually within a week. Ask for a review after a few days of silence.
- Changes to the method index, IDs, or cross-cutting rules need maintainer approval.
- Maintainers may ask for smaller pull requests. Splitting a large change is normal.

## Conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be published under the same license as this project.
