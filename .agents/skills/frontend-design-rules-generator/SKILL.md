---
name: frontend-design-rules-generator
description: Use when generating persistent frontend product development rules, AI prompts, or memory-ready UI engineering guidelines for web apps, mini-programs, dashboards, admin systems, or Next.js/shadcn projects. Produces detailed reusable rules documents similar to docs/design/ai-prompt.md, covering product context, design tokens, page templates, states, components, accessibility, responsive behavior, data fetching, forms, security, performance, testing, and code implementation constraints.
---

# Frontend Design Rules Generator

Use this skill to generate a reusable frontend design and development rules document for AI agents.

The output should be suitable for:

- adding to persistent agent memory or `rules/`;
- saving as `docs/design/ai-prompt.md`;
- pasting directly into Claude, GPT, Codex, OpenCode, or other AI coding agents;
- constraining future UI generation so pages remain visually consistent, usable, secure, and maintainable.

Do not treat this skill as a request to immediately implement a page. Its main job is to produce a detailed, reusable rules/prompt document.

## Core Intent

Generate rules that tell an AI agent:

- what product it is designing for;
- what users and business goals matter;
- what visual system must be followed;
- what page templates are allowed;
- what component and state rules are required;
- what accessibility, responsive, form, data, security, performance, and testing rules are required;
- how to translate design into frontend code;
- what must not be done.

The generated rules must be more specific than "make it look good". They should be concrete enough to guide repeated page generation across the same project.

## Input Discovery

Before generating rules, collect or infer these fields. If the user provides files, read them first.

### Product Context

- Product name
- Product type
- Target users
- Core business workflow
- Platform: web, mobile web, WeChat mini-program, SaaS dashboard, admin system, marketplace, content app, etc.
- Visual temperament: professional, restrained, dense, friendly, editorial, consumer, security-focused, education-focused, etc.

### Technical Context

- Framework: Next.js, React, Vue, Nuxt, UniApp, Taro, native WeChat mini-program, etc.
- Language: TypeScript, JavaScript, CSS, SCSS, Tailwind CSS, WXSS, etc.
- UI system: shadcn/ui, Radix, custom components, Vant, Ant Design, native mini-program components, etc.
- Icon system: lucide-react, iconfont, SVG, platform-native icons.
- Unit system: px, rem, rpx, Tailwind tokens.
- Design canvas: desktop width, mobile width, mini-program 375px/750rpx, etc.
- Data layer: Server Components, Client Components, fetch, SWR, TanStack Query, server actions, REST, GraphQL, local mock data.
- Form stack: native forms, react-hook-form, zod, custom validators, platform-native forms.
- Test stack: unit tests, component tests, Playwright/E2E, visual regression, typecheck, lint, build.

### Existing Design Evidence

Prefer real project evidence over generic defaults:

- design-system documents;
- existing page screenshots;
- existing CSS variables or Tailwind config;
- component library files;
- previous AI prompts;
- product screenshots;
- Figma/Paper Design constraints;
- page code that already represents the desired style.

If real evidence is missing, state that the generated rules include sensible defaults and should be refined after screenshots or tokens are available.

## Output Format

Generate a Markdown document with this structure by default:

```markdown
# <产品名或项目名> — AI 前端开发规则

> 此文档可直接交给 AI Agent 作为持久化前端开发约束。
> 目标是让后续生成的页面在视觉、交互、状态、代码结构、安全性和可维护性上保持一致。

---

## 核心提示词（复制使用）

\`\`\`text
你是一个资深前端设计师和前端工程师。

请根据以下设计规则，为「<产品名>」设计或实现前端页面。

...
\`\`\`

---

## 页面特定补充规则

...

---

## 工具或平台特定补充

...

---

## 前端工程规则

...

---

## 代码落地约束

...

---

## 质量检查清单

...
```

The `核心提示词（复制使用）` block is the most important part. It must be self-contained and detailed enough to paste into an AI agent.

## Rules Document Requirements

### 1. Product Background

Include:

- 产品名称
- 产品类型
- 目标用户
- 核心业务
- 页面设计目标
- 主要使用场景

Example:

```text
### 产品背景
- 产品名称：
- 产品类型：
- 目标用户：
- 核心业务：
- 使用场景：
```

### 2. Technical Stack

Include concrete implementation constraints:

- framework and router model;
- component system;
- styling approach;
- icon system;
- unit conversion rules;
- target devices and breakpoints;
- whether generated code should be production code, mockup, or design prompt only.

