# Frontend Drills System

## Overview

The Frontend Drills system (`/lib/frontend-drills/`) provides a complete learning platform for 4 frontend frameworks: **React**, **Angular**, **Vue**, and **Native JavaScript**. Each framework has its own set of drill problems, quiz questions, UI patterns, and cheatsheets.

## Module Structure

```
lib/frontend-drills/
├── index.ts              # Public API barrel
├── types.ts              # All type definitions
├── config.ts             # Framework config (colors, icons, docs URLs)
├── validator.ts          # Drill answer validation
├── quizGenerator.ts      # Quiz generation + scoring engine
├── problems/             # Drill problems per framework
│   ├── index.ts
│   ├── react.ts
│   ├── angular.ts
│   ├── vue.ts
│   └── native-js.ts
├── quiz/                 # Quiz questions per framework
│   ├── index.ts
│   ├── react.ts
│   ├── angular.ts
│   ├── vue.ts
│   └── native-js.ts
├── cheatsheet/           # Cheatsheets per framework
│   ├── index.ts
│   ├── react.ts
│   ├── angular.ts
│   ├── vue.ts
│   └── native-js.ts
└── ui-patterns/          # UI pattern catalog per framework
    ├── index.ts
    ├── types.ts
    ├── tutor-prompt.ts
    ├── react.ts
    ├── angular.ts
    ├── vue.ts
    └── native-js.ts
```

## Framework Configuration

Each framework has a config in `config.ts`:

| Framework | ID | Color | Icon | Version | Docs |
|-----------|-----|-------|------|---------|------|
| Native JavaScript | `native-js` | Yellow | JS | ES2024 | MDN |
| React | `react` | Cyan | ⚛ | 19 | react.dev |
| Angular | `angular` | Red | Ng | 19 | angular.dev |
| Vue | `vue` | Emerald | V | 3.5 | vuejs.org |

## Learning Modes

### 1. Drill Mode
Users type framework-specific code from memory. Data in `problems/[framework].ts`.

**Validation:** JavaScript/TypeScript problems are executed via `validateJavaScript()` in `lib/codeValidator.ts`, which supports both single-expression answers (e.g. `arr.map(x => x * 2)`) and multi-statement code (e.g. `const result = arr.filter(...)\nresult`). The validator uses depth-aware statement detection — it tracks `{}`/`()`/`[]` nesting depth so that keywords like `const` inside IIFEs or arrow function bodies are not mistaken for top-level statements. Only statements at depth 0 trigger multi-statement handling and return-value extraction. Angular problems use `validPatterns` regex arrays for pattern-based validation instead of code execution.

TypeScript type annotations are stripped before execution via `stripTypeScriptAnnotations()` in `lib/codeRunner.ts`, using a `looksLikeTypeAnnotation()` heuristic to distinguish types (`: string`) from value expressions (`: item.name`) to avoid corrupting object literals.

### 2. Quiz Mode
Multiple-choice questions about framework concepts. Scoring includes:
- Base points per correct answer
- Streak multiplier (3x at 3+ streak, 3x at 5+ streak)
- Time bonus for fast answers
- localStorage-based leaderboard per framework

### 3. Training Mode
Individual problem selection. Same problems as Drill but picked one at a time for focused practice.

**Real-World Context Examples:** All 460 training problems now include a `realWorldExample` field—a short sentence explaining why each pattern matters in real-world applications. This is displayed as a blue callout below the problem description on the training page to help learners understand the practical importance of each drill.

**Coverage:**
- React: 116 problems with real-world examples
- Angular: 116 problems with real-world examples
- Vue: 114 problems with real-world examples
- Native JavaScript: 114 problems with real-world examples

### 4. UI Patterns
Catalog of real-world UI patterns per framework:

**6 categories:**
- Forms & Input — form validation, search, multi-step forms
- Interactive — modals, accordions, drag-and-drop
- Data Display — tables, cards, lists, charts
- Navigation — tabs, breadcrumbs, sidebars
- Advanced — infinite scroll, virtual lists, real-time
- UI Components — buttons, badges, tooltips

**Pattern detail page features:**
- Skeleton starter code extracted from demoCode (setup/structure visible, logic as TODOs)
- Monaco code editor (editable JS tab, read-only HTML/CSS tabs)
- Live preview in sandboxed iframe
- Reference "Live Demo" with the complete working solution
- AI tutor (WebLLM) for hints and explanations
- Building Blocks checklist (pattern concepts)

**Starter code generation:**
When a pattern has `demoCode.js`, the `skeletonizeDemo()` function creates a learning-friendly skeleton:
1. Extracts setup lines (imports, state declarations, DOM refs) from the actual demoCode
2. Replaces implementation logic with concept-based TODO steps
3. Adds framework-specific teardown (return/mount/template)

This ensures the starter code matches the Live Demo structure so users can cross-reference.

### 5. Cheatsheet
6 sections per framework with interactive Monaco editors:
- Overview, Core Concepts, Key APIs, Common Patterns, Code Examples, Ecosystem

Content block types: text, code, interactive-code, list, table, tip, warning, subheading.

Features: scroll spy for active section, collapsible sections, mobile TOC dropdown.

## Public API (`index.ts`)

```typescript
// Config
FRAMEWORK_CONFIG, FRAMEWORK_IDS, isValidFramework()

// Problems
getProblemCount(framework), getProblems(framework)

// Quiz
getQuizQuestionCount(framework), getQuizQuestions(framework)

// UI Patterns
getUIPatternCount(framework), getUIPatterns(framework),
getUIPatternById(framework, patternId),
UI_PATTERN_CATEGORIES, UI_PATTERN_DIFFICULTY_CONFIG

// Cheatsheet
getCheatsheetSectionCount(framework), getCheatsheet(framework)
```
