# PHASE 10 — PROFESSIONAL AUDIOBOOK PRODUCTION WORKFLOW, AUTOMATION & PROJECT MANAGEMENT

## Project Context

You are working on an existing Windows desktop application called **Audio Silence Remover Pro**.

The application is being developed as a professional, commercial audiobook audio-production tool.

### Technology and architecture

- C# .NET 8
- WPF desktop application
- MVVM architecture
- Dependency Injection
- NAudio for audio playback and audio I/O
- FFmpeg for supported audio decoding, encoding and processing
- SQLite for persistent local data
- Serilog for structured logging
- Windows desktop deployment

The application is designed for offline/local processing.

There must be no mandatory cloud services, online accounts, remote processing or subscription dependencies.

## 1. Critical Instructions — Inspect Before Coding

Before changing anything:

1. Inspect the complete existing solution and repository structure.
2. Read the project files, architecture, namespaces, services, ViewModels, models, database schema and migrations.
3. Identify which Phase 1–9 features are actually implemented.
4. Identify existing services that can be reused.
5. Inspect existing navigation and UI conventions.
6. Inspect the existing SQLite database and persistence approach.
7. Inspect existing audio-processing, batch-processing and packaging implementations.
8. Identify incomplete features, known bugs and technical limitations.
9. Build the existing solution and record the baseline result.

Do not assume every previously planned feature has been implemented.

Do not invent existing classes, APIs, methods or services.

### Non-negotiable rules

- Preserve all existing working functionality.
- Do not rewrite the application from scratch.
- Do not create duplicate audio engines.
- Do not duplicate batch-processing or packaging systems.
- Reuse existing Phase 1–9 services wherever available.
- Do not break existing navigation or project data.
- Do not replace real functionality with mock UI.
- Do not generate fake processing progress.
- Do not use hardcoded sample project data in production screens.
- Do not silently discard existing user settings or project files.
- Do not overwrite original recordings.
- Do not delete completed outputs during project cleanup.
- Do not claim successful implementation or testing without verification.

If an existing dependency or service is missing, implement the smallest compatible extension and document the reason.

## 2. Phase 10 Objective

Implement a complete local audiobook production management system that connects the application's existing audio capabilities into one organized production workflow.

The user must be able to:

1. Create and manage audiobook projects.
2. Import and organize chapters.
3. Configure project-wide production settings.
4. Configure individual chapter overrides.
5. Define production stages and dependencies.
6. Create reusable automation workflows.
7. Execute workflows using existing processing engines.
8. Review results at configurable checkpoints.
9. Recover interrupted production.
10. Track revisions and project changes.
11. Approve or reject production stages.
12. Monitor project-wide production progress.
13. Archive completed projects.
14. Reopen projects and produce revised deliveries.

All project information must persist across application restarts.

## 3. Audiobook Project Manager

Create a professional Project Manager workspace.

### Project properties

Support:

- Project ID
- Project title
- Subtitle
- Author
- Narrator
- Publisher
- Translator
- Editor
- Producer
- Language
- Genre
- Description
- Series and series number
- ISBN
- Publication date
- Copyright
- Artwork reference
- Source folder
- Working folder
- Output folder
- Project status
- Created date
- Modified date
- Completion date
- Notes

Reuse Phase 9 metadata models where possible.

### Project actions

Implement:

- New project
- Open project
- Edit project
- Duplicate project
- Rename project
- Archive project
- Restore archived project
- Delete project with explicit confirmation
- Import project
- Export project configuration
- Backup project
- Search projects
- Filter by status
- Sort by name, creation date and modification date
- Recently opened projects

Deleting a project must never silently delete original recordings or previously exported audiobook files.

### Source-file management

Track source files using:

- Original filename
- Relative path where possible
- File size
- Duration
- Audio format
- Sample rate
- Channel count
- File hash
- Import date

Detect missing and modified source files.

Provide a Relink Source File action.

When a file changes, show a warning and ask whether the user wants to keep the existing processing decisions or revalidate the chapter.

Never assume a modified source file is identical to the original.

Use SHA-256 where appropriate for source verification.

## 4. Production Workflow Manager

Create a dedicated Production Workflow workspace.

Default workflow stages:

1. Project Setup
2. Audio Import and Validation
3. Silence Detection
4. Silence Editing and Removal
5. Audio Cleanup
6. Voice Enhancement
7. Chapter Mastering
8. Chapter Consistency Review
9. Quality Control
10. Audiobook Packaging
11. Final Delivery Validation
12. Project Completion

Reuse existing Phase 2–9 features.

### Stage statuses

Implement these persistent states:

