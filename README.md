# Personal Agent Skills

Three independent skills for maintaining project context and preparing release documentation. The verified runtime for this collection is **Pi with Gentle Shell and Gentle AI**; other agent runtimes are untested.

| Skill | Manual entry point | Responsibility |
| --- | --- | --- |
| [`project-foundation-manager`](project-foundation-manager/SKILL.md) | `init`, `audit`, `update` | Audit durable project documentation and propose the smallest evidenced changes. |
| [`agents-md-manager`](agents-md-manager/SKILL.md) | `init`, `audit`, `update` | Maintain the managed region of root `AGENTS.md`, preserving surrounding bytes by default. Routes to skills only when project evidence adds a condition Pi cannot infer from the skill description; audits stale routes without running workflows. |
| [`docs-guardian`](docs-guardian/SKILL.md) | `sync` | Prepare release documentation after ordinary verification and before final review. Uses a [project profile](docs-guardian/references/profile.md). |

## Install in Pi

From a local copy of this repository, copy the complete folders so each skill can find its references, assets, and scripts:

```sh
mkdir -p "$HOME/.pi/agent/skills"
cp -R agents-md-manager project-foundation-manager docs-guardian "$HOME/.pi/agent/skills/"
```

Use an empty destination for a fresh install; review and replace stale installed copies when upgrading. Start a fresh Pi session with Gentle Shell and Gentle AI in the target project. Pi's native commands are `/skill:project-foundation-manager audit`, `/skill:agents-md-manager update`, and `/skill:docs-guardian sync` (or use the corresponding manual skill invocation exposed by your host). The AGENTS helper needs Node.js 18 or later. Its local check is `node --test agents-md-manager/scripts/agents-md-region.test.mjs`.

For release docs, start from the [Lantern Atlas or Go profile example](docs-guardian/references/profile-examples.md). If there is no profile, Docs Guardian can propose one for your approval; it will not silently choose a version source. Schema 1 covers one versioned unit per project. Docs Guardian neither runs project tests nor creates tags.

## Worked example: Foundation audit with automated handoff

A verified Go CLI fix needs release notes, and the current root `AGENTS.md` still points to the old setup guide. `docs/setup.md` and the project's `.docs-guardian.yml` already exist. This example assumes the intended commit is `fix: preserve quoted arguments` and ordinary verification has passed.

1. In Pi, run `/skill:project-foundation-manager audit` with that task context. Ask the coordinating Pi session to follow the [orchestrator handoff contract](project-foundation-manager/references/foundation-standard.md#orchestrator-handoff) for final results in this repository. To make this automatic for future sessions, put the same routing instruction in the project's agent instructions. Foundation audit itself stays read-only.
2. The coordinating session consumes the final report's `Delegated follow-ups`, for example:

   ```text
   AGENTS_UPDATE_REQUIRED: yes
   Evidence: AGENTS.md points at the retired setup guide; README.md now links docs/setup.md.
   New/moved/removed sources: docs/setup.md replaces the old setup guide.
   Routing trigger: local development setup
   Suggested routing responsibility: route setup requests to docs/setup.md

   DOCS_GUARDIAN_REVIEW_REQUIRED: yes
   Evidence: verified CLI fix changes user-visible behavior; no release note exists yet.
   Affected lifecycle: release notes and possible version transition
   Review question: record under Unreleased or prepare a versioned release?
   Owner: docs-guardian
   ```

3. Without waiting for a second manual invocation, Pi loads the matching downstream skill in the same live workflow and root. Agents Manager reclassifies `AGENTS.md` and proposes updating the managed route. Docs Guardian reads the Go profile and proposes a release action. Each stops at **its own** approval gate; the flags authorize neither edit. Resolve approvals separately and do not reuse approval from Foundation. `no`, malformed, quoted, or stale handoffs are not actionable.
4. After you approve any exact plans and the skills verify their edits, the caller—not these skills—can stage or freeze the complete candidate for final review under the project's usual policy.

## License

[MIT](LICENSE), copyright 2026 Codenburg.
