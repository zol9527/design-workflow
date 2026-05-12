---
name: frontend-design-rules-generator
description: Use when generating persistent AI rules, prompts, or memory-ready guidelines for a frontend design system. Focuses on design-system boundaries and completeness: product design context, visual language, design tokens, typography, spacing, layout grid, responsive behavior, components, interaction states, accessibility, motion, data visualization, content style, theming, implementation handoff, and visual QA. Do not use for broad frontend architecture, backend architecture, data-fetching strategy, security policy, or repository structure except where those details directly affect design-system implementation.
---

# Frontend Design Rules Generator

Use this skill to generate or revise reusable AI rules for a project-specific frontend design system.

The output should be suitable for:

- adding to persistent agent memory or `rules/`;
- saving as a design-system rules document;
- pasting into Claude, GPT, Codex, OpenCode, or another AI coding agent;
- constraining future UI generation so screens remain visually consistent, usable, accessible, and implementable.

This is **not** a page implementation skill and **not** a general frontend architecture skill. Its job is to produce a durable design-system contract that future agents can follow when designing or implementing UI.

## Scope Boundary

### In Scope

Generate rules for:

- product design intent and target users;
- design-system boundary: what is global, what is page-specific, what is forbidden;
- brand and visual temperament;
- color tokens, semantic tokens, and chart palettes;
- typography, heading hierarchy, text styles, and numeric typography;
- spacing, layout grid, density, safe areas, and responsive behavior;
- radius, border, shadow, elevation, and surfaces;
- iconography, imagery, empty-state illustration rules, and media aspect ratios;
- component anatomy and variants;
- interaction states: hover, active, selected, focus, disabled, loading, empty, error, success, permission-like unavailable states;
- forms as UI patterns: field layout, validation display, helper text, submit state, destructive confirmation;
- navigation, app shell, page templates, dashboard/list/detail/settings patterns;
- accessibility rules that affect UI design and component behavior;
- motion and transition constraints;
- content style for button labels, empty states, errors, status labels, and domain terminology;
- design tokens and theming handoff to CSS variables, Tailwind theme, shadcn/ui variables, WXSS/rpx variables, or equivalent;
- visual QA checklist and rendered verification requirements.

### Out of Scope

Do not make the core rules about:

- backend architecture;
- clean architecture layers;
- database schema;
- API design beyond UI-facing data shape examples;
- auth implementation;
- security policy beyond UI-visible safety patterns such as destructive confirmation, masking, or untrusted-content display states;
- data-fetching architecture such as Server Components vs Client Components, SWR, query invalidation, or API adapter placement;
- repository folder structure except for where design-system assets/tokens/components should live;
- generic lint/typecheck/test strategy except rendered UI verification and design-system regression checks.

If the source document contains those topics, extract only the parts that directly affect the design system and move the rest out of the core prompt.

## Input Discovery

Read project evidence before inventing defaults. Useful inputs include:

- existing design rules or AI prompts;
- screenshots or live pages;
- CSS variables, Tailwind config, theme files, shadcn/ui variables, WXSS variables;
- component files that represent the desired system;
- Figma/Paper Design notes;
- brand assets, icons, typography choices;
- domain vocabulary and common workflows.

Collect or infer the following fields:

### Product and Usage Context

- product name;
- product type: SaaS admin, dashboard, mini-program, marketplace, content app, public site, internal tool, etc.;
- target users and their working environment;
- primary UI workflows;
- target platforms and viewport range;
- desired visual temperament;
- density target: sparse, normal, dense, operational, editorial, consumer, etc.

### Design-System Evidence

- existing colors and tokens;
- existing fonts and text hierarchy;
- layout dimensions and grid behavior;
- reusable component patterns;
- state styling;
- page templates already present;
- screenshots that should be treated as visual source of truth.

### Implementation Surface

Keep this narrow. Identify only what is needed to express the design system in code:

- styling mechanism: CSS variables, Tailwind, CSS Modules, SCSS, WXSS, inline tokens, etc.;
- component base: shadcn/ui, Radix, Ant Design, Vant, native mini-program components, custom UI;
- icon system;
- unit system: px, rem, rpx, CSS variable scale;
- token file or theme file location if known;
- whether the rules are for design prompt only, implementation guidance, or persistent memory.

If evidence is missing, state that the rules use placeholders or provisional defaults and should be refined after screenshots/tokens are available. Do not present invented values as confirmed facts.

## Output Shape

Generate Markdown in Chinese by default. Use this structure unless the user provides a stricter template:

```markdown
# <产品名或项目名> — AI 设计系统规则

> 此文档可直接交给 AI Agent 作为持久化设计系统约束。
> 目标是让后续生成的页面在视觉语言、组件行为、交互状态、响应式和可访问性上保持一致。

---

## 核心提示词（复制使用）

\`\`\`text
你是一个资深产品设计师、Design System Designer 和前端 UI 工程师。

请根据以下设计系统规则，为「<产品名>」设计或实现前端界面。

...
\`\`\`

---

## 设计系统边界

...

---

## 页面特定补充规则

...

---

## 平台或工具映射

...

---

## 质量检查清单

...
```

