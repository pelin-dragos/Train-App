# Debugging Workflow

Systematic approach to finding and fixing bugs.

## 1. Reproduce First

Before changing ANY code:
- [ ] Can I reproduce the bug consistently?
- [ ] What are the exact steps?
- [ ] Does it happen in development, staging, or production?

If not reproducible → add logging and ask user.

## 2. Read the Error

```
ERROR | request_id=req_001 | Traceback (most recent call last):
  File "app/src/api/trains.py", line 42, in search_trains
    result = await train_service.search(from_station, to_station, date)
  File "app/src/domain/train_service.py", line 88, in search
    trains = await self.repo.find_by_route(from_station, to_station, date)
  File "app/src/infrastructure/train_repository.py", line 25, in find_by_route
    return await self.db.query(Train).filter(...).all()
  sqlalchemy.exc.ProgrammingError: relation "trains" does not exist
```

**Read it bottom-up:**
- Root cause: `relation "trains" does not exist`
- Where: `train_repository.py:25`
- Middleware: `train_service.py:88`
- Entry: `api/trains.py:42`

## 3. Debugging Tools Per Stack

### Python / FastAPI

| Tool | Use case |
|------|----------|
| `print()` / `logger.debug()` | Quick variable inspection |
| `breakpoint()` | Pause execution, inspect locals |
| `pytest -s -vv` | Run tests with full output |
| `ipdb` / `pdb` | Interactive debugging |
| FastAPI `/docs` | Test endpoints directly |

**Debug mode:**
```python
# Add temporary route for debugging
@app.get("/debug/trains/{id}")
async def debug_trains(id: str, db: Session = Depends(get_db)):
    train = db.query(Train).filter(Train.id == id).first()
    # Inspect what exists
    all_trains = db.query(Train).limit(5).all()
    return {
        "found": train is not None,
        "train": train,
        "sample": [t.id for t in all_trains]
    }
```

### Node.js / Express

| Tool | Use case |
|------|----------|
| `console.log()` / `debug()` | Quick variable inspection |
| `--inspect` flag | Chrome DevTools protocol |
| `ndb` | Node debugger |
| `node --inspect-brk` | Pause at start |

### React / Next.js

| Tool | Use case |
|------|----------|
| React DevTools | Component tree, props, state |
| `console.log()` | Quick inspect |
| React Strict Mode | Double-invoke for side effect detection |
| Network tab | API request/response inspection |

### React Native

| Tool | Use case |
|------|----------|
| React Native DevTools | Components, network, perf |
| Flipper | Debug, inspect, crash reporter |
| `console.log()` → Metro logs | Quick inspect |

## 4. Common Bug Patterns

### Backend
| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| "relation X does not exist" | Migration not run | Run migration |
| "column X does not exist" | Schema mismatch DB ≠ models | Run migration / check model |
| 500 on every request | Unhandled exception | Add error handler middleware |
| Data not saving | Missing commit | Add `db.commit()` |
| Auth always fails | Wrong secret / wrong algorithm | Check JWT_SECRET, algorithm |
| Rate limit on first request | Missing rate limit config | Check rate limit default values |

### Frontend
| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Page is blank | JS error → check console | Fix the JS error |
| "undefined" in UI | Async state not initialized | Initialize state properly |
| States not updating | Missing re-render trigger | Use state setter / dependency array |
| API call not firing | Effect dependency missing | Add dependency to useEffect |
| CORS error | Server not allowing origin | Add CORS middleware on backend |

### Database
| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Slow query | Missing index | Add index, run EXPLAIN ANALYZE |
| Deadlock | Concurrent updates on same row | Add retry logic, order locks |
| Connection timeout | Connection pool exhausted | Check pool size, close connections |

## 5. The Scientific Method for Bugs

1. **Observe:** What exactly happens vs what should happen
2. **Hypothesize:** "I think X is causing Y because..." 
3. **Test:** Change ONE variable, see if behavior changes
4. **Conclude:** Was the hypothesis correct? If no → new hypothesis
5. **Fix:** Apply the confirmed fix
6. **Verify:** Bug is gone, no regressions

## 6. Debugging Checklist

- [ ] Can I reproduce the bug locally?
- [ ] Have I checked the error logs?
- [ ] Have I checked the network tab (frontend APIs)?
- [ ] Have I checked for missing migrations?
- [ ] Have I isolated the failing module?
- [ ] Have I written a failing test first (TDD debug)?
- [ ] Does the fix cause any test to fail?
