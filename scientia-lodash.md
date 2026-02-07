# Lodash Functions Cheatsheet

This guide documents common lodash functions used throughout the Scientia codebase with real examples from the project.

---

## Table of Contents

1. [Collection Methods](#collection-methods)
2. [Array Methods](#array-methods)
3. [Object Methods](#object-methods)
4. [String Methods](#string-methods)
5. [Math Methods](#math-methods)
6. [Utility Methods](#utility-methods)
7. [Common Patterns](#common-patterns)

---

## Collection Methods

### `groupBy()`

Groups collection elements by a property or function result.

```typescript
import { groupBy } from 'lodash'

// Group meetings by tutee
const grouped = groupBy(meetings, 'tutee')
// Returns: { 'user1': [...meetings], 'user2': [...meetings] }

// Group materials by category
const byCategory = groupBy(materials, 'category')
// Returns: { 'Lectures': [...], 'Labs': [...] }
```

**Real example from codebase:**
```typescript
// src/pages/PastoralCare/PersonalTutorMeetingsTable.tsx
const data = useMemo(
  () =>
    toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
      orderBy(ms, 'date', 'desc').map(({ id, tutor, date, label }) => ({
        login,
        id,
        tutor,
        date,
        label,
      }))
    ),
  [meetings]
)
```

**Another example:**
```typescript
// src/pages/SeniorTutor/PersonalTutoringDashboard/PersonalTutoringTable.tsx
const groupedMeetings = groupBy(orderBy(personalTutorMeetings, 'date'), 'tutee')
const meetingsLookup = new Map(Object.entries(groupedMeetings))
```

---

### `orderBy()`

Sorts collection by one or more properties with specified order.

```typescript
import { orderBy } from 'lodash'

// Sort meetings by date descending
const sorted = orderBy(meetings, 'date', 'desc')

// Sort by multiple fields
const sorted = orderBy(students, ['lastname', 'firstname'], ['asc', 'asc'])

// Sort with function
const sorted = orderBy(items, [(item) => item.name.toLowerCase()], ['asc'])
```

**Real example from codebase:**
```typescript
// src/pages/PastoralCare/PersonalTutorMeetingsTable.tsx
toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
  orderBy(ms, 'date', 'desc').map(({ id, tutor, date, label }) => ({
    login,
    id,
    tutor,
    date,
    label,
  }))
)
```

**Another example:**
```typescript
// src/pages/Timeline/DesktopTimeline/Switcher.tsx
const periods = keys(mapValues(groupBy(terms, 'name'), (vs) => orderBy(vs, 'start')))
```

---

### `sortBy()`

Sorts collection by a property or function (ascending only).

```typescript
import { sortBy } from 'lodash'

// Sort modules by code
const sorted = sortBy(modules, 'code')

// Sort with nested property
const sorted = sortBy(choices, 'degreeRegulations.module.code')
```

**Real example from codebase:**
```typescript
// src/pages/Modules.tsx
{sortBy(choices, 'degreeRegulations.module.code').map(
  ({ level, degreeRegulations: { module } }) => (
    <List.Item
      key={module.code}
      linkTo={`/${year}/modules/${module.code}/materials`}
      title={module.title}
    />
  )
)}
```

---

### `find()`

Finds the first element matching a condition.

```typescript
import { find } from 'lodash'

// Find by property value
const user = find(users, { id: 123 })

// Find with function
const student = find(students, (s) => s.cid === 'ABC123')

// Find value in mapped object
const currentValue = find(mapValues(options, 'value'), (v) => v === selectedValue)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/DesktopTimeline/Switcher.tsx
<Select.Root
  size="3"
  onValueChange={setPeriod}
  value={find(mapValues(periodOptions, 'value'), (v) => v === period)}
>
```

---

## Array Methods

### `uniq()`

Creates a duplicate-free version of an array.

```typescript
import { uniq } from 'lodash'

// Get unique cohorts
const cohorts = uniq(students.map((s) => s.cohort))
// Returns: ['Y1', 'Y2', 'Y3']

// Get unique categories
const categories = uniq(materials.map((m) => m.category))
```

**Real example from codebase:**
```typescript
// src/pages/SeniorTutor/PersonalTutoringDashboard/PersonalTutoringTable.tsx
const availableCohorts = uniq(allStudents.map((s) => s.cohort).filter(Boolean)).sort()
const availableStatuses = uniq(allStudents.map((s) => s.studentStatus).filter(Boolean)).sort()
const availableFeeStatuses = uniq(allStudents.map((s) => s.feeStatus).filter(Boolean)).sort()
```

**Another example:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const categories = useMemo(() => uniq(materials.map((m) => m.category)), [materials])
```

---

### `uniqBy()`

Creates a duplicate-free array using a property or function.

```typescript
import { uniqBy } from 'lodash'

// Remove duplicate modules by code
const uniqueModules = uniqBy(modules, 'code')

// Remove duplicates using function
const unique = uniqBy(items, (item) => item.id)
```

**Real example from codebase:**
```typescript
// src/pages/Modules.tsx
{uniqBy(user.modulesHelped, 'code')
  .sort((a, b) => a.code.localeCompare(b.code))
  .map(({ code, title }) => (
    <List.Item
      key={code}
      linkTo={`/${year}/modules/${code}/materials`}
      title={title}
    />
  ))}
```

---

## Object Methods

### `keyBy()`

Creates an object composed of keys from a property value.

```typescript
import { keyBy } from 'lodash'

// Create lookup by student CID
const studentLookup = keyBy(students, 'cid')
const student = studentLookup['ABC123']

// Create lookup by module code
const moduleLookup = keyBy(modules, 'code')
const module = moduleLookup['COMP1001']
```

**Real example from codebase:**
```typescript
// src/pages/ReasonableAdjustments/AccessibilityProfilesTable.tsx
const data = useMemo(() => {
  const studentLookup = keyBy(students, 'cid')
  return profiles.map((profile) => {
    const student = studentLookup[profile.cid]
    return {
      ...profile,
      login: student?.login,
      firstname: student?.firstname,
      lastname: student?.lastname,
      cohort: student?.cohort,
    }
  })
}, [profiles, students])
```

**Another example:**
```typescript
// src/pages/Timeline/DesktopTimeline/Modules.tsx
const titleLookup = mapValues(keyBy(modules, 'code'), 'title')
```

---

### `mapValues()`

Creates an object with the same keys but transformed values.

```typescript
import { mapValues } from 'lodash'

// Extract specific property from grouped data
const titleLookup = mapValues(keyBy(modules, 'code'), 'title')

// Transform all values
const doubled = mapValues({ a: 1, b: 2, c: 3 }, (n) => n * 2)
// Returns: { a: 2, b: 4, c: 6 }

// Initialize checkboxes
const checked = mapValues(groupBy(materials, 'category'), (ms) =>
  fromPairs(ms.map((m) => [m.id, false]))
)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/DesktopTimeline/Modules.tsx
const titleLookup = mapValues(keyBy(modules, 'code'), 'title')

return (
  <List.Root>
    {Object.entries(trackMap).map(([code, tracks]) => {
      return (
        <List.Item
          key={code}
          title={titleLookup[code]}
          subtitle={<Text color="gray">{code}</Text>}
        />
      )
    })}
  </List.Root>
)
```

**Another example:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
useEffect(() => {
  if (materials) {
    const initChecks = (ms: TeachingMaterial[]) => fromPairs(ms.map((m) => [m.id, false]))
    setChecked(mapValues(groupBy(materials, 'category'), initChecks))
  }
}, [materials])
```

---

### `toPairs()`

Converts an object to an array of [key, value] pairs.

```typescript
import { toPairs } from 'lodash'

// Convert object to array of pairs
const pairs = toPairs({ a: 1, b: 2, c: 3 })
// Returns: [['a', 1], ['b', 2], ['c', 3]]

// Use with groupBy for iteration
const grouped = groupBy(items, 'category')
toPairs(grouped).map(([category, items]) => {
  // Process each category
})
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const queryParameter = toPairs(Object.assign({}, ...Object.values(checked)))
  .filter(([_, v]) => v)
  .map(([k, _]) => `id=${k}`)
  .join('&')
```

**Another example:**
```typescript
// src/pages/PastoralCare/PersonalTutorMeetingsTable.tsx
const data = useMemo(
  () =>
    toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
      orderBy(ms, 'date', 'desc').map(({ id, tutor, date, label }) => ({
        login,
        id,
        tutor,
        date,
        label,
      }))
    ),
  [meetings]
)
```

---

### `fromPairs()`

Converts an array of [key, value] pairs to an object.

```typescript
import { fromPairs } from 'lodash'

// Create object from pairs
const obj = fromPairs([['a', 1], ['b', 2], ['c', 3]])
// Returns: { a: 1, b: 2, c: 3 }

// Initialize state from array
const initialState = fromPairs(items.map((item) => [item.id, false]))
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
useEffect(() => {
  if (materials) {
    const initChecks = (ms: TeachingMaterial[]) => fromPairs(ms.map((m) => [m.id, false]))
    setChecked(mapValues(groupBy(materials, 'category'), initChecks))
  }
}, [materials])
```

**Another example:**
```typescript
// src/utils/misc.ts
export const sortObjectByKey = (object: Record<string, any>): Record<string, any> =>
  fromPairs(sortBy(toPairs(object), ([key]) => key))
```

---

### `keys()`

Gets the property names of an object.

```typescript
import { keys } from 'lodash'

// Get all keys
const objectKeys = keys({ a: 1, b: 2, c: 3 })
// Returns: ['a', 'b', 'c']

// Use with mapValues and groupBy
const periods = keys(mapValues(groupBy(terms, 'name'), (vs) => orderBy(vs, 'start')))
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/DesktopTimeline/Switcher.tsx
const periods = keys(mapValues(groupBy(terms, 'name'), (vs) => orderBy(vs, 'start')))
const periodOptions = periods.map((p) => {
  return {
    value: p,
    label: p
      .split(' ')
      .map((word) => word.charAt(0).toUpperCase() + word.slice(1))
      .join(' '),
  }
})
```

---

## String Methods

### `capitalize()`

Capitalizes the first letter of a string.

```typescript
import { capitalize } from 'lodash'

const result = capitalize('hello world')
// Returns: 'Hello world'

const result = capitalize('HELLO')
// Returns: 'Hello'
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function formatEnumValue<T extends { toString(): string }>(enumValue: T): string {
  return capitalize(enumValue.toString().replace('_', ' '))
}
```

**Another example:**
```typescript
// src/components/NavBar/MobileNavBar.tsx
import { capitalize } from 'lodash'
```

---

### `startCase()`

Converts string to start case (capitalize first letter of each word).

```typescript
import { startCase } from 'lodash'

const result = startCase('hello world')
// Returns: 'Hello World'

const result = startCase('hello_world')
// Returns: 'Hello World'
```

**Real example from codebase:**
```typescript
// src/pages/YearOneTutorials/TermPill.tsx
import { startCase, toLower } from 'lodash'
```

**Another example:**
```typescript
// src/pages/SeniorTutor/TutorialAttendanceDashboard/TutorialAttendanceTable.tsx
import { startCase, toLower } from 'lodash'
```

---

### `toLower()`

Converts string to lowercase.

```typescript
import { toLower } from 'lodash'

const result = toLower('HELLO WORLD')
// Returns: 'hello world'
```

**Real example from codebase:**
```typescript
// src/pages/YearOneTutorials/TermPill.tsx
import { startCase, toLower } from 'lodash'
```

---

## Math Methods

### `sum()`

Calculates the sum of array values.

```typescript
import { sum } from 'lodash'

// Sum array of numbers
const total = sum([1, 2, 3, 4])
// Returns: 10

// Sum extracted values
const totalCredits = sum(modules.map((m) => m.credits))
```

**Real example from codebase:**
```typescript
// src/utils/moduleSelection.ts
export function isModuleSelectionIncomplete(
  selectedModules: ModuleChoice[],
  degreeConstraints: DegreeConstraints
): boolean {
  const currentEctsTotal = sum(
    creditChoices(selectedModules).map((m) => m.degreeRegulations.module.ects)
  )
  return currentEctsTotal < degreeConstraints.min
}
```

**Another example:**
```typescript
// src/pages/Timeline/DesktopTimeline/Tracks/Tracks.tsx
import { map, repeat, sum } from 'lodash'
```

---

## Utility Methods

### `isEmpty()`

Checks if a value is empty (object, array, string).

```typescript
import { isEmpty } from 'lodash'

isEmpty([])           // true
isEmpty({})           // true
isEmpty('')           // true
isEmpty([1, 2])       // false
isEmpty({ a: 1 })     // false
isEmpty('hello')      // false
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const allChecked = useMemo(() => {
  const values = Object.values(checked).flatMap(Object.values)
  return (
    !isEmpty(values) &&
    (values.every(Boolean) ? true : values.some(Boolean) ? 'indeterminate' : false)
  )
}, [checked])
```

**Another example:**
```typescript
// src/pages/SeniorTutor/PersonalTutoringDashboard/PersonalTutoringDashboard.tsx
import { isEmpty } from 'lodash'

if (isEmpty(tutees)) return <MessageBanner>No tutees to show yet.</MessageBanner>
```

---

### `isNil()`

Checks if value is null or undefined.

```typescript
import { isNil } from 'lodash'

isNil(null)       // true
isNil(undefined)  // true
isNil(0)          // false
isNil('')         // false
isNil(false)      // false
```

**Real example from codebase:**
```typescript
// src/components/Table/Table.tsx
export function linkColumn<T>(
  header: string,
  href: (v: string | number) => string,
  opts?: CreateLinkColOptions<T>
): DisplayColumnDef<T, string | number | null> {
  return {
    id: opts?.id ?? header.toLowerCase(),
    cell: (info: CellContext<T, string | number | null>) => {
      const value = info.getValue()
      return (
        <Flex {...opts?.flexProps}>
          <Link href={isNil(value) ? '#' : href(value)} {...opts?.linkProps}>
            {value}
          </Link>
        </Flex>
      )
    },
    // ...
  }
}
```

---

### `isNumber()`

Checks if value is a number (not NaN).

```typescript
import { isNumber } from 'lodash'

isNumber(3)        // true
isNumber(3.14)     // true
isNumber(NaN)      // false
isNumber('3')      // false
isNumber(Infinity) // true
```

**Real example from codebase:**
```typescript
// src/utils/marksCsv.ts
import { isNumber } from 'lodash'
```

**Another example:**
```typescript
// src/components/FormattedMark.tsx
import { isNumber } from 'lodash'
```

---

## Common Patterns

### Pattern 1: Group, Order, Transform

Group data, order each group, then transform.

```typescript
import { groupBy, orderBy, toPairs } from 'lodash'

const data = toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
  orderBy(ms, 'date', 'desc').map((meeting) => ({
    ...meeting,
    login,
  }))
)
```

**Real example from codebase:**
```typescript
// src/pages/PastoralCare/PersonalTutorMeetingsTable.tsx
const data = useMemo(
  () =>
    toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
      orderBy(ms, 'date', 'desc').map(({ id, tutor, date, label }) => ({
        login,
        id,
        tutor,
        date,
        label,
      }))
    ),
  [meetings]
)
```

---

### Pattern 2: Create Lookup Table

Use `keyBy()` or `keyBy() + mapValues()` for fast lookups.

```typescript
import { keyBy, mapValues } from 'lodash'

// Simple lookup
const studentLookup = keyBy(students, 'cid')
const student = studentLookup['ABC123']

// Extract specific property
const titleLookup = mapValues(keyBy(modules, 'code'), 'title')
const title = titleLookup['COMP1001']
```

**Real example from codebase:**
```typescript
// src/pages/ReasonableAdjustments/AccessibilityProfilesTable.tsx
const data = useMemo(() => {
  const studentLookup = keyBy(students, 'cid')
  return profiles.map((profile) => {
    const student = studentLookup[profile.cid]
    return {
      ...profile,
      login: student?.login,
      firstname: student?.firstname,
    }
  })
}, [profiles, students])
```

---

### Pattern 3: Get Unique Values

Extract and deduplicate values from array.

```typescript
import { uniq } from 'lodash'

// Get unique cohorts
const cohorts = uniq(students.map((s) => s.cohort).filter(Boolean)).sort()

// Get unique categories
const categories = uniq(materials.map((m) => m.category))
```

**Real example from codebase:**
```typescript
// src/pages/SeniorTutor/PersonalTutoringDashboard/PersonalTutoringTable.tsx
const availableCohorts = uniq(allStudents.map((s) => s.cohort).filter(Boolean)).sort()
const availableStatuses = uniq(allStudents.map((s) => s.studentStatus).filter(Boolean)).sort()
const availableFeeStatuses = uniq(allStudents.map((s) => s.feeStatus).filter(Boolean)).sort()
```

---

### Pattern 4: Initialize Nested State

Create nested checkbox/toggle state from grouped data.

```typescript
import { groupBy, mapValues, fromPairs } from 'lodash'

const checked = mapValues(groupBy(materials, 'category'), (ms) =>
  fromPairs(ms.map((m) => [m.id, false]))
)
// Returns: {
//   'Lectures': { 1: false, 2: false },
//   'Labs': { 3: false, 4: false }
// }
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
useEffect(() => {
  if (materials) {
    const initChecks = (ms: TeachingMaterial[]) => fromPairs(ms.map((m) => [m.id, false]))
    setChecked(mapValues(groupBy(materials, 'category'), initChecks))
  }
}, [materials])
```

---

### Pattern 5: Sort Object Keys

Sort an object's keys alphabetically.

```typescript
import { fromPairs, sortBy, toPairs } from 'lodash'

const sortObjectByKey = (object: Record<string, any>): Record<string, any> =>
  fromPairs(sortBy(toPairs(object), ([key]) => key))

const sorted = sortObjectByKey({ c: 3, a: 1, b: 2 })
// Returns: { a: 1, b: 2, c: 3 }
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export const sortObjectByKey = (object: Record<string, any>): Record<string, any> =>
  fromPairs(sortBy(toPairs(object), ([key]) => key))
```

---

### Pattern 6: Calculate Totals

Sum values from array of objects.

```typescript
import { sum } from 'lodash'

const totalCredits = sum(modules.map((m) => m.credits))
const totalEcts = sum(choices.map((c) => c.degreeRegulations.module.ects))
```

**Real example from codebase:**
```typescript
// src/utils/moduleSelection.ts
const currentEctsTotal = sum(
  creditChoices(selectedModules).map((m) => m.degreeRegulations.module.ects)
)
```

---

### Pattern 7: Filter and Sort for Display

Remove duplicates, sort, and map for UI display.

```typescript
import { uniqBy } from 'lodash'

const modules = uniqBy(user.modulesHelped, 'code')
  .sort((a, b) => a.code.localeCompare(b.code))
  .map(({ code, title }) => ({ code, title }))
```

**Real example from codebase:**
```typescript
// src/pages/Modules.tsx
{uniqBy(user.modulesHelped, 'code')
  .sort((a, b) => a.code.localeCompare(b.code))
  .map(({ code, title }) => (
    <List.Item
      key={code}
      linkTo={`/${year}/modules/${code}/materials`}
      title={title}
      label={<Badge size="3" color="gray">{code}</Badge>}
    />
  ))}
```

---

## Performance Considerations

### When to Use Lodash

**Use lodash when:**
- Working with complex data transformations
- Need consistent behavior across browsers
- Want readable, chainable operations
- Need utilities not in native JavaScript (groupBy, keyBy)

**Use native JavaScript when:**
- Simple operations (map, filter, find)
- Performance is critical (lodash adds overhead)
- ES6+ equivalents exist and are sufficient

---

### Lodash vs Native Equivalents

| Lodash | Native JavaScript |
|--------|------------------|
| `_.isEmpty([])` | `arr.length === 0` |
| `_.isNil(value)` | `value == null` |
| `_.capitalize(str)` | `str.charAt(0).toUpperCase() + str.slice(1)` |
| `_.keys(obj)` | `Object.keys(obj)` |
| `_.map(arr, fn)` | `arr.map(fn)` |
| `_.filter(arr, fn)` | `arr.filter(fn)` |
| `_.find(arr, fn)` | `arr.find(fn)` |

---

## Summary

**Most Used Lodash Functions in Scientia:**

1. **`groupBy()`** - Group data by property (meetings by tutee, materials by category)
2. **`orderBy()`** - Multi-field sorting with direction control
3. **`keyBy()`** - Create lookup objects for fast access
4. **`mapValues()`** - Transform object values while preserving keys
5. **`toPairs()` / `fromPairs()`** - Convert between objects and arrays
6. **`uniq()` / `uniqBy()`** - Remove duplicates
7. **`isEmpty()`** - Check for empty collections
8. **`sum()`** - Calculate totals

**Common Combinations:**
- `groupBy + orderBy + toPairs + flatMap` - Group, sort, and flatten data
- `keyBy + mapValues` - Create lookup tables
- `uniq + filter + sort` - Get unique, filtered, sorted values
- `mapValues + groupBy + fromPairs` - Initialize nested state

**Import Pattern:**
Always import specific functions (tree-shaking):
```typescript
import { groupBy, orderBy, uniq } from 'lodash'
```

Never import entire library:
```typescript
import _ from 'lodash' // ❌ Don't do this
```
