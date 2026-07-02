# Error Handling System

A layered approach to errors — from domain to user-facing.

## Layer Architecture

```
┌───────────────────────────────────────────────┐
│           USER INTERFACE LAYER                │
│  Catches errors → shows user message + retry  │
├───────────────────────────────────────────────┤
│           API / CONTROLLER LAYER              │
│  Catches domain errors → maps to HTTP codes   │
├───────────────────────────────────────────────┤
│          DOMAIN / SERVICE LAYER               │
│  Throws domain-specific errors (typed)        │
├───────────────────────────────────────────────┤
│        INFRASTRUCTURE LAYER                   │
│  Catches raw errors → wraps in domain errors  │
└───────────────────────────────────────────────┘
```

## Error Types

### Domain Errors (typed exceptions)
```python
class AppError(Exception):
    """Base error with stable machine-readable code."""
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(
            code=f"{resource.upper()}_NOT_FOUND",
            message=f"{resource} with id {id} not found",
            status_code=404
        )

class UnauthorizedError(AppError):
    def __init__(self, action: str):
        super().__init__(
            code="UNAUTHORIZED",
            message=f"You are not authorized to {action}",
            status_code=403
        )

class ValidationError(AppError):
    def __init__(self, field: str, reason: str):
        super().__init__(
            code="VALIDATION_ERROR",
            message=f"{field}: {reason}",
            status_code=400
        )
```

### Infrastructure Errors (wrap external)
```python
class ExternalServiceError(AppError):
    """Wrap 3rd party failures."""
    def __init__(self, service: str, original: Exception):
        super().__init__(
            code=f"{service.upper()}_ERROR",
            message=f"{service} is temporarily unavailable. Try again later.",
            status_code=502
        )
        self.original = original  # Logged, never exposed to user

class DatabaseError(AppError):
    """Wrap DB failures."""
    def __init__(self, operation: str, original: Exception):
        super().__init__(
            code="DATABASE_ERROR",
            message="An internal error occurred. Our team has been notified.",
            status_code=500
        )
        self.original = original
```

## Error Handler Pattern (API Layer)

### FastAPI
```python
@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": {
                "code": exc.code,
                "message": exc.message,
                "request_id": request.state.request_id
            }
        }
    )

@app.exception_handler(Exception)
async def generic_error_handler(request: Request, exc: Exception):
    logger.error(f"Unhandled error: {exc}", exc_info=True, extra={"request_id": request.state.request_id})
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "An unexpected error occurred. Our team has been notified.",
                "request_id": request.state.request_id
            }
        }
    )
```

### Express/Node
```typescript
class AppError extends Error {
  constructor(public code: string, public message: string, public statusCode: number) {
    super(message)
  }
}

app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: { code: err.code, message: err.message, request_id: req.id }
    })
  }
  
  logger.error({ err, requestId: req.id }, 'Unhandled error')
  return res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Internal server error', request_id: req.id }
  })
})
```

## Error Response Shape (standard)

```json
{
  "error": {
    "code": "TRAIN_NOT_FOUND",
    "message": "Train with id 'XYZ123' was not found",
    "request_id": "req_abc123",
    "details": {}  // Optional: field-level errors
  }
}
```

## Logging Rules

| Error type | Log level | What to log |
|------------|-----------|-------------|
| Validation Error (4xx) | WARN | code, message, request_id, user_id |
| Auth Error (401/403) | WARN | code, user_id, attempted action |
| Not Found (404) | INFO | resource type, id tried |
| External Service Error | ERROR | service name, original exception, duration |
| DB Error | ERROR | operation, duration, error code |
| Unhandled Exception | CRITICAL | full stack trace, request context |

**Never log:** passwords, tokens, secrets, PII, internal IPs/paths.

## UI Error Handling

```tsx
// API client with error handling
async function apiCall<T>(url: string): Promise<T> {
  const response = await fetch(url)
  if (!response.ok) {
    const body = await response.json()
    throw new AppError(body.error.code, body.error.message, response.status)
  }
  return response.json()
}

// Usage in component
try {
  setStatus('loading')
  const data = await apiCall('/api/trains')
  setData(data)
  setStatus('success')
} catch (err) {
  if (err instanceof AppError && err.code === 'TRAIN_NOT_FOUND') {
    setStatus('empty')  // Not an error — just no results
  } else {
    setStatus('error')
    setErrorMessage(err.message)
  }
}
```