- NotStarted
- Ready
- InProgress
- AwaitingReview
- Approved
- NeedsAttention
- Failed
- Skipped
- Cancelled

Do not allow invalid stage transitions.

Use a dedicated workflow state manager.

### Stage dependencies

Implement configurable dependencies.

Examples:

- Silence removal requires successful silence analysis.
- Audio cleanup requires a valid source recording.
- Mastering requires an available processed chapter.
- Final QC requires the relevant processing stages to finish.
- Packaging requires the necessary chapter outputs and metadata.
- Delivery approval requires successful package validation.

Allow administrators of the local project—meaning the user—to configure optional stages and review requirements.

Do not allow an incomplete mandatory stage to be silently marked successful.

### Manual and automatic progression

Support:

- Manual stage execution.
- Automatic progression when dependencies are satisfied.
- Manual approval checkpoints.
- Skip optional stages.
- Retry failed stages.
- Reopen an approved stage when relevant upstream settings change.

If a stage is reopened, mark downstream results as potentially outdated.

Do not automatically invalidate unrelated chapters or stages.

## 5. Automation Pipeline Builder

Implement a visual workflow editor.

### Workflow configuration

Users can:

- Create a workflow.
- Rename a workflow.
- Duplicate a workflow.
- Delete a workflow.
- Add processing stages.
- Remove stages.
- Reorder stages.
- Enable or disable stages.
- Configure stage parameters.
- Configure review checkpoints.
- Save a workflow template.
- Import and export workflow configurations.
- Apply a workflow to a project.
- Apply a workflow to selected chapters.
- Preview the workflow before execution.

### Available workflow operations

Reuse actual existing services for:

- Audio validation
- Silence analysis
- Silence removal
- Noise reduction
- Hum removal
- Click and pop handling
- EQ
- High-pass and low-pass filtering
- Voice enhancement
- Compression
- De-essing
- Loudness normalization
- Chapter mastering
- Quality analysis
- Quality control
- Chapter packaging
- Final package validation

Only expose an operation when its actual implementation is available.

Never show an enabled operation that has no functional backend.

### Pipeline execution

Create a workflow execution engine that:

- Reads the workflow definition.
- Validates dependencies.
- Resolves project-level and chapter-level settings.
- Executes stages using existing services.
- Records stage start and completion times.
- Captures actual results.
- Handles errors.
- Supports cancellation.
- Supports safe retries.
- Persists execution state.
- Creates checkpoints.
- Records the configuration used by each stage.

Do not execute UI-bound work on the UI thread.

Use asynchronous execution with cancellation tokens.

### Retry behavior

When a stage fails:

- Record the error.
- Preserve diagnostic information.
- Mark the stage Failed.
- Identify dependent stages.
- Allow retry.
- Avoid rerunning previously completed independent stages.
- Revalidate upstream outputs when necessary.

A retry must not accidentally process the same source twice or overwrite an existing result.

## 6. Project Templates and Presets

Provide built-in project templates:

1. Hindi Audiobook Production
2. English Audiobook Production
3. Clean Narration
4. Noisy Recording Cleanup
5. Natural Voice Preservation
6. Professional Audiobook Mastering
7. Multi-Chapter Audiobook
8. Custom Production

Templates may contain:

- Default workflow.
- Silence detection profile.
- Pause preservation profile.
- Noise reduction settings.
- EQ profile.
- Voice enhancement settings.
- Compression settings.
- Loudness settings.
- QC configuration.
- Export profile.
- Packaging configuration.

Use existing Phase 3–9 preset systems wherever possible.

Do not create competing preset stores.

Users must be able to create, rename, duplicate, import, export and delete custom templates.

Templates must not contain absolute machine-specific paths unless the user explicitly chooses to include them.

## 7. Chapter-Level and Project-Level Configuration

Implement a configuration inheritance system.

### Project defaults

The project stores default settings for all chapters.

### Chapter overrides

Individual chapters can override:

- Silence detection threshold.
- Minimum silence duration.
- Pause retention.
- Noise reduction strength.
- Hum-removal settings.
- EQ.
- Compression.
- De-essing.
- Voice enhancement.
- Loudness target.
- True-peak ceiling.
- QC rules.
- Export settings.

### Configuration resolution

Implement deterministic precedence:

1. Explicit chapter override
2. Project-level setting
3. Selected production template default
4. Application default

Show where each effective setting comes from.

Provide:

- Reset chapter to project defaults.
- Compare chapter settings.
- Apply settings to selected chapters.
- Apply settings to all chapters.
- Exclude selected chapters from workflow.
- Reprocess selected chapters.
- Reprocess chapters affected by a setting change.

