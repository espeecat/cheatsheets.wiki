# Form & API Cheatsheet for Exams UI

## 1. Create a Server Action (API Call Handler)

Create in `/src/lib/serverActions/yourDomain.ts`:

```typescript
'use server'

import { axiosInstance } from '@/lib/axios'
import { addContentHeaders } from '@/lib/utils'
import { retrieveIdentity } from './identity'

const API_URL = process.env.YOUR_API_URL

export async function postYourData(data: YourDataType): Promise<YourResponseType> {
  const user = await retrieveIdentity()

  return axiosInstance.post(
    `${API_URL}/your-endpoint`,
    data,
    addContentHeaders(user.login)
  )
}

export async function patchYourData(id: number, data: Partial<YourDataType>): Promise<YourResponseType> {
  const user = await retrieveIdentity()

  return axiosInstance.patch(
    `${API_URL}/your-endpoint/${id}`,
    data,
    addContentHeaders(user.login)
  )
}
```

**Key points:**
- Always use `'use server'` directive
- Call `retrieveIdentity()` to get user context
- Use `addContentHeaders(username)` for proper headers (includes `x-proxied-user`)
- Axios automatically converts camelCase ↔ snake_case

---

## 2. Create a Form Component

```typescript
'use client'

import { useForm, Controller } from 'react-hook-form'
import { TextField, Select, Button, Flex } from '@radix-ui/themes'
import { postYourData } from '@/lib/serverActions/yourDomain'
import { useState } from 'react'

type FormData = {
  name: string
  email: string
  category: string
  score: number
}

export function YourForm() {
  const [submitError, setSubmitError] = useState<string | null>(null)
  const [submitSuccess, setSubmitSuccess] = useState(false)

  const {
    register,
    handleSubmit,
    control,
    reset,
    formState: { errors, isSubmitting, isDirty, isValid }
  } = useForm<FormData>({
    mode: 'onTouched',
    defaultValues: {
      name: '',
      email: '',
      category: 'option1',
      score: 0
    }
  })

  async function onSubmit(data: FormData) {
    try {
      setSubmitError(null)
      await postYourData(data)
      setSubmitSuccess(true)
      reset() // Clear form after success
    } catch (error) {
      setSubmitError(error instanceof Error ? error.message : 'Submission failed')
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Flex direction="column" gap="3">

        {/* Text Input */}
        <TextField.Root
          {...register('name', {
            required: 'Name is required',
            minLength: { value: 2, message: 'Name must be at least 2 characters' }
          })}
          placeholder="Enter name"
        />
        {errors.name && <p style={{ color: 'red' }}>{errors.name.message}</p>}

        {/* Email Input */}
        <TextField.Root
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address'
            }
          })}
          type="email"
          placeholder="Enter email"
        />
        {errors.email && <p style={{ color: 'red' }}>{errors.email.message}</p>}

        {/* Number Input */}
        <TextField.Root
          {...register('score', {
            required: 'Score is required',
            valueAsNumber: true,
            min: { value: 0, message: 'Minimum score is 0' },
            max: { value: 100, message: 'Maximum score is 100' }
          })}
          type="number"
          placeholder="Enter score"
        />
        {errors.score && <p style={{ color: 'red' }}>{errors.score.message}</p>}

        {/* Select Dropdown (Controlled) */}
        <Controller
          name="category"
          control={control}
          rules={{ required: 'Category is required' }}
          render={({ field }) => (
            <Select.Root value={field.value} onValueChange={field.onChange}>
              <Select.Trigger placeholder="Select category" />
              <Select.Content>
                <Select.Item value="option1">Option 1</Select.Item>
                <Select.Item value="option2">Option 2</Select.Item>
                <Select.Item value="option3">Option 3</Select.Item>
              </Select.Content>
            </Select.Root>
          )}
        />
        {errors.category && <p style={{ color: 'red' }}>{errors.category.message}</p>}

        {/* Error/Success Messages */}
        {submitError && <p style={{ color: 'red' }}>{submitError}</p>}
        {submitSuccess && <p style={{ color: 'green' }}>Submitted successfully!</p>}

        {/* Submit Button */}
        <Button
          type="submit"
          disabled={!isDirty || !isValid || isSubmitting}
        >
          {isSubmitting ? 'Submitting...' : 'Submit'}
        </Button>
      </Flex>
    </form>
  )
}
```

