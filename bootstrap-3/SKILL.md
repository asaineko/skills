---
name: bootstrap-3
description: Build, revise, review, or diagnose user interfaces that intentionally use Bootstrap 3.4.1. Use for Bootstrap 3 grids, forms, navigation, components, responsive utilities, Glyphicons, or jQuery plugins, and to prevent accidental Bootstrap 4/5 syntax. Do not use for projects on another Bootstrap major version.
---

# Bootstrap 3

Create accessible Bootstrap 3.4.1 interfaces that fit the target repository's
existing framework, rendering model, asset strategy, and conventions.

## Establish the repository baseline

1. Read [references/bootstrap-3-reference.md](references/bootstrap-3-reference.md).
2. Inspect the target view, nearby examples, layouts or templates, global asset
   entry points, package manifests, and repository instructions before editing.
3. Confirm the actual Bootstrap version and whether the project loads only CSS
   or also loads jQuery and Bootstrap JavaScript. Do not infer this from class
   names alone.
4. Consult the linked Bootstrap 3.4 documentation for the exact component or
   plugin. Preserve the repository's asset and interaction strategy unless the
   request explicitly changes it.

## Build Bootstrap 3 markup

- Use Bootstrap 3 classes, data attributes, and documented DOM structures. Do
  not introduce Bootstrap 4/5 utilities, components, custom properties, or
  `data-bs-*` attributes.
- Prefer the existing grid, components, and utilities over custom CSS. Add
  narrowly scoped CSS only when Bootstrap 3 cannot express the requirement.
- Keep `.row` inside `.container` or `.container-fluid`. Its direct layout
  children should use `.col-xs-*`, `.col-sm-*`, `.col-md-*`, or `.col-lg-*`.
- Design mobile-first. Start with the smallest necessary breakpoint and add
  larger breakpoint overrides only when needed.
- Preserve semantic HTML and keyboard behavior. Use `<button type="button">`
  for actions and links with real destinations for navigation.
- Include the complete documented structure for navbars, modals, dropdowns,
  form groups, input groups, dismissible alerts, and other structure-sensitive
  components.
- Give interactive controls unique IDs and connect labels, targets, and ARIA
  attributes to existing elements. Use live-region roles for newly reported
  status or errors, not persistent help text.
- In horizontal forms, let `.form-group` provide row behavior; do not add
  `.row` to the same element.
- Use `.glyphicon` classes only when the project's Bootstrap build includes the
  Glyphicon fonts. Add accessible text when an icon conveys meaning.

## Integrate behavior with the host framework

- Bootstrap 3 JavaScript plugins require jQuery. Reuse the repository's pinned
  assets; do not add a second Bootstrap or jQuery copy to a page.
- Ensure jQuery loads before Bootstrap JavaScript when plugins are used. If the
  project intentionally uses Bootstrap CSS without its JavaScript, keep that
  boundary unless the requested interaction demonstrably requires a plugin.
- Use `data-toggle`, `data-target`, and `data-dismiss` for simple supported
  plugins. Use the host framework's state and event model for application
  workflows, validation, asynchronous progress, and other domain state.
- Give each stateful widget one lifecycle owner. Do not let jQuery and a UI
  framework independently control the same state or DOM subtree.
- Initialize opt-in tooltips and popovers only after their elements exist.
  Avoid duplicate initialization and destroy plugin instances before a
  framework removes their elements.
- In server-rendered applications, keep browser-only libraries and DOM access
  behind the framework's client lifecycle boundary. Provide an understandable
  server-rendered or loading fallback when the client enhancement is important.
- Keep authoritative validation and mutations on the server when the
  application has a server boundary; client validation is feedback, not trust.
- Clean up plugin instances, editors, subscriptions, observers, and timers when
  their owning view is destroyed.

## Validate

1. Compare final structures and attributes with the relevant Bootstrap 3.4
   documentation.
2. Check narrow and wide viewport behavior, including grid wrapping and navbar
   collapse.
3. Exercise interactive widgets with pointer and keyboard input; verify focus,
   labels, ARIA relationships, and state changes.
4. Run the repository's discovered formatter, type checks, and narrowest
   relevant tests. Use browser tests when behavior depends on layout or plugins.
5. Review the diff for newer-Bootstrap leakage, duplicate assets, missing button
   types, duplicate IDs, broken links, lifecycle conflicts, and avoidable CSS.

## Treat version changes as architecture

Bootstrap 3 is end-of-life. Upgrading Bootstrap, replacing pinned assets,
introducing another component system, or changing the rendering/interaction
architecture can be valuable, but it is outside an ordinary Bootstrap 3 task.
Explain the tradeoff and obtain direction unless the request already authorizes
that change.
