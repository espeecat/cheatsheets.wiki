# Form and Dialog Patterns with Axios

This guide covers patterns for creating dialogs/forms that:
1. Fetch data from a GET request using axios
2. Populate form fields with that data
3. Submit data via POST or PATCH using axios

---

## Architecture Overview

The form/dialog pattern follows a three-layer architecture:

1. **Custom Hook** - Handles GET/POST/PATCH/DELETE operations with axios
2. **Dialog/Form Component** - Manages form state and UI
3. **Page Component** - Orchestrates the hook and dialog

---

## 1. Custom Hook Pattern (API Layer)

The hook handles all axios operations using promise chaining:

```typescript
// src/pages/MyFeature/hooks/useMyResource.ts
import { plainToInstance } from 'class-transformer'
import { useContext, useEffect, useState } from 'react'
import { endpoints } from '../../../constants/endpoints'
import { AxiosContext } from '../../../contextManagers/axios.context'
import { useErrorMessage } from '../../../hooks/useErrorMessage'
import { useToast } from '../../../contextManagers/toast.context'
import { objectKeysToSnakeCase } from '../../../utils/misc'

export interface MyResourcePayload {
  id?: number
  name: string
  description: string
  date: Date
}

export const useMyResource = () => {
  const axiosInstance = useContext(AxiosContext)
  const displayError = useErrorMessage()
  const { addToast } = useToast()

  const [items, setItems] = useState<MyResource[]>([])
  const [isLoaded, setIsLoaded] = useState(false)

  // GET - Fetch all items on mount
  useEffect(() => {
    axiosInstance
      .get(endpoints.myResource)
      .then(({ data }) => {
        setItems(data.map((item) => plainToInstance(MyResource, item)))
      })
      .catch(displayError('Failed to fetch items'))
      .finally(() => setIsLoaded(true))
  }, [axiosInstance, displayError])

  // POST - Create new item
  function createItem(payload: MyResourcePayload) {
    return axiosInstance
      .post(endpoints.myResource, objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        const newItem = plainToInstance(MyResource, data)
        setItems((prev) => [...prev, newItem])
        addToast({ variant: 'success', title: 'Item created!' })
      })
      .catch(displayError('Failed to create item'))
  }

  // PATCH - Update existing item
  function updateItem(id: number, payload: MyResourcePayload) {
    return axiosInstance
      .patch(endpoints.myResourceItem(id), objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        const updatedItem = plainToInstance(MyResource, data)
        setItems((prev) => prev.map((item) => (item.id === id ? updatedItem : item)))
        addToast({ variant: 'success', title: 'Item updated!' })
      })
      .catch(displayError('Failed to update item'))
  }

  // DELETE - Remove item
  function deleteItem(id: number) {
    return axiosInstance
      .delete(endpoints.myResourceItem(id))
      .then(() => {
        setItems((prev) => prev.filter((item) => item.id !== id))
        addToast({ variant: 'success', title: 'Item deleted!' })
      })
      .catch(displayError('Failed to delete item'))
  }

  return {
    items,
    isLoaded,
    actions: {
      create: createItem,
      update: updateItem,
      delete: deleteItem,
    },
  }
}

export type MyResourceActions = ReturnType<typeof useMyResource>['actions']
```

### Key Patterns

- **Promise chaining** - Use `.then()/.catch()/.finally()` instead of async/await
- **Data transformation** - Use `plainToInstance()` for response data
- **Payload transformation** - Use `objectKeysToSnakeCase()` for request payloads
- **Optimistic updates** - Update local state immediately after successful API calls
- **Error handling** - Use `displayError()` for consistent error messages
- **Success feedback** - Use `addToast()` for success notifications
- **Export actions type** - Export the actions type for type-safe props

---

## 2. Dialog Component Patterns

There are two main patterns for managing form state in dialogs:

### Pattern A: Controlled State (Simple Forms)

Use `useState` for simple forms with few fields:

