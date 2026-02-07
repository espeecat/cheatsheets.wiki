# TypeScript Array Methods Cheatsheet

A **Markdown (README-ready)** cheatsheet covering the most common and useful **array methods in TypeScript**, with typing tips and practical examples.

---

## Example Data Used Below

```ts
const numbers = [1, 2, 3, 4, 5]

type User = {
  id: number
  name: string
  active: boolean
}

const users: User[] = [
  { id: 1, name: "Alice", active: true },
  { id: 2, name: "Bob", active: false },
  { id: 3, name: "Carol", active: true },
]
```

---

## `map` – Transform Elements

Transforms each element into a new value.

```ts
const doubled = numbers.map(n => n * 2)
// number[]
```

```ts
const names = users.map(user => user.name)
// string[]
```

---

## `filter` – Keep Matching Elements

Returns elements that match a condition.

```ts
const even = numbers.filter(n => n % 2 === 0)
// number[]
```

```ts
const activeUsers = users.filter(user => user.active)
// User[]
```

### Type Guard with `filter`

```ts
function isActive(user: User): user is User {
  return user.active
}

const activeUsers = users.filter(isActive)
```

---

## `reduce` – Accumulate to a Single Value

```ts
const sum = numbers.reduce((total, n) => total + n, 0)
// number
```

```ts
const userMap = users.reduce<Record<number, User>>((acc, user) => {
  acc[user.id] = user
  return acc
}, {})
```

---

## `forEach` – Execute Side Effects

⚠️ Does **not** return a new array.

```ts
users.forEach(user => {
  console.log(user.name)
})
```

---

## `find` – First Matching Element

```ts
const user = users.find(u => u.id === 2)
// User | undefined
```

With fallback:
```ts
const user = users.find(u => u.id === 2) ?? null
```

---

## `some` – Any Match?

```ts
const hasActiveUser = users.some(u => u.active)
// boolean
```

---

## `every` – All Match?

```ts
const allActive = users.every(u => u.active)
// boolean
```

---

## `includes` – Contains Value

```ts
const hasThree = numbers.includes(3)
// boolean
```

Works best with primitives.

---

## `sort` – Sort In Place ⚠️

⚠️ **Mutates the original array**.

### Numbers

```ts
const sorted = [...numbers].sort((a, b) => a - b)
```

### Objects

```ts
const sortedUsers = [...users].sort((a, b) =>
  a.name.localeCompare(b.name)
)
```

---

## `slice` – Copy a Portion

```ts
const firstTwo = numbers.slice(0, 2)
// [1, 2]
```

---

## `splice` – Insert / Remove (Mutates) ⚠️

```ts
const copy = [...numbers]
copy.splice(2, 1) // remove 1 element at index 2
```

---

## `concat` – Merge Arrays

```ts
const moreNumbers = numbers.concat([6, 7])
```

Preferred modern alternative:
```ts
const moreNumbers = [...numbers, 6, 7]
```

---

## `flat` – Flatten Arrays

```ts
const nested = [1, [2, [3]]]

nested.flat(2)
// [1, 2, 3]
```

---

## `flatMap` – Map + Flatten

```ts
const words = ["hello", "world"]

const letters = words.flatMap(word => word.split(""))
```

---

## `join` – Convert to String

```ts
const csv = numbers.join(",")
// "1,2,3,4,5"
```

---

## `at` – Safe Index Access

```ts
numbers.at(0)   // 1
numbers.at(-1)  // 5
```

---

## `toSorted`, `toMapped`, `toFiltered` (ES2023+)

Immutable alternatives (if supported):

```ts
const sorted = numbers.toSorted((a, b) => b - a)
```

---

## Common Patterns

### Chain Methods

```ts
const activeNames = users
  .filter(u => u.active)
  .map(u => u.name)
```

---

## Mutating vs Non-Mutating

| Method | Mutates? |
|------|--------|
| `map` | ❌ |
| `filter` | ❌ |
| `reduce` | ❌ |
| `slice` | ❌ |
| `concat` | ❌ |
| `sort` | ✅ |
| `splice` | ✅ |
| `forEach` | ❌ (but side effects) |

---

## Best Practices

- Prefer **immutable methods** (`map`, `filter`, `slice`)
- Avoid mutating arrays in React state
- Always clone before `sort`
- Use explicit generics with `reduce` when needed

---

