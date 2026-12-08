---
name: dompis-cons
description: Audit, diagnose, extend, and verify the Dompis Cons Laravel application while preserving LOP-level status, multi-LOP safety, Survey history, role access, and database migration safeguards. Use for Dompis Cons bug fixes, feature work, database audits, approval flows, PT2/PT3 workflows, monitoring, reporting, timeline, Kurva-S, or webhook changes.
---

# Dompis Cons

Use this skill only inside the Dompis Cons repository. It is a project-specific decision guide, not a generic Laravel workflow.

## Start here

Before taking task actions:

1. Read repository-root `AGENTS.md` completely.
2. Read `HANDOVER_DOMPIS_CONS.md`, prioritizing the database risks, domain invariants, latest changes, and open issues.
3. Use `Claude outputs/ANALISA_REFACTOR_PERSIAPAN.md` only for deeper history. Search its section headings first and load only the relevant section; current handover findings override stale historical claims.
4. Snapshot `git status --short`, recent commits, and the relevant diff. Preserve user changes.

## Choose the work mode

### Audit or diagnosis

- Trace route → middleware → controller → service/model → Blade/API → side effects.
- Identify PT3 versus PT2, actor role, project versus LOP scope, and whether the action is read-only or mutating.
- Verify assumptions against code and read-only schema/data checks.
- Report the cause and affected surfaces. Do not implement unless requested.

### Bug fix

- Reproduce or encode the failure with the smallest relevant test.
- Fix the canonical shared rule instead of patching only one Blade.
- Check desktop/mobile, Admin/Waspang or Admin/Teknisi symmetry when they share the flow.
- Verify legacy fallback and multi-LOP behavior.

### New feature

- Map role access, source of truth, state transitions, history/audit trail, notifications/webhooks, and UI entry points before coding.
- Prefer a service for rules consumed by more than one controller/view.
- Add authorization and regression tests with the implementation.
- Update the handover if the feature changes architecture or operational rules.

### Database or migration work

- Treat migration work as high risk. The live ledger, repository baseline, and physical schema are currently inconsistent.
- Begin with `migrate:status` and read-only table/signature inspection.
- Classify each migration as genuinely missing, physically present but unrecorded, or blocked by a signature mismatch.
- Never run all pending migrations, fresh/wipe/reset, or ledger apply as a shortcut.
- Require backup, preflight counts, a specific migration path, and a rollback plan before mutation.

## Non-negotiable domain rules

- PT3 status: `lops.status_progress`, `lops.sdi_approval_status`, `lops.is_golive`.
- PT2 status: `pt2_lops.status_progress`, `pt2_lops.sdi_approval_status`, `pt2_lops.is_golive`.
- Parent project status columns are legacy even while physically present.
- A project may contain multiple LOPs. New mutations must target the intended LOP.
- Preserve Survey/KML/BOQ round history; the newest completed Survey round is active without deleting older rounds.
- `quantity_survey` and `quantity_actual` have different meanings and must not be merged.
- Installation and Finishing reference the latest completed BOQ Survey, falling back to BOQ Plan through `Project::materialProgressItems()`.
- Approval Konstruksi tabs are mutually exclusive: no approval; partial/not Golive; all approved and every LOP Golive.
- FI-OGP submitted documents are locked; final Golive requires SDI completion.
- DRM is historical and excluded from the active flow.

## Verification routing

Run the narrowest meaningful suite, then broaden when risk warrants it:

- Survey/BOQ: `WaspangSurveyWorkflowTest`, `SurveyPreparationServiceTest`.
- Approval/FI-OGP: `ConstructionApprovalFlowTest`, `LopGoliveSubmissionTest`.
- Monitoring: `ApprovalCenterTest`.
- Kurva-S/reminders: `LopSCurveServiceTest`, `StaleProjectReminderCommandTest`.
- PT2 timeline: `Pt2TimelineServiceTest`.
- Webhooks: `TelegramWebhookEventServiceTest`.
- Deployment reporting: `DeploymentMovementSummaryServiceTest`, `ReportDeploymentRouteTest`.

For UI changes, compile Blade and run the Vite production build. Always run `git diff --check`.

Known full-suite failures are documented in the handover. Distinguish them from regressions introduced by the current task.

## Finish

Summarize behavior changed, important files, verification evidence, database impact, and remaining risk. Update `HANDOVER_DOMPIS_CONS.md` whenever a task changes status sources, schema/migrations, role access, the end-to-end flow, webhook events, or open-problem status.
