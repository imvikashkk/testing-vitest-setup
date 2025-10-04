# Vitest Unit Testing Setup Guide

## Node.js + Express.js + TypeScript

---

## Step 1: Install Dependencies

```bash
npm install --save-dev vitest @vitest/coverage-v8 supertest @types/supertest
```

**Optional (for UI dashboard):**

```bash
npm install --save-dev @vitest/ui
```

**For MongoDB Testing:**

```bash
npm install --save-dev mongodb-memory-server
```

**For PostgreSQL/MySQL Testing:**

```bash
npm install --save-dev testcontainers
```

---

## Step 2: Create vitest.config.ts

Create a file named `vitest.config.ts` in your project root:

```typescript
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    setupFiles: ['./vitest.setup.ts'],
    include: ['**/*.{test,spec}.{ts,tsx}'],
    exclude: ['node_modules', 'dist', 'build'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html', 'lcov'],
      include: ['src/**/*.ts'],
      exclude: [
        'src/**/*.test.ts',
        'src/**/*.spec.ts',
        'src/index.ts',
        'src/server.ts',
        'src/types/**',
        'src/config/**',
      ],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@config': path.resolve(__dirname, './src/config'),
      '@routes': path.resolve(__dirname, './src/routes'),
      '@controllers': path.resolve(__dirname, './src/controllers'),
      '@models': path.resolve(__dirname, './src/models'),
      '@middlewares': path.resolve(__dirname, './src/middlewares'),
      '@utils': path.resolve(__dirname, './src/utils'),
    },
  },
});
```

---

## Step 3: Create vitest.setup.ts

Create a file named `vitest.setup.ts` in your project root:

```typescript
import { beforeAll, afterAll, afterEach } from 'vitest';

// Setup before all tests
beforeAll(async () => {
  // Initialize test database connection
  // Set test environment variables
  process.env.NODE_ENV = 'test';
  process.env.PORT = '5001';
  process.env.JWT_SECRET = 'test-secret-key';
});

// Cleanup after each test
afterEach(() => {
  // Clear mocks
  vi.clearAllMocks();
});

// Cleanup after all tests
afterAll(async () => {
  // Close database connections
  // Clean up resources
});
```

---

## Step 4: Update tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020"],
    "moduleResolution": "node",
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@config/*": ["./src/config/*"],
      "@routes/*": ["./src/routes/*"],
      "@controllers/*": ["./src/controllers/*"],
      "@models/*": ["./src/models/*"],
      "@middlewares/*": ["./src/middlewares/*"],
      "@utils/*": ["./src/utils/*"]
    },
    "types": ["vitest/globals", "node"]
  },
  "include": ["src/**/*", "./vitest.setup.ts"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Step 5: Update package.json Scripts

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:watch": "vitest watch"
  }
}
```

---

## Step 6: Project Structure

```
your-express-project/
├── src/
│   ├── config/
│   │   ├── database.ts
│   │   └── database.test.ts
│   ├── controllers/
│   │   ├── userController.ts
│   │   └── userController.test.ts
│   ├── middlewares/
│   │   ├── auth.ts
│   │   └── auth.test.ts
│   ├── models/
│   │   ├── User.ts
│   │   └── User.test.ts
│   ├── routes/
│   │   ├── userRoutes.ts
│   │   └── userRoutes.test.ts
│   ├── utils/
│   │   ├── helpers.ts
│   │   └── helpers.test.ts
│   ├── app.ts
│   ├── server.ts
│   └── index.ts
├── vitest.config.ts
├── vitest.setup.ts
├── tsconfig.json
└── package.json
```

---

## Step 7: Testing Examples

### A. Basic Express App Setup

**File:** `src/app.ts`

```typescript
import express, { Application } from 'express';
import userRoutes from '@routes/userRoutes';
import { errorHandler } from '@middlewares/errorHandler';

export function createApp(): Application {
  const app = express();

  app.use(express.json());
  app.use(express.urlencoded({ extended: true }));

  // Routes
  app.use('/api/users', userRoutes);

  // Error handling
  app.use(errorHandler);

  return app;
}
```

### B. Testing Express Routes

**Route:** `src/routes/userRoutes.ts`

```typescript
import { Router } from 'express';
import { getUsers, createUser, getUserById } from '@controllers/userController';
import { authenticate } from '@middlewares/auth';

const router = Router();

router.get('/', getUsers);
router.post('/', authenticate, createUser);
router.get('/:id', getUserById);

