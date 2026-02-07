# Scientia Codebase Patterns Cheatsheet

## Component Creation Patterns

### Functional Component with TypeScript
```typescript
import { FC } from 'react'

interface MyComponentProps {
  title: string
  onAction: () => void
}

const MyComponent: FC<MyComponentProps> = ({ title, onAction }) => {
  // Component logic
  return <div>{title}</div>
}
```

### Custom Hook Pattern (Data Fetching + Actions)
```typescript
// src/hooks/useMyResource.ts
export const useMyResource = (year: string, id: string) => {
  const axiosInstance = useContext(AxiosContext)
  const displayError = useErrorMessage()
  const { addToast } = useToast()

  const [data, setData] = useState<MyType>()
  const [isLoaded, setIsLoaded] = useState<boolean>(false)

  // GET
  useEffect(() => {
    axiosInstance
      .get(endpoints.myResource(year, id))
      .then(({ data }) => setData(plainToInstance(MyType, data)))
      .catch(displayError('Failed to fetch resource'))
      .finally(() => setIsLoaded(true))
  }, [axiosInstance, displayError, year, id])

  // POST/PUT/PATCH/DELETE
  function createItem(payload: MyPayload) {
    return axiosInstance
      .post(endpoints.myResource(year, id), objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        setData(plainToInstance(MyType, data))
        addToast({ variant: 'success', title: 'Item created!' })
      })
      .catch(displayError('Failed to create item'))
  }

  function deleteItem(itemId: number) {
    return axiosInstance
      .delete(endpoints.myItem(year, id, itemId))
      .then(({ data }) => {
        setData(/* update state */)
        addToast({ variant: 'success', title: 'Item deleted' })
      })
      .catch(displayError('Failed to delete item'))
  }

  return { data, isLoaded, createItem, deleteItem }
}
```

### Loading State Pattern
```typescript
// Use WithLoading HOC
<WithLoading isLoaded={moduleIsLoaded}>
  <YourComponent />
</WithLoading>

// Or custom fallback
<WithLoading isLoaded={isLoaded} fallback={<CustomLoader />}>
  <YourComponent />
</WithLoading>
```

### Outlet Context Pattern (Nested Routes)
```typescript
// Parent route
export interface MyOutletContext {
  year: string
  module: Module
  user: UserDetails
}

const ParentRoute = () => {
  const { module, moduleIsLoaded } = useModule(year, moduleCode)
  return (
    <WithLoading isLoaded={moduleIsLoaded}>
      <Outlet context={{ year, module, user }} />
    </WithLoading>
  )
}

// Child route
const ChildRoute = () => {
  const { year, module, user } = useOutletContext<MyOutletContext>()
  // Use context data
}
```

## API Patterns

### Endpoint Definition
```typescript
// src/constants/endpoints.ts
export const baseURL = process.env.REACT_APP_API_ENTRYPOINT || 'http://localhost:8080/api'

export const endpoints = {
  // Simple endpoints
  login: `${baseURL}/auth/login`,
  logout: `${baseURL}/auth/logout`,

  // Parameterized endpoints (use functions)
  modules: (year: string) => `${baseURL}/${year}/modules`,
  module: (year: string, code: string) => `${baseURL}/${year}/modules/${code}`,
  mark: (year: string, code: string, ex: number, username: string) =>
    `${baseURL}/${year}/modules/${code}/exercises/${ex}/marks/${username}`,
}
```

### Axios Instance Usage
```typescript
// Access via context
const axiosInstance = useContext(AxiosContext)

// GET
axiosInstance.get(endpoints.myResource(year, id))
  .then(({ data }) => { /* ... */ })
  .catch(displayError('Error message'))
  .finally(() => setIsLoaded(true))

// POST
axiosInstance.post(
  endpoints.myResource(year, id),
  objectKeysToSnakeCase(payload),
  { params: { someParam: true } }
)

// PATCH
axiosInstance.patch(endpoint, objectKeysToSnakeCase(payload))

// DELETE
axiosInstance.delete(endpoint)
```