---

## 3. Common Form Input Patterns

### Radio Group
```typescript
<Controller
  name="choice"
  control={control}
  render={({ field }) => (
    <RadioGroup.Root value={field.value} onValueChange={field.onChange}>
      <RadioGroup.Item value="yes">Yes</RadioGroup.Item>
      <RadioGroup.Item value="no">No</RadioGroup.Item>
    </RadioGroup.Root>
  )}
/>
```

### Date Input
```typescript
<TextField.Root
  {...register('date', {
    required: 'Date is required',
    validate: (value) => {
      const date = new Date(value)
      return !isNaN(date.getTime()) || 'Invalid date'
    }
  })}
  type="date"
/>
```

### Checkbox
```typescript
<Controller
  name="agreed"
  control={control}
  render={({ field }) => (
    <Checkbox
      checked={field.value}
      onCheckedChange={field.onChange}
    >
      I agree to terms
    </Checkbox>
  )}
/>
```

---

## 4. Advanced Patterns

### Conditional Validation (Watch Field)
```typescript
import { useWatch, useEffect } from 'react-hook-form'

const policy = useWatch({ control, name: 'policy' })

useEffect(() => {
  trigger('dependentField') // Re-validate when policy changes
}, [policy, trigger])

register('dependentField', {
  validate: (value) => {
    if (policy === 'special' && value < 10) {
      return 'Must be at least 10 for special policy'
    }
    return true
  }
})
```

### Dynamic Calculation (Watch Multiple Fields)
```typescript
const [field1, field2] = watch(['field1', 'field2'])
const calculated = field1 * field2
```

### Batch API Calls
```typescript
async function submitBatch(items: Item[]) {
  try {
    await Promise.all(
      items.map(item => postYourData(item))
    )
    setSuccess(true)
  } catch (error) {
    setError(error.message)
  }
}
```

---

## 5. Form with State Management (Optimistic Updates)

```typescript
'use client'

import { useState } from 'react'
import { produce } from 'immer'

export function FormWithStateManagement({ initialData }: { initialData: Item[] }) {
  const [items, setItems] = useState(initialData)

  function updateItems(updater: (draft: Item[]) => void) {
    setItems(current => produce(current, updater))
  }

  async function onSubmit(data: FormData) {
    const newItem = await postYourData(data)

    // Optimistic update
    updateItems(draft => {
      draft.push(newItem)
    })
  }

  return <YourForm onSubmit={onSubmit} items={items} />
}
```

---

## 6. API Configuration Reference

Your axios instance (`/src/lib/axios.ts`) automatically:
- ✅ Converts **camelCase** → **snake_case** for requests
- ✅ Converts **snake_case** → **camelCase** for responses
- ✅ Handles authentication with credentials
- ✅ 60-second timeout
- ✅ Extracts error messages from API responses

**Headers pattern:**
```typescript
import { addContentHeaders } from '@/lib/utils'

// Automatically adds:
// - Content-Type: application/json
// - x-proxied-user: {username}
addContentHeaders(user.login)
```

---

## 7. Quick Reference

| Task | Library/Pattern |
|------|----------------|
| Form state | `useForm()` from react-hook-form |
| Validation | Built-in validators + custom `validate` |
| Controlled inputs | `Controller` component |
| API calls | Server Actions with `axiosInstance` |
| State management | `useState` + `immer` for complex state |
| Error handling | Try-catch in onSubmit |
| Loading state | `isSubmitting` from formState |
| Form reset | `reset()` after success |

---

This cheatsheet covers the patterns used throughout your codebase. All examples follow your project's conventions for type safety, user authentication, and error handling.