export default router;
```

**Test:** `src/routes/userRoutes.test.ts`

```typescript
import { describe, it, expect, beforeAll } from 'vitest';
import request from 'supertest';
import { createApp } from '@/app';
import { Application } from 'express';

describe('User Routes', () => {
  let app: Application;

  beforeAll(() => {
    app = createApp();
  });

  describe('GET /api/users', () => {
    it('should return all users', async () => {
      const response = await request(app).get('/api/users').expect(200);

      expect(response.body).toBeDefined();
      expect(Array.isArray(response.body.data)).toBe(true);
    });
  });

  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      const newUser = {
        name: 'John Doe',
        email: 'john@example.com',
        password: 'password123',
      };

      const response = await request(app)
        .post('/api/users')
        .send(newUser)
        .set('Authorization', 'Bearer valid-token')
        .expect(201);

      expect(response.body.data).toHaveProperty('id');
      expect(response.body.data.name).toBe(newUser.name);
      expect(response.body.data.email).toBe(newUser.email);
    });

    it('should return 400 for invalid data', async () => {
      const response = await request(app)
        .post('/api/users')
        .send({ name: 'John' })
        .set('Authorization', 'Bearer valid-token')
        .expect(400);

      expect(response.body).toHaveProperty('error');
    });

    it('should return 401 without authentication', async () => {
      await request(app)
        .post('/api/users')
        .send({ name: 'John', email: 'john@test.com' })
        .expect(401);
    });
  });

  describe('GET /api/users/:id', () => {
    it('should return user by id', async () => {
      const response = await request(app).get('/api/users/1').expect(200);

      expect(response.body.data).toHaveProperty('id', '1');
    });

    it('should return 404 for non-existent user', async () => {
      await request(app).get('/api/users/999').expect(404);
    });
  });
});
```

### C. Testing Controllers

**Controller:** `src/controllers/userController.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import { UserService } from '@/services/userService';

export const getUsers = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const users = await UserService.findAll();
    res.status(200).json({ data: users });
  } catch (error) {
    next(error);
  }
};

export const createUser = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const user = await UserService.create(req.body);
    res.status(201).json({ data: user });
  } catch (error) {
    next(error);
  }
};

export const getUserById = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const user = await UserService.findById(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    res.status(200).json({ data: user });
  } catch (error) {
    next(error);
  }
};
```

**Test:** `src/controllers/userController.test.ts`

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { Request, Response, NextFunction } from 'express';
import { getUsers, createUser, getUserById } from './userController';
import { UserService } from '@/services/userService';

vi.mock('@/services/userService');

describe('User Controller', () => {
  let req: Partial<Request>;
  let res: Partial<Response>;
  let next: NextFunction;

  beforeEach(() => {
    req = {
      body: {},
      params: {},
    };
    res = {
      status: vi.fn().mockReturnThis(),
      json: vi.fn(),
    };
    next = vi.fn();
  });

  describe('getUsers', () => {
    it('should return all users with 200 status', async () => {
      const mockUsers = [
        { id: '1', name: 'John', email: 'john@test.com' },
        { id: '2', name: 'Jane', email: 'jane@test.com' },
      ];

      vi.mocked(UserService.findAll).mockResolvedValue(mockUsers);

      await getUsers(req as Request, res as Response, next);

      expect(UserService.findAll).toHaveBeenCalledOnce();
      expect(res.status).toHaveBeenCalledWith(200);
      expect(res.json).toHaveBeenCalledWith({ data: mockUsers });
    });

    it('should call next with error on failure', async () => {
      const error = new Error('Database error');
      vi.mocked(UserService.findAll).mockRejectedValue(error);

      await getUsers(req as Request, res as Response, next);

      expect(next).toHaveBeenCalledWith(error);
    });
  });

  describe('createUser', () => {
    it('should create user and return 201', async () => {
      const newUser = { name: 'John', email: 'john@test.com' };
      const createdUser = { id: '1', ...newUser };

      req.body = newUser;
      vi.mocked(UserService.create).mockResolvedValue(createdUser);

      await createUser(req as Request, res as Response, next);

      expect(UserService.create).toHaveBeenCalledWith(newUser);
      expect(res.status).toHaveBeenCalledWith(201);
      expect(res.json).toHaveBeenCalledWith({ data: createdUser });
    });
  });

  describe('getUserById', () => {
    it('should return user by id', async () => {
      const mockUser = { id: '1', name: 'John', email: 'john@test.com' };
      req.params = { id: '1' };

      vi.mocked(UserService.findById).mockResolvedValue(mockUser);

      await getUserById(req as Request, res as Response, next);

      expect(UserService.findById).toHaveBeenCalledWith('1');
      expect(res.status).toHaveBeenCalledWith(200);
      expect(res.json).toHaveBeenCalledWith({ data: mockUser });
    });

    it('should return 404 if user not found', async () => {
      req.params = { id: '999' };
      vi.mocked(UserService.findById).mockResolvedValue(null);

      await getUserById(req as Request, res as Response, next);

      expect(res.status).toHaveBeenCalledWith(404);
      expect(res.json).toHaveBeenCalledWith({ error: 'User not found' });
    });
  });
});
```

