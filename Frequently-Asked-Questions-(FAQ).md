This page answers common questions about fog-ui, its design decisions, and how it is intended to be used.

---

## What is fog-ui?

fog-ui is an open-source React component library built on top of Material UI (MUI).
It provides reusable, tested UI components and a shared theming system intended for
teams building and maintaining multiple React applications.

fog-ui focuses on consistency, explicit APIs, and composability rather than offering a
full design system or visual framework.

---

## Why build fog-ui instead of using MUI directly?

MUI provides excellent low-level components, but most teams end up repeatedly building:

- the same card patterns
- the same table layouts
- the same form abstractions
- the same theme configuration

fog-ui centralizes these patterns into a shared library so they can be reused,
tested, and evolved in one place.

---

## Is fog-ui a design system?

No.

fog-ui is a **component library**, not a full design system.
It does not dictate branding, spacing rules, or visual identity beyond sensible defaults.

You are expected to:
- extend or override the theme
- compose components as needed
- apply application-specific layout and behavior outside the library

---

## Does fog-ui replace MUI?

No.

fog-ui **builds on top of MUI** and composes MUI primitives internally.
You still have full access to MUI components, props, and theming APIs.

Think of fog-ui as an opinionated layer *above* MUI, not a replacement.

---

## What styling system does fog-ui use?

fog-ui uses:
- Material UI (MUI)
- Emotion (via MUI)

No other styling frameworks (such as Tailwind or styled-components outside MUI) are supported.

---

## Can I override the theme?

Yes.

fog-ui exposes:
- a shared ThemeContext / ThemeProvider
- a theme creation helper

You can:
- use the default theme
- partially override palette, typography, or components
- integrate fog-ui into an existing MUI theme

Theme overrides are merged using MUI’s theming utilities.

---

## Does fog-ui support dark mode?

Yes.

fog-ui’s theming system supports light/dark modes and runtime switching where required.
The exact behavior depends on how the ThemeContext is used in your application.

---

## Is fog-ui tree-shakable?

Yes.

fog-ui is built as a library with:
- ESM and CJS outputs
- explicit exports
- no side-effect imports

Consumers should only bundle the components they import.

---

## What are the peer dependencies?

fog-ui expects the consuming application to provide:

- `react`
- `react-dom`
- `@mui/material`
- `@mui/system` (if used)
- `@emotion/react`
- `@emotion/styled`

These are declared as peer dependencies to avoid duplication and version conflicts.

---

## Is fog-ui production-ready?

fog-ui is actively developed and used in real projects.
It has strong test coverage and follows a library-first build and publish process.

That said:
- APIs may evolve
- breaking changes are documented
- stability is prioritized over rapid feature growth

---

## How stable are the APIs?

Public APIs are treated as stable once released.
Breaking changes are avoided when possible and clearly documented when necessary.

Internal refactors may occur without notice.

---

## How do I contribute?

Contributions are welcome.

You can contribute by:
- improving documentation
- adding or refining tests
- fixing bugs
- proposing API improvements
- submitting small, focused pull requests

Please see the Contributing page for details.

---

## Do I need to write tests when contributing?

Yes.

fog-ui values test coverage and reliability.
New components or behavior should include appropriate tests,
especially for conditional rendering and edge cases.

---

## Why is the repository strict about linting and types?

fog-ui is intended to be reused across applications.
Strict linting and type safety help prevent regressions and unclear APIs.

Temporary relaxations may exist during migrations, but the long-term goal is clarity and correctness.

---

## Who maintains fog-ui?

fog-ui is currently maintained by its original author and the community.
The project is open to additional maintainers as it grows.

---

## Where should I ask questions or report issues?

- Use GitHub Issues for bugs and feature requests
- Provide clear reproduction steps when reporting issues
- Be respectful and constructive

---

## Is fog-ui opinionated?

Yes — intentionally, but moderately.

fog-ui is opinionated about:
- composition patterns
- testing discipline
- explicit APIs

It is not opinionated about:
- application architecture
- business logic
- visual branding