For mini-program rules, include canvas and unit constraints such as `375px` and `750rpx`.

For Next.js rules, include App Router, Server/Client Component boundaries if relevant, TypeScript types, Tailwind, and shadcn/ui usage.

### 3. Color System

Use a structured color system:

- Primary: brand, CTA, active state, selected state, links, key metrics.
- Neutral: page background, surface, border, primary text, secondary text, muted text.
- Semantic: success, warning, error, info, critical.
- Accent: optional, only for special CTA or product-specific emphasis.

Rules must say:

- where each color is allowed;
- where each color is forbidden;
- whether new colors can be introduced;
- how semantic colors differ from decorative colors.

If exact colors are unknown, generate named token placeholders instead of inventing final brand colors:

```text
Primary:
- <primary> — 主按钮、Active 状态、关键 CTA

Neutral:
- <background> — 页面背景
- <surface> — 卡片/面板背景
- <border> — 边框/分割线
- <text-primary> — 主要文字
- <text-secondary> — 辅助文字
```

### 4. Typography System

Generate a table with:

- level;
- font family;
- font weight;
- font size;
- line height;
- color;
- usage.

At minimum cover:

- Brand / Logo
- Page Title
- Section Title
- Card Title
- Body
- Caption
- Label
- Button
- KPI / Metric, when the project has dashboards.

Rules must prevent arbitrary font sizes and unclear hierarchy.

### 5. Spacing System

Define spacing for:

- page horizontal padding;
- section gaps;
- card padding;
- card gaps;
- control internal gaps;
- form field gaps;
- table/list row height;
- mobile safe areas if relevant.

Prefer a 4px / 8px system for web and a matching rpx scale for mini-programs.

### 6. Radius System

Define radius for:

- buttons;
- inputs/search boxes;
- tabs;
- cards/panels;
- thumbnails/images;
- dialogs/sheets;
- badges/tags.

Rules must prohibit mixing unrelated radius styles on the same page.

### 7. Border, Shadow, and Elevation

Specify:

- when to use border;
- when shadow is allowed;
- allowed shadow values if known;
- whether ordinary cards may use gradients;
- how overlays, modals, dropdowns, and tab bars express elevation.

For admin, SaaS, security, data, and internal tools: prefer border, spacing, and background contrast over decorative shadows.

### 8. Page Structure and Templates

Generate reusable page patterns. Choose templates based on the product:

- App Shell: sidebar, topbar, breadcrumb, page header, content container.
- Dashboard: KPI cards, main chart, secondary panels, alert panel, data table.
- List/Table: title, description, primary action, search, filters, table, pagination, row actions, bulk actions.
- Detail: hero/header summary, status, metadata, tabs, information card, activity log, related records, danger zone.
- Form: grouped fields, validation messages, save/cancel, danger actions.
- Settings: section groups, tabs or secondary nav, sensitive settings, danger zone.
- Mobile/Mini-program Home: header, search, banner, quick grid, sections, card list, bottom tab bar.
- Feed: list/card stream, author metadata, media, interaction row, floating action.

For each selected template, describe:

- information order;
- required regions;
- primary action placement;
- allowed component style;
- required states.

### 9. State Rules

Always include these unless the target is purely static:

- Loading: skeleton preferred over one global spinner.
- Empty: explain the empty reason and provide a valid next action.
- Error: explain what failed and provide retry or next step.
- Disabled: visual reduction and no misleading actions.
- Permission denied: explain missing permission and avoid unavailable CTAs.
- Validation error: field-level message and repair guidance.
- Success: toast, inline status, or visible state update.
- Hover / active / selected: consistent interactive feedback.

### 10. Component Rules

Define:

- allowed base components;
- button variants and when to use each;
- card/list/table styles;
- form field layout;
- badge/tag usage;
- icon sizing and color;
- modal/sheet/drawer behavior;
- navigation/tab behavior.

For shadcn/ui projects, explicitly prefer shadcn primitives and lucide-react icons.

For mini-program projects, explicitly handle tabBar, safe area, rpx conversion, WXSS limits, and native component constraints.

### 11. Code Implementation Constraints

Rules should guide generated code, not only visual design.

Include:

- component naming rules;
- file organization;
- data type definitions;
- mock data shape;
- API boundary expectations;
- loading/error/empty state locations;
- responsive behavior;
- accessibility basics;
- avoid giant single-file pages.

For Next.js App Router:

```text
- app/ 放 route page
- components/ui 放基础 UI
- components/layout 放布局组件
- components/<domain> 放业务组件
- lib/ 放 API、工具函数、数据适配
- types/ 放 TypeScript 类型
- page.tsx 只负责路由级组织，不承载所有 UI 细节
```

For mini-program / UniApp:

```text
- px 转 rpx 时按 375px = 750rpx
- fixed 元素必须考虑顶部/底部安全区
- 不依赖浏览器不支持的小程序 CSS 选择器
- 不把 tabBar 误实现成普通页面元素，优先使用平台机制
```

### 12. Accessibility Rules

Generate accessibility rules unless the target platform makes a rule impossible. Keep them practical and implementation-oriented.

Include:

- semantic HTML or platform-native semantic components;
- keyboard navigation for interactive controls on web;
- visible focus states;
- correct `label` / input / error relationships for forms;
- `aria-label` or accessible text for icon-only buttons;
- alt text rules for meaningful images;
- decorative image handling;
- color contrast requirements;
- no information conveyed by color alone;
- modal, drawer, dropdown, and toast accessibility expectations.

For web apps:

```text
- Icon-only buttons must have accessible names.
- Dialogs must trap focus and restore focus when closed.
- Form fields must connect labels, descriptions, and errors.
- Custom clickable elements must not replace native button/link semantics.
```

For mini-programs:

```text
- 可点击区域不能过小。
- 图标按钮必须有可理解的文字、label 或上下文。
- 重要状态不能只靠颜色表达。
```

### 13. Responsive Layout Rules

Generate responsive rules for the target device range.

Include:

- mobile, tablet, desktop breakpoints when applicable;
- container max-width and page padding behavior;
- sidebar collapse or drawer behavior;
- table handling on small screens: horizontal scroll, compact list, or column priority;
- sticky/fixed elements and safe-area behavior;
- image/video aspect-ratio rules;
- text wrapping and overflow rules;
- touch target minimum size on mobile.

Rules must explicitly prevent overlap, clipped buttons, unreadable tables, and viewport-width font scaling.

### 14. Data Fetching and State Management Rules

Generate rules for where data lives and how UI states are represented.

Include:

- expected data source and API boundary;
- query/loading/error/empty ownership;
- caching and refetch behavior when known;
- mutation success and failure feedback;
- optimistic update rules when appropriate;
- pagination, search, filtering, sorting, and URL state;
- permission and feature-flag handling;
- local mock data shape matching future API responses.

For Next.js App Router:

```text
- Server Components should handle static/server-readable data where practical.
- Client Components should be used for interaction, browser APIs, local state, and client-side data hooks.
- Do not move an entire page to `"use client"` only because one widget is interactive.
- Keep API adapters and data mapping outside low-level UI components.
```

For SWR / TanStack Query projects:

```text
- Query keys must be stable and include filters/pagination.
- Loading, empty, and error states must be represented near the consuming surface.
- Mutations must invalidate or update relevant queries after success.
```

### 15. Form Rules

Generate form rules for create, edit, settings, checkout, login, search, and filtering flows.

Include:

- schema validation strategy, such as zod or platform validators;
- field-level validation messages;
- submit loading state;
- duplicate-submit protection;
- disabled and read-only behavior;
- dirty state and unsaved-change warnings when needed;
- destructive action confirmation;
- server-side error mapping back to fields;
- password, token, API key, and sensitive input handling.

For React projects:

```text
- Prefer react-hook-form + schema validation when the project already uses it.
- Validation errors should appear near the related field.
- Submit buttons must show pending state and prevent duplicate submissions.
```

### 16. Security Rules

Generate frontend security rules when the product handles user data, auth, HTML content, redirects, uploads, payments, admin actions, or API keys.

Include:

- XSS prevention;
- `dangerouslySetInnerHTML` restrictions;
- URL and redirect validation;
- file upload restrictions and preview safety;
- auth and permission boundaries;
- token/cookie/localStorage rules;
- CSRF considerations when cookie-based auth is used;
- sensitive data masking;
- no secrets in client bundles;
- destructive action confirmation and audit visibility.

Rules must state that frontend hiding is not authorization. Sensitive operations require server-side permission enforcement.

Example:

```text
- Do not render untrusted HTML unless it has been sanitized by an approved sanitizer.
- Do not store long-lived sensitive tokens in localStorage unless the project explicitly accepts that risk.
- Do not trust client-side role checks as the only permission boundary.
```

### 17. Performance Rules

Generate performance rules appropriate to the platform.

Include:

- image optimization and explicit dimensions/aspect ratio;
- lazy loading for below-the-fold heavy content;
- dynamic import for heavy widgets;
- list virtualization or pagination for large lists;
- avoid unnecessary client components;
- stable keys for list rendering;
- avoid expensive recalculation in render;
- bundle size awareness;
- Core Web Vitals or platform-equivalent checks;
- animation performance constraints.

For dashboards and admin tools, prefer predictable rendering and fast scanning over ornamental animation.

### 18. Testing and Verification Rules

Generate verification rules that tell the agent what must be checked before completion.

Include:

- typecheck;
- lint;
- unit or component tests when relevant;
- E2E or smoke tests for critical flows;
- visual verification for UI changes;
- responsive viewport checks;
- accessibility checks where possible;
- build verification;
- screenshot comparison when the task is visual.

Make rules command-aware when the project has a `Makefile`, `package.json`, or documented scripts. Prefer existing project commands.

Example:

```text
- 修改 UI 后必须在至少一个桌面宽度和一个移动宽度检查渲染结果。
- 不能用 build 通过代替页面运行时验证。
- 如果项目有 Makefile，优先查看并使用 make 暴露的命令。
```

### 19. Interaction Copy Rules

Generate rules for user-facing text.

Include:

- button text should be short action verbs;
- destructive actions must be explicit;
- empty states should explain next action;
- error messages should identify what failed and how to recover;
- success messages should confirm the completed action;
- avoid vague labels such as "Submit" when a domain-specific verb is clearer;
- keep product terminology consistent.

### 20. Design Token and Theming Rules

Generate rules for how visual values become code.

Include:

- CSS variables, Tailwind theme tokens, design-system constants, or platform variables;
- token naming conventions;
- light/dark mode behavior if supported;
- brand theme constraints;
- semantic tokens over raw color usage;
- no one-off values unless the design system explicitly allows them.

For Tailwind projects:

```text
- Prefer configured theme tokens and CSS variables over arbitrary raw values.
- Arbitrary values are allowed only when matching an existing design token or unavoidable layout constraint.
```

### 21. Documentation and Memory Rules

When the generated rules are intended for persistent memory, make them concise but complete.

Include:

- stable rules that should apply across future sessions;
- project-specific values and constraints;
- avoid volatile implementation details unless they are central to the workflow;
- include "when to apply" and "when not to apply" if the rules are project-specific;
- separate general frontend rules from product-specific overrides.

### 22. Negative Rules

Add a strong "不要做的事" section. It should include project-specific restrictions and general frontend hygiene:

- do not introduce colors outside the system;
- do not use heavy shadows unless allowed;
- do not mix multiple UI libraries;
- do not use gradients as ordinary card backgrounds unless specified;
- do not let button text overflow;
- do not make mobile text too small;
- do not hide important states;
- do not put all code into one huge page file;
- do not use marketing hero layouts for operational tools unless requested.
- do not rely on frontend-only permission checks for sensitive actions;
- do not render untrusted HTML directly;
- do not store secrets or private API keys in client-side code;
- do not skip responsive and rendered verification for visual changes.

### 23. Quality Checklist

End with a checklist covering:

- product fit;
- visual tokens;
- typography;
- spacing;
- state completeness;
- component consistency;
- responsive behavior;
- accessibility;
- data fetching and state ownership;
- form validation and submission behavior;
- security boundaries;
- performance risks;
- test and verification commands;
- code structure;
- API boundary;
- accessibility and usability;
- rendered verification.

## Style Requirements

- Write the generated rules in Chinese by default, unless the user asks otherwise.
- Use concrete values when project evidence provides them.
- Use placeholders when values are unknown; do not invent fake brand tokens as facts.
- Prefer tables for design tokens.
- Include a copy-ready fenced `text` prompt block.
- Make the rules persistent-memory friendly: clear, direct, and stable.
- Avoid long theoretical explanations inside the generated rules; make them operational.
- Include engineering rules when the user asks for frontend development rules, not just visual prompt rules.
- Keep page-specific examples separated from global rules so persistent memory does not become too narrow.

## Completion Criteria

Before finishing, verify:

- `SKILL.md` or generated rules document has a copy-ready core prompt.
- The rules cover visual system, page templates, states, components, accessibility, responsive behavior, data fetching, forms, security, performance, testing, code constraints, and negative rules.
- The output can be added directly to persistent memory or a `rules/` directory.
- The generated rules are not tied to one page unless the user explicitly asked for page-specific rules.
