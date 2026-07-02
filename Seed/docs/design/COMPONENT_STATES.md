# Component States

Every UI component must handle ALL states below. A component that only handles "happy path" is not complete.

## The 6 Essential States

### 1. Loading
**What user sees:** Skeleton/spinner/shimmer in the content area
**When:** Data is being fetched, processing is happening
**Implementation:**
```tsx
if (status === 'loading') return <Skeleton width={200} height={40} />
```
**Never:** Show partial data while loading, block the entire page with one big spinner

### 2. Empty
**What user sees:** Informational message + call-to-action
**When:** Data fetched successfully but array is empty, or no results matched filters
**Implementation:** 
```tsx
if (data.length === 0) return <EmptyState icon={search} title="No trains found" action={<Button>Try different date</Button>} />
```
**Never:** Show a table with 0 rows and no message, show "undefined" or "[object Object]"

### 3. Success (Default)
**What user sees:** Normal data/content rendered
**When:** Everything worked

### 4. Error
**What user sees:** Friendly error message + retry/alternative action
**When:** Network failure, server error, permission denied
**Implementation:**
```tsx
if (status === 'error') return <ErrorState message="Could not load trains. Check your connection." onRetry={refetch} />
```
**Never:** Show raw error to user, show stack trace, show technical jargon

### 5. Edge Case
**What user sees:** Tailored message for boundary condition
**When:** 
- Very long text (truncate with "Show more")
- Very large lists (paginate or virtualize)
- Very long names/dates
- Special characters in input
- Rapid double-click on submit
**Implementation:**
```tsx
// Truncate long text
const displayName = name.length > 50 ? name.slice(0, 47) + '...' : name
// Debounce rapid clicks
const handleSubmit = useDebouncedCallback(onSubmit, 300)
```

### 6. Partial / Offline
**What user sees:** Stale data + offline indicator
**When:** App has cached data but no network connection
**Implementation:**
```tsx
if (!navigator.onLine) return <OfflineBanner /> // above cached content
```

---

## Pattern: Status Machine

```tsx
type ScreenState = 'loading' | 'empty' | 'success' | 'error'

function TrainList() {
  const [state, setState] = useState<ScreenState>('loading')
  const [data, setData] = useState<Train[]>([])

  useEffect(() => {
    loadTrains()
      .then(result => {
        if (result.length === 0) setState('empty')
        else { setData(result); setState('success') }
      })
      .catch(() => setState('error'))
  }, [])

  switch (state) {
    case 'loading': return <SkeletonList />
    case 'empty':   return <EmptyTrainList />
    case 'error':   return <ErrorRetry onRetry={() => setState('loading')} />
    case 'success': return <TrainCards data={data} />
  }
}
```

---

## State Inventory Checklist

For every screen/component, mark which states are handled:

| State | Handled? | Notes |
|-------|----------|-------|
| Loading | ☐ | Skeleton or spinner? |
| Empty | ☐ | What message + CTA? |
| Error | ☐ | What message + retry? |
| Edge: long text | ☐ | Truncation strategy |
| Edge: double tap | ☐ | Debounce? |
| Edge: offline | ☐ | Cached data? |
| Transition | ☐ | Between states animation? |
