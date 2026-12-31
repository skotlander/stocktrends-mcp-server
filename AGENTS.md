# stocktrends-mcp-server engineering instructions

## Stock Trends change control and emergency recovery

These requirements apply to routine work and urgent fixes. Keep project-specific controls and stricter approval gates in force. If instructions conflict, flag the conflict before proceeding.

### Project folders and baseline

- Keep one owner-designated Windows folder per project directly under `Projects`. Do not change its path, remote, or role without explicit owner approval. A temporary clone never becomes the primary checkout by default.
- Keep worktrees, review copies, test output and caches outside the top level of `Projects`. Use an isolated scratch location outside that folder. Record purpose, owner and cleanup plan. Review linked worktrees with Git before moving or retiring them. Preserve unique work, ignored files, local branches, stashes and evidence. Never discard them to make a status check pass.
- Before editing, confirm the repository, remote URL, default branch, working directory, branch, status and worktrees. Fetch and compare local and remote commit IDs and divergence. For deployed projects, verify the live release identifier and artifact checksums against the approved source. Record any unavailable check. Resolve unexplained drift before development or obtain a scoped exception. Protect unrelated edits.

### Delivery and closeout

1. Start a dedicated branch from the verified baseline. Limit the changes to the authorized scope. Run relevant tests and regressions. Report failures, skipped checks and limitations.
2. Follow the project's push authorization rules. Open a pull request with scope, base and head revisions, test evidence, risks and any deployment and rollback steps. No direct changes to the default branch.
3. Obtain an independent Claude Code review of the exact proposed revision. Record findings and disposition, correct defects, retest and obtain independent re-review of revisions. Never self-approve. If review is unavailable, report it and stop at the review gate.
4. Obtain owner approval for the exact PR revision before merging. Recheck the head and required checks immediately before merge. Renew approval after any head change. Verify the merge result and record its commit ID. Merge approval alone does not authorize deployment.
5. For a release, obtain deployment authority, retain the prior working release and configuration, verify the artifact against the approved source, and document rollback criteria. Run the agreed preflight and staging checks. Deploy only the authorized release. Verify live identity, service health and affected user journeys. Roll back on agreed failure criteria. Keep secrets and private data out of evidence.
6. After merge, fetch and fast-forward the clean designated Windows default branch. Verify local HEAD, freshly fetched remote tracking ref and GitHub default branch agree and the working tree is clean. Check the running version separately where applicable. Record intentional differences, including unreleased commits. Never force, reset, silently stash or replace a checkout to resolve divergence.
7. Report the PR, reviewed and merged revisions, tests, production state where applicable, Windows path and verified status. Account for temporary workspaces and outstanding exceptions. Leave the assignment open if synchronization or required verification is pending. Engineering owns follow-through.

### Emergency procedure

- State the incident, impact, planned containment, specific steps to defer, risk, rollback and reconciliation owner. Obtain explicit owner authorization for the exception before deviating, within any existing emergency mandate. Urgency alone waives no checks.
- Capture the starting release and recovery point. Make the smallest reversible change. Record each live change, time, reason, affected files or settings and validation result without exposing sensitive data. Verify recovery immediately.
- Keep deferred work visible as an open priority. Reconcile the live change through a branch, PR, tests, independent review and owner-approved merge. Verify the deployed artifact and synchronize the primary Windows checkout. Report outstanding differences until resolved, then close the incident with evidence.