The `核心提示词（复制使用）` block must be self-contained and detailed enough to paste into an AI agent. Keep implementation architecture out of that block unless it is needed to preserve design-system consistency.

## Required Rule Sections

### 1. Product Design Context

Include:

- 产品名称；
- 产品类型；
- 目标用户；
- 核心 UI 工作流；
- 主要使用场景；
- 视觉气质；
- 页面设计目标；
- 密度与信息层级目标。

This section should guide design decisions, not describe backend architecture.

### 2. Design-System Boundary

Explicitly define:

- global rules that apply to all screens;
- page-specific overrides that must stay outside global memory;
- which values must come from tokens;
- which components are canonical;
- what kinds of one-off styling are forbidden;
- what counts as a design-system exception and how to document it.

Example:

```text
- 全局规则只定义色彩、字体、间距、组件状态和页面模板。
- 具体页面的数据字段、API 字段和业务流程不得写入全局规则，除非它们影响通用组件形态。
- 新增颜色、字号、阴影、圆角或组件变体时，必须先说明为什么现有系统无法覆盖。
```

### 3. Color and Semantic Tokens

Use structured tokens, not loose color descriptions.

Cover:

- brand/primary colors;
- neutral colors;
- surface colors;
- border and divider colors;
- semantic colors: success, warning, error, info, critical, neutral;
- accent colors and when they are allowed;
- chart or data-visualization palette when relevant;
- disabled, focus, selected, hover, and active colors;
- light/dark theme behavior if supported.

Rules must state:

- where each token is allowed;
- where each token is forbidden;
- whether new colors can be introduced;
- how semantic tokens differ from decorative tokens;
- whether raw hex values may appear in component code.

Use placeholders when values are unknown:

```text
--color-primary: <待确认> — 主按钮、Active 导航、关键 CTA
--color-bg: <待确认> — 页面背景
--color-surface: <待确认> — 卡片/面板背景
--color-border: <待确认> — 边框/分割线
```

### 4. Typography System

Generate a table with:

- role, token name, font family, weight, size, line height, letter spacing, color token, and usage.

At minimum cover:

- brand/logo, page title, section title, card title, body, body small, caption, label, button, link, status label, numeric/KPI text, and code/ID text.

Rules must prevent arbitrary font sizes and unclear hierarchy. Include heading hierarchy only when semantic headings are relevant to the platform.

### 5. Spacing, Layout, and Density

Define:

- base spacing scale, page padding, section gaps, grid gutters, card padding, form field gaps, list/table row height, toolbar spacing, density modes, safe areas, and scroll container behavior.

Prefer a 4px or 8px system for web and a matching rpx scale for mini-programs. Include layout constraints that prevent overlap, clipped controls, and unstable resizing.

### 6. Grid and Responsive Rules

Cover:

- design canvas, container widths, breakpoints, grid columns, common ratios, sidebar/topbar collapse, narrow table behavior, card/list stacking, media aspect ratios, wrapping/overflow, and touch target minimums.

Do not use viewport-width font scaling. Text must not overflow buttons, cards, tabs, or table cells.

### 7. Radius, Border, Shadow, and Elevation

Define tokens for:

- buttons, inputs/search boxes, tabs/segmented controls, cards/panels, thumbnails/images, dialogs/sheets, and badges/tags.

Specify when to use border, shadow, background contrast, blur, overlay, and elevation. For admin, SaaS, security, data, and internal tools, prefer border, spacing, and surface contrast over decorative shadows.

### 8. Iconography, Imagery, and Media

Include:

- icon library, icon sizes, stroke/fill rules, color inheritance, icon-only button accessible names, decorative vs meaningful image rules, avatar/thumbnail rules, empty-state illustration style, media aspect ratios, and cropping behavior.

For lucide icons, prefer existing icons over custom SVGs when a matching icon exists.

### 9. Motion and Interaction Feedback

Define:

- duration tokens, easing tokens, hover/press/selected/active/focus/disabled behavior, drawer/modal/toast/menu transitions, skeleton behavior, and reduced-motion expectations.

Operational tools should prioritize predictable rendering and fast scanning over decorative animation.

### 10. Component System

For each relevant component, define anatomy, variants, sizes, states, and usage rules.

Common components:

- button, icon button, input/search/select/textarea, checkbox/radio/switch/slider, tabs/segmented control, card/panel, table/list, badge/status pill/tag, avatar, tooltip/popover/dropdown, modal/dialog/drawer/sheet, toast/inline alert, pagination, navigation, chart, and KPI widgets.

For shadcn/ui projects, state which shadcn primitives should be used and how local variants map to design tokens. For mini-program projects, handle native component limitations, `tabBar`, safe area, rpx conversion, and WXSS constraints.

### 11. Page Templates and Layout Patterns

Generate only templates relevant to the product:

