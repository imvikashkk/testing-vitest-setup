# Vitest Unit Testing Setup Guide

## Next.js + TypeScript

---

## Step 1: Install Dependencies

```bash
npm install --save-dev vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**Optional (for UI dashboard & coverage):**

```bash
npm install --save-dev @vitest/ui @vitest/coverage-v8
```

---

## Step 2: Create vitest.config.ts

Create a file named `vitest.config.ts` in your project root:

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '~': path.resolve(__dirname, './'),
    },
  },
});
```

**For Next.js App Router (with server components):**

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
    include: ['**/*.{test,spec}.{ts,tsx}'],
    exclude: ['node_modules', '.next', 'out'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '~': path.resolve(__dirname, './'),
    },
  },
});
```

---

## Step 3: Create vitest.setup.ts

Create a file named `vitest.setup.ts` in your project root:

```typescript
import '@testing-library/jest-dom/vitest';
import { afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';

// Cleanup after each test
afterEach(() => {
  cleanup();
});

// Mock Next.js router
vi.mock('next/navigation', () => ({
  useRouter: () => ({
    push: vi.fn(),
    replace: vi.fn(),
    prefetch: vi.fn(),
    back: vi.fn(),
    pathname: '/',
    query: {},
    asPath: '/',
  }),
  usePathname: () => '/',
  useSearchParams: () => new URLSearchParams(),
}));

// Mock Next.js Image component
vi.mock('next/image', () => ({
  default: (props: any) => {
    // eslint-disable-next-line jsx-a11y/alt-text
    return <img {...props} />;
  },
}));
```

---

## Step 4: Update tsconfig.json

Add/modify these in your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    "./vitest.setup.ts"
  ]
}
```

**Or create separate tsconfig.vitest.json:**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  },
  "include": [
    "src",
    "app",
    "./vitest.setup.ts",
    "**/*.test.ts",
    "**/*.test.tsx"
  ]
}
```

---

## Step 5: Update package.json Scripts

Add these scripts to your `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

---

## Step 6: Testing Examples

### A. Testing Client Component (Pages Router)

**Component:** `src/components/Button.tsx`

```typescript
'use client'; // If using App Router

interface ButtonProps {
  onClick?: () => void;
  children: React.ReactNode;
}

export default function Button({ onClick, children }: ButtonProps) {
  return (
    <button onClick={onClick} className="btn">
      {children}
    </button>
  );
}
```

**Test:** `src/components/Button.test.tsx`

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import Button from './Button';

describe('Button Component', () => {
  it('renders button with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('handles click events', async () => {
    const user = userEvent.setup();
    const handleClick = vi.fn();

    render(<Button onClick={handleClick}>Click</Button>);
    await user.click(screen.getByRole('button'));

    expect(handleClick).toHaveBeenCalledOnce();
  });
});
```

### B. Testing Page Component (Pages Router)

**Page:** `src/pages/about.tsx`

```typescript
export default function About() {
  return (
    <div>
      <h1>About Page</h1>
      <p>Welcome to our about page</p>
    </div>
  );
}
```

**Test:** `src/pages/about.test.tsx`

```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import About from './about';

describe('About Page', () => {
  it('renders about page content', () => {
    render(<About />);
    expect(
      screen.getByRole('heading', { name: /about page/i })
    ).toBeInTheDocument();
    expect(screen.getByText(/welcome to our about page/i)).toBeInTheDocument();
  });
});
```

### C. Testing with Next.js Router

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { useRouter } from 'next/navigation';
import Navigation from './Navigation';

vi.mock('next/navigation');

describe('Navigation Component', () => {
  it('navigates on click', async () => {
    const user = userEvent.setup();
    const push = vi.fn();

    vi.mocked(useRouter).mockReturnValue({
      push,
      replace: vi.fn(),
      prefetch: vi.fn(),
      back: vi.fn(),
    } as any);

    render(<Navigation />);
    await user.click(screen.getByText('Home'));

    expect(push).toHaveBeenCalledWith('/');
  });
});
```

### D. Testing API Route Handlers (App Router)

**API Route:** `src/app/api/users/route.ts`

```typescript
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({ users: ['John', 'Jane'] });
}
```

**Test:** `src/app/api/users/route.test.ts`

```typescript
import { describe, it, expect } from 'vitest';
import { GET } from './route';

describe('GET /api/users', () => {
  it('returns users list', async () => {
    const response = await GET();
    const data = await response.json();

    expect(data).toEqual({ users: ['John', 'Jane'] });
    expect(response.status).toBe(200);
  });
});
```

### E. Testing Server Components (App Router)

**Component:** `src/app/components/ServerCard.tsx`

