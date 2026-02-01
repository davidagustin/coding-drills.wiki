# Contributing

## Adding a New Programming Language

1. **Add to types:** Add the language ID to `LanguageId` in `lib/types.ts`
2. **Add to language registry:** Add config entry in `lib/languages.ts` (name, icon, color, categories, extension, Monaco language ID)
3. **Add route config:** Add to `app/[language]/config.ts` (color, version, docs URL)
4. **Create problem file:** Create `lib/problems/[lang].ts` with problems following the `Problem` interface
5. **Register problems:** Import and add to `lib/problems/index.ts` registry
6. **Create cheatsheet:** Create `lib/cheatsheets/[lang].ts`
7. **Add methods (optional):** Create `lib/methods/[lang].ts` for method reference

## Adding New Problems

Add problems to the appropriate `lib/problems/[lang].ts` file:

```typescript
{
  id: 'unique-id',
  title: 'Problem Title',
  description: 'What to implement',
  difficulty: 'easy' | 'medium' | 'hard',
  category: 'arrays',
  solution: 'The correct code',
  hint: 'A helpful hint',
  tags: ['array', 'sorting'],
  // For JS/TS: test cases for execution
  testCases: [
    { input: [[1, 2, 3]], expected: 6 }
  ],
  // For non-JS/TS: regex patterns for validation
  validPatterns: [/\.map\(/, /\.reduce\(/],
}
```

## Adding New Exercises

Add to `lib/exercises/[lang].ts`:

```typescript
{
  id: 'exercise-id',
  title: 'Exercise Title',
  category: 'traversal',
  difficulty: 'beginner',
  description: 'What to learn',
  explanation: 'How it works',
  instructions: ['Step 1: ...', 'Step 2: ...'],
  starterCode: '// Starter template',
  solutionCode: '// Complete solution',
  testCases: [...],
  hints: ['Hint 1', 'Hint 2'],
  concepts: ['concept1', 'concept2'],
}
```

### Adding a Visualization
1. Run `pnpm viz:generate <exercise-id>` for boilerplate
2. Implement the step-through animation in `components/visualizations/<Name>Viz.tsx`
3. Register in `components/visualizations/index.ts`

## Adding Frontend Drill Content

### New Problems
Add to `lib/frontend-drills/problems/[framework].ts`

### New Quiz Questions
Add to `lib/frontend-drills/quiz/[framework].ts`

### New UI Patterns
Add to `lib/frontend-drills/ui-patterns/[framework].ts`:

```typescript
{
  id: 'pattern-id',
  title: 'Pattern Name',
  category: 'forms-input',
  difficulty: 'beginner',
  description: 'What this pattern teaches',
  concepts: ['concept1', 'concept2'],
  framework: 'react',
  demoCode: {
    html: '<div id="app"></div>',
    css: '.container { ... }',
    js: 'const { useState } = React; ...',
  },
}
```

## Development Workflow

```bash
# Install dependencies
pnpm install

# Start dev server
pnpm dev

# Run checks before committing
pnpm typecheck          # TypeScript
pnpm lint               # ESLint
pnpm lint:biome         # Biome
pnpm test               # Unit tests
pnpm build              # Full build

# Full CI check
pnpm ci
```

## Code Style

- **Formatting:** Biome (auto-fixed on commit)
- **Linting:** ESLint with Next.js presets (auto-fixed on commit)
- **Types:** TypeScript strict mode — no `any` without good reason
- **Components:** Functional components with hooks
- **Naming:** PascalCase for components, camelCase for functions/variables
- **Files:** kebab-case for non-component files, PascalCase for component files

## Testing Requirements

Before submitting changes:
- [ ] `pnpm typecheck` passes
- [ ] `pnpm lint` passes
- [ ] `pnpm test` passes
- [ ] `pnpm build` succeeds
- [ ] New features have corresponding tests
- [ ] Problem data follows the correct interface
