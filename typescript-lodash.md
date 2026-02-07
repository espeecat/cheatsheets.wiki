
# Lodash + TypeScript Cheatsheet

A **Markdown (README-ready)** cheatsheet for using **Lodash with TypeScript**, including the most common utilities, typing tips, and practical examples.

---

## Installation

```bash
npm install lodash
npm install --save-dev @types/lodash
```

```ts
import _ from "lodash"
```

Or per-method (recommended for tree-shaking):

```ts
import map from "lodash/map"
import groupBy from "lodash/groupBy"
```

---

## Example Data

```ts
type User = {
  id: number
  name: string
  age: number
  active: boolean
  role: "admin" | "user"
}

const users: User[] = [
  { id: 1, name: "Alice", age: 30, active: true, role: "admin" },
  { id: 2, name: "Bob", age: 22, active: false, role: "user" },
  { id: 3, name: "Carol", age: 30, active: true, role: "user" },
]
```

---

## Collection Methods

### `_.map`

```ts
const names = _.map(users, u => u.name)
// string[]
```

---

### `_.filter`

```ts
const activeUsers = _.filter(users, u => u.active)
// User[]
```

---

### `_.find`

```ts
const admin = _.find(users, u => u.role === "admin")
// User | undefined
```

---

### `_.groupBy`

```ts
const byAge = _.groupBy(users, u => u.age)
/*
{
  22: User[]
  30: User[]
}
*/
```

---

### `_.orderBy`

```ts
const sorted = _.orderBy(users, ["age", "name"], ["asc", "desc"])
```

---

## Array Utilities

### `_.uniq`

```ts
_.uniq([1, 2, 2, 3])
// [1, 2, 3]
```

---

### `_.uniqBy`

```ts
_.uniqBy(users, u => u.age)
```

---

### `_.chunk`

```ts
_.chunk([1, 2, 3, 4], 2)
// [[1, 2], [3, 4]]
```

---

### `_.flatten` / `_.flattenDeep`

```ts
_.flatten([1, [2, [3]]])
_.flattenDeep([1, [2, [3]]])
```

---

## Object Utilities

### `_.pick`

```ts
const summary = _.pick(users[0], ["id", "name"])
// { id: number; name: string }
```

---

### `_.omit`

```ts
const safeUser = _.omit(users[0], ["age"])
```

---

### `_.get`

```ts
const value = _.get(users[0], "profile.email", "unknown")
```

---

### `_.set`

```ts
const user = {}
_.set(user, "profile.email", "test@example.com")
```

---

### `_.merge`

```ts
const defaults = { theme: "dark" }
const settings = { theme: "light", debug: true }

const result = _.merge(defaults, settings)
```

---

## Function Utilities

### `_.debounce`

```ts
const save = _.debounce((value: string) => {
  console.log(value)
}, 300)
```

---

### `_.throttle`

```ts
const onScroll = _.throttle(() => {
  console.log("scrolling")
}, 500)
```

---

### `_.once`

```ts
const init = _.once(() => {
  console.log("init")
})
```

---

## Equality & Checks

### `_.isEqual`

```ts
_.isEqual({ a: 1 }, { a: 1 }) // true
```

---

### `_.isEmpty`

```ts
_.isEmpty([])      // true
_.isEmpty({})      // true
_.isEmpty("text")  // false
```

---

### `_.isNil`

```ts
_.isNil(null)      // true
_.isNil(undefined) // true
```

---

## Utility Helpers

### `_.range`

```ts
_.range(0, 5)
// [0, 1, 2, 3, 4]
```

---

### `_.clamp`

```ts
_.clamp(10, 0, 5)
// 5
```

---

### `_.times`

```ts
_.times(3, i => i)
// [0, 1, 2]
```

---

## Chaining

```ts
const names = _.chain(users)
  .filter(u => u.active)
  .orderBy("age")
  .map("name")
  .value()
```

---

## Lodash vs Native

| Task | Native | Lodash |
|----|------|--------|
| Map | `array.map` | `_.map` |
| Filter | `array.filter` | `_.filter` |
| Deep equality | ❌ | `_.isEqual` |
| Safe access | ❌ | `_.get` |
| Grouping | ❌ | `_.groupBy` |

---

## Best Practices

- Prefer **native array methods** when possible
- Use Lodash for:
  - Deep equality
  - Object manipulation
  - Safe property access
  - Debounce / throttle
- Import per-method for smaller bundles
- Avoid mutating data in React state

---

## TL;DR

- `map`, `filter`, `groupBy`, `orderBy` → collections
- `pick`, `omit`, `get`, `set`, `merge` → objects
- `debounce`, `throttle`, `once` → functions
- `isEqual`, `isEmpty` → comparisons

