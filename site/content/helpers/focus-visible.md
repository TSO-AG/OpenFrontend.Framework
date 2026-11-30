---
layout: docs
title: Focus visible
description: A consistent keyboard focus indicator for all focusable elements that do not define their own focus styles.
group: helpers
toc: true
---

All focusable elements without their own focus styles (links, pagination bullets, elements with `tabindex`, etc.) display an outline when they receive the keyboard focus (`:focus-visible`). The rule has zero specificity (`:where(:focus-visible)`), so components with their own focus styles, like buttons, form controls or nav links using the [focus ring]({{< docsref "/helpers/focus-ring" >}}), keep them and any custom style can override it easily.

## Example

Click into the example below and then press <kbd>Tab</kbd>.

{{< example >}}
<p>A paragraph with a <a href="#">link</a> and a <span tabindex="0">focusable element</span>.</p>
{{< /example >}}

## Customize

### CSS variables

Modify the `--bs-focus-visible-outline-*` CSS variables on the `:root` level or on any parent element.

{{< example >}}
<p style="--bs-focus-visible-outline-color: var(--bs-danger); --bs-focus-visible-outline-style: dashed">A paragraph with a <a href="#">custom focus outline</a>.</p>
{{< /example >}}

{{< scss-docs name="focus-visible-css-vars" file="src/scss/helpers/_focus-visible.scss" >}}

### Sass variables

{{< scss-docs name="focus-visible-variables" file="src/scss/_variables.scss" >}}
