# Testing Practices

Practical testing guide with tooling, patterns, and examples per stack.

## Testing Levels

```
                    ┌──────────┐
                    │   E2E    │  Critical user journeys only
                    ├──────────┤
                    │   INT    │  Module boundaries, API + DB
                    ├──────────┤
                    │  UNIT    │  Pure logic, domain, validation
                    └──────────┘
```

## Per-Stack Tooling

| Stack | Framework | Runner | Coverage | E2E |
|-------|-----------|--------|----------|-----|
| Python (FastAPI) | pytest | pytest | pytest-cov | playwright |
| Node (Express/Nest) | jest / vitest | jest / vitest | c8 / v8 | playwright |
| React (Next.js) | vitest | vitest | istanbul | playwright |
| React Native | jest + testing-library | jest | istanbul | detox |
| Flutter | flutter_test | flutter test | flutter test --coverage | integration_test |

## Test Organization

Tests mirror the source structure:

```
src/
  api/
    trains.py
  domain/
    train_service.py
  infrastructure/
    train_repository.py

tests/
  unit/
    api/
      test_trains.py
    domain/
      test_train_service.py
  integration/
    test_train_api.py
    test_train_repository.py
  e2e/
    test_search_flow.py
```

## Patterns

### Unit Test Pattern (Python/pytest)
```python
# tests/unit/domain/test_train_service.py
import pytest
from app.domain.train_service import TrainService

def test_search_returns_trains_for_valid_route():
    # Given
    repo = MockTrainRepository([
        Train(id="1", from_station="Bucharest", to_station="Cluj"),
        Train(id="2", from_station="Bucharest", to_station="Iasi"),
    ])
    service = TrainService(repo)
    
    # When
    results = service.search("Bucharest", "Cluj", "2026-07-02")
    
    # Then
    assert len(results) == 1
    assert results[0].id == "1"

def test_search_returns_empty_for_no_results():
    # Given
    repo = MockTrainRepository([])
    service = TrainService(repo)
    
    # When
    results = service.search("Nowhere", "Nowhere", "2026-07-02")
    
    # Then
    assert results == []
```

### Integration Test Pattern (FastAPI + httpx)
```python
# tests/integration/test_train_api.py
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.mark.asyncio
async def test_search_trains_endpoint(test_db):
    # Given — seed data
    test_db.add(Train(id="1", from_station="Bucharest", to_station="Cluj"))
    test_db.commit()
    
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        # When
        response = await client.get("/api/v1/trains?from=Bucharest&to=Cluj")
        
        # Then
        assert response.status_code == 200
        data = response.json()
        assert len(data["data"]) == 1
        assert data["data"][0]["from_station"] == "Bucharest"

@pytest.mark.asyncio
async def test_search_no_results(test_db):
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.get("/api/v1/trains?from=Nowhere&to=Nowhere")
        
        assert response.status_code == 200
        assert response.json()["data"] == []
```

### Unit Test Pattern (React/vitest)
```tsx
// tests/unit/components/TrainCard.test.tsx
import { render, screen } from '@testing-library/react'
import { TrainCard } from '@/components/TrainCard'

describe('TrainCard', () => {
  it('renders train information', () => {
    const train = { id: '1', name: 'IC 555', departure: '08:00', arrival: '12:30' }
    
    render(<TrainCard train={train} />)
    
    expect(screen.getByText('IC 555')).toBeDefined()
    expect(screen.getByText('08:00')).toBeDefined()
    expect(screen.getByText('12:30')).toBeDefined()
  })
  
  it('shows loading state', () => {
    render(<TrainCard loading />)
    
    expect(screen.getByTestId('skeleton')).toBeDefined()
  })
})
```

## Fixtures and Factories

### Python (pytest fixtures)
```python
# tests/conftest.py
@pytest.fixture
def test_db():
    """Create a fresh test DB for each test."""
    engine = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(engine)
    session = Session(engine)
    yield session
    session.close()

@pytest.fixture
def sample_train(test_db):
    train = Train(id="1", from_station="Bucharest", to_station="Cluj")
    test_db.add(train)
    test_db.commit()
    return train
```

### TypeScript (test factories)
```typescript
// tests/factories.ts
export function createTrain(overrides?: Partial<Train>): Train {
  return {
    id: '1',
    fromStation: 'Bucharest',
    toStation: 'Cluj',
    departureTime: '08:00',
    arrivalTime: '12:30',
    price: 99.99,
    ...overrides,
  }
}
```

## Coverage Measurement

```bash
# Python
pytest --cov=app --cov-report=term --cov-fail-under=70

# Node/TypeScript
vitest --coverage --coverage.thresholds.lines=70

# React
vitest --coverage --coverage.thresholds.statements=70
```

## Test Checklist for Every Feature

- [ ] Unit tests for new domain logic
- [ ] Integration test for new API endpoints
- [ ] Component tests for new UI (each state)
- [ ] No regressions (all existing tests still pass)
- [ ] Coverage ≥ 70% (or gap documented)
- [ ] Edge cases tested (empty, error, boundary)
