# Manual Integration (Other Agents)

## Purpose

Use this guide when an agent has no tested integration guide or automatic skill-loading mechanism.

## Placement and access

1. Keep the complete `design-intelligence/` directory together.
2. Make the directory available through the agent's supported file, project, or context feature.
3. If the agent cannot read folders, provide `SKILL.md` and the required reference files individually.
4. Do not assume the agent can access local files, tools, or the internet unless that access is available and tested.

## Loading

1. Provide `SKILL.md` first.
2. Identify the task and provide only the relevant references.
3. Provide only adapter documents relevant to the current project.
4. Confirm that the agent has received and can read the required files.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. The agent must wait for explicit owner approval before changing files.

## Missing references and unavailable capabilities

If a file is missing or cannot be read, stop and report the gap. Do not reconstruct it from memory. Mark any test or capability that cannot be used as NOT VERIFIED.

## Verification status

Manual use is a documented fallback process, not proof of compatibility with a particular agent. Record the agent name, model/version, file-provisioning method, date, task used, and actual result.
