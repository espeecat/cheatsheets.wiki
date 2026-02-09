# NextJS Exams System - API Integration Cheatsheet

## Architecture Overview
- **HTTP Client**: Axios with interceptors (camelCase/snake_case conversion)
- **Auth**: NextAuth → Identity Service → `x-proxied-user` header
- **Pattern**: Server Actions (`'use server'`) → Axios → REST API
- **State**: Immer for immutable updates
- **Forms**: React Hook Form

---

## GET Requests

### Server-Side Fetching (Server Actions)

#### Simple GET
```typescript
// src/lib/serverActions/modules.ts
export async function getModules(year: string, registryCode?: string[]): Promise<Module[]> {
  const { login } = await retrieveIdentity()
  return axiosInstance.get(ExamsApi.modules, {
    params: { year, registryCode },
    headers: { 'x-proxied-user': login }
  })
}
```

#### GET with Multiple Query Params
```typescript
// src/lib/serverActions/progressions.ts
export async function getProgressions(year: string, examClasses?: string[], cids?: string[]) {
  const { login } = await retrieveIdentity()
  const params: Record<string, string[]> = {}
  if (examClasses) params.exam_class = examClasses
  if (cids) params.cid = cids

  return axiosInstance.get(ExamsApi.progressions(year), {
    headers: { 'x-proxied-user': login },
    params
  })
}
```

#### Server Component (Parallel Fetching)
```typescript
// src/app/[year]/cohorts/[cohort]/page.tsx
export default async function CohortMarksPage({ params }) {
  const { year, cohort } = await params

  // Multiple parallel server-side fetches
  const cohortOverview = await getCohortOverview(year, cohort)
  const modules = await getModules(year, moduleCodes)
  const yearTotals = await getYearTotals(year, cohort, cids)

  // Pass to client component
  return <ClientComponent data={cohortOverview} modules={modules} />
}
```

---

## POST Requests

### Simple POST
```typescript
// src/lib/serverActions/exams.ts
export async function signExam(examId: number, markerId: number): Promise<Signature> {
  const { login } = await retrieveIdentity()
  return axiosInstance.post(
    ExamsApi.signature(examId, markerId),
    {},  // Empty body
    { headers: { 'x-proxied-user': login } }
  )
}
```

### POST with Object Body
```typescript
// src/lib/serverActions/modules.ts
export async function postPenalty(moduleId: number, penalty: PenaltyWrite) {
  const { login } = await retrieveIdentity()
  return axiosInstance.post(
    ExamsApi.penalties(moduleId),
    penalty,  // { cid: string, comment: string, value: number, scope: string }
    { headers: { 'x-proxied-user': login } }
  )
}
```

### POST with Array Body
```typescript
// src/lib/serverActions/absentees.ts
export async function postAbsentees(examId: number, cids: string[]): Promise<Absentee[]> {
  const { login } = await retrieveIdentity()
  return axiosInstance.post(
    ExamsApi.absentees(examId),
    cids,  // ["cid123", "cid456"]
    { headers: { 'x-proxied-user': login } }
  )
}
```

### Bulk POST (Parallel)
```typescript
// src/lib/serverActions/modules.ts
export async function postMitigatingCircumstancesOverModules(
  records: PostModuleMitigatingCircumstances[]
) {
  const { login } = await retrieveIdentity()
  const promises = records.map((record) =>
    axiosInstance.post(
      ExamsApi.mitigatingCircumstances(record.moduleId),
      record.studentCids,
      addContentHeaders(login)
    )
  )
  await Promise.all(promises)
}
```

### Client-Side POST via Hook
```typescript
// src/components/pages/AbsenteesManagementPage/hooks.ts
async function submitAbsentees(absentees: Record<string, string[]>) {
  await Promise.all(
    Object.entries(absentees).map(async ([code, cids]) => {
      const newAbsentees = await postAbsentees(exam.id, cids)
      // Update local state with Immer
      updateExams((draft) => {
        const targetExam = draft.find((e) => e.id === exam.id)
        if (targetExam) targetExam.absentees.push(...newAbsentees)
      })
    })
  )
}
```

---

## PATCH Requests

### PATCH with Array
```typescript
// src/lib/serverActions/exams.ts
export async function patchExamQuestionMarks(
  examId: number,
  data: ExamQuestionMarkWrite[]  // [{ cid, question, mark }]
): Promise<ExamQuestionMark[]> {
  const { login } = await retrieveIdentity()
  return axiosInstance.patch(
    ExamsApi.examQuestionMarks(examId),
    data,
    { headers: { 'x-proxied-user': login } }
  )
}
```