### File Upload Pattern
```typescript
function uploadFile(url: string) {
  return (files: FileList) => {
    let formData = new FormData()
    formData.append('file', files[0])
    return axiosInstance
      .patch(url, formData)
      .then(({ data }) => {
        setData(plainToInstance(MyType, data))
        addToast({ variant: 'success', title: 'File uploaded successfully.' })
      })
      .catch(displayError('Error uploading file.'))
  }
}
```

### Error Handling
```typescript
// In your hook/component
const displayError = useErrorMessage()

// Usage
axiosInstance.get(endpoint)
  .catch(displayError('Default error message'))

// With custom severity
axiosInstance.get(endpoint)
  .catch(displayError('Warning message', 'warning'))
```

### Data Transformation
```typescript
// Single object
import { plainToInstance } from 'class-transformer'
const myObject = plainToInstance(MyClass, data)

// Array of objects
import { mapPlainToInstance } from '@/utils/misc'
const myArray = mapPlainToInstance(MyClass, dataArray)

// Object to snake_case (for API payloads)
import { objectKeysToSnakeCase } from '@/utils/misc'
axiosInstance.post(endpoint, objectKeysToSnakeCase(payload))
```

## State Management Patterns

### Context Access
```typescript
// User context
const { userDetails, storeUserDetails, clearUserDetails } = useUser()

// Authenticated user (throws if not authenticated)
const { user } = useAuthenticatedUser()

// Toast notifications
const { addToast } = useToast()
addToast({ variant: 'success', title: 'Success message' })
addToast({ variant: 'error', title: 'Error message' })
addToast({ variant: 'warning', title: 'Warning message' })

// Axios instance
const axiosInstance = useContext(AxiosContext)

// Accent color
const { accentColour, setAccentColour } = useAccentColour()
```

### Local State
```typescript
const [data, setData] = useState<MyType[]>([])
const [isLoaded, setIsLoaded] = useState<boolean>(false)
```

## Form Patterns

### react-hook-form Basic Usage
```typescript
import { useForm } from 'react-hook-form'

const MyForm = () => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<FormData>()

  const onSubmit = async (data: FormData) => {
    // Handle submission
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <TextField.Root
        {...register('fieldName', {
          required: 'Field is required',
          minLength: { value: 3, message: 'Min 3 chars' }
        })}
      />
      {errors.fieldName && (
        <Text color="red">{errors.fieldName.message}</Text>
      )}
      <Button type="submit">Submit</Button>
    </form>
  )
}
```

### Controller for Custom Components
```typescript
import { Controller, useFormContext } from 'react-hook-form'

const { control } = useFormContext<FormShape>()

<Controller
  control={control}
  name="myField"
  rules={{ required: 'This field is required' }}
  render={({ field, fieldState }) => (
    <CustomSelect
      {...field}
      onChange={(value) => field.onChange(value)}
      error={fieldState.error?.message}
    />
  )}
/>
```

## Routing Patterns

### Route Structure
```typescript
<Routes>
  {/* Public routes */}
  <Route index element={<Login />} />
  <Route path="public-resources" element={<PublicMaterials />} />

  {/* Protected routes */}
  <Route element={<AuthProtectedRoute />}>
    <Route path=":year" element={<YearRoute />}>
      <Route index element={<Timeline />} />

      {/* Role-based protection */}
      <Route
        path="admin/*"
        element={<RoleProtectedRoute roles={[ADMIN]} to={<AdminRoutes />} />}
      />

      {/* Nested routes */}
      <Route path="modules">
        <Route index element={<Modules />} />
        <Route path=":moduleCode" element={<Module />}>
          <Route index element={<Navigate to="materials" />} />
          <Route path="materials" element={<Materials />} />
        </Route>
      </Route>
    </Route>
  </Route>
</Routes>
```

### Route Guards
```typescript
// Auth guard
<Route element={<AuthProtectedRoute redirectPath="/" />}>
  {/* Protected routes */}
</Route>

// Role guard
<RoleProtectedRoute roles={['ADMIN', 'SENIOR_TUTOR']} to={<YourComponent />} />
```

### URL Parameters
```typescript
import { useParams } from 'react-router-dom'

const { year, moduleCode } = useParams()
```

## Type Safety Patterns

