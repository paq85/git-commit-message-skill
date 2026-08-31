---
name: git-commit-message
description: 'Generate well-structured git commit messages using a hash-tag convention with scope suffixes. Use when creating, reviewing, or suggesting commit messages, or when the user asks for commit message formatting guidance.'
---

# Git Commit Message Convention

Use the commit subject convention below as the default commit message format unless a project has stricter documented rules.

## When to Use

- Generating a commit message from staged or unstaged changes
- Reviewing or suggesting improvements to a commit message
- Creating branch names or PR titles derived from a commit subject
- Any task where the user asks "how should I name this commit?"

## General rules

- Write concise subject lines in imperative mood and sentence case.
- For a single-concern commit, use one subject line.
- If a commit intentionally bundles multiple meaningful concerns, write one subject line per concern and use as many lines as needed.
- Do not insert blank lines between those subject lines.
- Each subject line must stand on its own with an appropriate tag, clear context in the body, and a trailing scope suffix.
- In a multi-line commit message, order lines by user, business, or runtime significance rather than by file count or implementation order.
- Put product/runtime/user-visible lines first (`#feat`, `#fix`, `#ui`, `#ux`, `#admin`, `#performance`, `#reliability`), then any independently noteworthy documentation, content, or operations lines (`#docs`, `#content`, `#devops`, `#itops`, `#seo`), and keep developer-only lines (`#dev`, `#devbranch`) last.
- Never place a non-`#dev` line after a `#dev` line.
- If there is exactly one non-`#dev` line and many `#dev` lines, the non-`#dev` line still goes first.
- If a multi-line commit message includes multiple `#dev` lines, group them together at the end of the message.
- Do not add separate lines only for supporting tests, fixtures, or documentation that exist solely to support the same primary product change; split them out only when they are independently noteworthy concerns.
- If a commit changes only automated tests or test-support code — for example Playwright, PHPUnit, Pytest, or Vitest specs; test fixtures; snapshots; mocks; fake servers; or coverage maps — use `#dev`, not `#feat`.
- A test-only regression, acceptance-coverage, or assertion-update commit remains `#dev` even when it protects a user-visible feature or bug fix. The tag should describe the commit's direct code impact, not the product area being exercised.
- Keep each subject line ideally under about 100–120 characters.
- Do not end the subject with a period.
- Do not use Conventional Commit prefixes like `feat:`, `fix:`, `chore:`, or `docs:`. If you need a tag, use the hash-tag format such as `#feat`, `#fix`, `#docs`, or `#dev`.
- By default, assume the change is providing a feature only when it clearly adds or expands user/customer-facing behavior.
- Feature commits always use `#feat`.
- `#feature` is not a valid tag. Never use it as an alias for `#feat`, and never use either feature tag for pure operations, infrastructure, or automated-test-only work.
- Write `#feat` lines so a regular project/app user could understand what changed without knowing code symbols, repositories, services, flags, database fields, or internal logic names.
- Prefer the product's visible nouns, labels, and outcomes over code-level nouns. Use the exact visible label from the app or product.
- Do not use `#feat` for workspace maintenance, cleanup, deleted obsolete files, developer tooling, configuration, or documentation changes; use the more specific non-feature tag instead, usually `#dev` or `#docs`.
- Do not use `#feat` or `#feature` for CI/CD, deploys, release automation, build pipelines, infra-as-code, containers, service-manager changes such as `systemd`, boot/startup automation, or other operational or infrastructure changes; choose `#devops` or `#itops` instead.
- If a `#feat` line is primarily API-facing rather than UI-facing, make that explicit in the subject body. Name the API surface directly, such as `HTTP API`, `GraphQL API`, `public API`, `admin API`, or a concrete endpoint/module area.
- API-facing feature work still uses `#feat` when it adds or expands real product capabilities through the API; just do not let the subject read like a generic UI feature when the change is actually in an API surface.
- If a commit changes only automated tests, test-support code, development scripts, local tasks, debugging helpers, test harness tooling, process management, or other internal workflow code, keep the entire commit message in `#dev` lines.
- If a commit changes only deployment/runtime operations such as compose files, service units, deployment scripts, release workflow definitions, environment bootstrap, or other ops plumbing, keep the entire commit message in `#devops` or `#itops` lines unless there is a separate user-visible product change to describe.
- Do not add a `#feat` line merely because development tooling or automated test coverage became more capable or reliable. If no intended product/runtime/user-facing behavior changed, there should be no `#feat` line in the commit message.
- In `#feat`, lead with the user-visible, customer-visible, or business outcome. Mention technical implementation details only when there is no honest user-facing label for the change.
- Do not center a `#feat` subject on internal implementation terms such as repository/service/controller/entity names, database fields, flags, helper classes, or vague endings like `and related logic`.
- Name the affected module, flow, or exact user-facing control/context directly in the subject body, not only in the scope suffix.
- When multiple similarly named controls or flows exist, use the exact user-facing label or exact feature name in the subject body instead of a broader category name.
- Describe cleanup and deletion changes literally. Prefer direct wording such as `Remove unused image` over inflated benefit claims like `Optimize project assets` unless the optimization is the real primary change.
- If the change touches an API, explicitly say `HTTP API`, `GraphQL API`, `public API`, `admin API`, the endpoint area, or another concrete API module/context in the subject.
- Avoid vague API-related `#feat` subjects such as `#feat Add user filters [Project]` when the change is API-only; prefer wording like `#feat Add user filters to user HTTP API [Project]`.
- Every subject line must end with a square-bracket suffix that names the modified project or projects.
- Never include secrets, tokens, credentials, or low-value noisy detail.