### PATCH Single Resource
```typescript
// src/lib/serverActions/modules.ts
export async function patchCandidateOutcome(
  moduleId: number,
  candidateOutcomeId: number,
  value: string
): Promise<CandidateOutcome> {
  const { login } = await retrieveIdentity()
  return axiosInstance.patch(
    ExamsApi.candidateOutcome(moduleId, candidateOutcomeId),
    { value },
    { headers: { 'x-proxied-user': login } }
  )
}
```

### PATCH with Complex Object
```typescript
// src/lib/serverActions/exams.ts
export async function patchIndividualExam(
  examId: number,
  examPatch: ExamPatch,  // { numberOfQuestions?, date?, etc }
  username: string
): Promise<Exam> {
  return axiosInstance.patch(
    ExamsApi.individualExam(examId),
    examPatch,
    addContentHeaders(username)
  )
}
```

---

## DELETE Requests

### Simple DELETE
```typescript
// src/lib/serverActions/absentees.ts
export async function deleteAbsentee(examId: number, absenteeId: number) {
  const { login } = await retrieveIdentity()
  await axiosInstance.delete(
    ExamsApi.absenteesById(examId, absenteeId),
    { headers: { 'x-proxied-user': login } }
  )
}
```

### DELETE with Response
```typescript
// src/lib/serverActions/exams.ts
export async function deleteScalingConfiguration(examId: number) {
  const { login } = await retrieveIdentity()
  return axiosInstance.delete(
    ExamsApi.scaling(examId),
    { headers: { 'x-proxied-user': login } }
  )
}
```

---

## Client-Side Form Patterns

### React Hook Form → Server Action
```typescript
// src/components/pages/ExamMarksheetPage/table/MarksheetTable.tsx
const { register, handleSubmit, formState: { isDirty } } = useForm({
  defaultValues: existingMarks
})

const onSubmit = async (formData: FieldValues) => {
  const changedMarks = Object.entries(formData).map(([k, v]) => ({
    cid: extractCid(k),
    question: extractQuestion(k),
    mark: v
  }))

  await patchExamQuestionMarks(exam.id, changedMarks)  // Server action
}

return (
  <form onSubmit={handleSubmit(onSubmit)}>
    <input {...register(`${cid}-${question}`)} />
    <button type="submit" disabled={!isDirty}>Save</button>
  </form>
)
```

### Form with Validation
```typescript
// src/components/admin/ExamConfiguration.tsx
const { register, handleSubmit, formState: { errors } } = useForm({
  defaultValues: { numberOfQuestions: exam.numberOfQuestions }
})

function onSubmit(data: FieldValues) {
  patchIndividualExam(exam.id, data, login).then((response) => {
    setExam((current) => ({ ...current, ...response }))
  })
}

return (
  <form>
    <input {...register('numberOfQuestions', { required: 'Required' })} />
    {errors.numberOfQuestions && <span>{errors.numberOfQuestions.message}</span>}
    <button onClick={handleSubmit(onSubmit)}>Save</button>
  </form>
)
```

### Form with RadioGroup Controller
```typescript
// src/components/pages/ModulePage/components/penalising/PenaltyPopover.tsx
const { register, handleSubmit, control, formState: { isValid } } = useForm({
  mode: 'onChange',
  defaultValues: { scope: PenaltyScope.MODULE }
})

async function onPenalty(data: PenaltyFormData) {
  await addPenalty({ ...data, cid: row.cid })
}

return (
  <form onSubmit={handleSubmit(onPenalty)}>
    <Controller
      name="scope"
      control={control}
      render={({ field }) => (
        <RadioGroup.Root value={field.value} onValueChange={field.onChange}>
          <RadioGroup.Item value="MODULE">Module</RadioGroup.Item>
          <RadioGroup.Item value="EXAM">Exam</RadioGroup.Item>
        </RadioGroup.Root>
      )}
    />
    <input {...register('penaltyPercentage', { required: true })} />
    <button type="submit" disabled={!isValid}>Apply</button>
  </form>
)
```

---

## File Upload Pattern

