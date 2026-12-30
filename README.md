# Polymarket AI

A research and engineering monorepo for prediction-market operations, data ingestion, risk controls, monitoring and operator tooling.

The project combines Rust services and shared crates with a TypeScript/Next.js operator console. It is an experimental codebase, not a hosted trading service or a claim of independently audited, profitable or production-ready strategies.

## Components

| Area | Location | Purpose |
| --- | --- | --- |
| Backend | `crates/`, `services/` | Domain models, persistence, ingestion, governance, execution and reporting |
| Operator UI | `apps/operator-console/` | Browser-based operational workflows |
| Infrastructure | `infra/` | Local and deployment configuration |
| Tests | `tests/` | API, contract, integration and regression coverage |
| Developer tooling | `tools/` | Bootstrap and validation helpers |

## Prerequisites

- Node.js 20.9 or newer
- pnpm 10.x (`pnpm-lock.yaml` is authoritative)
- Rust and Cargo, using `rust-toolchain.toml`

## Local setup

```bash
pnpm install --frozen-lockfile
npm run bootstrap:verify
```

Run the Rust and web checks separately to isolate failures:

```bash
npm run ci:rust
npm run ci:web
npm run ci:security
```

For focused development:

```bash
cargo test --workspace --all-targets
pnpm --filter operator-console typecheck
pnpm --filter operator-console build
```

Individual packages may have their own prerequisites; consult their package manifests and README files before starting services.

## Security

Never commit credentials or private wallet material. `.env.example` documents configuration names, while real credentials must be supplied through a secure local or deployment-specific mechanism. Git history and public pull requests are not secret stores. Do not connect real funds or keys to an unreviewed development build.

For security-sensitive changes, verify authorization, least privilege, replay safety and fail-closed behavior. A successful build is not proof of safe trading execution. See [SECURITY.md](SECURITY.md) for private vulnerability reporting.

## Contributing

Keep pull requests focused, describe behavioral changes, include relevant tests and avoid disclosing private keys, customer data or operational records. Review the license terms of dependencies and third-party assets before redistribution.

## Licensing

No repository-wide open-source license is declared at present. The presence of source code on GitHub does not imply permission for unrestricted reuse.
