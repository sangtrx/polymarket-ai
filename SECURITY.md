# Security policy

Polymarket AI is an experimental research codebase. The repository does **not** certify its software for live trading, custody, or handling real funds.

## Report a vulnerability

Please report security issues privately through GitHub's **Report a vulnerability** feature when available, or contact the repository maintainer through the [GitHub profile](https://github.com/sangtrx).

Do not open a public issue containing exploit instructions, wallet private keys, API credentials, personal information, or production data. A useful private report includes affected component, expected versus observed behavior, impact, and a minimal **synthetic** reproduction.

No guaranteed remediation SLA or formal security-audit certification is offered.

## Secrets and key safety

- Never commit real wallet keys, API secrets, passwords, tokens, or local `.env` files.
- Use secure, environment-specific secret management. Keep `.env.example` limited to non-secret placeholders.
- Treat any previously published credential as compromised until revoked or replaced. Removing the file or rewriting Git history alone does not restore key safety.
- Do not run unreviewed builds with live account permissions or real funds.

## Contribution expectations

Security-sensitive changes should include tests for authorization, fail-closed behavior, replay/retry semantics, and error handling. Keep detailed vulnerability discussion private until mitigations and disclosure can be coordinated.
