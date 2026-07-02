# Blueprint: Web App

## Suggested Stack
- **Frontend:** Next.js 14+ (App Router) + TypeScript + Tailwind CSS
- **Backend:** Next.js API routes OR separate FastAPI
- **DB:** PostgreSQL
- **Auth:** NextAuth.js / JWT
- **State:** React Query (server state) + Zustand (client state)
- **UI Library:** shadcn/ui or custom from DESIGN_SYSTEM.md

## Detailed Folder Structure

```
app/
  src/
    app/                          # Next.js App Router pages
      (public)/
        page.tsx                  # Landing page
        search/
          page.tsx                # Search form
          results/
            page.tsx              # Search results
        trains/
          [id]/
            page.tsx              # Train detail
      (authenticated)/
        (tabs)/
          tickets/
            page.tsx              # Tickets list
            [id]/
              page.tsx            # Ticket detail
          profile/
            page.tsx              # Profile
            settings/
              page.tsx            # Settings
        booking/
          [trainId]/
            page.tsx              # Booking flow
          confirmation/
            [id]/
              page.tsx            # Confirmation
      api/                        # API routes (if using Next.js backend)
        auth/
          [...nextauth]/
            route.ts
        trains/
          route.ts                # GET /api/trains (search)
          [id]/
            route.ts              # GET /api/trains/:id
        bookings/
          route.ts                # POST /api/bookings
          [id]/
            route.ts              # GET /api/bookings/:id
        stations/
          route.ts                # GET /api/stations?q=
      layout.tsx                  # Root layout
      providers.tsx               # Auth provider, query provider
    components/
      ui/                         # Design system components
        Button.tsx
        Input.tsx
        Card.tsx
        Modal.tsx
        Skeleton.tsx
        EmptyState.tsx
        ErrorState.tsx
        Badge.tsx
        DatePicker.tsx
        Autocomplete.tsx
        Select.tsx
        Spinner.tsx
        Toast.tsx
      layout/
        Header.tsx
        Footer.tsx
        Sidebar.tsx
        PageShell.tsx
      features/
        search/
          SearchForm.tsx
          StationAutocomplete.tsx
          TrainCard.tsx
          TrainList.tsx
          FilterBar.tsx
          ResultsMap.tsx
        tickets/
          TicketCard.tsx
          TicketList.tsx
          QRCode.tsx
        booking/
          SeatSelector.tsx
          PassengerForm.tsx
          PriceSummary.tsx
          BookingStepper.tsx
        profile/
          ProfileCard.tsx
          SettingsForm.tsx
          LoginForm.tsx
    lib/
      api/
        client.ts                 # Fetch wrapper with auth
        auth.ts                   # Login, register, refresh
        trains.ts                 # Train search API calls
        bookings.ts               # Booking API calls
        stations.ts               # Station autocomplete
      utils/
        format.ts                 # Date, price, duration
        validators.ts
        cn.ts                     # clsx + tailwind-merge
        constants.ts
    hooks/
      useTrains.ts
      useSearch.ts
      useBooking.ts
      useAuth.ts
      useStations.ts
      useTickets.ts
    stores/
      searchStore.ts
      bookingStore.ts
    types/
      train.ts
      booking.ts
      user.ts
      api.ts
    theme/
      tokens.ts                   # From DESIGN_SYSTEM.md colors/typography/spacing
```

## Route Table

| Path | Page | Auth Required |
|------|------|:---:|
| `/` | Landing / Home | No |
| `/search` | Search form | No |
| `/search/results?from=X&to=Y&date=Z` | Results | No |
| `/trains/:id` | Train detail | No |
| `/booking/:trainId` | Booking form | Yes |
| `/booking/confirmation/:id` | Confirmation | Yes |
| `/tickets` | Tickets list | Yes |
| `/tickets/:id` | Ticket detail | Yes |
| `/profile` | Profile | Yes |
| `/profile/settings` | Settings | Yes |
| `/login` | Login | No |
| `/register` | Register | No |

## Core Modules

| Module | Responsibility |
|--------|---------------|
| `auth` | Login/register, session, protected routes |
| `search` | Train search form, autocomplete, filtering |
| `booking` | Multi-step booking (seat, passenger, payment) |
| `tickets` | View/manage bookings |
| `profile` | User profile, preferences, settings |

## Component States (Per Component)

Every component in `components/ui/` must handle:

| Component | States |
|-----------|--------|
| Button | default, hover, active, disabled, loading |
| Input | default, focus, filled, error, disabled |
| Card | default, hover (if clickable), selected |
| Modal | open, close animation, keyboard trap |
| Autocomplete | typing, loading suggestions, results, no results, error |
| DatePicker | default, disabled past, selected, range |

## Data Fetching Pattern

```tsx
// hooks/useTrains.ts
import { useQuery } from '@tanstack/react-query'
import { fetchTrains } from '@/lib/api/trains'

export function useTrains(from: string, to: string, date: string) {
  return useQuery({
    queryKey: ['trains', from, to, date],
    queryFn: () => fetchTrains(from, to, date),
    enabled: !!from && !!to && !!date,  // Only fetch when all params present
    staleTime: 60_000,  // 1 min cache
  })
}

// Usage in component
function ResultsPage() {
  const { data, isLoading, isError, error, refetch } = useTrains(from, to, date)
  
  if (isLoading) return <SkeletonList />
  if (isError) return <ErrorState message={error.message} onRetry={refetch} />
  if (!data?.length) return <EmptyState title="No trains found" action={<Button>Try different date</Button>} />
  
  return <TrainList trains={data} />
}
```

## Mandatory Gates

| Gate | Check |
|------|-------|
| SSR/SSG | Pages cached where possible, dynamic where needed |
| UI States | Loading, empty, error per data-fetching screen |
| Forms | Client + server validation, error states per field |
| Performance | Bundle analyzed, lazy routes, image optimization |
| a11y | Keyboard nav, aria labels, contrast check |
| Responsive | Mobile → tablet → desktop layout tested |
| API Cache | React Query staleTime configured per resource |