Never copy one chapter's silence regions, analysis data or noise profile to another chapter unless a specific compatible operation explicitly supports that behavior.

Each chapter must retain independent analysis and processing results.

## 8. Smart Checkpoint and Recovery System

Implement persistent project checkpoints.

### Checkpoint creation

Create checkpoints:

- Before major workflow execution.
- Before project-wide settings changes.
- Before changing chapter ordering.
- Before applying a new workflow template.
- Before modifying packaging configuration.
- At safe workflow completion points.
- At user-requested save points.

Avoid generating unnecessary full copies of large audio files.

Prefer configuration snapshots, references to validated outputs, hashes and small metadata records.

### Recovery

On application startup:

1. Detect incomplete project operations.
2. Inspect saved execution states.
3. Identify interrupted processing.
4. Validate required source and intermediate files.
5. Validate recorded hashes where available.
6. Display a recovery summary.
7. Allow the user to resume, restart, discard the incomplete operation or inspect it.

Never mark an interrupted job Completed.

### Safe resumption

Resume only from a validated stage boundary.

Do not claim arbitrary sample-level resume unless the underlying processing engine supports it.

If the current stage cannot safely resume, restart that stage using its last validated input.

Preserve previously completed valid outputs.

### Cleanup

Temporary-file cleanup must:

- Identify application-owned temporary files.
- Avoid deleting files referenced by active projects.
- Avoid deleting final exports.
- Avoid deleting original source files.
- Log cleanup actions.

## 9. Revision History and Change Tracking

Create a revision history system.

Track:

- Project metadata changes.
- Chapter additions and removals.
- Chapter reordering.
- Source-file relinking.
- Silence edit decisions.
- Processing settings.
- Effect-chain changes.
- Workflow changes.
- Mastering configuration changes.
- QC configuration changes.
- Export settings.
- Packaging changes.
- Approval and rejection events.

Each revision should store:

- Revision ID
- Project ID
- Timestamp
- Affected entity
- Change category
- Change summary
- Previous configuration where appropriate
- New configuration where appropriate
- Related workflow execution ID
- Optional user note

### Revision interface

Provide:

- Chronological revision timeline.
- Search and filtering.
- Revision details.
- Compare two configuration snapshots.
- Restore supported settings.
- Add revision notes.
- Link revisions to processing executions and delivery packages.

Do not pretend to restore audio data when only configuration data was captured.

Do not silently overwrite existing outputs when restoring a revision.

A restored configuration must create a new revision entry.

## 10. Review and Approval System

Implement a local review and approval system.

Approval types:

- Editing Approved
- Silence Removal Approved
- Cleanup Approved
- Voice Enhancement Approved
- Mastering Approved
- Chapter QC Approved
- Packaging Approved
- Final Delivery Approved

Each approval record contains:

- Approval ID
- Project ID
- Optional chapter ID
- Stage ID
- Decision
- Reviewer display name
- Comment
- Timestamp
- Related revision ID
- Related output hash where applicable

Decisions:

- Approved
- Rejected
- NeedsChanges

### Review experience

Provide:

- Review queue.
- Pending approvals.
- Approved items.
- Rejected items.
- Review comments.
- Chapter-level review.
- Project-level review.
- Audio preview where supported.
- A/B comparison where supported.
- Relevant QC report.

When an approved stage's underlying configuration or output changes, flag its approval as outdated.

Do not silently retain approval for a different output revision.

This is initially a local single-user system. Design the models so multi-user support can be added later, but do not add online accounts, cloud services or networking in Phase 10.

## 11. Production Dashboard

Create a professional dashboard using real SQLite data.

Display:

- Total projects.
- Active projects.
- Completed projects.
- Archived projects.
- Projects requiring attention.
- Total chapters.
- Chapters awaiting review.
- Failed workflow stages.
- Active processing jobs.
- Recent activity.
- Recent delivery packages.

### Project progress

Calculate project progress from actual stage completion and configured workflow requirements.

Show:

- Overall progress.
- Stage-level progress.
- Chapter-level progress.
- Completed chapters.
- Failed chapters.
- Pending chapters.
- Chapters awaiting approval.

Do not use a hardcoded percentage.

Clearly distinguish processing progress from approval progress.

### Dashboard interactions

Clicking a dashboard metric should navigate to its corresponding filtered view.

Use real project records.

Provide useful empty states when no projects exist.

Do not populate production data with sample records.

## 12. Project Archive and Delivery Management

Implement a project archive.

Support:

