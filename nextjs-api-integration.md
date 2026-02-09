# Next.js API Integration Cheatsheet

A comprehensive guide for GET, POST, and PATCH requests to external APIs in Next.js 13+ (App Router).

## Table of Contents
- [Server-Side Data Fetching](#server-side-data-fetching)
- [Client-Side Data Fetching](#client-side-data-fetching)
- [Best Practices](#best-practices)

---

## Server-Side Data Fetching

### Summary
Server-side fetching happens on the server before rendering. Benefits include:
- No CORS issues
- Can use private API keys securely
- Better SEO (content is rendered)
- Reduced client bundle size

### 1. Server Components (Recommended for App Router)

#### GET Request
```tsx
// app/users/page.tsx
async function getUsers() {
  const res = await fetch('https://api.example.com/users', {
    cache: 'no-store', // or 'force-cache' for static, or { next: { revalidate: 60 } }
  });

  if (!res.ok) {
    throw new Error('Failed to fetch users');
  }

  return res.json();
}

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <div>
      {users.map((user) => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
}
```

### 2. Route Handlers (API Routes)

#### GET Request
```tsx
// app/api/users/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const res = await fetch('https://api.example.com/users');
  const data = await res.json();

  return NextResponse.json(data);
}
```

#### POST Request
```tsx
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const body = await request.json();

  const res = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.API_KEY}`, // Server-side only!
    },
    body: JSON.stringify(body),
  });

  const data = await res.json();

  return NextResponse.json(data, { status: res.status });
}
```

#### PATCH Request
```tsx
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function PATCH(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const body = await request.json();

  const res = await fetch(`https://api.example.com/users/${params.id}`, {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.API_KEY}`,
    },
    body: JSON.stringify(body),
  });

  const data = await res.json();

  return NextResponse.json(data, { status: res.status });
}
```

### 3. Server Actions (for Mutations)

#### POST Request
```tsx
// app/actions/createUser.ts
'use server';

export async function createUser(formData: FormData) {
  const name = formData.get('name');
  const email = formData.get('email');

  const res = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.API_KEY}`,
    },
    body: JSON.stringify({ name, email }),
  });

  if (!res.ok) {
    throw new Error('Failed to create user');
  }

  return res.json();
}

// Usage in a component
// app/users/new/page.tsx
import { createUser } from '@/app/actions/createUser';

export default function NewUserPage() {
  return (
    <form action={createUser}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit">Create User</button>
    </form>
  );
}
```

#### PATCH Request
```tsx
// app/actions/updateUser.ts
'use server';

import { revalidatePath } from 'next/cache';

export async function updateUser(userId: string, data: { name?: string; email?: string }) {
  const res = await fetch(`https://api.example.com/users/${userId}`, {
    method: 'PATCH',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.API_KEY}`,
    },
    body: JSON.stringify(data),
  });

  if (!res.ok) {
    throw new Error('Failed to update user');
  }

  const result = await res.json();

  // Revalidate the cache
  revalidatePath('/users');
  revalidatePath(`/users/${userId}`);

  return result;
}
```

---

## Client-Side Data Fetching

### Summary
Client-side fetching happens in the browser after the page loads. Use when:
- Data is user-specific
- You need real-time updates
- You want to show loading states
- Data doesn't need to be SEO-indexed

### 1. Basic fetch with useEffect

#### GET Request
```tsx
'use client';

import { useState, useEffect } from 'react';

export default function UsersClient() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('https://api.example.com/users')
      .then((res) => {
        if (!res.ok) throw new Error('Failed to fetch');
        return res.json();
      })
      .then((data) => {
        setUsers(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      {users.map((user) => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
}
```

#### POST Request
```tsx
'use client';

import { useState } from 'react';

export default function CreateUserForm() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    const formData = new FormData(e.currentTarget);
    const data = {
      name: formData.get('name'),
      email: formData.get('email'),
    };

    try {
      const res = await fetch('https://api.example.com/users', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(data),
      });

      if (!res.ok) {
        throw new Error('Failed to create user');
      }

      const result = await res.json();
      console.log('Created:', result);

      // Reset form or redirect
      e.currentTarget.reset();
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit" disabled={loading}>
        {loading ? 'Creating...' : 'Create User'}
      </button>
      {error && <div>Error: {error}</div>}
    </form>
  );
}
```

#### PATCH Request
```tsx
'use client';

import { useState } from 'react';

export default function EditUserForm({ userId, initialData }) {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const handleUpdate = async (updates: { name?: string; email?: string }) => {
    setLoading(true);
    setError(null);

    try {
      const res = await fetch(`https://api.example.com/users/${userId}`, {
        method: 'PATCH',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(updates),
      });

      if (!res.ok) {
        throw new Error('Failed to update user');
      }

      const result = await res.json();
      console.log('Updated:', result);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      const formData = new FormData(e.currentTarget);
      handleUpdate({
        name: formData.get('name') as string,
        email: formData.get('email') as string,
      });
    }}>
      <input name="name" defaultValue={initialData.name} required />
      <input name="email" type="email" defaultValue={initialData.email} required />
      <button type="submit" disabled={loading}>
        {loading ? 'Updating...' : 'Update User'}
      </button>
      {error && <div>Error: {error}</div>}
    </form>
  );
}
```

### 2. Using SWR (Recommended for Client-Side)

#### Installation
```bash
npm install swr
```

#### GET Request
```tsx
'use client';

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then((res) => res.json());

