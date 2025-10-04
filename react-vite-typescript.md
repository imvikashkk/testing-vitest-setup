# Vitest Unit Testing Setup Guide

## React + Vite + TypeScript

---

## Step 1: Install Dependencies

```bash
npm install --save-dev vitest @testing-library/jest-dom @testing-library/react @testing-library/user-event jsdom
```

**Optional (for UI dashboard):**

```bash
npm install --save-dev @vitest/ui
```

---

## Step 2: Create vitest.config.ts

Create a file named `vitest.config.ts` in your project root:

```typescript
/// <reference types="vitest" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
  },
});
```

**Note:** Replace `react` plugin based on your setup:

- `@vitejs/plugin-react` (Babel-based)
- `@vitejs/plugin-react-swc` (SWC-based, faster)

---

## Step 3: Create vitest.setup.ts

Create a file named `vitest.setup.ts` in your project root:

```typescript
import '@testing-library/jest-dom/vitest';
import { afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';

afterEach(() => {
  cleanup();
});
```

---

## Step 4: Update tsconfig.json

**Option A: Modify existing tsconfig.json**

Add these to your `compilerOptions`:

```json
{
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  }
}
```

**Option B: Create separate tsconfig.vitest.json**

Create `tsconfig.vitest.json`:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  },
  "include": ["src", "./vitest.setup.ts", "**/*.test.ts", "**/*.test.tsx"]
}
```

---

## Step 5: Update package.json Scripts

Add these scripts to your `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run",
    "coverage": "vitest run --coverage"
  }
}
```

---

## Step 6: Create Your First Test

Create a test file (e.g., `src/components/Button.test.tsx`):

```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import Button from './Button';

describe('Button Component', () => {
  it('renders button with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
});
```

---

## Step 7: Run Tests

```bash
# Watch mode (default)
npm run test

# Run once
npm run test:run

# With UI dashboard
npm run test:ui

# With coverage
npm run coverage
```

---

## Optional: Coverage Setup

Install coverage tool:

```bash
npm install --save-dev @vitest/coverage-v8
```

Update `vitest.config.ts`:

```typescript
export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: ['node_modules/', 'src/main.tsx'],
    },
  },
});
```

---

## Project Structure

```
your-project/
├── src/
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Button.test.tsx
│   └── main.tsx
├── vitest.config.ts
├── vitest.setup.ts
├── tsconfig.json
├── tsconfig.vitest.json (optional)
└── package.json
```

---

## Common Testing Patterns

### 1. Testing User Interactions

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';

it('handles click events', async () => {
  const user = userEvent.setup();
  const handleClick = vi.fn();

  render(<Button onClick={handleClick}>Click</Button>);
  await user.click(screen.getByRole('button'));

  expect(handleClick).toHaveBeenCalledOnce();
});
```

### 2. Testing Async Operations

```typescript
it('loads data', async () => {
  render(<DataComponent />);
  expect(await screen.findByText('Loaded')).toBeInTheDocument();
});
```

### 3. Testing with Props

```typescript
it('renders with custom props', () => {
  render(<Card title="Test" description="Description" />);
  expect(screen.getByText('Test')).toBeInTheDocument();
  expect(screen.getByText('Description')).toBeInTheDocument();
});
```

---

## Troubleshooting

### Issue: "Cannot find module '@testing-library/jest-dom/vitest'"

**Solution:** Make sure you have the latest version:

```bash
npm install --save-dev @testing-library/jest-dom@latest
```

### Issue: TypeScript errors with test matchers

**Solution:** Ensure `vitest/globals` is in your tsconfig types array.

### Issue: Tests not running in watch mode

**Solution:** Check your vitest.config.ts has `globals: true`.

---

## Additional Resources

- Vitest Docs: https://vitest.dev/
- Testing Library: https://testing-library.com/react
- React Testing Examples: https://github.com/testing-library/react-testing-library#examples

---

**Setup Complete! Happy Testing! 🎉**
