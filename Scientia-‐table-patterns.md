# Table Display Patterns from API GET Requests

## Architecture Overview

The codebase uses **TanStack Table** (React Table v8) with **Radix UI** components following a three-layer architecture:

1. **Custom Hook** - Handles data fetching and CRUD operations
2. **Table Component** - Defines columns and table configuration
3. **Page Component** - Orchestrates the hook and table with loading states

---

## 1. Custom Hook Pattern (Data Fetching Layer)

Custom hooks handle API communication using **promise-based axios calls** (not async/await):

```typescript
// src/hooks/useMyResource.ts
export const useMyResource = (year: string) => {
  const axiosInstance = useContext(AxiosContext)
  const displayError = useErrorMessage()
  const { addToast } = useToast()

  const [data, setData] = useState<MyType[]>([])
  const [isLoaded, setIsLoaded] = useState(false)

  // GET - Fetch data on mount
  useEffect(() => {
    axiosInstance
      .get(endpoints.myResource(year))
      .then(({ data }) => {
        setData(mapPlainToInstance(MyType, data))
      })
      .catch(displayError('Failed to fetch resource'))
      .finally(() => setIsLoaded(true))
  }, [axiosInstance, displayError, year])

  // POST - Create new item
  function createItem(payload: MyPayload) {
    return axiosInstance
      .post(endpoints.myResource(year), objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        setData((prev) => [...prev, plainToInstance(MyType, data)])
        addToast({ variant: 'success', title: 'Item created!' })
      })
      .catch(displayError('Failed to create item'))
  }

  // DELETE - Remove item
  function deleteItem(id: number) {
    return axiosInstance
      .delete(endpoints.myResourceItem(year, id))
      .then(() => {
        setData((prev) => prev.filter((item) => item.id !== id))
        addToast({ variant: 'success', title: 'Item deleted' })
      })
      .catch(displayError('Failed to delete item'))
  }

  // PATCH - Update item
  function updateItem(id: number, payload: MyPayload) {
    return axiosInstance
      .patch(endpoints.myResourceItem(year, id), objectKeysToSnakeCase(payload))
      .then(({ data }) => {
        setData((prev) => [
          ...prev.filter((item) => item.id !== id),
          plainToInstance(MyType, data)
        ])
        addToast({ variant: 'success', title: 'Item updated' })
      })
      .catch(displayError('Failed to update item'))
  }

  return {
    data,
    isLoaded,
    actions: {
      create: createItem,
      delete: deleteItem,
      update: updateItem,
    },
  }
}
```

### Key Patterns

- Use **promise chaining** (`.then()/.catch()/.finally()`) instead of async/await
- Always include `.finally()` to set loading state
- Use `plainToInstance()` from `class-transformer` for type safety
- Use `objectKeysToSnakeCase()` for payloads (API expects snake_case)
- Group CRUD operations under `actions` object
- Show toast notifications on successful mutations
- Use `displayError()` for consistent error handling

---

## 2. Table Component Pattern

Table components define columns and handle table state:

```typescript
// src/pages/MyFeature/MyTable.tsx
import {
  SortingState,
  ColumnFiltersState,
  createColumnHelper,
  getCoreRowModel,
  getSortedRowModel,
  getFilteredRowModel,
  useReactTable,
} from '@tanstack/react-table'
import { useMemo, useState } from 'react'
import Table, { plainColumn, datetimeColumn, linkColumn } from '../../components/Table/Table'

type Row = {
  id: number
  name: string
  date: Date
  status: string
}

interface MyTableProps {
  data: MyType[]
  actions: MyActions
}

const MyTable: FC<MyTableProps> = ({ data, actions }) => {
  const columnHelper = createColumnHelper<Row>()

  // Define columns with type-safe accessors
  const columns = useMemo(
    () => [
      columnHelper.accessor(
        (row) => row.name,
        plainColumn<Row>('Name', {
          enableColumnFilter: true,  // Enable text filtering
        })
      ),
      columnHelper.accessor(
        (row) => row.date,
        datetimeColumn<Row>('Date', {
          dateFormat: 'dd/MM/yyyy',  // Custom date format
        })
      ),
      columnHelper.accessor(
        (row) => row.status,
        plainColumn<Row>('Status', {
          enableColumnFilter: true,
          filterConfig: {
            type: 'select',  // Dropdown filter
            options: ['Active', 'Inactive'],
          },
        })
      ),
      columnHelper.accessor((row) => row, {
        id: 'actions',
        header: 'Actions',
        cell: (info) => (
          <Flex gap="1">
            <EditIconButton onEdit={() => actions.edit(info.getValue().id)} />
            <DeleteIconButton onDelete={() => actions.delete(info.getValue().id)} />
          </Flex>
        ),
        enableSorting: false,  // Disable sorting for action column
      }),
    ],
    [columnHelper, actions]
  )

  // Transform data if needed (join with other datasets, etc.)
  const tableData = useMemo(() => {
    return data.map((item) => ({
      id: item.id,
      name: item.name,
      date: item.date,
      status: item.status,
    }))
  }, [data])

  // Table state management
  const [sorting, setSorting] = useState<SortingState>([])
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([])

  const table = useReactTable({
    data: tableData,
    columns,
    state: {
      sorting,
      columnFilters,
    },
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
  })

  return <Table table={table} />
}

export default MyTable
```