- App Shell, Dashboard, List/Table, Detail, Form, Settings, Mobile/Mini-program Home, Feed, Checkout, Auth, and Content/detail pages.

For each template, describe:

- information order, required regions, primary action placement, component style, state handling, and responsive behavior.

Keep page-specific business fields in a separate section so they do not pollute global design-system memory.

### 12. State Rules

Always include state rules unless the output is purely static:

- loading, empty, error, disabled, unavailable/permission-like, validation error, success, hover, focus, active, selected, pending/submitting, and visible transient states.

State rules should specify visual treatment, copy pattern, and valid next action.

### 13. Forms as Design-System Patterns

Include UI rules for:

- label placement, required/optional markers, helper text, field-level errors, grouped fields, submit/cancel placement, pending state, duplicate-submit UI, destructive confirmation, sensitive field masking, and server-error display as UI behavior.

Avoid turning this into a form library or validation architecture guide unless the user explicitly asks.

### 14. Accessibility and Usability

Include practical UI rules:

- semantic HTML or platform-native semantics, keyboard navigation on web, visible focus states, label/input/error relationships, icon-only accessible names, meaningful alt text, decorative image handling, contrast, non-color-only status, modal/drawer/dropdown focus behavior, touch target size, and readable text.

### 15. Data Visualization

When the product has metrics or charts, include:

- chart color sequence, positive/negative color semantics, axis/grid/tooltip/legend styling, empty/loading/error chart states, KPI formatting, trend indicators, density, and label truncation.

### 16. Content Style

Generate rules for user-facing UI text:

- button labels use clear verbs, destructive actions name consequences, empty states explain reason and next action, errors say what failed and how to recover, success messages confirm completed action, and status/domain vocabulary stays consistent.

### 17. Token and Theme Handoff

Define how design values become implementable tokens:

- CSS variable naming, Tailwind theme mapping, shadcn/ui variable mapping, mini-program rpx/WXSS variable mapping, theme modes, token extension process, and raw-value restrictions.

This is the main allowed implementation section. Keep it focused on design-system implementation, not application architecture.

### 18. Platform-Specific Design Constraints

Add only relevant platform constraints:

- Web/Next.js: semantic HTML, responsive desktop/mobile behavior, shadcn/Radix mapping, browser rendering verification.
- WeChat mini-program/UniApp: `375px = 750rpx`, safe areas, native navigation/tabBar behavior, WXSS support limits, DevTools visual verification.
- Dashboard/admin: dense but readable information hierarchy, table scanning, restrained motion, predictable states.
- Consumer/content: imagery, typography rhythm, card/list hierarchy, sharing or reading flows.

### 19. Negative Rules

Add a strong "不要做的事" section. Include project-specific restrictions and general design-system hygiene:

- do not introduce colors, fonts, sizes, shadows, radii, or spacing outside the system;
- do not mix multiple UI libraries visually;
- do not use marketing hero layouts for operational tools unless requested;
- do not use gradients as ordinary card backgrounds unless specified;
- do not rely on color alone for status;
- do not let text overflow controls;
- do not hide loading/empty/error states;
- do not put page-specific business fields into global design rules;
- do not turn design-system rules into backend/API/security architecture rules.

### 20. Quality Checklist

End with a checklist covering:

- design-system boundary, product fit, color tokens, typography, spacing/grid, radius/border/shadow, components, states, forms as UI patterns, responsive behavior, accessibility, data visualization, content style, token/theme mapping, rendered verification, and separation of page-specific rules.

## Style Requirements

- Write generated rules in Chinese by default unless the user asks otherwise.
- Use concrete values only when project evidence provides them.
- Use placeholders for unknown values; do not invent fake brand tokens as facts.
- Prefer tables for tokens, typography, spacing, component variants, and breakpoints.
- Include a copy-ready fenced `text` prompt block.
- Make the result persistent-memory friendly: stable, operational, and not tied to one temporary page.
- Keep design-system rules separate from page-specific examples.
- Remove or quarantine broad engineering architecture content unless it directly affects design-system implementation.
- Use direct rules rather than long theory.

## Revision Workflow

When revising an existing rules document:

1. Identify sections that are design-system core, page-specific, or out of scope.
2. Preserve confirmed design evidence such as tokens, typography, layout dimensions, component styles, and screenshots.
3. Move route/data/security/test architecture out of the core prompt unless it changes UI behavior.
4. Add missing design-system dimensions: boundary, density, grid, motion, imagery, data visualization, content style, token handoff, and visual QA.
5. Keep the final document copy-ready for AI agents.

## Completion Criteria

Before finishing, verify:

- `SKILL.md` or generated rules output has a copy-ready core prompt requirement.
- The rules focus on design-system generation and implementation, not broad technical architecture.
- The required sections cover visual system, tokens, typography, spacing, layout, components, states, responsive behavior, accessibility, motion, content style, theming, and visual QA.
- Page-specific examples are separated from global rules.
- Out-of-scope architecture content is removed, minimized, or explicitly marked as UI-facing only.