export default function UsersWithSWR() {
  const { data, error, isLoading } = useSWR('https://api.example.com/users', fetcher);

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading users</div>;

  return (
    <div>
      {data.map((user) => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
}
```

#### POST/PATCH with SWR
```tsx
'use client';

import useSWR, { mutate } from 'swr';

export default function UserActions() {
  const createUser = async (data: { name: string; email: string }) => {
    const res = await fetch('https://api.example.com/users', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });

    // Revalidate the users list
    mutate('https://api.example.com/users');

    return res.json();
  };

  const updateUser = async (userId: string, updates: Partial<User>) => {
    const res = await fetch(`https://api.example.com/users/${userId}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(updates),
    });

    // Revalidate specific user and list
    mutate(`https://api.example.com/users/${userId}`);
    mutate('https://api.example.com/users');

    return res.json();
  };

  return (
    // Your component UI
  );
}
```

### 3. Using TanStack Query (React Query)

#### Installation
```bash
npm install @tanstack/react-query
```

#### Setup Provider
```tsx
// app/providers.tsx
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useState } from 'react';

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient());

  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

#### GET Request
```tsx
'use client';

import { useQuery } from '@tanstack/react-query';

export default function UsersWithQuery() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const res = await fetch('https://api.example.com/users');
      if (!res.ok) throw new Error('Failed to fetch');
      return res.json();
    },
  });

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      {data.map((user) => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
}
```

#### POST Request
```tsx
'use client';

import { useMutation, useQueryClient } from '@tanstack/react-query';

export default function CreateUserMutation() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (newUser: { name: string; email: string }) => {
      const res = await fetch('https://api.example.com/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newUser),
      });
      if (!res.ok) throw new Error('Failed to create');
      return res.json();
    },
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    mutation.mutate({
      name: formData.get('name') as string,
      email: formData.get('email') as string,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Create User'}
      </button>
      {mutation.isError && <div>Error: {mutation.error.message}</div>}
      {mutation.isSuccess && <div>User created successfully!</div>}
    </form>
  );
}
```

#### PATCH Request
```tsx
'use client';

import { useMutation, useQueryClient } from '@tanstack/react-query';

export default function UpdateUserMutation({ userId }: { userId: string }) {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (updates: { name?: string; email?: string }) => {
      const res = await fetch(`https://api.example.com/users/${userId}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updates),
      });
      if (!res.ok) throw new Error('Failed to update');
      return res.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
      queryClient.invalidateQueries({ queryKey: ['users', userId] });
    },
  });

  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      const formData = new FormData(e.currentTarget);
      mutation.mutate({
        name: formData.get('name') as string,
        email: formData.get('email') as string,
      });
    }}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Updating...' : 'Update User'}
      </button>
      {mutation.isError && <div>Error: {mutation.error.message}</div>}
    </form>
  );
}
```

---

## Best Practices

### General
1. **Use TypeScript**: Type your API responses for better DX
2. **Error Handling**: Always handle errors gracefully
3. **Loading States**: Provide feedback during async operations
4. **Environment Variables**: Store API keys in `.env.local` (never commit!)
5. **Revalidation**: Use appropriate cache strategies

### Server-Side
- Use Server Components for initial data loading
- Keep API keys server-side only
- Use Route Handlers as a proxy for external APIs if needed
- Use Server Actions for mutations with form data

### Client-Side
- Use SWR or React Query for better caching and revalidation
- Call internal Route Handlers instead of external APIs directly
- Implement optimistic updates for better UX
- Debounce search inputs to reduce API calls

### Security
```tsx
// .env.local
API_KEY=your_secret_key_here
NEXT_PUBLIC_API_URL=https://api.example.com
```

```tsx
// Server-side (Route Handler or Server Component)
const apiKey = process.env.API_KEY; // ✅ Safe

// Client-side
const apiUrl = process.env.NEXT_PUBLIC_API_URL; // ✅ Public URL only
const apiKey = process.env.API_KEY; // ❌ Won't work, undefined
```

### Error Handling Pattern
```tsx
async function fetchWithErrorHandling(url: string, options?: RequestInit) {
  try {
    const res = await fetch(url, options);

    if (!res.ok) {
      const errorData = await res.json().catch(() => ({}));
      throw new Error(errorData.message || `HTTP error! status: ${res.status}`);
    }

    return await res.json();
  } catch (error) {
    console.error('Fetch error:', error);
    throw error;
  }
}
```

---

## Quick Decision Guide

**Use Server Components when:**
- Fetching data on page load
- Data doesn't depend on user interaction
- You want better SEO

**Use Route Handlers when:**
- You need to proxy external APIs
- You want to hide API keys
- Client components need to fetch data

**Use Server Actions when:**
- Handling form submissions
- Performing mutations
- You want progressive enhancement

**Use Client-Side Fetching when:**
- Data depends on user interaction
- You need real-time updates
- Building an interactive dashboard

---

## Additional Resources
- [Next.js Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching)
- [SWR Documentation](https://swr.vercel.app/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)