### Column Helper Functions

- `plainColumn<Row>()` - Simple text/number display
- `datetimeColumn<Row>()` - Date formatting with `date-fns`
- `linkColumn<Row>()` - Clickable links
- Custom cell renderers for complex content (badges, buttons, etc.)

### Column Options

- `enableColumnFilter: true` - Enable filtering for the column
- `filterConfig.type` - Filter type: `'text'`, `'select'`, `'date'`
- `enableSorting` - Control sorting (enabled by default)
- `dateFormat` - Custom date format string

---

## 3. Page Component Integration

Page components orchestrate the hook and table with loading/error states:

```typescript
// src/pages/MyFeature/index.tsx
import { useState } from 'react'
import { useParams } from 'react-router-dom'
import LoadingBanner from '../../components/common/LoadingBanner'
import MessageBanner from '../../components/common/MessageBanner'
import PageContainer from '../../components/common/layout/PageContainer'
import PageHeader from '../../components/common/layout/PageHeader'
import { useMyResource } from './hooks/useMyResource'
import MyTable from './MyTable'
import MyDialog from './MyDialog'

const MyFeaturePage = () => {
  const { year } = useParams()
  const { data, isLoaded, actions } = useMyResource(year!)

  // Dialog state for create/edit
  const [dialogOpen, setDialogOpen] = useState(false)
  const [selectedItem, setSelectedItem] = useState<MyType | undefined>()

  function handleEdit(id: number) {
    setSelectedItem(data.find((item) => item.id === id))
    setDialogOpen(true)
  }

  async function handleSubmit(payload: MyPayload) {
    if (selectedItem) {
      await actions.update(selectedItem.id, payload)
    } else {
      await actions.create(payload)
    }
    setDialogOpen(false)
    setSelectedItem(undefined)
  }

  // Loading state
  if (!isLoaded) return <LoadingBanner />

  // Empty state
  if (data.length === 0) {
    return <MessageBanner>No data to display yet.</MessageBanner>
  }

  return (
    <PageContainer>
      <PageHeader title="My Feature" />
      <Button onClick={() => setDialogOpen(true)}>Add New</Button>

      <MyTable
        data={data}
        actions={{
          edit: handleEdit,
          delete: actions.delete,
        }}
      />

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

- Check `isLoaded` before rendering table
- Show `<LoadingBanner />` while fetching
- Show `<MessageBanner>` for empty states
- Handle create/edit with shared dialog component
- Pass action handlers to table via props

---

## 4. Data Transformation Patterns

### Joining Multiple Data Sources

```typescript
const tableData = useMemo(() => {
  const studentLookup = keyBy(students, 'cid')
  return profiles.map((profile) => {
    const student = studentLookup[profile.cid]
    return {
      ...profile,
      login: student?.login,
      name: student?.fullName,
    }
  })
}, [profiles, students])
```

### Filtering and Flattening

```typescript
const tableData = useMemo(() => {
  return exercises
    .filter((e) => e.extensions.length > 0)
    .flatMap((e) =>
      e.extensions.map((ext) => ({
        exercise: e.number,
        student: ext.studentUsername,
        deadline: ext.revisedDeadline,
      }))
    )
}, [exercises])
```

---

## 5. Common Utilities

### Class Transformer

```typescript
import { plainToInstance } from 'class-transformer'

// Single object
const item = plainToInstance(MyClass, data, { excludeExtraneousValues: true })

// Array of objects
const items = data.map((item) =>
  plainToInstance(MyClass, item, { excludeExtraneousValues: true })
)

// Or use helper
const items = mapPlainToInstance(MyClass, data)
```

### Payload Transformation

```typescript
import { objectKeysToSnakeCase } from '../../utils/misc'

const payload = objectKeysToSnakeCase({
  firstName: 'John',
  lastName: 'Doe',
})
// Result: { first_name: 'John', last_name: 'Doe' }
```

---

## 6. Complete Example References

See these files for working examples:

- **Hook**: `/src/pages/PastoralCare/hooks/useOwnPersonalTutoringMeetings.ts`
- **Table**: `/src/pages/PastoralCare/PersonalTutorMeetingsTable.tsx`
- **Page**: `/src/pages/PastoralCare/index.tsx`
- **Base Table Component**: `/src/components/Table/Table.tsx`

Other examples:
- `/src/pages/ReasonableAdjustments/AccessibilityProfilesTable.tsx` - Table with filtering
- `/src/pages/SeniorTutor/DeadlineExtensionsDashboard/DeadlineExtensionsTable.tsx` - Data joining

---

## Summary

This pattern ensures:

- Consistent error handling across the application
- Type-safe data transformations
- Reusable column definitions
- Proper loading and empty states
- Clean separation of concerns between data fetching, presentation, and orchestration
