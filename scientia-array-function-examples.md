# Array Methods Cheatsheet

This guide documents common array method patterns used throughout the Scientia codebase, with real examples from the project.

---

## Table of Contents

1. [map() - Transform Arrays](#map---transform-arrays)
2. [filter() - Select Elements](#filter---select-elements)
3. [reduce() - Accumulate Values](#reduce---accumulate-values)
4. [flatMap() - Map and Flatten](#flatmap---map-and-flatten)
5. [sort() - Order Elements](#sort---order-elements)
6. [find() - Locate Single Element](#find---locate-single-element)
7. [every() - Test All Elements](#every---test-all-elements)
8. [some() - Test Any Element](#some---test-any-element)
9. [forEach() - Iterate with Side Effects](#foreach---iterate-with-side-effects)
10. [Method Chaining Patterns](#method-chaining-patterns)
11. [Common Patterns with Lodash](#common-patterns-with-lodash)

---

## map() - Transform Arrays

### Basic Transformation

Transform each element in an array to a new value.

```typescript
// Transform API response to typed class instances
const students = data.map((item) => plainToInstance(Student, item))
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function mapPlainToInstance<T>(
  instanceType: ClassConstructor<T>,
  data: unknown[],
  options?: ClassTransformOptions
): T[] {
  return data.map((d) => plainToInstance(instanceType, d, options))
}
```

---

### Extract Property Values

Extract a specific property from each object.

```typescript
// Get all module codes
const moduleCodes = modules.map((m) => m.code)

// Get all student logins
const logins = students.map((s) => s.login)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
const moduleCodesForTerm = modulesForTerm.map((m) => m.code)

// Get module codes for API params
params: { module_code: modulesForCohort.map((m) => m.code) }
```

---

### Transform Objects

Create new objects with modified or extended properties.

```typescript
// Join data from two sources
const data = profiles.map((profile) => {
  const student = studentLookup[profile.cid]
  return {
    ...profile,
    login: student?.login,
    firstname: student?.firstname,
    lastname: student?.lastname,
    cohort: student?.cohort,
  }
})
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

---

### Create React Elements

Transform data into JSX elements for rendering.

```typescript
// Render list of badges
{m.tags.map((tag) => (
  <Badge key={tag} radius="full">
    {tag}
  </Badge>
))}

// Render table rows
{students.map((student) => (
  <TableRow key={student.id}>
    <TableCell>{student.name}</TableCell>
  </TableRow>
))}
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
<Flex gap="1">
  {m.tags.map((tag) => (
    <Badge key={tag} radius="full">
      {tag}
    </Badge>
  ))}
</Flex>
```

---

### Transform to Key-Value Pairs

```typescript
// Create array of [key, value] tuples
const pairs = materials.map((m) => [m.id, false])

// Create options for select dropdown
const options = students.map(({ login, fullName }) => ({
  value: login,
  label: `${fullName} (${login})`,
}))
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const initChecks = (ms: TeachingMaterial[]) =>
  fromPairs(ms.map((m) => [m.id, false]))

// Create checkbox state from materials
setChecked(
  mapValues(groupBy(materials, 'category'), (ms) =>
    fromPairs(ms.map((m) => [m.id, !!v]))
  )
)
```

---

## filter() - Select Elements

### Basic Filtering

Select elements that meet a condition.

```typescript
// Get exercises with extensions
const withExtensions = exercises.filter((e) => e.extensions.length > 0)

// Get visible materials
const visible = materials.filter((m) => m.isVisibleToStudents())

// Get non-empty adjustments
const validAdjustments = adjustments.filter((adj) => adj.label && adj.label.trim())
```

**Real example from codebase:**
```typescript
// src/pages/SeniorTutor/DeadlineExtensionsDashboard/DeadlineExtensionsTable.tsx
const data = useMemo(() => {
  const studentLookup = toLookupTable(allStudents, 'login')
  return exercises
    .filter((e) => e.extensions.length > 0)
    .flatMap(...)
}, [allStudents, exercises])
```

---

### Filter with Complex Conditions

```typescript
// Filter modules for a specific term
const modulesForTerm = modules.filter((module) =>
  module.terms.includes(termToNumber(term)) ||
  moduleCodesForExercisesInTerm.includes(module.code)
)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
const modulesToShow = modulesForCohort
  .filter((module) =>
    module.terms.includes(termToNumber(term)) ||
    moduleCodesForExercisesInTerm.includes(module.code)
  )
  .sort((m1, m2) => (m1.code < m2.code ? -1 : 1))
```

---

### Filter Key-Value Pairs

```typescript
// Filter query parameters with truthy values
const queryParams = toPairs(checked)
  .filter(([_, v]) => v)
  .map(([k, _]) => `id=${k}`)
  .join('&')
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const queryParameter = toPairs(Object.assign({}, ...Object.values(checked)))
  .filter(([_, v]) => v)
  .map(([k, _]) => `id=${k}`)
  .join('&')
```

---

### Filter Object Entries

```typescript
// Filter track map by module codes
const filtered = Object.fromEntries(
  Object.entries(trackMap).filter(([code, _]) =>
    moduleCodesForTerm.includes(code)
  )
)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
setTrackMapForTerm(
  Object.fromEntries(
    Object.entries(trackMap).filter(([code, _]) =>
      moduleCodesForTerm.includes(code)
    )
  )
)
```

---

## reduce() - Accumulate Values

### Build Object from Array

Accumulate array elements into an object.

```typescript
// Group exercises by module code
const grouped = data
  .sort((a, b) => (a[orderBy] > b[orderBy] ? 1 : -1))
  .reduce(
    (groups, item) => ({
      ...groups,
      [item[groupBy]]: [...(groups[item[groupBy]] || []), item],
    }),
    {}
  )
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function groupByProperty<T extends object>(
  data: T[],
  groupBy: string,
  orderBy: string,
  sortByKey: boolean = false,
  orderAsc: boolean = true
): { [key: string]: T[] } {
  const sortingValue = orderAsc ? 1 : -1
  const newObject = data
    .sort((a: any, b: any) => (a[orderBy] > b[orderBy] ? sortingValue : -sortingValue))
    .reduce(
      (groups: any, item: any) => ({
        ...groups,
        [item[groupBy]]: [...(groups[item[groupBy]] || []), item],
      }),
      {}
    )
  return sortByKey ? sortObjectByKey(newObject) : newObject
}
```

---

### Calculate Row Heights

```typescript
// Calculate heights based on track counts
const rowHeights = Object.entries(trackMapForTerm).reduce(
  (accumulator: { [code: string]: string }, [code, tracks]): { [code: string]: string } => {
    accumulator[code] = `calc(${TRACK_HEIGHT} * ${tracks.length || 1})`
    return accumulator
  },
  {}
)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
useEffect(() => {
  setRowHeights(
    Object.entries(trackMapForTerm).reduce(
      (accumulator: { [code: string]: string }, [code, tracks]): { [code: string]: string } => {
        accumulator[code] = `calc(${TRACK_HEIGHT} * ${tracks.length || 1})`
        return accumulator
      },
      {}
    )
  )
}, [trackMapForTerm])
```

---

### Create Lookup Maps

```typescript
// Create track map from exercises
const trackMap = Object.entries(exercises).reduce(
  (accumulator: TrackMap, [code, exercises]) => {
    accumulator[code] = computeTracks(exercises, term)
    return accumulator
  },
  {}
)
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function generateTrackMap(exercises: { [code: string]: Exercise[] }, term: Term): TrackMap {
  return Object.entries(exercises).reduce((accumulator: TrackMap, [code, exercises]) => {
    accumulator[code] = computeTracks(exercises, term)
    return accumulator
  }, {})
}
```

---

## flatMap() - Map and Flatten

Combines mapping and flattening into a single operation.

### Flatten Nested Arrays

```typescript
// Get all extensions from exercises
const data = exercises
  .filter((e) => e.extensions.length > 0)
  .flatMap((e) =>
    e.extensions.map((extension) => ({
      login: extension.studentUsername,
      module: e.moduleCode,
      extension: extension.revisedDeadline,
    }))
  )
```

**Real example from codebase:**
```typescript
// src/pages/SeniorTutor/DeadlineExtensionsDashboard/DeadlineExtensionsTable.tsx
const data = useMemo(() => {
  const studentLookup = toLookupTable(allStudents, 'login')
  return exercises
    .filter((e) => e.extensions.length > 0)
    .sort((e1, e2) =>
      e1.moduleCode > e2.moduleCode || (e1.moduleCode === e2.moduleCode && e1.number > e2.number)
        ? 1
        : -1
    )
    .flatMap((e) =>
      e.extensions.map((extension) => {
        return {
          login: extension.studentUsername,
          name: studentLookup.get(extension.studentUsername)?.fullName ?? CellValues.NOT_FOUND,
          module: e.moduleCode,
          exercise: e.number.toString(),
          deadline: e.endDate,
          extension: extension.revisedDeadline,
          grantedBy: extension.grantedBy,
          reason: extension.reason,
        }
      })
    )
}, [allStudents, exercises])
```

---

### Group and Transform

```typescript
// Group meetings by tutee, then transform
const data = toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
  orderBy(ms, 'date', 'desc').map(({ id, tutor, date, label }) => ({
    login,
    id,
    tutor,
    date,
    label,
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

### Flatten with Object Values

```typescript
// Flatten all checked values from nested object
const values = Object.values(checked).flatMap(Object.values)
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

---

## sort() - Order Elements

### Sort by String Property

```typescript
// Sort modules by code
const sorted = modules.sort((m1, m2) => (m1.code < m2.code ? -1 : 1))
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
const modulesToShow = modulesForCohort
  .filter((module) => ...)
  .sort((m1, m2) => (m1.code < m2.code ? -1 : 1))
```

---

### Sort by Multiple Criteria

```typescript
// Sort by module code, then by number
const sorted = exercises.sort((e1, e2) =>
  e1.moduleCode > e2.moduleCode ||
  (e1.moduleCode === e2.moduleCode && e1.number > e2.number)
    ? 1
    : -1
)
```

**Real example from codebase:**
```typescript
// src/pages/SeniorTutor/DeadlineExtensionsDashboard/DeadlineExtensionsTable.tsx
return exercises
  .filter((e) => e.extensions.length > 0)
  .sort((e1, e2) =>
    e1.moduleCode > e2.moduleCode || (e1.moduleCode === e2.moduleCode && e1.number > e2.number)
      ? 1
      : -1
  )
```

---

### Sort by Date

```typescript
// Sort exercises by start date
const ordered = exercises.sort((e1, e2) =>
  Number(e1.startDate) - Number(e2.startDate)
)
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function computeTracks(exercises: Exercise[], term: Term): Track[] {
  const orderedExercises = exercises
    .filter(exerciseInTermFilter(term))
    .sort((e1, e2) => Number(e1.startDate) - Number(e2.startDate))
  // ...
}
```

---

### Sort with Custom Logic

```typescript
// Sort with ascending/descending order parameter
const sorted = data.sort((a: any, b: any) =>
  a[orderBy] > b[orderBy] ? sortingValue : -sortingValue
)
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function groupByProperty<T extends object>(
  data: T[],
  groupBy: string,
  orderBy: string,
  sortByKey: boolean = false,
  orderAsc: boolean = true
): { [key: string]: T[] } {
  const sortingValue = orderAsc ? 1 : -1
  const newObject = data
    .sort((a: any, b: any) => (a[orderBy] > b[orderBy] ? sortingValue : -sortingValue))
    .reduce(...)
  return sortByKey ? sortObjectByKey(newObject) : newObject
}
```

---

## find() - Locate Single Element

### Find by Property Match

```typescript
// Find student by ID
const student = students.find((s) => s.id === studentId)

// Find current term
const currentTerm = terms.find((term) =>
  term.start < now() && term.end > now()
)
```

**Real example from codebase:**
```typescript
// src/pages/Timeline/hooks/useTimeline.tsx
useEffect(() => {
  if (terms.length > 0) {
    setTerm(
      terms.find(
        (term: Term) => term.start < now() && includeWeekendInEndOfTerm(term.end) > now()
      ) || terms[0]
    )
  }
}, [terms])
```

---

### Find with Fallback

```typescript
// Find or use default
const selectedNote = notes.find((n) => n.id === noteId) || defaultNote
```

---

## every() - Test All Elements

### Check All Elements Meet Condition

```typescript
// Check all values are true
const allTrue = values.every(Boolean)

// Check all required fields present
const isValid = data.every((d) =>
  groupBy in d && orderBy in d
)
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function groupByProperty<T extends object>(
  data: T[],
  groupBy: string,
  orderBy: string,
  sortByKey: boolean = false,
  orderAsc: boolean = true
): { [key: string]: T[] } {
  if (!data.every((d) => groupBy in d && orderBy in d))
    throw Error(`'${groupBy}' and '${orderBy}' need be properties of provided objects`)
  // ...
}
```

---

### Checkbox State with every()

```typescript
// Determine checkbox state (all checked, none, or indeterminate)
const checkState =
  values.every(Boolean) ? true :
  values.some(Boolean) ? 'indeterminate' :
  false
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

---

### Validate Track Placement

```typescript
// Check exercise doesn't overlap with any in track
const canFit = track.every((trackExercise) =>
  !exercisesOverlap(exercise, trackExercise)
)
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function computeTracks(exercises: Exercise[], term: Term): Track[] {
  const orderedExercises = exercises
    .filter(exerciseInTermFilter(term))
    .sort((e1, e2) => Number(e1.startDate) - Number(e2.startDate))
  const tracks: Track[] = []

  for (const exercise of orderedExercises) {
    let exerciseAssignedToTrack = false
    for (const track of tracks) {
      if (track.every((trackExercise) => !exercisesOverlap(exercise, trackExercise))) {
        exerciseAssignedToTrack = true
        track.push(exercise)
        break
      }
    }
    if (!exerciseAssignedToTrack) tracks.push([exercise])
  }
  return tracks
}
```

---

## some() - Test Any Element

### Check If Any Element Meets Condition

```typescript
// Check if any value is true
const anyChecked = values.some(Boolean)

// Check if category has visible materials
const hasVisible = materials.some((m) => m.isVisibleToStudents())
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
{toPairs(groupBy(orderBy(materials, 'category'), 'category'))
  .filter(([_, ms]) => ms.some((m) => m.isVisibleToStudents()))
  .map(([category, ms]) => (
    // Render category
  ))}
```

---

### Indeterminate Checkbox State

```typescript
// Indeterminate: some but not all checked
const checkState = values.some(Boolean) ? 'indeterminate' : false
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
function categoryIsAllChecked(category: string) {
  const values = Object.values(checked[category] ?? {})
  return (
    !isEmpty(values) &&
    (values.every(Boolean) ? true : values.some(Boolean) ? 'indeterminate' : false)
  )
}
```

---

## forEach() - Iterate with Side Effects

### Build Data Structures

```typescript
// Populate a Map
const lookupTable = new Map()
items.forEach((i) => lookupTable.set(i[key], i))
```

**Real example from codebase:**
```typescript
// src/utils/misc.ts
export function toLookupTable<T, K extends keyof T>(items: T[], key: K): Map<T[K], T> {
  const lookupTable = new Map()
  items.forEach((i) => lookupTable.set(i[key], i))
  return lookupTable
}
```

---

### Perform Side Effects

```typescript
// Add files to DataTransfer
files.forEach((f) => dt.items.add(f))
```

---

## Method Chaining Patterns

### Common Chain: filter → sort → map

```typescript
const result = exercises
  .filter((e) => e.extensions.length > 0)  // Select subset
  .sort((a, b) => a.moduleCode.localeCompare(b.moduleCode))  // Order
  .map((e) => ({  // Transform
    module: e.moduleCode,
    extensions: e.extensions.length
  }))
```

---

### Common Chain: filter → flatMap

```typescript
const result = exercises
  .filter((e) => e.deadline > today)
  .flatMap((e) => e.submissions.map((s) => ({ ...s, exercise: e.id })))
```

---

### Common Chain: filter → map → join

```typescript
const queryString = items
  .filter((item) => item.selected)
  .map((item) => `id=${item.id}`)
  .join('&')
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const queryParameter = toPairs(Object.assign({}, ...Object.values(checked)))
  .filter(([_, v]) => v)
  .map(([k, _]) => `id=${k}`)
  .join('&')
```

---

## Common Patterns with Lodash

### groupBy + orderBy + flatMap

```typescript
import { groupBy, orderBy, toPairs } from 'lodash'

const grouped = toPairs(groupBy(meetings, 'tutee')).flatMap(([login, ms]) =>
  orderBy(ms, 'date', 'desc').map((m) => ({ ...m, login }))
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

### keyBy for Lookups

```typescript
import { keyBy } from 'lodash'

const studentLookup = keyBy(students, 'cid')
const student = studentLookup[cid]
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

---

### uniq for Unique Values

```typescript
import { uniq } from 'lodash'

const categories = uniq(materials.map((m) => m.category))
```

**Real example from codebase:**
```typescript
// src/pages/Module/Materials/StudentView.tsx
const categories = useMemo(() =>
  uniq(materials.map((m) => m.category)),
  [materials]
)
```

---

### mapValues + fromPairs

```typescript
import { mapValues, fromPairs } from 'lodash'

// Initialize checkboxes
const checked = mapValues(
  groupBy(materials, 'category'),
  (ms) => fromPairs(ms.map((m) => [m.id, false]))
)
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

## Performance Tips

### Use useMemo for Expensive Computations

Always wrap expensive array operations in `useMemo`:

```typescript
const processedData = useMemo(() => {
  return data
    .filter(...)
    .sort(...)
    .map(...)
}, [data])
```

---

### Prefer Method Chaining

Instead of multiple intermediate variables:

```typescript
// ❌ Less readable
const filtered = data.filter(...)
const sorted = filtered.sort(...)
const mapped = sorted.map(...)

// ✅ More readable
const result = data
  .filter(...)
  .sort(...)
  .map(...)
```

---

### Use Map for Lookups

Instead of `find()` in loops, create a lookup Map:

```typescript
// ❌ O(n²) complexity
const enriched = items.map((item) => ({
  ...item,
  user: users.find((u) => u.id === item.userId)
}))

// ✅ O(n) complexity
const userLookup = new Map(users.map((u) => [u.id, u]))
const enriched = items.map((item) => ({
  ...item,
  user: userLookup.get(item.userId)
}))
```

---

## Summary

**Most Common Patterns in Scientia Codebase:**

1. **`.map()`** - Transform API responses, extract properties, create JSX
2. **`.filter()`** - Select subsets based on conditions
3. **`.flatMap()`** - Flatten nested structures (extensions, submissions)
4. **`.sort()`** - Order by module code, date, or multiple criteria
5. **`.every()` / `.some()`** - Checkbox states, validation
6. **`.reduce()`** - Build objects, accumulate values
7. **`.find()`** - Locate single items (current term, selected item)

**Method Chaining:**
- `filter → sort → map` - Most common pattern
- `filter → flatMap` - For nested data
- `map → filter → join` - For query strings

**With Lodash:**
- `groupBy + orderBy + flatMap` - Group and transform
- `keyBy` - Fast lookups
- `uniq` - Remove duplicates
- `mapValues + fromPairs` - Initialize nested state

