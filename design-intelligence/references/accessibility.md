# Accessibility and Responsive Design

Accessibility is part of the design and implementation, not a final decoration step. Use the standards required by the project, product, and target users. When no standard is specified, use WCAG 2.2 Level AA as the default web reference, while checking the current standard and platform guidance before making a compliance claim.

## Accessibility checks

- Keyboard access to all interactive functions.
- Logical focus order and visible focus indicators.
- Semantic structure, accessible names, roles, and states.
- Screen-reader feedback for important status changes.
- Text and non-text contrast.
- Text resizing and zoom without loss of content or function.
- Form labels, instructions, validation, and error messages.
- Alternatives for meaningful images and icons.
- Captions or alternatives for meaningful audio/video.
- Reduced-motion support.
- No reliance on color, sound, or motion alone to convey meaning.

## Contrast reference

For WCAG AA checks on web content:

- Normal text: at least 4.5:1.
- Large text: at least 3:1.
- Essential user-interface components and graphical information: at least 3:1 against adjacent colors.

Check the actual foreground/background combinations and relevant states. Do not judge contrast by color names or appearance alone. Exceptions and special cases must be evaluated against the applicable standard.

## Target sizes

- WCAG 2.2 AA includes a 24 × 24 CSS pixel minimum target-size criterion, with defined exceptions and spacing rules.
- Aim for 44 × 44 CSS pixels or larger for common touch controls when the platform and layout allow it.
- Do not describe 44 × 44 as the universal WCAG AA minimum.
- Check spacing between nearby controls so users do not activate the wrong action.
- Use the native platform's current guidance where it applies.

## Responsive checks

Test the actual supported range, including:

- Large and small desktop layouts.
- Tablet layouts.
- Narrow mobile layouts (use 375px as a useful test width, not the only width).
- Portrait and landscape where relevant.
- RTL layouts when required.
- Longer translated text and text expansion.
- Local date, number, and currency formats.
- Zoom, font scaling, and dynamic text settings.

## Rules

- Do not rely on color alone to communicate meaning.
- Do not remove focus indicators without an equally clear replacement.
- Give icon-only controls accessible names.
- Test with keyboard-only navigation.
- Respect reduced-motion preferences.
- Do not assume a target is large enough because it looks large on desktop.
- Check errors and status messages with assistive technology where possible.
- Record the standard, tool, and test method used. Do not claim full compliance from a partial audit.

## Report

For each issue, record: location, user impact, applicable criterion or platform guidance, evidence, severity, suggested fix, and verification status.
