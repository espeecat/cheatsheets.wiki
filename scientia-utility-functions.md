# Utility Functions Cheatsheet

This guide documents common utility functions used throughout the Scientia codebase for data manipulation, datetime operations, and more.

---

## Table of Contents

1. [Data Transformation](#data-transformation)
2. [DateTime Utilities](#datetime-utilities)
3. [Data Structures & Collections](#data-structures--collections)
4. [String Manipulation](#string-manipulation)
5. [Formatting & Display](#formatting--display)
6. [Type Utilities](#type-utilities)
7. [URL & Route Parameters](#url--route-parameters)

---

## Data Transformation

### `mapPlainToInstance<T>()`

Transforms an array of plain objects into class instances using `class-transformer`.

```typescript
import { mapPlainToInstance } from '../utils/misc'
import { Student } from '../types/schemas/abc'

// Transform API response to typed instances
const students = mapPlainToInstance(Student, data)
// Returns: Student[]
```

**Use case**: Converting API responses to typed class instances with decorators.

---

### `objectKeysToSnakeCase()`

Converts object keys from camelCase to snake_case (shallow conversion).

```typescript
import { objectKeysToSnakeCase } from '../utils/misc'

const payload = objectKeysToSnakeCase({
  firstName: 'John',
  lastName: 'Doe',
  emailAddress: 'john@example.com'
})
// Returns: { first_name: 'John', last_name: 'Doe', email_address: 'john@example.com' }
```

**Use case**: Preparing payloads for API requests that expect snake_case.

---

### `recursiveObjectToSnakeCase()`

Recursively converts object keys from camelCase to snake_case (deep conversion).

```typescript
import { recursiveObjectToSnakeCase } from '../utils/misc'

const payload = recursiveObjectToSnakeCase({
  studentInfo: {
    firstName: 'John',
    homeAddress: {
      streetName: 'Main St',
      postCode: 'SW1A 1AA'
    }
  },
  enrollmentDate: new Date('2024-09-01')
})
// Returns: {
//   student_info: {
//     first_name: 'John',
//     home_address: {
//       street_name: 'Main St',
//       post_code: 'SW1A 1AA'
//     }
//   },
//   enrollment_date: Date (preserved)
// }
```

**Use case**: Preparing nested payloads for API requests. Note: Date objects are preserved.

---

## DateTime Utilities

### `now()`

Returns the current datetime in London timezone.

```typescript
import { now } from '../utils/misc'

const currentTime = now()
// Returns: Date object in Europe/London timezone
```

**Use case**: Getting timezone-aware current time for the UK.

---

### `londonDatetime()`

Creates a Date object from date and time strings in London timezone.

```typescript
import { londonDatetime } from '../utils/dateTime'

const deadline = londonDatetime('2024-11-15', '16:00')
// Returns: Date object for 2024-11-15 at 16:00 London time (converted to UTC)
```

**Use case**: Creating deadline dates from form inputs with proper timezone handling.

---

### `combineDateAndTime()`

Combines separate date and time strings into a Date object.

```typescript
import { combineDateAndTime } from '../utils/dateTime'

const datetime = combineDateAndTime('2024-11-15', '16:00')
// Returns: Date object for 2024-11-15T16:00
```

**Use case**: Parsing date and time inputs from forms.

---

### `parseDate()`

Parses an ISO date string into a Date object.

```typescript
import { parseDate } from '../utils/dateTime'

const date = parseDate('2024-11-15')
// Returns: Date object for 2024-11-15
```

**Use case**: Parsing date-only strings from APIs or inputs.

---

### `shortYear()`

Computes the short academic year (e.g., "2122" for 2021-2022).

```typescript
import { shortYear } from '../utils/misc'

const currentYear = shortYear()
// Returns: '2526' (for academic year 2025-2026)

const specificYear = shortYear(new Date('2023-10-01'))
// Returns: '2324' (for academic year 2023-2024)
```

**Use case**: Working with academic year identifiers throughout the app.

---

### `formatShortYear()`

Formats short year into readable format.

```typescript
import { formatShortYear } from '../utils/misc'

const formatted = formatShortYear('2526')
// Returns: '2025-26'
```

**Use case**: Displaying academic years to users.

---

### `validShortYears()`

Gets all enabled academic years from base year to current.

```typescript
import { validShortYears } from '../utils/misc'

const years = validShortYears()
// Returns: ['2122', '2223', '2324', '2425', '2526']
```

**Use case**: Populating year selectors in UI.

---

### `displayTimestamp()`

Formats a date for display with timezone awareness.

```typescript
import { displayTimestamp } from '../utils/misc'

const timestamp = displayTimestamp(new Date('2024-11-15T16:30:00Z'))
// Returns: 'Friday, 15 Nov by 4:30pm'

const timestampCustom = displayTimestamp(new Date('2024-11-15T16:00:00Z'), 'dd/MM/yyyy HH:mm')
// Returns: '15/11/2024 16:00'
```

**Use case**: Displaying deadlines and timestamps to users.

---

### `formatDateRange()`

Formats a date range intelligently (same month or different months).

```typescript
import { formatDateRange } from '../utils/misc'

const range1 = formatDateRange(new Date('2024-11-10'), new Date('2024-11-15'))
// Returns: '10–15 Nov'

const range2 = formatDateRange(new Date('2024-11-25'), new Date('2024-12-05'))
// Returns: '25 Nov–5 Dec'
```

**Use case**: Displaying exercise or event date ranges.

---

### `formatTutorialSessionDate()`

Formats date for tutorial sessions.

```typescript
import { formatTutorialSessionDate } from '../utils/misc'

const sessionDate = formatTutorialSessionDate(new Date('2024-11-15'))
// Returns: 'Fri, 15/11/2024'
```

**Use case**: Displaying tutorial session dates.

---

### `computeTermAndWeekFromDate()`

Calculates which term and week a date falls into.

```typescript
import { computeTermAndWeekFromDate } from '../utils/misc'

const result = computeTermAndWeekFromDate(new Date('2024-10-15'), terms)
// Returns: { term: Term, week: 3 } or undefined if not in any term
```

**Use case**: Determining academic calendar position for a given date.

---

### `isCurrentAcademicYear()`

Checks if a given year is the current academic year.

```typescript
import { isCurrentAcademicYear } from '../utils/dateTime'

const isCurrent = isCurrentAcademicYear('2526')
// Returns: true or false
```

**Use case**: Conditional logic based on current vs past academic years.

---

## Data Structures & Collections

### `toLookupTable<T>()`

Creates a Map-based lookup table from an array using a specified key.

```typescript
import { toLookupTable } from '../utils/misc'

const students = [
  { cid: 'ABC123', name: 'John' },
  { cid: 'DEF456', name: 'Jane' }
]

const lookup = toLookupTable(students, 'cid')
// Returns: Map { 'ABC123' => { cid: 'ABC123', name: 'John' }, ... }

// Usage
const student = lookup.get('ABC123')
```

**Use case**: Fast O(1) lookups when joining data from multiple sources.

---

### `groupByProperty<T>()`

Groups and sorts objects by a specified property.

```typescript
import { groupByProperty } from '../utils/misc'

const submissions = [
  { student: 'Alice', mark: 85, exercise: 'Ex1' },
  { student: 'Bob', mark: 92, exercise: 'Ex1' },
  { student: 'Alice', mark: 78, exercise: 'Ex2' }
]

const grouped = groupByProperty(submissions, 'student', 'mark', false, false)
// Returns: {
//   'Alice': [
//     { student: 'Alice', mark: 85, exercise: 'Ex1' },
//     { student: 'Alice', mark: 78, exercise: 'Ex2' }
//   ],
//   'Bob': [{ student: 'Bob', mark: 92, exercise: 'Ex1' }]
// }
```

**Parameters**:
- `data` - Array to group
- `groupBy` - Property to group by
- `orderBy` - Property to sort each group by
- `sortByKey` - Whether to sort the group keys alphabetically (default: false)
- `orderAsc` - Whether to sort in ascending order (default: true)

**Use case**: Organizing data for display in grouped tables or charts.

---

### `removeDuplicates<T>()`

Removes duplicate values from an array.

```typescript
import { removeDuplicates } from '../utils/misc'

const unique = removeDuplicates([1, 2, 2, 3, 1, 4])
// Returns: [1, 2, 3, 4]

const uniqueStrings = removeDuplicates(['a', 'b', 'a', 'c'])
// Returns: ['a', 'b', 'c']
```

**Use case**: Deduplicating arrays of primitive values.

---

### `setIntersection<T>()`

Finds the intersection of two Sets.

```typescript
import { setIntersection } from '../utils/patches'

const setA = new Set([1, 2, 3, 4])
const setB = new Set([3, 4, 5, 6])

const intersection = setIntersection(setA, setB)
// Returns: Set { 3, 4 }
```

**Use case**: Finding common elements between two sets.

---

## String Manipulation

### `capitaliseFirstLetter()`

Capitalizes the first letter of a string.

```typescript
import { capitaliseFirstLetter } from '../utils/misc'

const name = capitaliseFirstLetter('john')
// Returns: 'John'
```

**Use case**: Formatting user input or display names.

---

### `capitalizeEachWord()`

Capitalizes the first letter of each word in a sentence.

```typescript
import { capitalizeEachWord } from '../utils/misc'

const title = capitalizeEachWord('introduction to computer science')
// Returns: 'Introduction To Computer Science'
```

**Use case**: Formatting titles or headings.

---

### `formatEnumValue<T>()`

Formats enum values for display.

```typescript
import { formatEnumValue } from '../utils/misc'

enum Status {
  IN_PROGRESS = 'IN_PROGRESS',
  COMPLETED = 'COMPLETED'
}

const display = formatEnumValue(Status.IN_PROGRESS)
// Returns: 'In progress'
```

**Use case**: Converting enum values to user-friendly display strings.

---

### `removeSlashes()`

Replaces all slashes with dashes.

```typescript
import { removeSlashes } from '../utils/misc'

const safe = removeSlashes('path/to/file')
// Returns: 'path-to-file'
```

**Use case**: Sanitizing strings for use in URLs or filenames.

---

### `splitFilename()`

Splits a filename into basename and extension.

```typescript
import { splitFilename } from '../utils/misc'

const [basename, extension] = splitFilename('document.pdf')
// Returns: ['document', 'pdf']

const [name, ext] = splitFilename('report.final.docx')
// Returns: ['report.final', 'docx']
```

**Use case**: Extracting file information for validation or display.

---

### `getFileExtension()`

Extracts the file extension from a path.

```typescript
import { getFileExtension } from '../utils/misc'

const ext = getFileExtension('path/to/file.pdf')
// Returns: '.pdf'

const noExt = getFileExtension('README')
// Returns: ''
```

**Use case**: File type validation or icon selection.

---

## Formatting & Display

### `calculateGrade()`

Converts a numerical mark to a letter grade.

```typescript
import { calculateGrade } from '../utils/misc'

const grade = calculateGrade(72, 100)
// Returns: 'B'

const gradeFromPartial = calculateGrade(18, 25)
// Returns: 'B' (72%)
```

**Grading scale**:
- A*: 80%+
- A: 70-79%
- B: 60-69%
- C: 50-59%
- D: 40-49%
- E: 30-39%
- F: <30%

---

### `percentageString()`

Formats a mark as a percentage string.

```typescript
import { percentageString } from '../utils/misc'

const percent = percentageString(72, 100)
// Returns: '72%'

const rounded = percentageString(72.8, 100)
// Returns: '72%' (rounds down)
```

**Use case**: Displaying percentage scores to users.

---

### `calculatePercentageGrade()`

Calculates the percentage grade as a number.

```typescript
import { calculatePercentageGrade } from '../utils/misc'

const percentage = calculatePercentageGrade(18, 25)
// Returns: 72
```

**Use case**: Computing percentages for further calculations.

---

### `passMark()`

Determines the pass mark for a module based on its code.

```typescript
import { passMark } from '../utils/misc'

const pass1 = passMark('COMP1001')
// Returns: 40 (year 1-6 modules)

const pass2 = passMark('COMP7012')
// Returns: 50 (year 7+ modules - postgraduate)
```

**Use case**: Determining if a student has passed a module.

---

### `toOption()`

Converts a Person object or string into a ReactSelect Option.

```typescript
import { toOption } from '../utils/misc'

// From Person object
const option1 = toOption({ login: 'jd123', firstname: 'John', lastname: 'Doe' })
// Returns: { value: 'jd123', label: 'John Doe (jd123)' }

// From string
const option2 = toOption('Module A')
// Returns: { value: 'Module A', label: 'Module A' }
```

**Use case**: Preparing data for ReactSelect dropdowns.

---

## Type Utilities

### `isNumber()`

Type guard to check if a value is a valid number.

```typescript
import { isNumber } from '../utils/misc'

isNumber(42)        // Returns: true
isNumber('42')      // Returns: false
isNumber(NaN)       // Returns: false
isNumber(undefined) // Returns: false
```

**Use case**: Type-safe number validation.

---

### `errorMessage()`

Extracts error message from Axios error response.

```typescript
import { errorMessage } from '../utils/misc'

// In a catch block
.catch((error) => {
  const msg = errorMessage(error)
  // Returns: 'Validation failed' or null
})
```

**Use case**: Extracting user-friendly error messages from API errors.

---

### `stringToEnumValue<T>()`

Safely converts a string to an enum value.

```typescript
import { stringToEnumValue } from '../utils/misc'

enum Status {
  ACTIVE = 'ACTIVE',
  INACTIVE = 'INACTIVE'
}

const status = stringToEnumValue(Status, 'ACTIVE')
// Returns: Status.ACTIVE

// Throws error for invalid values
stringToEnumValue(Status, 'UNKNOWN') // Throws: Error: Invalid value: UNKNOWN
```

**Use case**: Parsing enum values from API responses or user input.

---

## URL & Route Parameters

### URL Parameter Hooks

Type-safe hooks for extracting and validating route parameters.

#### `useYearParam()`

```typescript
import { useYearParam } from '../utils/urlParams'

// In component (route: /:year/...)
const { year } = useYearParam()
// Returns: { year: '2526' }
// Throws error if year is missing
```

---

#### `useModuleParams()`

```typescript
import { useModuleParams } from '../utils/urlParams'

// In component (route: /:year/modules/:moduleCode)
const { year, moduleCode } = useModuleParams()
// Returns: { year: '2526', moduleCode: 'COMP1001' }
// Throws error if any param is missing
```

---

#### `useStudentParams()`

```typescript
import { useStudentParams } from '../utils/urlParams'

// In component (route: /:year/students/:username)
const { year, username } = useStudentParams()
// Returns: { year: '2526', username: 'jd123' }
// Throws error if any param is missing
```

---

#### `useExerciseParams()`

```typescript
import { useExerciseParams } from '../utils/urlParams'

// In component (route: /:year/modules/:moduleCode/exercises/:exerciseNumber)
const { year, moduleCode, exerciseNumber } = useExerciseParams()
// Returns: { year: '2526', moduleCode: 'COMP1001', exerciseNumber: 1 }
// Automatically parses exerciseNumber to number
// Throws error if any param is missing or exerciseNumber is not a valid number
```

---

### URL Utilities

#### `encodeURL()`

Encodes special characters in URLs.

```typescript
import { encodeURL } from '../utils/misc'

const encoded = encodeURL('search?query=C++')
// Returns: 'search?query=C%2B%2B'
```

---

#### `externalRes()`

Creates a URL for external resources via proxy.

```typescript
import { externalRes } from '../utils/misc'

const url = externalRes('https://example.com/doc.pdf')
// Returns: '/external-resource?url=https://example.com/doc.pdf'
```

**Use case**: Proxying external resources through the app.

---

#### `getCookie()`

Retrieves a cookie value by name.

```typescript
import { getCookie } from '../utils/misc'

const token = getCookie('auth_token')
// Returns: cookie value or empty string
```

---

## File Utilities

### `toFileList()`

Converts an array of File objects to a FileList.

```typescript
import { toFileList } from '../utils/file'

const files = [file1, file2]
const fileList = toFileList(files)
// Returns: FileList object
```

**Use case**: Setting file input values programmatically.

---

## Constants

Common constants used throughout the app:

```typescript
import { LONDON_TIMEZONE, ONE_DAY, GRACE_PERIOD_AFTER_DEADLINE_IN_DAYS } from '../constants/global'

// LONDON_TIMEZONE = 'Europe/London'
// ONE_DAY = 86400000 (milliseconds)
// GRACE_PERIOD_AFTER_DEADLINE_IN_DAYS = 14
```

---

## Complete Examples

### Example 1: Processing API Response

```typescript
import { mapPlainToInstance, toLookupTable } from '../utils/misc'
import { Student, Module } from '../types/schemas/abc'

// Fetch and transform data
const { data: studentData } = await axios.get('/api/students')
const { data: moduleData } = await axios.get('/api/modules')

const students = mapPlainToInstance(Student, studentData)
const modules = mapPlainToInstance(Module, moduleData)

// Create lookup for fast access
const studentLookup = toLookupTable(students, 'cid')

// Use lookup
const student = studentLookup.get('ABC123')
```

---

### Example 2: Preparing Form Data for API

```typescript
import { objectKeysToSnakeCase, londonDatetime } from '../utils/misc'
import { format } from 'date-fns'

// Form data
const formData = {
  studentName: 'John Doe',
  enrollmentDate: new Date('2024-09-01'),
  courseCode: 'COMP1001'
}

// Prepare for API (expects snake_case)
const payload = objectKeysToSnakeCase({
  studentName: formData.studentName,
  enrollmentDate: format(formData.enrollmentDate, 'yyyy-MM-dd'),
  courseCode: formData.courseCode
})
// Result: { student_name: 'John Doe', enrollment_date: '2024-09-01', course_code: 'COMP1001' }

await axios.post('/api/students', payload)
```

---

### Example 3: Working with Dates and Timezones

```typescript
import { now, londonDatetime, displayTimestamp } from '../utils/misc'
import { format } from 'date-fns'

// Get current time in London
const currentTime = now()

// Create a deadline from form inputs
const deadline = londonDatetime('2024-11-15', '16:00')

// Display to user
const displayText = displayTimestamp(deadline)
// Result: 'Friday, 15 Nov by 4pm'

// Format for API
const apiFormat = format(deadline, 'yyyy-MM-dd\'T\'HH:mm:ss')
```

---

### Example 4: Formatting Marks and Grades

```typescript
import { calculateGrade, percentageString, passMark } from '../utils/misc'

const mark = 72
const maxMark = 100
const moduleCode = 'COMP1001'

const grade = calculateGrade(mark, maxMark)
// Returns: 'B'

const percentage = percentageString(mark, maxMark)
// Returns: '72%'

const requiredPass = passMark(moduleCode)
// Returns: 40

const hasPassed = mark >= requiredPass
// Returns: true
```

---

## Summary

These utility functions provide:

- **Type-safe transformations** - Convert between API formats and TypeScript classes
- **Timezone-aware datetime handling** - Consistent London timezone handling
- **Data manipulation** - Grouping, filtering, deduplication
- **Formatting** - Dates, grades, percentages, strings
- **Validation** - Type guards, route parameters
- **Performance** - Lookup tables for O(1) access

Always prefer these utilities over writing custom implementations to ensure consistency across the codebase.
