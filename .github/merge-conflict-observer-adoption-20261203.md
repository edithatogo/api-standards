# Shared merge-conflict observer adoption

## Scope and source

Repository: `edithatogo/api-standards`. Receiving base: `313870b74acbe41f25c220bd36901602b670cb7c`;
Git tree: `42361a0cc459d959173088f000ca4434f03184a8`; default branch: `main`.
The current open-PR paths were inventoried before this additive change.
The caller and this record are new; no existing owner branch is changed.

The caller uses the qualified shared workflow at immutable revision
`815472862ddc38564816363f1d7d98a9a83306dd`.
[Shared source](https://github.com/edithatogo/repository-standards/blob/815472862ddc38564816363f1d7d98a9a83306dd/.github/workflows/reusable-merge-conflict-reconcile.yml).
Shared Git blob: `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`.
Shared SHA-256: `6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.
Caller SHA-256: `dd7a3c925314a5f9ad4f33601e1b7963678e1dd56d84819a61847c69418ae530`.

PR lifecycle events, default-branch pushes, other workflow activity and a daily
backstop refresh the current provider state. The source-only job is bounded to
12 minutes and two preparations. It can fetch bounded repository Git objects
and build disposable proposals; it does not execute this repository's code.
It checks out only the central implementation, with persisted credentials off,
contents/PR read permissions, no inherited secrets, no triggering-run artifact
consumption, serialised concurrency and a self-event guard.

Branch writing, PR merging, model execution and source/data promotion are not
enabled by this caller. Candidate preparation and an `agent_required` request
are distinct from an applied resolution. No local user-machine installation is
performed. Rollback is the normal revert of this additive adoption change.

## Repository boundary

This is maintenance of the user-owned fork. The upstream standards content, Docusaurus pages and upstream review/publication process are unchanged. The adoption receipt is outside the site docs tree. Existing PR3 owns the privacy/dependency maintenance paths and is unchanged. The existing main-push Pages workflow retains its existing behavior; this change adds no site content or deployment configuration.

## Validation

Focused workflow/source checks and any applicable existing acceptance results
are recorded below. Final hosted required checks and an actual receiving
observer run remain separate gates; presence of the file alone is not deployment
evidence.

Actionlint 1.7.12 passed. Pedantic offline Zizmor 1.31.1 reported zero
unignored findings; the two existing trigger annotations bind the reviewed
source-only boundary. The shared source Git/SHA-256 identities and caller
permissions/event guard were checked. No application or external-service test
is represented by these workflow checks.
