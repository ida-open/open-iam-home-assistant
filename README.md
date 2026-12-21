# Open IAM Home Assistant Adapter

**Language:** [Deutsch](README.de.md)

## What is Open IAM Home Assistant Adapter?

The Open IAM Home Assistant Adapter is intended to become an independently
publishable library for provisioning user accounts and group memberships in
Home Assistant via its WebSocket API (`/api/websocket`). Open IAM defines the
desired state, approvals, adoption, and verification; the adapter is intended
to implement the public `ProvisioningTarget` target contract without its own
runtime or database and without changes to the Open IAM core. Authentication,
MFA, and single sign-on remain the responsibility of the identity provider and
are outside this adapter's scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open IAM Home Assistant Adapter?

Home Assistant can be connected to an identity provider through an OIDC
connector; that connection handles authentication, not the controlled
management of local shadow accounts. This adapter is intended to fill exactly
that gap: provisioning user accounts and the approved system groups
*Administrators* and *Users* without simulating a fine-grained permission
model. Accounts created automatically during OIDC login are not owned by the
adapter.

## Core principle

Open IAM remains authoritative for desired state, approvals, and lifecycle;
the adapter implements only the approved target specification. Ownership is
tracked exclusively in Open IAM using the stable Home Assistant `user_id`;
a matching display name alone never results in the takeover of an account
owned by others.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
