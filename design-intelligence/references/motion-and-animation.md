# Motion and Animation

## Principle

Motion should support understanding and feedback. It must not delay important business tasks.

## Inspect first

Check the project's existing motion language before creating one. Reuse approved motion rules when they exist.

## Consider

- Press feedback.
- Selection feedback.
- Menus and dialogs.
- Loading indicators.
- Transitions.
- Reduced motion.
- Performance impact.
- User interruption (can the user cancel or skip?).

## Rules

- Never use motion that delays important business tasks.
- Respect prefers-reduced-motion.
- Keep animations short and purposeful.
- Do not assume spring, liquid, or any specific animation style is universal.
- Test motion on low-end devices.
- Project-specific motion rules belong in adapters, not in this universal reference.

## When to avoid motion

- During critical data entry.
- When the user is under time pressure.
- When it hides system status.
- When it cannot be cancelled.