## Project and app suffix format

- Always append the scope suffix at the very end of each subject line: `[<Project Scope>]`.
- In a multi-line commit message, every line gets its own trailing scope suffix. Repeat the same suffix when multiple lines describe the same scope, or use the relevant suffix for each line when the concerns point at different scopes.
- Use `[Workspace]` when the change applies to the repository/workspace in general rather than to a specific project or app.
- Typical `[Workspace]` changes include repo-root cleanup, root docs, `.github/`, `.vscode/`, shared workspace scripts, top-level assets, and cross-project developer configuration.
- If the changed files are entirely outside `projects/`, prefer starting with `[Workspace]` unless the files clearly belong to one specific project.
- Single-project change affecting the whole project: `[Project Name]`.
- Multi-project change affecting whole projects: `[Project A & Project B]`.
- Specific apps inside a multi-app project: `[Project Name: App A, App B]`.
- Mixed whole-project and app-specific scope: `[Project A & Project B: App C, App D]`.
- For version bumps in multi-app projects, use the project-only suffix for whole-project releases and use the app-scoped suffix when the changed version identifier belongs to one specific app.
- If more than 2 apps from the same project are involved, prefer collapsing to the project name unless the specific app list is important to understand the change.
- If a change affects the whole project, list only the project name and do not enumerate all of its apps.
- If a project is effectively a single-app product, use just the project name in brackets.
- Use canonical project names from project documentation.
- Use the short app label documented by the project when an app-scoped suffix is needed.

## Tag convention

- `#feat`: user/customer-facing feature work (default for features)
- `#fix`: incorrect behavior, regressions, or broken flows
- `#performance`: measurable speed or resource-usage improvement
- `#reliability`: stability, resilience, recovery, hardening, or error-handling improvement
- `#admin`: admin-only feature
- `#ui`: visual or interface implementation changes
- `#ux`: user-flow or usability behavior changes
- `#docs`: documentation changes
- `#content`: marketing articles, blog posts, editorial copy, case studies, or publishing changes
- `#dev`: developer workflow, automated tests, test-support code, tooling, maintenance, cleanup, or refactoring with no intended product behavior change and no primary deployment/infrastructure operations change
- `#devbranch`: branch development or branch-only fix
- `#seo`: SEO changes
- `#devops`: CI/CD, deploys, release/build pipelines, infra-as-code, containers, service-manager or startup automation changes (such as `systemd`), reverse proxies, or application-delivery operations
- `#itops`: machines, environments, access, provisioning, operational runbooks, workstation/server administration, or admin infrastructure changes

## Quick tag choice for operations and infrastructure

