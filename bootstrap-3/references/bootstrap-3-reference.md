# Bootstrap 3.4 reference

## Official documentation

Use the narrowest relevant versioned page and section:

- [Getting started](https://getbootstrap.com/docs/3.4/getting-started/) — assets,
  jQuery requirements, browser support, starter markup, and accessibility.
- [CSS](https://getbootstrap.com/docs/3.4/css/) — containers, the 12-column grid,
  typography, tables, forms, buttons, images, helpers, and responsive utilities.
- [Components](https://getbootstrap.com/docs/3.4/components/) — Glyphicons,
  dropdowns, button and input groups, navigation, navbars, breadcrumbs,
  pagination, labels, badges, alerts, progress bars, panels, wells, and more.
- [JavaScript](https://getbootstrap.com/docs/3.4/javascript/) — data APIs, plugin
  dependencies, events, transitions, modals, dropdowns, tabs, tooltips,
  popovers, collapse, carousel, and affix.
- [Accessibility guidance](https://getbootstrap.com/docs/3.4/getting-started/#accessibility)
  — semantic markup, ARIA, contrast, and documented keyboard limitations.

Bootstrap 3.4.1 is end-of-life. Treat these versioned pages as the API contract;
do not substitute current Bootstrap documentation.

## Version traps

- Use `data-toggle`, `data-target`, and `data-dismiss`, never `data-bs-toggle`,
  `data-bs-target`, or `data-bs-dismiss`.
- Bootstrap 3 offers `.pull-left`, `.pull-right`, `.center-block`, and
  `.hidden-*`/`.visible-*`; it does not offer newer spacing, flexbox, display,
  gap, or directional utility APIs.
- Use `.panel`, `.well`, `.thumbnail`, `.navbar-default`, and `.glyphicon` where
  appropriate. `.card`, `.badge-*` color variants, `.navbar-expand-*`, and
  Bootstrap Icons are not Bootstrap 3 APIs.
- Use `.col-xs-*`, `.col-sm-*`, `.col-md-*`, and `.col-lg-*`. There are no
  breakpoint-free `.col-*` classes, `.col-xl-*`, or CSS-grid gutters.
- Use Bootstrap 3 form structures such as `.form-group`, `.control-label`,
  `.form-control`, and `.help-block`; do not assume newer form markup.
- Bootstrap 3 plugins use jQuery and structure-sensitive selectors. Do not call
  them through Bootstrap 5's native-JavaScript API.

## Interaction map

- The data API normally covers collapse, dropdowns, modals, dismissible alerts,
  tabs, and carousels once Bootstrap JavaScript is loaded.
- Tooltips and popovers require explicit initialization.
- Programmatic control and custom event handling use Bootstrap 3's jQuery
  plugin methods and documented event names.
- Check global setup and component lifecycle code before initializing a plugin;
  a plugin must not be initialized twice.
- When a reactive UI framework is present, choose either the plugin or the
  framework as the state owner and tear down plugin state before DOM removal.
