# Frontend

This page covers JavaScript, Vue.js, and Tailwind CSS in Concrete CMS projects. It applies to interactive components, dashboard extensions, and front-end themes.

## 1. Scope and versions

- **Must** check the Vue, Tailwind, and build tool versions in the project's `package.json` before you write code. Vue 3 is the default for new work. Vue 2 support ended on 31 December 2023.
- **Should** use Tailwind CSS 4 with its Vite plugin for new projects, following the [Tailwind installation guide](https://tailwindcss.com/docs/installation/using-vite). If the project uses Tailwind 3, stay on 3 until a planned upgrade.
- **Should** follow the project's ESLint and Prettier configuration. If the project has none, follow the official Concrete JavaScript style: lowercase file names with dashes, and 4-space indentation.

## 2. Vue.js

- **Should** write new components as Single-File Components (`.vue`) with `<script setup>` and the Composition API.
- **Must** keep one API style per file. Existing Options API components can stay as they are; do not mix both styles in one component.
- **Must** declare `props` and `emits` for every component. Props are read-only; do not mutate them.
- **Must** use a stable `:key` in `v-for` (an ID, not the array index for lists that change).
- **Should** name components in multi-word PascalCase (`InvoiceTable.vue`) so they do not clash with HTML elements. Prefix generic base components with `Base`.
- **Must not** use `v-html` with data that a user can influence. See [Security, section 3](security.md#3-xss-and-output-escaping).

```vue
<script setup>
const props = defineProps({
  invoices: { type: Array, required: true },
})
const emit = defineEmits(['select'])
</script>

<template>
  <ul>
    <li v-for="invoice in props.invoices" :key="invoice.id">
      <button type="button" @click="emit('select', invoice.id)">
        {{ invoice.number }}
      </button>
    </li>
  </ul>
</template>
```

## 3. JavaScript

- **Must** use `const` by default and `let` only when the value changes.
- **Should** use `async` and `await` for asynchronous code. Handle failed requests and show the user what went wrong.
- **Must not** rely on global variables shared between components. Pass data through props, emits, or a shared store.
- **Should** keep modules small and focused. Put reusable logic in a composable (`useInvoiceFilter.js`) rather than a large component.
- **Should** avoid adding a dependency for something the browser or the framework already provides.

## 4. Tailwind CSS

- **Must** write complete class names in the source. Tailwind scans files for class names, so `text-${color}-500` will not be generated. Map the value to a complete class instead.
- **Should** use the project's theme tokens (colors, spacing, fonts) defined in the Tailwind configuration, not arbitrary values scattered through the code.
- **Should** prefer utility classes in templates. Use `@apply` only for repeated patterns in a component library, and avoid it for one-off styles.
- **Should** check visually for conflicts with Concrete's stylesheets. Tailwind's base styles (Preflight) reset browser defaults. Test in the actual Concrete page, not only in isolation.

```html
<!-- Don't: class name cannot be detected by Tailwind -->
<span class="text-{{ color }}-600">Status</span>

<!-- Do: complete class names, selected in code -->
<span :class="statusClass">Status</span>
```

## 5. Reusable components

- **Should** build components for things that appear in more than one place: buttons, form fields, modals, tables, and empty states.
- **Should** separate presentational components (display only, driven by props) from container components (load data, handle actions).
- **Should** document props and events for shared components in a short comment or the component's README.
- **Should not** build a shared component for one use. Wait until a second use is clear.

## 6. Accessibility

Target [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/) for public interfaces. Dashboard features should be keyboard-usable and labeled correctly.

- **Must** use semantic HTML (`button` for actions, `a` for navigation, `label` for form fields).
- **Must** make every interactive element reachable and usable with the keyboard, and keep a visible focus style.
- **Must** provide text alternatives for meaningful images (`alt`). Use `alt=""` for decorative images.
- **Must** check colour contrast: 4.5:1 for normal text and 3:1 for large text.
- **Should** announce dynamic messages (for example, "Saved") with `role="status"` or `aria-live`.
- **Should** test with a screen reader or the browser's accessibility inspector for each new interactive component.

## 7. Performance

- **Should** load images with explicit dimensions and `loading="lazy"` when they are below the fold.
- **Should** split large routes or dashboard screens so users only download what they need.
- **Should** measure before optimizing. Check the bundle size after adding a dependency.
- **Should** avoid rendering large lists without pagination or virtualization.
- **Must not** fetch the same data from several components. Fetch once and share it.

## 8. Concrete CMS integration

- **Must** send state-changing requests with a CSRF token (see [Security, section 5](security.md#5-csrf-protection)).
- **Must** escape data passed from PHP into HTML. Prefer passing data through an endpoint or a `data-` attribute escaped with `h()`.
- **Should** avoid AJAX when a normal form submission and a page reload are enough. Concrete's official guidance is to avoid AJAX unnecessarily.
- **Should** keep page-specific JavaScript and CSS in the block or page's own directory, not in a global file.
- **Should** use Concrete's own UI helpers in the dashboard so the interface matches the rest of the admin.

## 9. Testing

- **Should** test components with unit tests when they contain logic, using the project's test runner.
- **Should** test important user flows end to end with the project's browser-testing tool.
- **Must** check keyboard use and the accessibility of new interactive components during self-testing (see [Testing and QA](testing-qa.md)).

## Related pages

- [Security](security.md)
- [PHP / Concrete CMS](php-concrete-cms.md)
- [Testing and QA](testing-qa.md)
