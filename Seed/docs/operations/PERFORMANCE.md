# Performance Guide

When and how to optimize.

## Golden Rule: Don't Optimize Prematurely

```
Write clear code → Measure → If slow → Profile → Optimize specific bottleneck
```

## When to Optimize

| Situation | Action |
|-----------|--------|
| Feature works but user complains it's slow | Optimize |
| Metrics show p99 > 2s on critical path | Optimize |
| CI test takes > 10 minutes | Optimize |
| Code has N+1 queries in a loop | Fix immediately (it's a bug) |
| "This might be slow someday for millions of users" | Ignore until you have 1M users |

## Key Metrics

| Metric | What it measures | Target |
|--------|-----------------|--------|
| p50 latency | Typical response time | < 200ms API |
| p95 latency | Slow but acceptable | < 500ms API |
| p99 latency | Worst case | < 2s API |
| Time to Interactive (TTI) | When page becomes usable | < 3s web |
| First Contentful Paint (FCP) | When user sees something | < 2s web |
| Largest Contentful Paint (LCP) | When main content loads | < 2.5s web |
| Cumulative Layout Shift (CLS) | Visual stability | < 0.1 |

## Backend Optimization

### N+1 Query Detection
```sql
-- Enable query logging
-- If you see the same SELECT N times for N items → N+1 bug
SELECT * FROM trains WHERE id = '1'
SELECT * FROM trains WHERE id = '2'
SELECT * FROM trains WHERE id = '3'
-- Fix: eager loading or JOIN
```

### Query Performance
```sql
-- Check if query uses index
EXPLAIN ANALYZE SELECT * FROM trains WHERE departure_station = 'Bucharest';

-- Missing index? Add one
CREATE INDEX idx_trains_departure ON trains(departure_station);
```

### Caching Strategy
| Data type | Cache strategy | TTL |
|-----------|---------------|-----|
| Reference data (stations, operators) | Cache forever, invalidate on update | 1 hour |
| User-specific data (bookings, profile) | Cache per user | 5 min |
| Search results | Cache query + params | 1 min |
| Static content (images, CSS) | CDN or long browser cache | 1 week |

## Frontend Optimization

### Bundle Size
```bash
# Analyze bundle
npx source-map-explorer build/static/js/main.*.js

# Next.js: check bundle
ANALYZE=true npm run build
```

### Image Optimization
- Use next-gen formats: WebP, AVIF
- Lazy load below-fold images: `loading="lazy"`
- Responsive images: `srcset` with multiple sizes
- CDN with image transformation

### Rendering Performance
```tsx
// Memoize expensive calculations
const sortedTrains = useMemo(() => 
  trains.sort((a, b) => a.departureTime.localeCompare(b.departureTime)),
  [trains]
)

// Prevent unnecessary re-renders
const TrainCard = React.memo(({ train }: { train: Train }) => (
  <div>{train.name}</div>
))

// Virtual list for long lists
import { FixedSizeList } from 'react-window'
```

### Mobile Performance
| Concern | Solution |
|---------|----------|
| Slow first load | Code splitting, lazy routes |
| Large images | Resize on server, cache on CDN |
| Janky scrolling | Virtual list, avoid heavy layout |
| Battery drain | Batch API calls, reduce polling |
| Memory leaks | Clean up subscriptions in useEffect return |

## Database Performance

### Index Rules
- Index foreign keys (every FK needs an index)
- Index columns used in WHERE, JOIN, ORDER BY, GROUP BY
- Composite indexes for multi-column queries (order matters: equality first, then range)
- Don't index columns with low cardinality (boolean, status with 2 values)

### Query Anti-Patterns
```sql
-- ❌ Avoid: SELECT *
SELECT * FROM trains WHERE id = '1';
-- ✅ Better: select only needed columns
SELECT id, name, departure_time, arrival_time FROM trains WHERE id = '1';

-- ❌ Avoid: function on indexed column
SELECT * FROM trains WHERE LOWER(name) = 'express';
-- ✅ Better: use case-insensitive collation or generated column

-- ❌ Avoid: pagination with OFFSET for deep pages
SELECT * FROM trains LIMIT 20 OFFSET 100000;
-- ✅ Better: cursor-based pagination
SELECT * FROM trains WHERE cursor > 'last_id' ORDER BY cursor LIMIT 20;
```

## Measuring Baseline

Before optimizing, measure:
```bash
# API response time
time curl -X GET "http://localhost:8000/api/v1/trains"

# Page load
npm run build && npm run start
# Check Lighthouse in browser DevTools

# DB query
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;

# Bundle size
npx bundle-wizard
```

## Performance Budget

| Resource | Budget |
|----------|--------|
| JS bundle (initial load) | < 200KB gzipped |
| CSS bundle | < 50KB gzipped |
| Total page weight | < 1MB |
| Time to Interactive | < 3s on 3G |
| API response (p50) | < 200ms |
