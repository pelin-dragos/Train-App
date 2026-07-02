# Blueprint: Mobile App

## Suggested Stack
- **Framework:** React Native (Expo) or Flutter
- **Backend:** FastAPI + PostgreSQL + Redis
- **Auth:** JWT + refresh token
- **State:** Zustand (RN) / Riverpod (Flutter)
- **Navigation:** React Navigation / GoRouter
- **HTTP Client:** axios / dio
- **Storage:** AsyncStorage / SharedPreferences (tokens), SQLite (offline)

## Detailed Folder Structure

```
app/
  src/
    api/
      client.ts              # Axios instance with interceptors
      endpoints/
        auth.ts              # login, register, refresh, logout
        trains.ts            # search, detail, book
        tickets.ts           # list, detail, cancel
    components/
      ui/
        Button.tsx           # Primary, Secondary, Ghost, Danger
        TextInput.tsx        # With states: default, focus, error
        Card.tsx             # List card, detail card
        Modal.tsx            # Confirmation, form modal
        BottomSheet.tsx      # Filter, options
        Skeleton.tsx         # Loading skeleton
        EmptyState.tsx       # Empty state with CTA
        ErrorState.tsx       # Error with retry
        Badge.tsx            # Status badge
        Header.tsx           # Screen header
      layout/
        Screen.tsx           # Safe area + padding wrapper
        TabBar.tsx           # Bottom tab navigation
    features/
      search/
        screens/
          SearchScreen.tsx
          ResultsScreen.tsx
          DetailScreen.tsx
        components/
          StationAutocomplete.tsx
          DatePicker.tsx
          SearchForm.tsx
          TrainCard.tsx
          FilterChips.tsx
        hooks/
          useSearch.ts
          useStations.ts
      tickets/
        screens/
          TicketsListScreen.tsx
          TicketDetailScreen.tsx
        components/
          TicketCard.tsx
          QRCode.tsx
        hooks/
          useTickets.ts
      profile/
        screens/
          ProfileScreen.tsx
          SettingsScreen.tsx
          LoginScreen.tsx
        components/
          ProfileCard.tsx
          SettingsRow.tsx
        hooks/
          useProfile.ts
      booking/
        screens/
          BookingScreen.tsx
          ConfirmationScreen.tsx
        components/
          SeatSelector.tsx
          PassengerForm.tsx
          PriceSummary.tsx
        hooks/
          useBooking.ts
    navigation/
      AppNavigator.tsx        # Root navigator
      SearchStack.tsx
      TicketsStack.tsx
      ProfileStack.tsx
      types.ts                # Navigation types
    hooks/
      useAuth.ts
      useNetwork.ts           # Online/offline detection
      useDebounce.ts
    stores/
      authStore.ts
      searchStore.ts
      bookingStore.ts
    utils/
      format.ts               # Date, price formatting
      validators.ts
      storage.ts              # Token storage
    theme/
      colors.ts               # From DESIGN_SYSTEM.md
      typography.ts
      spacing.ts
      index.ts
    App.tsx
```

## Navigation / Route Table

| Route | Screen | Auth Required |
|-------|--------|:---:|
| `SearchStack` | | |
| `/search` | SearchScreen | No |
| `/search/results?from=X&to=Y&date=Z` | ResultsScreen | No |
| `/trains/:id` | DetailScreen | No |
| `/book/:trainId` | BookingScreen | Yes |
| `/booking/confirmation/:id` | ConfirmationScreen | Yes |
| `TicketsStack` | | |
| `/tickets` | TicketsListScreen | Yes |
| `/tickets/:id` | TicketDetailScreen | Yes |
| `ProfileStack` | | |
| `/profile` | ProfileScreen | Yes |
| `/profile/settings` | SettingsScreen | Yes |
| `/profile/login` | LoginScreen | No |
| `Modals` | | |
| `filter` | FilterBottomSheet | No |
| `confirm` | ConfirmationDialog | Varies |

## Core Modules

| Module | Responsibility | Depends on |
|--------|---------------|------------|
| `auth` | Login, register, token refresh, logout | api client, storage |
| `search` | Train search, stations autocomplete, results | api/client |
| `booking` | Seat selection, passenger form, payment | auth, api/client |
| `tickets` | List bookings, view/cancel tickets | auth, api/client |
| `profile` | User profile, settings | auth |

## Data Flow

```
User Action → Screen → Hook → API Client → Backend
                              ↓
                         Store (Zustand) ← response
                              ↓
                         Screen re-renders
```

## Mandatory Gates

| Gate | Check |
|------|-------|
| UI States | Loading, empty, error, edge case per screen |
| Offline | Graceful degradation with cached data |
| Auth Flow | Token expiry → auto-refresh → retry |
| Performance | Virtual list for 50+ items, image caching |
| Accessibility | All buttons labeled, keyboard nav works |
| Secure storage | Tokens in SecureStore/Keychain, not plain AsyncStorage |

## API Client Setup

```typescript
// app/src/api/client.ts
import axios from 'axios'
import { getToken, setToken, clearTokens } from '../utils/storage'

const client = axios.create({ baseURL: process.env.API_URL })

// Request interceptor: attach auth token
client.interceptors.request.use(async (config) => {
  const token = await getToken()
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Response interceptor: auto-refresh on 401
client.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      const refreshed = await refreshToken()
      if (refreshed) {
        error.config.headers.Authorization = `Bearer ${await getToken()}`
        return client(error.config)
      }
      // Redirect to login
      await clearTokens()
    }
    return Promise.reject(error)
  }
)
```
