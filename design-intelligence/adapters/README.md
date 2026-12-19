# Project Adapter Guide

A project adapter is an optional set of documents that records rules for one specific product, repository, or organization. It keeps private or project-specific requirements out of the universal core.

## Suggested structure

Use only the files the project needs. Do not create empty documents just to match this example.

```text
adapters/
└── your-project/
    ├── README.md
    ├── architecture-and-contracts.md
    ├── design-system-and-components.md
    ├── workflows-and-protected-behavior.md
    └── performance-profile.md
```

## What to include

Possible topics include:

- Product purpose, users, and supported environments.
- Architecture, framework, and repository rules.
- Approved brand and design-system requirements.
- Existing shared components and styling ownership.
- Business workflows and behavior that must not change.
- Security, permissions, privacy, and data-integrity requirements.
- Project-specific performance targets and known limitations.
- Test commands, environments, and verification procedures.

Include only topics supported by current, approved project sources.

## Adapter quality rules

1. Identify the source document, owner, and last-checked date for important rules.
2. Separate current facts, target architecture, historical notes, and assumptions.
3. Do not invent project rules or claim a source says something it does not.
4. Keep documents focused so an agent can load only what applies to its task.
5. Do not copy another project's confidential or proprietary information.
6. Never put secrets, credentials, private customer data, or access tokens in an adapter.
7. Do not weaken the universal approval, security, or protected-behavior rules.
8. If adapter guidance conflicts with the current project source of truth or this skill, stop and report the conflict.
9. Recheck adapter content when the project architecture or approved rules change.

## Using an adapter

Read the adapter README first, then load only the relevant topic documents after `SKILL.md` and the required universal references. If no adapter exists, use the universal core only.

## Starting a new adapter

Audit the project and its documentation first. Propose the adapter contents and sources, then wait for owner approval before creating or changing project files.