### D. Testing Middleware

**Middleware:** `src/middlewares/auth.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

export interface AuthRequest extends Request {
  user?: { id: string; email: string };
}

export const authenticate = async (
  req: AuthRequest,
  res: Response,
  next: NextFunction
) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];

    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
    req.user = { id: decoded.id, email: decoded.email };

    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
};
```

**Test:** `src/middlewares/auth.test.ts`

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { authenticate, AuthRequest } from './auth';

vi.mock('jsonwebtoken');

describe('Auth Middleware', () => {
  let req: Partial<AuthRequest>;
  let res: Partial<Response>;
  let next: NextFunction;

  beforeEach(() => {
    req = {
      headers: {},
    };
    res = {
      status: vi.fn().mockReturnThis(),
      json: vi.fn(),
    };
    next = vi.fn();
  });

  it('should authenticate valid token', async () => {
    const token = 'valid-token';
    const decoded = { id: '1', email: 'test@example.com' };

    req.headers = { authorization: `Bearer ${token}` };
    vi.mocked(jwt.verify).mockReturnValue(decoded as any);

    await authenticate(req as AuthRequest, res as Response, next);

    expect(jwt.verify).toHaveBeenCalledWith(token, process.env.JWT_SECRET);
    expect(req.user).toEqual(decoded);
    expect(next).toHaveBeenCalled();
  });

  it('should return 401 if no token provided', async () => {
    await authenticate(req as AuthRequest, res as Response, next);

    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith({ error: 'No token provided' });
    expect(next).not.toHaveBeenCalled();
  });

  it('should return 401 for invalid token', async () => {
    req.headers = { authorization: 'Bearer invalid-token' };
    vi.mocked(jwt.verify).mockImplementation(() => {
      throw new Error('Invalid token');
    });

    await authenticate(req as AuthRequest, res as Response, next);

    expect(res.status).toHaveBeenCalledWith(401);
    expect(res.json).toHaveBeenCalledWith({ error: 'Invalid token' });
  });
});
```

### E. Testing Services with Database Mocking

**Service:** `src/services/userService.ts`

```typescript
import { User } from '@models/User';

export class UserService {
  static async findAll() {
    return await User.find();
  }

  static async findById(id: string) {
    return await User.findById(id);
  }

  static async create(data: any) {
    const user = new User(data);
    return await user.save();
  }

  static async update(id: string, data: any) {
    return await User.findByIdAndUpdate(id, data, { new: true });
  }

  static async delete(id: string) {
    return await User.findByIdAndDelete(id);
  }
}
```

**Test:** `src/services/userService.test.ts`

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from './userService';
import { User } from '@models/User';

vi.mock('@models/User');

describe('UserService', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe('findAll', () => {
    it('should return all users', async () => {
      const mockUsers = [
        { id: '1', name: 'John', email: 'john@test.com' },
        { id: '2', name: 'Jane', email: 'jane@test.com' },
      ];

      vi.mocked(User.find).mockResolvedValue(mockUsers as any);

      const result = await UserService.findAll();

      expect(User.find).toHaveBeenCalledOnce();
      expect(result).toEqual(mockUsers);
    });
  });

  describe('create', () => {
    it('should create and return new user', async () => {
      const userData = { name: 'John', email: 'john@test.com' };
      const savedUser = { id: '1', ...userData };

      const mockSave = vi.fn().mockResolvedValue(savedUser);
      vi.mocked(User).mockImplementation(
        () =>
          ({
            save: mockSave,
          } as any)
      );

      const result = await UserService.create(userData);

      expect(mockSave).toHaveBeenCalledOnce();
      expect(result).toEqual(savedUser);
    });
  });

  describe('update', () => {
    it('should update and return user', async () => {
      const updateData = { name: 'John Updated' };
      const updatedUser = { id: '1', ...updateData, email: 'john@test.com' };

      vi.mocked(User.findByIdAndUpdate).mockResolvedValue(updatedUser as any);

      const result = await UserService.update('1', updateData);

      expect(User.findByIdAndUpdate).toHaveBeenCalledWith('1', updateData, {
        new: true,
      });
      expect(result).toEqual(updatedUser);
    });
  });
});
```

