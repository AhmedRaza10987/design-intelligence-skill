# Gemini Integration

## Purpose

This guide explains how to provide the Universal Design Intelligence Skill to a Gemini-based workflow. Exact file and context capabilities depend on the Gemini product and tools being used.

## Placement and access

1. Keep the complete `design-intelligence/` directory together in a location your Gemini workflow can access.
2. Provide `SKILL.md` as the entry point.
3. Make the required `references/` and relevant adapter files available as attachments, project files, or through the connected development tool.
4. Check the current Gemini product documentation for supported project instructions, file limits, and context behavior.

Do not assume Gemini can discover local folders or read files from your computer without an enabled tool or explicit upload.

## Loading

1. Start with `SKILL.md`.
2. Provide only the references needed for the task.
3. Provide only the adapter documents relevant to the current project.
4. Ask Gemini to identify missing files and unavailable capabilities before relying on them.

## Working rules

The skill's AUDIT → PLAN → APPROVAL → IMPLEMENT → VERIFY process applies. Gemini must wait for explicit owner approval before changing files.

## Missing references and unavailable capabilities

If a reference cannot be attached or read, report the gap. Do not assume its contents. If the workflow cannot run tests or inspect the app, mark those checks NOT VERIFIED.

## Verification status

Compatibility with Gemini is NOT VERIFIED. To verify, record the exact Gemini product and model/version, tooling, file-provisioning method, date, task used, and actual result.