```typescript
// src/pages/MyFeature/MyDialog.tsx
import { AlertDialog, Button, Flex, Text, TextField } from '@radix-ui/themes'
import { format, isValid } from 'date-fns'
import { FC, useEffect, useState } from 'react'

export interface MyPayload {
  name: string
  date: Date
}

interface MyDialogProps {
  item?: MyResource  // Undefined for create, populated for edit
  open: boolean
  onOpenChange: (open: boolean) => void
  onSubmit: (payload: MyPayload) => void
}

const MyDialog: FC<MyDialogProps> = ({ item, open, onOpenChange, onSubmit }) => {
  const initialData: MyPayload = {
    name: '',
    date: new Date(),
  }

  const [formData, setFormData] = useState<MyPayload>(initialData)

  // Populate form when editing existing item
  useEffect(() => {
    if (item) {
      setFormData({
        name: item.name,
        date: item.date,
      })
    } else {
      setFormData(initialData)
    }
  }, [item])

  // Update individual field
  const updateField = (key: keyof MyPayload, value: MyPayload[keyof MyPayload]) => {
    setFormData((current) => ({ ...current, [key]: value }))
  }

  // Handle date input change
  const handleDateChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const parsed = Date.parse(e.target.value)
    if (isValid(parsed)) {
      updateField('date', new Date(parsed))
    }
  }

  const handleSubmit = () => {
    onSubmit(formData)
    onOpenChange(false)
    setFormData(initialData)  // Reset form
  }

  return (
    <AlertDialog.Root open={open} onOpenChange={onOpenChange}>
      <AlertDialog.Content maxWidth="500px">
        <AlertDialog.Title>{item ? 'Edit Item' : 'Create Item'}</AlertDialog.Title>

        <Flex direction="column" gap="3" mt="4">
          <Flex direction="column" gap="1">
            <Text size="2">Name</Text>
            <TextField.Root
              required
              value={formData.name}
              onChange={(e) => updateField('name', e.target.value)}
            />
          </Flex>

          <Flex direction="column" gap="1">
            <Text size="2">Date</Text>
            <TextField.Root
              type="date"
              required
              value={format(formData.date, 'yyyy-MM-dd')}
              onChange={handleDateChange}
            />
          </Flex>
        </Flex>

        <Flex justify="end" gap="2" mt="4">
          <AlertDialog.Cancel>
            <Button variant="soft" color="gray">
              Cancel
            </Button>
          </AlertDialog.Cancel>
          <AlertDialog.Action>
            <Button onClick={handleSubmit}>Submit</Button>
          </AlertDialog.Action>
        </Flex>
      </AlertDialog.Content>
    </AlertDialog.Root>
  )
}

export default MyDialog
```

### Pattern B: React Hook Form (Complex Forms)

Use `react-hook-form` for complex forms with validation:

```typescript
// src/pages/MyFeature/MyDialog.tsx
import { Button, Dialog, Flex, TextField } from '@radix-ui/themes'
import { format } from 'date-fns'
import { FC, ReactNode, useEffect, useMemo } from 'react'
import { useForm } from 'react-hook-form'
import FormField from '../../components/common/forms/FormField'

export interface MyPayload {
  name: string
  description: string
  date: Date
}

interface MyDialogProps {
  item?: MyResource  // Undefined for create, populated for edit
  open: boolean
  onOpenChange: (open: boolean) => void
  onSubmit: (payload: MyPayload) => Promise<void>
  children: ReactNode  // Trigger button
}

type FormValues = {
  name: string
  description: string
  date: string
}

const MyDialog: FC<MyDialogProps> = ({ item, open, onOpenChange, onSubmit, children }) => {
  // Set default values based on whether editing or creating
  const defaults: FormValues = useMemo(
    () => ({
      name: item?.name ?? '',
      description: item?.description ?? '',
      date: item?.date ? format(item.date, 'yyyy-MM-dd') : format(new Date(), 'yyyy-MM-dd'),
    }),
    [item]
  )

  const form = useForm<FormValues>({
    defaultValues: defaults,
  })

  // Reset form when item changes or dialog opens/closes
  useEffect(() => {
    if (open) {
      form.reset(defaults)
    }
  }, [open, item, defaults, form])

  const handleSubmit = async (values: FormValues) => {
    const payload: MyPayload = {
      name: values.name,
      description: values.description,
      date: new Date(values.date),
    }
    await onSubmit(payload)
    onOpenChange(false)
    form.reset()
  }

  return (
    <Dialog.Root
      open={open}
      onOpenChange={(isOpen) => {
        onOpenChange(isOpen)
        if (!isOpen) form.reset()
      }}
    >
      <Dialog.Trigger>{children}</Dialog.Trigger>
      <Dialog.Content maxWidth="500px">
        <Dialog.Title>{item ? 'Edit Item' : 'Create Item'}</Dialog.Title>
        <Dialog.Description>
          {item ? 'Edit the details below.' : 'Enter the details for the new item.'}
        </Dialog.Description>

        <form onSubmit={form.handleSubmit(handleSubmit)}>
          <Flex direction="column" gap="3" mt="3">
            <FormField label="Name" error={form.formState.errors.name}>
              <TextField.Root
                {...form.register('name', {
                  required: 'Name is required',
                  minLength: { value: 3, message: 'Name must be at least 3 characters' },
                })}
              />
            </FormField>

            <FormField label="Description" error={form.formState.errors.description}>
              <TextField.Root {...form.register('description', { required: 'Required' })} />
            </FormField>

            <FormField label="Date" error={form.formState.errors.date}>
              <TextField.Root
                type="date"
                {...form.register('date', { required: 'Date is required' })}
              />
            </FormField>

            <Flex justify="end" gap="3" mt="2">
              <Dialog.Close>
                <Button variant="soft" color="gray" type="button">
                  Close
                </Button>
              </Dialog.Close>
              <Button type="submit" loading={form.formState.isSubmitting}>
                {item ? 'Update' : 'Create'}
              </Button>
            </Flex>
          </Flex>
        </form>
      </Dialog.Content>
    </Dialog.Root>
  )
}

export default MyDialog
```

