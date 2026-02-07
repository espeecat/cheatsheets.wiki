# React Function Components with Props (TypeScript Cheatsheet)

A practical, modern cheatsheet for writing **React function components
with props in TypeScript**. Class components are intentionally excluded.

------------------------------------------------------------------------

## Basic Function Component

``` ts
type Props = {
  title: string
  count: number
}

function MyComponent(props: Props) {
  return <div>{props.title} – {props.count}</div>
}
```

------------------------------------------------------------------------

## Destructuring Props (Recommended)

``` ts
type Props = {
  title: string
  count: number
}

function MyComponent({ title, count }: Props) {
  return <div>{title} – {count}</div>
}
```

------------------------------------------------------------------------

## Arrow Function Component

``` ts
type Props = {
  title: string
}

const MyComponent = ({ title }: Props) => {
  return <h1>{title}</h1>
}
```

------------------------------------------------------------------------

## Implicit Return

``` ts
type Props = {
  label: string
}

const Button = ({ label }: Props) => (
  <button>{label}</button>
)
```

------------------------------------------------------------------------

## Optional Props

``` ts
type Props = {
  title: string
  subtitle?: string
}

function Header({ title, subtitle }: Props) {
  return (
    <>
      <h1>{title}</h1>
      {subtitle && <h2>{subtitle}</h2>}
    </>
  )
}
```

------------------------------------------------------------------------

## Default Values (Preferred over defaultProps)

``` ts
type Props = {
  size?: number
}

function Box({ size = 100 }: Props) {
  return <div style={{ width: size, height: size }} />
}
```

------------------------------------------------------------------------

## Children Prop

``` ts
type Props = {
  children: React.ReactNode
}

function Layout({ children }: Props) {
  return <main>{children}</main>
}
```

### Using PropsWithChildren

``` ts
type Props = {
  title: string
}

function Card({ title, children }: React.PropsWithChildren<Props>) {
  return (
    <>
      <h2>{title}</h2>
      {children}
    </>
  )
}
```

------------------------------------------------------------------------

## No Props

``` ts
const Spinner = () => <div>Loading…</div>
```

------------------------------------------------------------------------

## Explicit Return Type (Rare)

``` ts
function MyComponent(props: Props): JSX.Element {
  return <div />
}
```

------------------------------------------------------------------------

## React.FC (Discouraged but Valid)

``` ts
import type { FC } from "react"

const Emarking: FC = () => {
  return <div />
}
```

⚠️ Implicitly includes `children`. Prefer plain functions.

------------------------------------------------------------------------

## Union Props

``` ts
type Props =
  | { variant: "primary"; primaryColor: string }
  | { variant: "secondary"; secondaryColor: string }

function Button(props: Props) {
  return props.variant === "primary"
    ? <button style={{ color: props.primaryColor }} />
    : <button style={{ color: props.secondaryColor }} />
}
```

------------------------------------------------------------------------

## Generic Props

``` ts
type Props<T> = {
  items: T[]
  renderItem: (item: T) => React.ReactNode
}

function List<T>({ items, renderItem }: Props<T>) {
  return <ul>{items.map(renderItem)}</ul>
}
```

------------------------------------------------------------------------

## Extending HTML Props

``` ts
type Props = React.ButtonHTMLAttributes<HTMLButtonElement> & {
  variant: "primary" | "secondary"
}

function Button({ variant, ...rest }: Props) {
  return <button {...rest} data-variant={variant} />
}
```

------------------------------------------------------------------------

## ComponentProps Utility

``` ts
type ButtonProps = React.ComponentProps<"button">
```

------------------------------------------------------------------------

## Forwarding Refs

``` ts
type Props = {
  label: string
}

const Input = React.forwardRef<HTMLInputElement, Props>(
  ({ label }, ref) => (
    <label>
      {label}
      <input ref={ref} />
    </label>
  )
)
```

------------------------------------------------------------------------

## Memoized Component

``` ts
type Props = {
  value: number
}

const Counter = React.memo(function Counter({ value }: Props) {
  return <div>{value}</div>
})
```

------------------------------------------------------------------------

## Recommended Default Pattern

``` ts
type Props = {
  title: string
  children?: React.ReactNode
}

export function MyComponent({ title, children }: Props) {
  return (
    <section>
      <h1>{title}</h1>
      {children}
    </section>
  )
}
```

### REACT FC

```
const MyComp: FC = () => {
  return <div />
}
```


React.FC is generally discouraged

Implicit children

Less precise typing

Adds little value in modern TS + React

Typing FC with no props is redundant

const MyComp: FC = () => { … }


gives you no benefit over:

const MyComp = () => { … }

If you do want to include it in a “complete” cheatsheet

Here it is, explicitly:

```
import type { FC } from "react"

const MyComp: FC = () => {
  return <div />
}
```


or with implicit return:

```
const MyComp: FC = () => <div />
```

⚠️ This still implicitly allows children, even though you didn’t declare them.

```
Recommended modern equivalent (no props)
const MyComp = () => {
  return <div />
}

```

```

function Emarking() {
  return <div />
}
```


❌ const MyComp: FC = () => {} — valid, but not recommended

✅ const MyComp = () => {} — preferred