### F. Testing with MongoDB Memory Server

**Setup:** `src/config/testDatabase.ts`

```typescript
import { MongoMemoryServer } from 'mongodb-memory-server';
import mongoose from 'mongoose';

let mongoServer: MongoMemoryServer;

export const connectTestDB = async () => {
  mongoServer = await MongoMemoryServer.create();
  const mongoUri = mongoServer.getUri();
  await mongoose.connect(mongoUri);
};

export const disconnectTestDB = async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
};

export const clearTestDB = async () => {
  const collections = mongoose.connection.collections;
  for (const key in collections) {
    await collections[key].deleteMany({});
  }
};
```

**Test with Real Database:** `src/services/userService.integration.test.ts`

```typescript
import { describe, it, expect, beforeAll, afterAll, afterEach } from 'vitest';
import { UserService } from './userService';
import {
  connectTestDB,
  disconnectTestDB,
  clearTestDB,
} from '@config/testDatabase';

describe('UserService Integration Tests', () => {
  beforeAll(async () => {
    await connectTestDB();
  });

  afterEach(async () => {
    await clearTestDB();
  });

  afterAll(async () => {
    await disconnectTestDB();
  });

  it('should create and retrieve user from database', async () => {
    const userData = {
      name: 'Integration Test User',
      email: 'integration@test.com',
      password: 'password123',
    };

    const createdUser = await UserService.create(userData);
    expect(createdUser).toHaveProperty('_id');

    const foundUser = await UserService.findById(createdUser._id);
    expect(foundUser?.name).toBe(userData.name);
    expect(foundUser?.email).toBe(userData.email);
  });

  it('should update user in database', async () => {
    const user = await UserService.create({
      name: 'Original Name',
      email: 'original@test.com',
    });

    const updated = await UserService.update(user._id, {
      name: 'Updated Name',
    });

    expect(updated?.name).toBe('Updated Name');
    expect(updated?.email).toBe('original@test.com');
  });

  it('should delete user from database', async () => {
    const user = await UserService.create({
      name: 'To Delete',
      email: 'delete@test.com',
    });

    await UserService.delete(user._id);
    const found = await UserService.findById(user._id);
    expect(found).toBeNull();
  });
});
```

### G. Testing Utilities

**Utility:** `src/utils/validators.ts`

```typescript
export const isValidEmail = (email: string): boolean => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
};

export const isStrongPassword = (password: string): boolean => {
  return (
    password.length >= 8 &&
    /[A-Z]/.test(password) &&
    /[a-z]/.test(password) &&
    /[0-9]/.test(password)
  );
};

export const sanitizeInput = (input: string): string => {
  return input.trim().replace(/[<>]/g, '');
};
```

**Test:** `src/utils/validators.test.ts`

```typescript
import { describe, it, expect } from 'vitest';
import { isValidEmail, isStrongPassword, sanitizeInput } from './validators';

describe('Validators', () => {
  describe('isValidEmail', () => {
    it('should validate correct emails', () => {
      expect(isValidEmail('test@example.com')).toBe(true);
      expect(isValidEmail('user.name@domain.co.in')).toBe(true);
    });

    it('should reject invalid emails', () => {
      expect(isValidEmail('invalid')).toBe(false);
      expect(isValidEmail('test@')).toBe(false);
      expect(isValidEmail('@example.com')).toBe(false);
    });
  });

  describe('isStrongPassword', () => {
    it('should validate strong passwords', () => {
      expect(isStrongPassword('Password123')).toBe(true);
      expect(isStrongPassword('MyP@ssw0rd')).toBe(true);
    });

    it('should reject weak passwords', () => {
      expect(isStrongPassword('weak')).toBe(false);
      expect(isStrongPassword('nouppercas3')).toBe(false);
      expect(isStrongPassword('NOLOWERCASE1')).toBe(false);
      expect(isStrongPassword('NoNumbers')).toBe(false);
    });
  });

  describe('sanitizeInput', () => {
    it('should remove dangerous characters', () => {
      expect(sanitizeInput('<script>alert("xss")</script>')).toBe(
        'scriptalert("xss")/script'
      );
      expect(sanitizeInput('  trimmed  ')).toBe('trimmed');
    });
  });
});
```