```typescript
async function getData() {
  return { title: 'Server Data', count: 42 };
}

export default async function ServerCard() {
  const data = await getData();

  return (
    <div>
      <h2>{data.title}</h2>
      <p>Count: {data.count}</p>
    </div>
  );
}
```

**Test:** `src/app/components/ServerCard.test.tsx`

```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import ServerCard from './ServerCard';

describe('ServerCard Component', () => {
  it('renders server data', async () => {
    const Component = await ServerCard();
    render(Component);

    expect(screen.getByText('Server Data')).toBeInTheDocument();
    expect(screen.getByText('Count: 42')).toBeInTheDocument();
  });
});
```

---

## Step 7: Advanced Setup - Testing with Context

**Context Provider:** `src/context/ThemeContext.tsx`

```typescript
'use client';

import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext({ theme: 'light', toggle: () => {} });

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState('light');

  const toggle = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'));

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => useContext(ThemeContext);
```

**Test with Context:**

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ThemeProvider } from '@/context/ThemeContext';
import ThemeButton from './ThemeButton';

describe('ThemeButton', () => {
  it('toggles theme', async () => {
    const user = userEvent.setup();

    render(
      <ThemeProvider>
        <ThemeButton />
      </ThemeProvider>
    );

    const button = screen.getByRole('button');
    expect(button).toHaveTextContent('light');

    await user.click(button);
    expect(button).toHaveTextContent('dark');
  });
});
```

---

## Step 8: Coverage Configuration

Update `vitest.config.ts`:

```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html', 'lcov'],
      include: ['src/**/*.{ts,tsx}'],
      exclude: [
        'node_modules/',
        'src/**/*.test.{ts,tsx}',
        'src/**/*.spec.{ts,tsx}',
        '.next/',
        'out/',
        'public/',
        'src/app/layout.tsx',
        'src/pages/_app.tsx',
        'src/pages/_document.tsx',
      ],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

---

## Project Structure

```
your-nextjs-project/
├── src/
│   ├── app/                     # App Router (Next.js 13+)
│   │   ├── api/
│   │   │   └── users/
│   │   │       ├── route.ts
│   │   │       └── route.test.ts
│   │   ├── components/
│   │   │   ├── ServerCard.tsx
│   │   │   └── ServerCard.test.tsx
│   │   └── page.tsx
│   ├── pages/                   # Pages Router
│   │   ├── about.tsx
│   │   └── about.test.tsx
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Button.test.tsx
│   └── context/
│       └── ThemeContext.tsx
├── vitest.config.ts
├── vitest.setup.ts
├── tsconfig.json
├── next.config.js
└── package.json
```

---

## Running Tests

```bash
# Watch mode (default)
npm run test

# Run once
npm run test:run

# With UI dashboard
npm run test:ui

# With coverage report
npm run test:coverage
```

---

## Common Next.js Testing Patterns

### 1. Mock Next.js Image

Already included in `vitest.setup.ts`

### 2. Mock Next.js Link

```typescript
vi.mock('next/link', () => ({
  default: ({ children, href }: any) => <a href={href}>{children}</a>,
}));
```

### 3. Mock Environment Variables

```typescript
import { beforeEach } from 'vitest';

beforeEach(() => {
  process.env.NEXT_PUBLIC_API_URL = 'http://localhost:3000';
});
```

### 4. Test Dynamic Routes

```typescript
import { render, screen } from '@testing-library/react';
import ProductPage from '@/app/products/[id]/page';

describe('Product Page', () => {
  it('renders product details', async () => {
    const params = { id: '123' };
    const Component = await ProductPage({ params });
    render(Component);

    expect(screen.getByText(/product 123/i)).toBeInTheDocument();
  });
});
```

---

## Troubleshooting

### Issue: "Cannot find module 'next/navigation'"

**Solution:** Ensure mocks are in `vitest.setup.ts` before imports.

### Issue: Server Component testing errors

**Solution:** Await the component before rendering:

```typescript
const Component = await ServerComponent();
render(Component);
```

### Issue: CSS/SCSS imports failing

**Solution:** Add to `vitest.config.ts`:

```typescript
test: {
  css: false, // or true to process CSS
}
```

### Issue: Absolute imports not resolving

**Solution:** Check `resolve.alias` in `vitest.config.ts` matches your `tsconfig.json` paths.

---

## Additional Resources

- Next.js Testing Docs: https://nextjs.org/docs/testing/vitest
- Vitest Docs: https://vitest.dev/
- Testing Library: https://testing-library.com/react
- Next.js Examples: https://github.com/vercel/next.js/tree/canary/examples

---

**Next.js Testing Setup Complete! 🚀**