### Key Patterns

**Controlled State:**
- Use `useState` for form data
- Use `useEffect` to populate form when `item` prop changes
- Reset form on close
- Simple and direct for basic forms

**React Hook Form:**
- Use `useForm` with `defaultValues`
- Use `useMemo` for default values to avoid recreating on every render
- Use `useEffect` to reset form when dialog opens or item changes
- Built-in validation with `register()`
- Loading state with `isSubmitting`
- Better for complex forms with validation

---

## 3. Page Component Integration

The page component orchestrates the hook and dialog:

```typescript
// src/pages/MyFeature/index.tsx
import { useState } from 'react'
import { Button } from '@radix-ui/themes'
import LoadingBanner from '../../components/common/LoadingBanner'
import MessageBanner from '../../components/common/MessageBanner'
import PageContainer from '../../components/common/layout/PageContainer'
import PageHeader from '../../components/common/layout/PageHeader'
import { useMyResource } from './hooks/useMyResource'
import MyDialog from './MyDialog'
import MyTable from './MyTable'

const MyFeaturePage = () => {
  const { items, isLoaded, actions } = useMyResource()

  // Dialog state
  const [dialogOpen, setDialogOpen] = useState(false)
  const [selectedItem, setSelectedItem] = useState<MyResource | undefined>()

  // Open dialog for creating new item
  function handleCreate() {
    setSelectedItem(undefined)
    setDialogOpen(true)
  }

  // Open dialog for editing existing item
  function handleEdit(id: number) {
    setSelectedItem(items.find((item) => item.id === id))
    setDialogOpen(true)
  }

  // Handle form submission (create or update)
  async function handleSubmit(payload: MyPayload) {
    if (selectedItem) {
      // Edit mode - PATCH request
      await actions.update(selectedItem.id, payload)
    } else {
      // Create mode - POST request
      await actions.create(payload)
    }
    setDialogOpen(false)
    setSelectedItem(undefined)
  }

  // Loading state
  if (!isLoaded) return <LoadingBanner />

  return (
    <PageContainer>
      <PageHeader title="My Feature" />

      <Button onClick={handleCreate}>Create New</Button>

      {items.length > 0 ? (
        <MyTable
          data={items}
          onEdit={handleEdit}
          onDelete={actions.delete}
        />
      ) : (
        <MessageBanner>No items to display yet.</MessageBanner>
      )}

      <MyDialog
        item={selectedItem}
        open={dialogOpen}
        onOpenChange={setDialogOpen}
        onSubmit={handleSubmit}
      />
    </PageContainer>
  )
}

export default MyFeaturePage
```

### Key Patterns

- **Shared dialog for create/edit** - Use `selectedItem === undefined` to determine mode
- **Handle both operations** - Single `handleSubmit` function branches based on `selectedItem`
- **Clear state on close** - Reset `selectedItem` after submission
- **Loading states** - Show `LoadingBanner` while fetching
- **Empty states** - Show `MessageBanner` when no data

---

## 4. Complete Simple Example

Here's a minimal working example of the entire pattern:

### Step 1: Define the data model

