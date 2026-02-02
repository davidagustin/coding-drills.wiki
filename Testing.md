# Testing

## Overview

| Layer | Tool | Directory |
|-------|------|-----------|
| Unit | Vitest | `lib/**/*.test.ts`, `hooks/__tests__/` |
| Component | Storybook + Vitest | `stories/` |
| E2E | Playwright | `e2e/` |

## Unit Tests (Vitest)

Configuration: `vitest.config.ts` with two projects:
1. **Storybook browser tests** — via Playwright browser
2. **Node unit tests** — for lib/hooks/components

### Test Files

| File | What it tests |
|------|--------------|
| `lib/codeRunner.test.ts` | Safe code execution, anti-cheat detection, timeout handling |
| `lib/codeValidator.test.ts` | Drill validation, Unicode normalization, pattern matching |
| `lib/quizGenerator.test.ts` | Quiz scoring: correct/incorrect, fast bonuses, streak multipliers |
| `lib/storage.test.ts` | localStorage persistence, SSR safety, export/import |
| `lib/__tests__/problems-validation.test.ts` | Data integrity across all 24 language problem sets |
| `lib/__tests__/codeValidator.test.ts` | Additional validator tests |
| `hooks/__tests__/useDrill.test.tsx` | Drill hook: session management, answer checking, streaks |
| `hooks/__tests__/useQuiz.test.tsx` | Quiz hook: question flow, scoring, time bonuses |

### Frontend Drill Sample Validation

A dedicated script validates that all 345 frontend drill sample solutions produce the correct expected output when run through the code runner:

```bash
npx tsx scripts/test-frontend-samples.ts
```

This tests every problem in `react.ts`, `vue.ts`, `native-js.ts`, and non-pattern-validated Angular problems by executing each `sample` through `validateJavaScript()` and comparing the result to `expected`. Run this after modifying any problem definitions or the code runner/validator.

### Running
```bash
pnpm test              # Run all unit tests
pnpm test:watch        # Watch mode
pnpm test -- --coverage # With coverage
```

## E2E Tests (Playwright)

Configuration: `playwright.config.ts`

### Browser Projects
| Project | Viewport |
|---------|----------|
| Chromium | Desktop |
| Firefox | Desktop |
| WebKit (Safari) | Desktop |
| Mobile Chrome | 390x844 |
| Mobile Safari | 390x844 |

### Test Files

| File | What it tests |
|------|--------------|
| `e2e/home.spec.ts` | Home page renders, language grid visible |
| `e2e/language-selection.spec.ts` | Language selection and routing |
| `e2e/drill-mode.spec.ts` | Drill flow: start, type, validate, next |
| `e2e/quiz-mode.spec.ts` | Quiz flow: start, answer, score |
| `e2e/reference.spec.ts` | Reference page loads methods |
| `e2e/exercises.spec.ts` | Exercise page: Learn/Practice tabs, tests |
| `e2e/problems/` | Per-language problem validation (JS, TS, Python, Java, Go, Ruby, C, C++, C#, MongoDB, PostgreSQL, MySQL) |
| `e2e/problems/all-problems-validation.spec.ts` | Cross-language problem data integrity |

### Shared Utilities
- `e2e/fixtures/test-utils.ts` — Common test helpers

### Running
```bash
pnpm test:e2e           # Run all E2E tests
pnpm test:e2e:ui        # Interactive Playwright UI
```

## Storybook

Configuration: `.storybook/main.ts` (nextjs-vite framework)

### Stories

| Story | Component |
|-------|-----------|
| `stories/DifficultyBadge.stories.tsx` | Difficulty badges in all states |
| `stories/LanguageIcon.stories.tsx` | Language icons for all 24 languages |
| `stories/LoadingSpinner.stories.tsx` | Loading states |
| `stories/MethodCard.stories.tsx` | Method cards |
| `stories/ProgressBar.stories.tsx` | Progress bar variants |
| `stories/StatsBar.stories.tsx` | Stats display |
| `stories/Timer.stories.tsx` | Timer modes |

### Running
```bash
pnpm storybook          # Start Storybook dev server (port 6006)
pnpm build-storybook    # Static Storybook build
```

## CI Pipeline

```bash
pnpm ci   # Runs: typecheck → lint:biome → lint → build → vitest
```

## Pre-commit Hooks (Husky + lint-staged)

On every commit:
1. **Biome** — `biome check --write` on staged `.js/.jsx/.ts/.tsx` files
2. **ESLint** — `eslint --fix --max-warnings 0` on staged files