- Mark project completed.
- Archive completed project.
- Restore archived project.
- View project completion report.
- View all delivery packages.
- Verify delivery package.
- Open output folder.
- Export project configuration.
- Export project manifest.
- Reopen project for revisions.

Archive metadata must retain:

- Project details.
- Chapter ordering.
- Processing configuration.
- Workflow definitions.
- Execution history.
- Revision history.
- Approval history.
- Delivery package references.
- Relevant QC reports.

Do not silently move or delete source files.

If the user requests a portable project backup, provide an explicit option to include source audio and generated outputs. Clearly display estimated storage requirements when they can be measured.

## 13. Production Reports

Generate local reports in appropriate formats.

Support:

- Project production summary.
- Chapter status report.
- Workflow execution report.
- Processing failure report.
- Revision history report.
- QC summary.
- Approval report.
- Final delivery report.

Where appropriate, support CSV, JSON and HTML exports.

Reports must use actual stored data.

Do not expose private absolute paths in exported reports by default.

Allow users to opt in to including local paths.

## 14. User Interface and UX

Follow the application's existing design system.

If the current design system needs improvement, extend it consistently.

### Main navigation

Add or extend:

- Project Manager
- Production Workflow
- Automation Builder
- Review & Approval
- Production Dashboard
- Revision History
- Project Archive

Do not create duplicate navigation entries if equivalent screens already exist.

### Design direction

Create a polished professional Windows desktop interface.

Visual style:

- Deep navy and slate backgrounds.
- Electric blue primary actions.
- Emerald for successful and approved states.
- Orange for warnings and attention.
- Red for failures.
- Clear typography.
- Consistent spacing.
- Subtle borders and shadows.
- Professional data tables.
- Resizable panels where appropriate.
- Useful empty states.
- Tooltips for complex controls.

### Important UI screens

**Project Manager**
- Project list.
- Search and filters.
- Create project dialog.
- Project information panel.
- Recent projects.

**Project Workspace**
- Project header.
- Chapter list.
- Workflow stage overview.
- Production activity.
- Project settings.

**Production Workflow**
- Visual stage sequence.
- Stage dependencies.
- Stage status.
- Start, pause, resume and cancel controls.
- Review checkpoints.

**Automation Builder**
- Workflow stage list.
- Stage configuration panel.
- Drag-and-drop ordering where supported.
- Validation warnings.
- Workflow preview.
- Save and execute actions.

**Review Workspace**
- Pending review queue.
- Chapter preview.
- QC results.
- Revision details.
- Approve, reject and request changes.

**Revision History**
- Timeline.
- Search.
- Revision comparison.
- Restore configuration.

**Dashboard**
- Real production metrics.
- Activity.
- Progress.
- Attention items.

All buttons must perform real actions.

Do not display nonfunctional controls.

## 15. Database and Persistence

Extend the existing SQLite database using migrations.

First inspect existing entities and avoid duplicating them.

Introduce or extend appropriate models for:

- AudiobookProject
- ProjectChapter
- ProjectSourceFile
- ProductionWorkflow
- WorkflowStage
- WorkflowExecution
- WorkflowStageExecution
- ProjectCheckpoint
- ProjectRevision
- ProjectApproval
- ProjectActivity
- ProjectArchiveRecord
- DeliveryPackageReference

Use stable IDs and explicit relationships.

Use foreign keys where appropriate.

Add indexes for project IDs, statuses, timestamps and frequently queried relationships.

Use transactions for operations that modify multiple related records.

Use optimistic concurrency or equivalent safeguards where needed to prevent stale UI edits from overwriting newer project state.

Persist dates consistently, preferably in UTC, and display them in local time.

Provide a migration strategy that preserves existing user data.

Test upgrades from the existing database schema.

## 16. Architecture and Code Quality

Follow existing architecture.

Use MVVM.

Keep UI code separate from business logic.

Use dependency injection.

Create or extend services for:

- Project management
- Chapter management
- Workflow definition
- Workflow validation
- Workflow execution
- Configuration resolution
- Checkpoint management
- Recovery
- Revision tracking
- Approval management
- Dashboard queries
- Archive management
- Report generation

Use interfaces where consistent with the existing architecture.

Avoid giant ViewModels.

Avoid static global state.

Use asynchronous operations.

Use CancellationToken for long-running operations.

Ensure database access does not block the UI.

Keep all processing orchestration separate from WPF controls.

## 17. Reliability, Security and Data Protection

Implement:

