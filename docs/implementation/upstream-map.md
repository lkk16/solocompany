# SoloCompany AI — M0 Upstream Architecture Map

> Status: static source inspection completed through the GitHub API. No application code has been changed.
>
> Repository: [lkk16/solocompany](https://github.com/lkk16/solocompany)
> Upstream: [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
> Inspected base commit: `3f27081d379ddfbdecb6318d7a88fe8522c01c25`
> Base branch: `master`
> Product branch: `product/solocompany-mvp`

## 1. Executive conclusion

Paperclip is a strong base for SoloCompany AI. It already provides most of the control-plane primitives required by the product: companies, agents, goals, issues/tasks, approvals, execution runs, cost accounting, budget policies, and adapter-based runtime integration.

**Recommendation: configure and extend Paperclip; do not replace its core orchestration or merge multiple agent frameworks into the repository.**

The first product increment should focus on onboarding, opinionated company/employee templates, a founder-oriented dashboard, and a daily operating report. Keep the upstream execution model and permission system intact.

## 2. Repository and runtime baseline

| Area | Finding |
|---|---|
| Repository | Fork of `paperclipai/paperclip` |
| Default branch | `master` |
| Inspected commit | `3f27081d379ddfbdecb6318d7a88fe8522c01c25` |
| Root package | `paperclip`, private ESM workspace |
| Language | TypeScript |
| Package manager | pnpm; root package declares a pnpm workspace |
| Runtime floor | Node.js `>=24.11.0` (from the inspected package metadata) |
| Build | `pnpm build` |
| Type check | `pnpm typecheck` |
| Tests | `pnpm test` / `pnpm test:run` |
| Development | `pnpm dev` |
| Database package | `packages/db` |
| Server | `server` |
| UI | `ui` |
| CLI | `cli` |
| Adapter packages | `packages/adapters/*` |
| License | MIT (verify the checked-out LICENSE file again before distributing a derivative build) |

The root scripts show that build, typecheck, and test commands are workspace-wide. This report does not claim these commands have been executed: source inspection was performed remotely through GitHub, not in a local Node/pnpm environment.

## 3. Existing domain model

The database package is organized under `packages/db/src`, with schema modules in `packages/db/src/schema/` and SQL migrations in `packages/db/src/migrations/`.

Relevant schema modules found in the inspected tree include:

- `companies.ts`
- `agents.ts`
- `goals.ts`
- `issues.ts`
- `approvals.ts`
- `budget_policies.ts`
- `cost_events.ts`
- `heartbeat_runs.ts`

The exact schema definitions and migration constraints must be reviewed locally before adding columns or tables. For MVP planning, treat these existing entities as the source of truth:

| Product concept | Existing Paperclip primitive | Decision |
|---|---|---|
| A founder's company | Company | Reuse |
| AI employee / department head | Agent | Reuse |
| Company objective / OKR | Goal | Reuse |
| Work item | Issue | Reuse |
| Human approval queue | Approval | Reuse |
| Agent execution history | Heartbeat run | Reuse |
| Model usage / spend | Cost events | Reuse |
| Spending controls | Budget policy | Reuse |

Avoid creating parallel tables such as `employees`, `tasks`, `agent_runs`, or `approvals` unless a concrete gap is demonstrated.

## 4. Server routes and access control

Relevant route modules found:

- `server/src/routes/agents.ts`
- `server/src/routes/goals.ts`
- `server/src/routes/issues.ts`
- `server/src/routes/approvals.ts`

The inspected goals route uses shared validation schemas and service-layer operations, and checks company access plus goal-specific permissions before reading or mutating data. This is an important architectural boundary: product features should call the existing service/API layer and preserve company scoping and authorization checks.

Before changing routes, inspect the corresponding service modules, shared Zod schemas, API client usage in the UI, and tests. Do not implement product-only endpoints that bypass existing access-control helpers.

## 5. Agent runtime and adapter extension

The repository contains adapter packages under `packages/adapters/`. The inspected tree includes:

- `claude-local`
- `codex-local`
- `cursor-cloud`
- `cursor-local`
- `gemini-local`
- `grok-local`
- `hermes-gateway`
- `hermes`
- `kimi-local`
- `openclaw-gateway`
- `opencode-local`
- `pi-local`

The official adapter authoring guide is `docs/adapters/creating-an-adapter.md`. It explicitly distinguishes built-in adapters from external adapter plugins and recommends an external plugin for most custom integrations, since it can be independently versioned and does not require modifying Paperclip core.

**Decision:** use the existing OpenClaw Gateway adapter as an optional runtime choice. Do not vendor or merge the OpenClaw source tree into this fork. Prefer configuration and existing adapters for the first release. Only create a custom external adapter if a required runtime cannot be supported by the existing adapters.

## 6. Approvals, permissions, and budgets

The official operator documentation is located at:

- `docs/guides/board-operator/approvals.md`
- `docs/guides/board-operator/costs-and-budgets.md`
- `docs/guides/board-operator/managing-agents.md`
- `docs/guides/board-operator/low-trust-agents.md`

The approvals guide documents an approval queue and approval states including pending, approved, rejected, and revision requested. It describes hire-agent and CEO strategy approval flows. The budget guide documents company, agent, and project scopes, cost events, warning thresholds, and hard stops.

Important limitation: Paperclip's documented dollar budget accounting does not necessarily cap subscription-based provider usage, because subscription-included usage can be recorded at $0. Do not market the existing dollar budget as a universal token or subscription quota. If SoloCompany needs token/run caps, specify and implement them separately with explicit enforcement and tests.

**Product safety defaults:**

1. Keep external side effects approval-gated (sending messages, publishing content, payments, deleting data, changing production systems).
2. Do not rely on prompt instructions as a security boundary; enforce permissions server-side.
3. Preserve per-company access controls and secret isolation.
4. Make the exact action payload visible to the approver.
5. Document what data is sent to external model providers.
6. Do not expose arbitrary shell/process execution to newly seeded agents by default.

## 7. Local deployment and persistence

The quickstart compose file is `docker/docker-compose.quickstart.yml`. It describes a single-container quickstart with an embedded database, binds the application port (default 3100), and persists the Paperclip home directory through a host volume (default `../data/docker-paperclip`). It requires a stable `BETTER_AUTH_SECRET` and documents `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` for signed approval-gated tool actions.

**Decision:** retain the upstream Docker deployment for the MVP. Add a SoloCompany-branded setup guide and carefully tested defaults rather than creating a second deployment stack. Review exposure/authentication settings before recommending LAN or internet access; never publish an unauthenticated instance.

## 8. Proposed product additions (not yet implemented)

Prefer a thin product layer over core rewrites:

1. **Company setup wizard** — choose a starter business template and create a company.
2. **Employee role templates** — versioned definitions for CEO/COO, market researcher, content marketer, sales assistant, and customer support.
3. **Founder dashboard** — summarize existing goals, issues, approvals, run health, and spend.
4. **Daily operating report** — summarize completed work, blockers, approvals awaiting review, and suggested next steps.

Possible new product-owned content can initially live in a clearly isolated directory such as `product/` or in the existing UI/server feature structure after reviewing repository conventions. Do not create the proposed directory until its integration point and build/test conventions are confirmed.

Potential new persistence should be minimal. A template catalog can likely start as versioned static data. Add a database table only if users need to edit, share, or version templates dynamically. A daily report can initially be generated from existing goals, issues, approvals, and run data rather than persisted as a new entity.

## 9. M0 verification still required in a local development environment

This remote inspection does not establish that the project installs, builds, passes tests, or runs on the target machine. Before feature work, run:

```bash
node --version
pnpm --version
pnpm install
pnpm typecheck
pnpm test:run
pnpm build
```

Then perform a local Docker smoke test using the repository's documented quickstart, with unique persistent secrets. Record the actual command output and any environment-specific failures.

Also inspect the exact schema definitions and their relations, route/service tests, UI navigation conventions, and current onboarding flows before choosing insertion points for product code.

## 10. M0 exit criteria

- [x] Confirm the fork exists and is derived from `paperclipai/paperclip`.
- [x] Confirm the default branch and inspected base commit.
- [x] Inspect root package scripts and workspace layout.
- [x] Identify the main domain schema modules and server route modules.
- [x] Confirm existing adapter extension model and OpenClaw Gateway package.
- [x] Review approval, budget, and Docker quickstart documentation.
- [ ] Run install, typecheck, tests, build, and Docker smoke test locally.
- [ ] Review exact DB schema definitions and relevant UI implementation points.

**M0 status: remote architecture map drafted; local reproducibility checks remain open.** Do not begin broad feature implementation until those checks are completed.

## 11. Next implementation sequence

1. Complete local baseline verification and record the result.
2. Design the employee-template contract and map each field to existing Agent configuration/permissions.
3. Implement the first company template using existing company and agent creation flows.
4. Add a focused onboarding UI and tests.
5. Add founder dashboard aggregation using existing API/service data.
6. Add daily report generation after validating data completeness and authorization.

Keep the first pull request narrow: templates and onboarding only. No database migration unless the schema review proves it is necessary.