- Use `#feat` only when the commit clearly adds or expands a user/customer-facing capability.
- Use `#devops` for delivery and runtime operations work such as CI/CD, deploy scripts, release automation, container/runtime plumbing, reverse proxies, infra-as-code, or boot/startup service automation such as `systemd`.
- Use `#itops` for machine and environment administration work such as provisioning, server/workstation setup, access management, operational runbooks, or admin infrastructure.
- Use `#dev` for internal developer workflow, automated tests, test fixtures/mocks/snapshots, local scripts, test harnesses, debugging helpers, cleanup, or refactoring when the change is not primarily a deployment/infrastructure operations change.
- Test-only Playwright, PHPUnit, Pytest, or Vitest changes remain `#dev` even when they cover a user-visible feature or bug fix.
- If a commit contains both product work and independently noteworthy ops work, put the product line first and the `#devops` or `#itops` line after it.

## Deprecated tags

- Do not use deprecated hash tags such as `#export` or `#api`.
- Instead, name the concrete context directly in the subject body, such as `HTTP API`, `results export`, or another specific module/context.
- Use `#content` for marketing articles, blog posts, and editorial copy changes (do not use the deprecated `#blog` tag for this).

## Version bumps and release commits

- When the commit bumps a version or records a release version, use an explicit version-bump action in the subject body and choose the trailing bracket suffix based on the ownership of that version identifier.
- Use the project-only suffix when the version bump is for a whole-project release in a multi-app project.
- Use the app-scoped suffix when the version bump is specific to one app-local version file or version constant inside a multi-app project.
- Project-wide format: `#dev Bump version to <version> [<Project Name>]`
- App-local format: `#dev Bump version to <version> [<Project Name>: <App Name>]`
- Project-wide example: `#dev Bump version to 26.03.13.2 [Project Name]`
- App-local example: `#dev Bump version to 26.04.20.1 [Project Name: App Name]`
- Keep the git tag name itself as the bare version string when automation expects it; only the commit subject and annotated tag message need the bracketed project suffix.

## Writing `#feat` for regular product users

- Treat `#feat` as customer-readable first. If a regular product user would not understand the line without knowing implementation internals, rewrite it.
- Prefer the product's visible nouns, labels, and outcomes over code-level nouns. Use the exact label the user can actually see in the product.
- When a commit includes both product behavior and plumbing, keep the product behavior in `#feat` and move the implementation-heavy follow-up into `#dev` if it deserves its own line.
- Avoid implementation-centered `#feat` subjects such as:
	- `#feat Exclude archived items from results and queries in ItemReportLogic and ItemRepo [Project]`
	- `#feat Add isArchived flag to ItemResultsCanBeViewed and related logic [Project]`
- Prefer outcome-centered `#feat` subjects such as:
	- `#feat Hide archived items from regular item lists and results [Project]`
	- `#feat Block user and regular-results access to archived items [Project]`
- If the same commit also includes independently noteworthy plumbing, split it like this:
	- `#feat Hide archived items from regular item lists and results [Project]`
	- `#dev Add archived-item filtering in ItemRepo and ItemReportLogic [Project]`

## Branch name derivation

A Git branch cannot reuse the canonical commit title literally because Git ref names cannot contain the required `[` or `]` scope characters. Derive a Git-safe branch name as `<tag>/<scope-slug>/<subject-slug>`:

- Remove the leading `#` from the tag.
- Convert the scope and subject independently to lower-case ASCII kebab case: preserve words and digits, write `&` as `and`, replace every other run of non-alphanumeric characters with one `-`, then remove leading and trailing `-` characters.
- Remove the tag and trailing scope suffix before producing the subject slug. Do not include brackets, spaces, `#`, `:`, or other invalid Git-ref characters.
- For example, `#fix Prevent duplicate user invite emails in HTTP API [Project A]` becomes `fix/project-a/prevent-duplicate-user-invite-emails-in-http-api`.

## Examples