```typescript
// src/types/schemas/note.ts
import { Expose, Type } from 'class-transformer'

export class Note {
  @Expose()
  id: number

  @Expose()
  title: string

  @Expose()
  content: string

  @Expose({ name: 'created_at' })
  @Type(() => Date)
  createdAt: Date
}
```

### Step 2: Add API endpoint

```typescript
// src/constants/endpoints.ts
export const endpoints = {
  // ... other endpoints
  notes: '/api/notes',
  note: (id: number) => `/api/notes/${id}`,
}
```

### Step 3: Create the custom hook

```typescript
// src/pages/Notes/hooks/useNotes.ts
import { plainToInstance } from 'class-transformer'
import { useContext, useEffect, useState } from 'react'
import { endpoints } from '../../../constants/endpoints'
import { AxiosContext } from '../../../contextManagers/axios.context'
import { useToast } from '../../../contextManagers/toast.context'
import { useErrorMessage } from '../../../hooks/useErrorMessage'
import { Note } from '../../../types/schemas/note'
import { objectKeysToSnakeCase } from '../../../utils/misc'

export interface NotePayload {
  title: string
  content: string
}

export const useNotes = () => {
  const axiosInstance = useContext(AxiosContext)
  const displayError = useErrorMessage()
  const { addToast } = useToast()

  const [notes, setNotes] = useState<Note[]>([])
  const [isLoaded, setIsLoaded] = useState(false)

  // GET all notes
  useEffect(() => {
    axiosInstance
      .get(endpoints.notes)
      .then(({ data }) => {
        setNotes(data.map((item: any) => plainToInstance(Note, item)))
      })
      .catch(displayError('Failed to fetch notes'))
      .finally(() => setIsLoaded(true))
  }, [axiosInstance, displayError])

  // POST - Create note
  function createNote(payload: NotePayload) {
    return axiosInstance
      .post(endpoints.notes, objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        const newNote = plainToInstance(Note, data)
        setNotes((prev) => [...prev, newNote])
        addToast({ variant: 'success', title: 'Note created!' })
      })
      .catch(displayError('Failed to create note'))
  }

  // PATCH - Update note
  function updateNote(id: number, payload: NotePayload) {
    return axiosInstance
      .patch(endpoints.note(id), objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        const updated = plainToInstance(Note, data)
        setNotes((prev) => prev.map((n) => (n.id === id ? updated : n)))
        addToast({ variant: 'success', title: 'Note updated!' })
      })
      .catch(displayError('Failed to update note'))
  }

  // DELETE - Remove note
  function deleteNote(id: number) {
    return axiosInstance
      .delete(endpoints.note(id))
      .then(() => {
        setNotes((prev) => prev.filter((n) => n.id !== id))
        addToast({ variant: 'success', title: 'Note deleted!' })
      })
      .catch(displayError('Failed to delete note'))
  }

  return {
    notes,
    isLoaded,
    actions: {
      create: createNote,
      update: updateNote,
      delete: deleteNote,
    },
  }
}
```

### Step 4: Create the dialog component

```typescript
// src/pages/Notes/NoteDialog.tsx
import { AlertDialog, Button, Flex, Text, TextField } from '@radix-ui/themes'
import { FC, useEffect, useState } from 'react'
import { Note } from '../../types/schemas/note'

export interface NotePayload {
  title: string
  content: string
}

interface NoteDialogProps {
  note?: Note
  open: boolean
  onOpenChange: (open: boolean) => void
  onSubmit: (payload: NotePayload) => void
}

const NoteDialog: FC<NoteDialogProps> = ({ note, open, onOpenChange, onSubmit }) => {
  const initialData: NotePayload = {
    title: '',
    content: '',
  }

  const [formData, setFormData] = useState<NotePayload>(initialData)

  // Populate form when editing
  useEffect(() => {
    if (note) {
      setFormData({
        title: note.title,
        content: note.content,
      })
    } else {
      setFormData(initialData)
    }
  }, [note])

  const updateField = (key: keyof NotePayload, value: string) => {
    setFormData((current) => ({ ...current, [key]: value }))
  }

  const handleSubmit = () => {
    onSubmit(formData)
    onOpenChange(false)
    setFormData(initialData)
  }

  return (
    <AlertDialog.Root open={open} onOpenChange={onOpenChange}>
      <AlertDialog.Content maxWidth="500px">
        <AlertDialog.Title>{note ? 'Edit Note' : 'Create Note'}</AlertDialog.Title>

        <Flex direction="column" gap="3" mt="4">
          <Flex direction="column" gap="1">
            <Text size="2">Title</Text>
            <TextField.Root
              required
              value={formData.title}
              onChange={(e) => updateField('title', e.target.value)}
            />
          </Flex>

          <Flex direction="column" gap="1">
            <Text size="2">Content</Text>
            <TextField.Root
              required
              value={formData.content}
              onChange={(e) => updateField('content', e.target.value)}
            />
          </Flex>
        </Flex>

        <Flex justify="end" gap="2" mt="4">
          <AlertDialog.Cancel>
            <Button variant="soft" color="gray">
              Cancel
            </Button>
          </AlertDialog.Cancel>
          <AlertDialog.Action>
            <Button onClick={handleSubmit}>Submit</Button>
          </AlertDialog.Action>
        </Flex>
      </AlertDialog.Content>
    </AlertDialog.Root>
  )
}

export default NoteDialog
```

