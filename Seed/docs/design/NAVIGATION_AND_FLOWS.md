# Navigation and User Flows

How to design navigation structure and user flows.

## Navigation Architecture

### Types

| Type | Use case | Platform |
|------|----------|----------|
| **Stack** | Drill-down screens: List → Detail → Edit | Mobile, Desktop |
| **Tab / Bottom Tab** | Top-level sections: Home, Search, Profile | Mobile |
| **Sidebar / Drawer** | Many sections, settings | Desktop, Tablet |
| **Modal** | Temporary focus: confirm, filter, quick form | All |
| **Bottom Sheet** | Contextual actions on mobile | Mobile |

### Rules

1. **3-tab maximum** for bottom navigation (more = confusion). Use drawer beyond 3.
2. **One level deep** for primary navigation. Avoid nested tabs.
3. **Modal for interruptions**, not navigation.
4. **Back button always works** — user should never be trapped.

---

## User Flow Template

Document every feature's user flow:

```
Feature: [Name]

Entry Point: [Where user starts, e.g. Home → Search]

Flow:
1. User taps Search → SearchScreen loads (loading → form)
2. User fills From/To/Date → taps Search
3. ResultsScreen loads (loading → results/empty/error)
4. User taps a result → DetailScreen opens
5. User taps Book → BookingScreen (modal)

Alternative Flows:
- No results: Empty state → "Try different date" suggestion
- Network error: Error state → retry button
- Auth required mid-flow → redirect to Login, then return

Exit Points:
- Back to Home
- Booking confirmed → TicketScreen
```

---

## Screen Map Template

```
App
├── Search Tab
│   ├── SearchScreen (entry)
│   ├── ResultsScreen
│   └── DetailScreen
├── Tickets Tab
│   ├── TicketsListScreen
│   └── TicketDetailScreen (modal)
├── Profile Tab
│   ├── ProfileScreen
│   ├── SettingsScreen
│   └── LoginScreen (modal if needed)
└── Shared
    ├── BookingModal
    ├── FilterBottomSheet
    └── ConfirmationDialog
```

---

## Navigation Implementation Per Stack

### React Navigation (React Native)
```tsx
const Stack = createNativeStackNavigator()
const Tab = createBottomTabNavigator()

function AppNavigator() {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen name="Search" component={SearchStack} />
        <Tab.Screen name="Tickets" component={TicketsStack} />
        <Tab.Screen name="Profile" component={ProfileStack} />
      </Tab.Navigator>
    </NavigationContainer>
  )
}
```

### Next.js Pages Router (Web)
```
pages/
  index.tsx              # Home
  search.tsx            # Search form
  search/[from]/[to]/   # Results
  trains/[id].tsx       # Detail
  tickets/              # Tickets list
  profile/              # Profile
```

### React Router (SPA)
```tsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/search" element={<Search />} />
  <Route path="/results/:from/:to" element={<Results />} />
  <Route path="/trains/:id" element={<Detail />} />
  <Route path="/tickets" element={<Tickets />} />
  <Route path="/profile" element={<Profile />} />
</Routes>
```

---

## State Transitions

Between every two screens, consider:
- **Loading animation** when navigating to a data screen
- **Optimistic navigation** (go to screen, show loading state, then content)
- **Error recovery** (navigate back on error, or show error on current screen)
