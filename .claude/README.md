# Claude Code Harness

This directory configures Claude Code for ongoing AI-assisted work on the GitOps Enterprise Lab. It
encodes the platform's hard rules, its recurring procedures, and runnable commands so an agent can
contribute without re-deriving the topology each session.

## Contents

```
.claude/
├── rules/
│   ├── architecture.md        # cluster topology, layers, Git as source of truth, platform/app boundary, secrets
│   ├── gitops-conventions.md  # change flow (validate → commit → gitea:ship → Argo), env separation, promotion
│   ├── coding-style.md        # shell, Taskfile, YAML/Kustomize, Terraform conventions; version pinning
│   └── testing.md             # static gates + post-sync health checks
├── skills/
│   ├── promote-app/SKILL.md          # promote a stack change DEV → PROD via Git
│   └── validate-manifests/SKILL.md   # full static sweep: kustomize, helm, YAML, scripts
└── commands/
    ├── quality-gate.md   # /quality-gate — the pre-commit gate (this repo's CI)
    ├── validate.md       # /validate — runs the validate-manifests skill over the whole repo
    ├── promote.md        # /promote <stack> — runs the promote-app skill
    └── status.md         # /status — read-only health report of a running lab
```

## How it is used

- **Rules** are always-on constraints. Before changing anything, read `rules/architecture.md`,
  `rules/gitops-conventions.md`, `rules/coding-style.md` and `rules/testing.md` and treat them as
  non-negotiable. Each rule owns one topic and links to the others rather than repeating them.
- **Skills** are step-by-step procedures for recurring tasks (promotion, full validation). They keep
  changes consistent with the existing stacks.
- **Commands** are runnable workflows. `/quality-gate` is the pre-commit gate; there is no CI
  workflow in this repo, so it is the only automated check a change gets before it reaches Gitea.

## Relationship to the agent harness

The role-based team lives under `.agents/` (Lead, Architect, Developer, Tester, DevOps, SRE — see
`.agents/README.md`). The `.claude/` rules and skills are the concrete conventions those roles
enforce: the Architect owns `rules/architecture.md` and `rules/gitops-conventions.md`, the
Developer and DevOps follow `rules/coding-style.md` and the skills, and the Tester owns
`rules/testing.md` and `/quality-gate`.

## Source of truth

These files summarize and operationalize the MkDocs site in `docs/` (`task docs:serve`) and the
code itself (`Taskfile.yml`, `install.sh`, `lib/common.sh`). Where they disagree, the code wins,
then the docs — update these files to match.