- Safe path validation.
- Path traversal protection.
- Safe project-relative paths.
- File existence and access checks.
- Unique output naming.
- No source-file overwrites.
- No accidental output deletion.
- SQLite transaction safety.
- Database backup before schema migrations where appropriate.
- Safe temporary-file handling.
- Exception handling.
- Structured logs.
- Recovery after interrupted operations.
- Input validation for imported project files.
- Size limits and validation for imported configuration files.
- Safe JSON deserialization.
- No execution of commands from imported workflow definitions.
- No execution of arbitrary scripts from project metadata.
- No automatic network access.

Imported workflow definitions must be treated as untrusted data.

Only predefined application operations may be executed by the workflow engine.

## 18. Performance

The application must remain responsive when managing large audiobook projects.

Support:

- Large chapter lists.
- Multiple projects.
- Long audio files.
- Large workflow histories.
- Many revisions.
- Large QC reports.

Use pagination, virtualization or incremental loading where appropriate.

Avoid loading complete audio files into memory for project management operations.

Use bounded concurrency.

Respect the existing batch-processing concurrency configuration.

Do not run multiple processing tasks against the same output file simultaneously.

Do not create duplicate workflow executions for the same project and chapter combination without an explicit user decision.

## 19. Testing Requirements

Add unit tests, integration tests and UI-level tests where appropriate.

### Project tests

- Create project.
- Update metadata.
- Duplicate project.
- Archive and restore.
- Import and export configuration.
- Missing source detection.
- Modified source detection.
- Source relinking.

### Workflow tests

- Valid workflow.
- Invalid workflow.
- Dependency validation.
- Stage ordering.
- Disabled stages.
- Optional stages.
- Failed stage handling.
- Retry behavior.
- Cancellation.
- Downstream invalidation.

### Configuration tests

- Project defaults.
- Chapter overrides.
- Correct precedence.
- Reset to defaults.
- Multi-chapter settings application.

### Recovery tests

- Interrupted workflow.
- Restart after crash simulation.
- Missing intermediate output.
- Invalid checkpoint.
- Recovery from valid stage boundary.
- Temporary-file cleanup.

### Revision tests

- Record changes.
- Compare revisions.
- Restore configuration.
- Preserve previous history.
- Do not overwrite source audio.

### Approval tests

- Approve.
- Reject.
- Request changes.
- Detect outdated approval.
- Link approval to the correct revision and output.

### Dashboard tests

- Correct counts.
- Correct progress calculation.
- Empty-state behavior.
- Failed and pending stage reporting.

### Data integrity tests

Verify that original source files remain unchanged after Phase 10 project and workflow operations.

Verify that existing Phase 1–9 functionality still works.

## 20. Final Build and Verification

After implementation:

1. Build the complete solution.
2. Fix all errors introduced by Phase 10.
3. Run existing tests.
4. Run new Phase 10 tests.
5. Run database migration tests.
6. Verify application startup.
7. Verify project creation and reopening.
8. Verify workflow execution using actual existing services.
9. Verify checkpoint and recovery behavior.
10. Verify revision and approval persistence.
11. Verify archive and restore.
12. Verify dashboard values against database records.
13. Verify original audio files are not modified.
14. Build the Windows Release configuration.

Do not claim a test passed unless it was actually executed.

If a feature cannot be completed because a required earlier-phase engine is missing, clearly identify the dependency and do not simulate the feature.

### Final implementation report

Provide:

- Repository structure inspected.
- Existing architecture reused.
- New files created.
- Existing files modified.
- Database changes and migrations.
- Implemented features.
- Features blocked by missing dependencies.
- Tests executed and exact results.
- Build configuration and actual result.
- Remaining known issues.
- Recommended next phase.

## 21. Phase 10 Acceptance Criteria

Phase 10 is complete only when:

- Users can create and manage persistent audiobook projects.
- Projects retain chapters and source references.
- Project-level and chapter-level settings work correctly.
- Production workflows can be configured and executed.
- Workflow execution uses actual Phase 1–9 services.
- Dependencies and stage states are enforced.
- Failed stages can be retried safely.
- Checkpoints are persisted.
- Interrupted projects can be recovered safely.
- Revision history is accurate.
- Configuration restoration is safe.
- Approval records persist and become outdated when their underlying output changes.
- Dashboard metrics reflect real data.
- Projects can be archived and restored.
- Reports contain real production data.
- Existing functionality remains operational.
- Tests and Release build results are documented honestly.

**Implementation priority:** First complete the project and workflow data models, persistence and execution engine. Then implement checkpoint/recovery, revision tracking and approval. Finally complete dashboard, archive, reports and UI polish.

Do not attempt to implement every screen with mock data before the underlying services work.

Build Phase 10 as a production-ready extension of the existing Audio Silence Remover Pro application.