### DTO Classes with Decorators
```typescript
// src/types/schemas/myType.ts
import { Expose, Transform, Type } from 'class-transformer'

export class MyResource {
  id: number

  // Map snake_case API field to camelCase
  @Expose({ name: 'created_at' })
  createdAt: string

  // Transform nested objects
  @Type(() => NestedType)
  @Expose({ name: 'nested_data' })
  nestedData: NestedType[]

  // Custom transformation
  @Transform(({ value }) => new Date(value))
  timestamp: Date
}
```

### Export Types from Hooks
```typescript
// In hook file
type MyHookReturn = {
  data: MyType[]
  isLoaded: boolean
  actions: {
    create: (payload: MyPayload) => Promise<void>
    delete: (id: number) => Promise<void>
  }
}

export const useMyHook = (): MyHookReturn => {
  // ... hook implementation
}

// Export for reuse
export type MyActions = MyHookReturn['actions']
```

## Authentication Patterns

### Login Flow
```typescript
import useAuth from '@/hooks/useAuth'

const { loginUser, logoutUser, isLoggedIn } = useAuth()

// Login
await loginUser({ username: 'user', password: 'pass' })

// Logout
logoutUser()
```

### Protected Components
```typescript
// Check authentication
const { isLoggedIn } = useAuth()

// Get user details (throws if not authenticated)
const { user } = useAuthenticatedUser()

// Check roles
const hasRole = user.rolesInDepartment.some(role =>
  ['ADMIN', 'TUTOR'].includes(role)
)
```

## Common Utilities

### Date Formatting
```typescript
import { formatShortYear, shortYear, validShortYears } from '@/utils/year'

const currentYear = shortYear() // e.g., "2425"
const years = validShortYears() // Array of valid years
const formatted = formatShortYear("2425") // "2024/25"
```

### Error Message Extraction
```typescript
import { errorMessage } from '@/utils/misc'

// Extract error from axios error response
const msg = errorMessage(error) // Returns error.response.data.message or .detail
```

## UI Components (Radix)

### Common Radix Components
```typescript
import { Button, TextField, Text, Dialog, AlertDialog } from '@radix-ui/themes'

// Button
<Button onClick={handleClick}>Click me</Button>
<Button variant="soft" color="red">Delete</Button>

// TextField
<TextField.Root placeholder="Enter text" {...register('field')} />

// Dialog
<Dialog.Root>
  <Dialog.Trigger>
    <Button>Open Dialog</Button>
  </Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Title>Dialog Title</Dialog.Title>
    <Dialog.Description>Dialog content</Dialog.Description>
  </Dialog.Content>
</Dialog.Root>

// Alert Dialog (for confirmations)
<AlertDialog.Root>
  <AlertDialog.Trigger>
    <Button color="red">Delete</Button>
  </AlertDialog.Trigger>
  <AlertDialog.Content>
    <AlertDialog.Title>Confirm Delete</AlertDialog.Title>
    <AlertDialog.Description>Are you sure?</AlertDialog.Description>
    <AlertDialog.Action>
      <Button onClick={handleDelete}>Confirm</Button>
    </AlertDialog.Action>
    <AlertDialog.Cancel>
      <Button variant="soft">Cancel</Button>
    </AlertDialog.Cancel>
  </AlertDialog.Content>
</AlertDialog.Root>
```

## Quick Reference

### File Structure
```
src/
├── components/
│   ├── common/          # Reusable UI components
│   ├── guards/          # Auth/role guards
│   └── YearRoute.tsx    # Year validation
├── contextManagers/     # React contexts
├── hooks/               # Global custom hooks
├── pages/               # Page components
│   └── [Page]/
│       └── hooks/       # Page-specific hooks
├── types/
│   └── schemas/         # DTO classes
├── constants/
│   └── endpoints.ts     # API endpoints
└── utils/               # Utility functions
```

### Key Dependencies
- **State**: React Context API (no Redux)
- **Forms**: `react-hook-form`
- **HTTP**: `axios` with interceptors
- **Routing**: `react-router-dom` v6
- **UI**: `@radix-ui/themes`
- **Data Transform**: `class-transformer`
- **Dates**: `date-fns`, `date-fns-tz`
- **Type Safety**: TypeScript strict mode
