# Accessibility and Responsive Design

## Accessibility checks

- Keyboard navigation for all interactive elements.
- Visible focus indicators.
- Screen-reader labels and roles.
- Accessible feedback for status changes.
- Color contrast (text and UI).
- Text resizing support.
- Touch target sizes (minimum 44x44 CSS px where possible).
- Semantic HTML structure.
- Reduced motion support.
- Form labels and error messages.

## Responsive checks

- Desktop layout.
- Tablet layout.
- 375px mobile layout.
- RTL layouts when required by the project.
- Language expansion (longer text).
- Local date and currency formats.

## Rules

- Do not rely on color alone to convey meaning.
- Do not remove focus outlines without a replacement.
- Provide text alternatives for icons.
- Test with keyboard only.
- Respect prefers-reduced-motion.
- Do not assume touch targets are large enough.

## Report

For each issue, record: location, problem, impact, severity, suggested fix, and whether it was verified.