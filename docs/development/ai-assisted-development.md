# AI-assisted development

`AGENTS.md` is the shared repository guide for Codex and other coding agents. Focused Skills are stored at `.agents/skills/<skill-name>/SKILL.md`; YAML `name` and `description` help Codex match a workflow to a request. Contributors may explicitly invoke a Skill when their Codex interface supports it.

Keep Skills limited to recurring registry workflows, self-contained, and free of repeated repository-wide rules. Validate frontmatter when the Agent Skills validator is available. Keep instructions aligned with actual Eureka and configuration behavior, and distinguish configured infrastructure from runtime availability.

Give Codex acceptance criteria and relevant client effects. Review changes to discovery contracts and actual test results before integration. Commit, push, merge, and deploy only with explicit authorization.
