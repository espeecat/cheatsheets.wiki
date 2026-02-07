# React + TypeScript — Function Definition & Calling Cheatsheet

A practical **Markdown (README-ready)** cheatsheet covering **all common ways to define and call functions in React**, including:

- Arrow vs `function`
- With / without **input types**
- With / without **return types**
- Event handlers
- Inline calls
- Functions as props
- Async functions

---

## 1. Function Declarations

### No parameters, inferred return
```ts
function doSomething() {
  console.log("Hello")
}
```

### With parameter types
```ts
function add(a: number, b: number) {
  return a + b
}
```

### With explicit return type
```ts
function add(a: number, b: number): number {
  return a + b
}
```

### Void return
```ts
function logMessage(msg: string): void {
  console.log(msg)
}
```

---

## 2. Arrow Functions (Most Common in React)

### No parameters
```ts
const doSomething = () => {
  console.log("Hello")
}
```

### With parameter types
```ts
const add = (a: number, b: number) => {
  return a + b
}
```

### With explicit return type
```ts
const add = (a: number, b: number): number => {
  return a + b
}
```

### Implicit return
```ts
const add = (a: number, b: number) => a + b
```

---

## 3. Arrow Functions Typed as Variables

```ts
const add: (a: number, b: number) => number = (a, b) => {
  return a + b
}
```

### Void return
```ts
const log: (msg: string) => void = (msg) => {
  console.log(msg)
}
```

---

## 4. Reusable Function Types

```ts
type AddFn = (a: number, b: number) => number

const add: AddFn = (a, b) => a + b
```

---

## 5. Inline Arrow Functions (JSX)

```tsx
<button onClick={() => doSomething()} />
```

With arguments:
```tsx
<button onClick={() => handleClick(5)} />
```

⚠️ Creates a new function on every render (usually fine).

---

## 6. Event Handler Functions

### Mouse event
```ts
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  e.preventDefault()
}
```

### Input change
```ts
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value)
}
```

---

## 7. Functions Returning JSX

### Block body
```ts
const renderItem = (value: string) => {
  return <li>{value}</li>
}
```

### Implicit JSX return
```ts
const renderItem = (value: string) => <li>{value}</li>
```

### Explicit JSX return type (rare)
```ts
const renderItem = (value: string): JSX.Element => {
  return <li>{value}</li>
}
```

---

## 8. Functions as Props

### Declaring function props
```ts
type Props = {
  onSave: (value: string) => void
}

function Form({ onSave }: Props) {
  onSave("hello")
}
```

### Passing functions
```tsx
<Form onSave={(value) => console.log(value)} />
```

---

## 9. Memoized Functions (`useCallback`)

```ts
const handleClick = React.useCallback(() => {
  console.log("clicked")
}, [])
```

With parameters:
```ts
const handleSave = React.useCallback(
  (value: string) => {
    save(value)
  },
  []
)
```

---

## 10. Async Functions

### Async function declaration
```ts
async function loadData(): Promise<void> {
  await fetch("/api")
}
```

### Async arrow function
```ts
const loadData = async (): Promise<void> => {
  await fetch("/api")
}
```

### Async event handler
```ts
const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault()
  await submit()
}
```

---

## 11. Immediately Invoked Functions (Rare)

```ts
(() => {
  console.log("run once")
})()
```

---

## 12. Conditional Function Calls

```ts
isEnabled && doSomething()
```

```ts
if (isEnabled) {
  doSomething()
}
```

---

## 13. Higher-Order Functions

```ts
const withLogger =
  (name: string) =>
  () => {
    console.log(name)
  }
```

Usage:
```tsx
<button onClick={withLogger("Save")} />
```

---

## 14. Default Parameters

```ts
const greet = (name = "World") => {
  console.log(`Hello ${name}`)
}
```

Typed:
```ts
const greet = (name: string = "World"): void => {
  console.log(`Hello ${name}`)
}
```

---

## 15. Rest Parameters

```ts
const sum = (...nums: number[]) => {
  return nums.reduce((a, b) => a + b, 0)
}
```

---

## 16. When to Explicitly Type Return Values

**Recommended when:**
- Exported functions
- Public APIs
- Complex logic
- Async functions

**Usually unnecessary when:**
- Inline handlers
- Simple callbacks

---

## Recommended Defaults

```ts
const handleClick = () => {}

const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value)
}

const fetchData = async (): Promise<Data> => {
  return await api.get()
}
```

---


| Pattern | Recommendation |
|------|----|
| Arrow functions | ✅ Default in React |
| Implicit returns | ✅ Small helpers |
| Explicit return types | ✅ Public / async |
| Inline callbacks | ✅ Event handlers |
| `useCallback` | ⚠️ Only when needed |

---