### Step 5: Create the page component

```typescript
// src/pages/Notes/index.tsx
import { Button, Card, Flex, Text } from '@radix-ui/themes'
import { useState } from 'react'
import LoadingBanner from '../../components/common/LoadingBanner'
import MessageBanner from '../../components/common/MessageBanner'
import PageContainer from '../../components/common/layout/PageContainer'
import PageHeader from '../../components/common/layout/PageHeader'
import { Note } from '../../types/schemas/note'
import NoteDialog, { NotePayload } from './NoteDialog'
import { useNotes } from './hooks/useNotes'

const NotesPage = () => {
  const { notes, isLoaded, actions } = useNotes()

  const [dialogOpen, setDialogOpen] = useState(false)
  const [selectedNote, setSelectedNote] = useState<Note | undefined>()

  function handleCreate() {
    setSelectedNote(undefined)
    setDialogOpen(true)
  }

  function handleEdit(note: Note) {
    setSelectedNote(note)
    setDialogOpen(true)
  }

  async function handleSubmit(payload: NotePayload) {
    if (selectedNote) {
      await actions.update(selectedNote.id, payload)
    } else {
      await actions.create(payload)
    }
    setDialogOpen(false)
    setSelectedNote(undefined)
  }

  if (!isLoaded) return <LoadingBanner />

  return (
    <PageContainer>
      <PageHeader title="My Notes" />

      <Button onClick={handleCreate}>Create Note</Button>

      {notes.length > 0 ? (
        <Flex direction="column" gap="3">
          {notes.map((note) => (
            <Card key={note.id}>
              <Flex justify="between" align="center">
                <Flex direction="column">
                  <Text weight="bold">{note.title}</Text>
                  <Text size="2" color="gray">
                    {note.content}
                  </Text>
                </Flex>
                <Flex gap="2">
                  <Button size="1" onClick={() => handleEdit(note)}>
                    Edit
                  </Button>
                  <Button size="1" color="red" onClick={() => actions.delete(note.id)}>
                    Delete
                  </Button>
                </Flex>
              </Flex>
            </Card>
          ))}
        </Flex>
      ) : (
        <MessageBanner>No notes yet. Create your first note!</MessageBanner>
      )}

      <NoteDialog
        note={selectedNote}
        open={dialogOpen}
        onOpenChange={setDialogOpen}
        onSubmit={handleSubmit}
      />
    </PageContainer>
  )
}

export default NotesPage
```

---

## Summary

This pattern ensures:

- **Consistent API communication** - All axios calls use promise chaining
- **Type safety** - TypeScript interfaces for payloads and responses
- **Reusable components** - Dialogs handle both create and edit modes
- **Proper state management** - Forms reset correctly when opening/closing
- **User feedback** - Toast notifications and error handling
- **Clean separation** - API logic in hooks, UI in components

### When to Use Each Pattern

- **Controlled State (useState)** - Simple forms with 2-5 fields, minimal validation
- **React Hook Form** - Complex forms with many fields, advanced validation, nested data

### Real Examples in Codebase

- **Controlled State**: `/src/pages/PastoralCare/PersonalTutorMeetingDialog.tsx`
- **React Hook Form**: `/src/pages/Module/Materials/StaffView/LinkResourceDialog.tsx`
- **Complete Integration**: `/src/pages/ReasonableAdjustments/`