- `#dev Remove unused image [Workspace]`
- `#docs Update commit message guidance [Workspace]`
- `#dev Clean up obsolete repo-root screenshot asset [Workspace]`
- `#feat Allow importing CSV to users in user import flow [Project A]`
- `#feat Add user segment filters to user HTTP API [Project A]`
- `#feat Add polygon editing in Web App [Project B: Web App]`
- `#admin Allow admin to view ignored recordings in admin dashboard [Project A]`
- `#fix Prevent duplicate user invite emails in HTTP API [Project A]`
- `#ui Improve calibration status panel in Demo App [Project C: Demo App]`
- `#docs Document port bridge workflow in developer guide [Project A]`
- `#dev Simplify analyzer webpack pipeline [Project A]`
- `#dev Enhance Playwright process management in live run scripts [Project A]`
- `#dev Add Playwright regression coverage for toggle state checks [Project A]`
- `#dev Update embedded website SDK E2E fixtures and assertions [Project A]`
- `#dev Add Playwright child-process cleanup in stop script [Project A]`
- `#devops Add boot-time systemd support to Web App deployment [Project B: Web App]`
- `#performance Reduce worker startup time in runtime bootstrap [Project C & Project A]`
- `#feat Allow importing CSV to users in user import flow [Project A & Project C: Trainer, Demo App]`
- `#devops Stabilize staging deploy pipeline in GitHub Actions [Project A]`
- `#itops Update workstation GPU provisioning guide [Project B]`
- `#content Rewrite product case study for new brand voice [Marketing]`
- `#content Remove outdated pricing article [Marketing]`
- `#dev Bump version to 26.03.13.2 [Project A]`
- `#dev Bump version to 26.04.20.1 [Project B: Web App]`
- Common multi-line feature + ops ordering example:
	- `#feat Add polygon editing in Web App [Project B: Web App]`
	- `#devops Add boot-time systemd support to Web App deployment [Project B: Web App]`
- Common multi-line feature + dev example:
	- `#fix Hide calibration preview before showing issue modal in user runtime [Project A]`
	- `#dev Add Playwright live-run tasks and stop workflow for headed test debugging [Project A]`
- Common multi-line fix + test coverage example:
	- `#fix Keep toggle button state in sync in embedded studies [Project A]`
	- `#dev Add Playwright regression coverage for toggle state sync [Project A]`
- Common multi-line UI + dev ordering example:
	- `#ui Remove AI Predicted Heatmap button from item cards [Project A]`
	- `#dev Remove AI predicted heatmap controller wiring [Project A]`
	- `#dev Clean up related service configuration [Project A]`
- Common archive-related feature + dev example:
	- `#feat Hide archived items from regular item lists and results [Project A]`
	- `#dev Add archived-item filtering in ItemRepo and ItemReportLogic [Project A]`
- Multi-line example with three independently noteworthy concerns:
	- `#feat Improve gaze dwell feedback in dictation flow [Project D]`
	- `#docs Document the updated dwell timing behavior in user guidance [Project D]`
	- `#dev Simplify local proxy startup workflow for dictation debugging [Project D]`
- Multi-line example with feature + content + dev ordering:
	- `#feat Improve gaze dwell feedback in dictation flow [Project D]`
	- `#content Update blog post with new dwell timing behavior [Marketing]`
	- `#dev Simplify local proxy startup workflow for dictation debugging [Project D]`

If you are unsure which tag to use in a project that lacks stricter local rules, reuse the closest tag from the list above. In all cases, keep the project/app suffix at the very end of each subject line.

## Bootstrap VS Code Copilot commit-message instructions

**Trigger**: the user asks to use these instructions when clicking "Generate Commit Message" in VS Code, or says "bootstrap the VS Code commit message instructions" / "set up commit message instructions for VS Code".

**Procedure**:

1. **Ask scope** (if not already specified): workspace (default) or user profile.
   - Workspace: file lives in the repo, setting goes in `.vscode/settings.json`.
   - User profile: file lives in the user's home directory, setting goes in the user-level `settings.json`.

2. **Create the instructions file** with the full convention body from this skill (everything from "General rules" through the end of "Examples", including all sub-sections). No YAML frontmatter — it is a plain Markdown file referenced by the setting.
   - Workspace path: `.github/copilot-commit-message-instructions.md`
   - User profile path: `~/.github/copilot-commit-message-instructions.md`

3. **Add the VS Code setting** pointing the commit button at that file:
   - Workspace (`.vscode/settings.json`):
     ```json
     {
       "github.copilot.chat.commitMessageGeneration.instructions": [
         { "file": ".github/copilot-commit-message-instructions.md" }
       ]
     }
     ```
   - User profile (user `settings.json`):
     ```json
     {
       "github.copilot.chat.commitMessageGeneration.instructions": [
         { "file": "~/.github/copilot-commit-message-instructions.md" }
       ]
     }
     ```
   - If the settings file already exists, merge the key without overwriting other settings. If the `instructions` array already has entries, append to it rather than replacing.

4. **Confirm** to the user: the file was created, the setting was added, and the "Generate Commit Message" button will now use these instructions.
