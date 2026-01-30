# Hard Specification for Plan Documentation and Parallel Planning (Applicable to All New/Old Plans)

> This specification is independent and self-contained, not relying on external files; any plan documentation (including new additions) must fully comply, and cannot be merged if requirements are not met.

## Scope and Objectives
- Directory: Subsequent new plans.
- Audience: Service backend, admin/user frontend, automation-shell/runtime/webui, documentation authors and reviewers.
- Objective: Plan documentation can directly guide implementation, support multi-person/multi-instance parallelism, and eliminate ambiguity.

## Required Outline and Mandatory Items per Section
1) **Background and Objectives**: Clarify business purpose and launch criteria.
2) **Current Status**: Precise to file/class/function/component/route. Example: `service/src/api/v1/cases.py:get_cases`.
3) **Gaps**: List items, prohibit general statements.
4) **Design and Integration Plan** (must include):
   - API Contract: Path/method/request body/response body examples (JSON field names).
   - Database tables and indexes: Fields, types, indexes; Alembic migration naming `YYYYMMDDHHMM_TaskID_<slug>`.
   - Modules/components/packages: Reusable function/type/component paths, icon names.
   - ENV/Configuration: Variable names, read locations, whether mandatory, need to sync `.env.example` and `infra/docker-compose*.yml`.
5) **Implementation Steps**: List in executable order, mark whether parallel/serial.
6) **Testing and Acceptance** (write clearly):
   - Test file (new/modified) paths.
   - Commands (including `-k` filtering) and estimated time.
   - Whether frontend needs E2E; backend pytest can only use `task test:api:run ...`.
7) **Risks and Dependencies**: Include external services/data/permissions/migration conflicts, etc.
8) **Milestones**: Dates or phases, including acceptance criteria.
9) **Appendix**:
   - Required context file list.
   - Estimated modified lines (total/major files).
   - Single file <500 lines constraint and split plan.
   - Mandatory static/type/test command list.

## Technical and Quality Requirements
- **Static Check**: `uv run ruff check src --select F401,F841,F822` (backend); frontend `pnpm --filter admin lint && pnpm --filter admin type-check`, User/Tauri use corresponding filter.
- **Type Check**: `pnpm type-check` (turbo triggers service mypy).
- **Testing**: Backend always through `task test:api:run ...`; frontend page modifications need evaluation and note E2E.
- **ENV Sync**: New/modified variables must simultaneously update `.env.example`, `infra/docker-compose*.yml`, specify read location.
- **RBAC/Menu**: Each backend task ending must `pnpm run rbac:prepare`, and specify resource name/menu changes in documentation.
- **File Size**: Any single file after modification <500 lines, exceeding limit requires module/component splitting.
- **Mock→Real Switch**: If using mock, must specify switch variable, default value, switching timing.

## Parallel Planning Template (Required for Large Tasks)
- Use Gate/Wave structure: Gate (baseline) → Wave-1/2/3.
- Each Task entry must specify:
  - Task ID and scope
  - Dependencies (file locks/migration/ENV/RBAC/critical path)
  - Required documentation and core code entry points
  - Planned modified/added test files and commands
  - Estimated modified lines (major files) and whether mock is needed
- **Critical path/file lock default priority**: `core/auth.py` > `core/sse_manager.py` > `api/v1/__init__.py` > Alembic migration files. Involving above files must be serial or locked.
- Parallel documentation examples can reference `AUTO-DEV-MASTER-PLAN` (if exists); if missing, create according to this template.

## Submission and Review Checklist (Must Meet Each Item)
- [ ] Nine-section outline complete, each section includes mandatory items.
- [ ] API contract, table/index/migration naming, ENV, RBAC/menu, component/icon, test files and commands are specified.
- [ ] Single file <500 lines constraint is explained, exceeding limit split plan is written.
- [ ] Parallel planning (Gate/Wave/Task table) is provided, critical path and file locks are clear.
- [ ] Synchronization requirements are specified: migration naming, `.env.example` and docker-compose updates, `pnpm run rbac:prepare`.
- [ ] Mandatory commands are listed: ruff, `pnpm type-check`, `task test:api:run ...`, frontend lint/type-check/E2E (if applicable).
- [ ] No "optional/case-by-case" ambiguous wording.
- [ ] If referencing external documentation, can write independently according to this specification without dependency on its existence.

## Storage and Organization Specification
- **Small tasks**: Single document form, placed in `docs/plan/` root (or current cycle subdirectory), file naming needs to include serial number or task identifier, comply with this specification outline and checklist.
- **Large tasks**: Must use folder form, structure similar to `docs/plan/current-plan/`:
  - Establish `README.md` as index under `docs/plan/<task-name>/`.
  - If there is parallel splitting, establish `tasks/` (or `task/`) subdirectory, separately store Gate/Wave split sub-plan documents, naming includes Task ID.
  - Large task Gate/Wave planning and Task table need to be written into the README of this folder, and synchronize updates to overview (such as `AUTO-DEV-MASTER-PLAN`) to keep consistent.
- All new plans (small/large) are placed under `docs/plan`, must not scatter elsewhere; self-check according to "Submission and Review Checklist" before submission.

## Reference (Align if Exists, Must Follow This Specification if Not Exists)
- `docs/plan/current-plan/AUTO-DEV-MASTER-PLAN.md`
- `docs/plan/current-plan/*` 12 ready plans
- Type convergence: `05-mypy-phase4-5-closure.md`
- ruff cleanup: `12-service-unused-code-cleanup.md`