### CSV Upload with Validation
```typescript
// src/components/pages/ExternalModuleResultsPage/ExternalModuleResultsCsvUpload.tsx
async function handleExternalResultsUpload(file: File) {
  const fileContent = await file.text()
  const parsedResults = await parseExternalModuleResultsCsv(fileContent)

  if (!parsedResults.ok) {
    setUploadResult(failedUpload(parsedResults.error))
    return
  }

  const results = deserializeResults(parsedResults.data, moduleCodesToIds)
  const validation = validateExternalResultsUpload(results, modules)

  if (!validation.ok) {
    setUploadResult(validation)
    return
  }

  await postExternalResultsOverModules(results)  // Bulk POST
  setUploadResult(successfulUpload(`Added all results`))
}

// With Dropzone
const { getRootProps, getInputProps } = useDropzone({
  onDrop: (files) => setFile(files[0]),
  maxFiles: 1,
  accept: { 'text/csv': [] }
})

return (
  <div {...getRootProps()}>
    <input {...getInputProps()} />
    <button onClick={() => handleExternalResultsUpload(file!)}>Upload</button>
  </div>
)
```

---

## State Management with Immer

### Custom Hook Pattern
```typescript
// src/components/pages/ModulePage/hooks.ts
export default function useModule(initialModule: Module) {
  const [module, setModule] = useState<Module>(initialModule)

  function updateModule(updater: (draft: Module) => void) {
    setModule((current) => produce(current, updater))
  }

  async function addPenalty(penalty: PenaltyWrite) {
    const newPenalty = await postPenalty(module.id, penalty)

    // Immutable update with Immer
    updateModule((draft) => {
      draft.penalties.push(newPenalty)
      const outcome = draft.candidateOutcomes.find(o => o.cid === penalty.cid)
      if (outcome) outcome.value = newPenalty.candidateOutcome.value
    })
  }

  async function removePenalty(penaltyId: number) {
    await deletePenalty(module.id, penaltyId)

    updateModule((draft) => {
      draft.penalties = draft.penalties.filter(p => p.id !== penaltyId)
    })
  }

  return { module, actions: { addPenalty, removePenalty } }
}
```

---

## Key Files

| File | Purpose |
|------|---------|
| `src/lib/axios.ts` | Axios instance with interceptors |
| `src/lib/endpoints.ts` | API endpoint definitions |
| `src/lib/access.ts` | Authentication helpers |
| `src/lib/utils/headers.ts` | Common header utilities |
| `src/lib/serverActions/*` | All server actions organized by domain |

---

## Common Patterns Summary

1. **Server-Side**: Server Actions → `retrieveIdentity()` → Axios + `x-proxied-user` header
2. **Client-Side**: React Hook Form → `onSubmit` → Server Action → Immer state update
3. **Bulk Operations**: `Promise.all()` with mapped server actions
4. **Authentication**: NextAuth session → Identity service → Proxied header
5. **Forms**: `react-hook-form` + validation + `Controller` for complex inputs
6. **State**: Immer's `produce()` for immutable updates
7. **File Uploads**: Dropzone → Parse/Validate → Bulk POST server action

---

## API Configuration

### Axios Instance
**File**: `src/lib/axios.ts`

- Automatic camelCase/snake_case conversion
- 60-second timeout
- Basic auth from environment variables
- Custom error handling with detailed logging

### Environment Variables
```bash
EXAMS_API_URL=http://localhost:8000
ABC_API_URL=http://localhost:8001
API_ROLE_USERNAME=adumble
API_ROLE_PASSWORD=pass
```

### Endpoint Structure
```typescript
// src/lib/endpoints.ts
export const ExamsApi = {
  modules: `${EXAMS_API_URL}/modules`,
  exams: `${EXAMS_API_URL}/exams`,
  penalties: (moduleId: number) => `${EXAMS_API_URL}/modules/${moduleId}/penalties`,
  absentees: (examId: number) => `${EXAMS_API_URL}/exams/${examId}/absentees`,
  // ... more endpoints
}
```

---

## Data Flow Diagram

```
┌─────────────────┐
│  Server         │
│  Component      │ ──── Server Action ────┐
└─────────────────┘                        │
                                           ▼
┌─────────────────┐                  ┌──────────────┐
│  Client         │                  │ Axios Client │
│  Component      │ ── Form Submit ─▶│ + Auth       │ ──▶ REST API
│  (with state)   │                  └──────────────┘
└─────────────────┘                        │
       ▲                                   │
       │                                   ▼
       └─────── Immer State Update ────────┘
```

---

## Dependencies

- **axios** ^1.13.2 - HTTP client with interceptors
- **react-hook-form** ^7.66.0 - Form state management
- **immer** ^10.2.0 - Immutable state updates
- **papaparse** ^5.5.3 - CSV parsing
- **react-dropzone** ^14.3.8 - File upload handling
- **next-auth** ^5.0.0-beta.25 - Authentication
- **@radix-ui/themes** ^3.2.1 - UI components
