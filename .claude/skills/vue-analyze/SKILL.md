---
name: vue-analyze
description: Analyzes Vue 3 component structure and suggests optimizations for performance and code reuse. Use when asked to review, audit, or optimize Vue components.
---

# Vue Component Analysis

Analyze Vue 3 components in `client/src/views/` and `client/src/components/` for performance issues and code reuse opportunities. Report findings with specific file:line references and actionable fixes.

## Step 1 — Discover components

```bash
find client/src -name "*.vue" | sort
```

Read every `.vue` file found before reporting anything.

## Step 2 — Performance checks

For each component, look for:

### Computed vs method
- Template expressions that call a method with no arguments and no side effects → should be a `computed`
- Example: `{{ formatTotal() }}` in template where `formatTotal` reads reactive state → move to `computed`

### Expensive template expressions
- Filter/map/sort chains directly in the template (`v-for="item in items.filter(...)"`) → extract to `computed`
- Math or string operations inline in template → extract to `computed`

### Watcher vs computed
- `watch` that only sets another `ref` based on other reactive state → replace with `computed`
- `watch` with `immediate: true` that just derives a value → replace with `computed`

### v-for key quality
- `v-for` using array index as `:key` → flag and suggest a stable unique id (sku, id, order_number, etc.)
- `v-for` with no `:key` at all → flag as missing

### v-if vs v-show
- `v-if` on elements that toggle frequently (button states, tab content) → suggest `v-show`
- `v-show` on elements that are rarely visible (error states, empty states) → suggest `v-if`

### Reactivity overhead
- `ref()` wrapping a large array/object that is replaced wholesale → suggest `shallowRef`
- Deep reactive objects where only top-level properties change → suggest `shallowReactive`

### Missing async component splitting
- Large components (>300 lines) imported eagerly in a router → suggest `defineAsyncComponent`

## Step 3 — Code reuse checks

Compare all components together and look for:

### Duplicated composable logic
- Same `ref` + `watch` + API call pattern repeated across 2+ components → extract to a composable in `client/src/composables/`
- Same date formatting, currency formatting, or status badge logic in multiple components → extract to a shared utility or composable
- Repeated `onMounted` → `loading = true` → `fetchData()` → `loading = false` pattern → extract to a `useAsyncData` composable

### Repeated template blocks
- Identical or near-identical table/card markup in 2+ components → extract to a child component
- Status badge `<span :class="...">` with the same class-map logic repeated → extract to a `StatusBadge.vue` component

### Shared filter logic
- Same filter param building (warehouse, category, month) replicated in multiple components → consolidate in `api.js` or a `useFilters` composable

### API call duplication
- Multiple components calling the same endpoint and storing the result in local refs → consider a shared store or composable that caches the result

## Step 4 — Report format

Group findings into two sections: **Performance** and **Code Reuse**.

For each finding:
- File path and line number: `client/src/views/Orders.vue:142`
- What the problem is (one sentence)
- Concrete fix (show the before/after code if short, or describe the refactor)
- Severity: **High** (measurable render impact), **Medium** (best practice, minor perf), **Low** (style/maintainability)

Prioritize High findings first. Skip Low findings if there are more than 5 Medium/High findings — don't overwhelm.

## Step 5 — Summary

End with:
1. Total component count reviewed
2. Count of High / Medium / Low findings
3. The single highest-impact change to make first