---

## Step 8: Advanced Testing Patterns

### A. Testing with Request Validation

```typescript
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { createApp } from '@/app';

describe('Validation Tests', () => {
  const app = createApp();

  it('should validate email format', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({
        name: 'John',
        email: 'invalid-email',
        password: 'Password123',
      })
      .set('Authorization', 'Bearer token');

    expect(response.status).toBe(400);
    expect(response.body.error).toContain('email');
  });
});
```

### B. Testing Error Handling

**Error Handler:** `src/middlewares/errorHandler.ts`

```typescript
import { Request, Response, NextFunction } from 'express';

export class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
  }
}

export const errorHandler = (
  err: Error | AppError,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({ error: err.message });
  }

  console.error(err);
  return res.status(500).json({ error: 'Internal server error' });
};
```

**Test:** `src/middlewares/errorHandler.test.ts`

```typescript
import { describe, it, expect, vi } from 'vitest';
import { Request, Response, NextFunction } from 'express';
import { errorHandler, AppError } from './errorHandler';

describe('Error Handler', () => {
  let req: Partial<Request>;
  let res: Partial<Response>;
  let next: NextFunction;

  beforeEach(() => {
    req = {};
    res = {
      status: vi.fn().mockReturnThis(),
      json: vi.fn(),
    };
    next = vi.fn();
  });

  it('should handle AppError correctly', () => {
    const error = new AppError(404, 'Not found');

    errorHandler(error, req as Request, res as Response, next);

    expect(res.status).toHaveBeenCalledWith(404);
    expect(res.json).toHaveBeenCalledWith({ error: 'Not found' });
  });

  it('should handle generic errors', () => {
    const error = new Error('Something went wrong');

    errorHandler(error, req as Request, res as Response, next);

    expect(res.status).toHaveBeenCalledWith(500);
    expect(res.json).toHaveBeenCalledWith({ error: 'Internal server error' });
  });
});
```

### C. Testing Async Operations

```typescript
import { describe, it, expect, vi } from 'vitest';

describe('Async Operations', () => {
  it('should handle promise resolution', async () => {
    const asyncFunction = vi.fn().mockResolvedValue('success');
    const result = await asyncFunction();
    expect(result).toBe('success');
  });

  it('should handle promise rejection', async () => {
    const asyncFunction = vi.fn().mockRejectedValue(new Error('failed'));
    await expect(asyncFunction()).rejects.toThrow('failed');
  });
});
```

---

## Running Tests

```bash
# Watch mode
npm run test

# Run once
npm run test:run

# With UI
npm run test:ui

# Coverage report
npm run test:coverage

# Watch specific file
npm run test -- src/controllers/userController.test.ts
```

---

## Troubleshooting

### Issue: "Cannot find module '@/...'"

**Solution:** Ensure path aliases in `vitest.config.ts` match `tsconfig.json`.

### Issue: Database connection errors

**Solution:** Use `mongodb-memory-server` for isolated tests or proper test DB setup.

### Issue: Timeout errors in async tests

**Solution:** Increase timeout in test:

```typescript
it('long running test', async () => {
  // test code
}, 10000); // 10 second timeout
```

### Issue: Port already in use

**Solution:** Use dynamic ports or ensure cleanup:

```typescript
let server;
beforeAll(() => {
  server = app.listen(0); // Use random available port
});
afterAll(() => {
  server.close();
});
```

---

## Best Practices

1. **Use Dependency Injection** - Makes mocking easier
2. **Test Behavior, Not Implementation** - Focus on what, not how
3. **Keep Tests Isolated** - Each test should be independent
4. **Use Factories** - Create test data generators
5. **Mock External Services** - APIs, databases, file systems
6. **Test Edge Cases** - Empty inputs, null values, errors
7. **Organize Tests by Feature** - Group related tests together
8. **Use Meaningful Test Names** - Describe what is being tested

---

## Additional Resources

- Vitest Docs: https://vitest.dev/
- Supertest Docs: https://github.com/ladjs/supertest
- MongoDB Memory Server: https://github.com/nodkz/mongodb-memory-server
- Express Best Practices: https://expressjs.com/en/advanced/best-practice-performance.html

---

**Node.js + Express Testing Setup Complete! 🚀**
