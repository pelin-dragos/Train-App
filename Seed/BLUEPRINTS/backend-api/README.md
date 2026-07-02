# Blueprint: Backend API

## Suggested Stack
- **Framework:** FastAPI (Python) or Express/NestJS (Node)
- **Database:** PostgreSQL + SQLAlchemy (Python) / Prisma (Node)
- **Cache:** Redis
- **Auth:** JWT (access + refresh tokens)
- **Queue:** Celery / Bull (for async tasks)
- **Validation:** Pydantic (Python) / Zod (Node)

## Detailed Folder Structure

```
app/
  src/
    api/
      __init__.py
      deps.py                   # Dependency injection (get_db, get_current_user)
      middleware/
        auth.py                 # JWT middleware
        error_handler.py        # Global error handler
        request_id.py           # Request ID middleware
        cors.py                 # CORS config
        rate_limit.py           # Rate limiting
      v1/
        __init__.py
        router.py               # Include all v1 routers
        endpoints/
            auth/
              __init__.py
              router.py         # POST /login, /register, /refresh, /logout
              schemas.py        # LoginRequest, TokenResponse
            trains/
              __init__.py
              router.py         # GET /trains, GET /trains/:id
              schemas.py        # TrainResponse, SearchQuery
            bookings/
              __init__.py
              router.py         # POST /bookings, GET /bookings
              schemas.py        # BookingRequest, BookingResponse
            stations/
              __init__.py
              router.py         # GET /stations?q=
              schemas.py        # StationResponse
    domain/
      __init__.py
      auth/
        service.py              # login(), register(), refresh_token()
        models.py               # User domain entity
        interfaces.py           # IUserRepository, ITokenService
      trains/
        service.py              # search(), get_by_id()
        models.py               # Train, Route domain entities
        interfaces.py           # ITrainRepository
      bookings/
        service.py              # create(), cancel(), get_by_user()
        models.py               # Booking domain entity
        interfaces.py           # IBookingRepository
      stations/
        service.py              # search_by_name()
        models.py               # Station domain entity
        interfaces.py           # IStationRepository
    infrastructure/
      __init__.py
      database/
        __init__.py
        session.py              # SQLAlchemy session factory
        base.py                 # DeclarativeBase
        models/
          __init__.py
          user.py               # User ORM model
          train.py              # Train ORM model
          station.py            # Station ORM model
          booking.py            # Booking ORM model
        migrations/
          versions/             # Alembic migration files
          alembic.ini
          env.py
      repositories/
        __init__.py
        user_repository.py      # SQLAlchemy implementation
        train_repository.py
        booking_repository.py
        station_repository.py
      cache/
        __init__.py
        redis.py                # Redis client
        train_cache.py          # Train search caching
      auth/
        __init__.py
        jwt_service.py          # JWT encode/decode
        password_service.py     # Hash/verify passwords
      external/
        __init__.py
        payment_gateway.py      # 3rd party payment API
        notification_service.py # Email/push notifications
    shared/
      __init__.py
      exceptions/
        __init__.py
        app_error.py            # AppError base
        not_found.py            # NotFoundError
        unauthorized.py         # UnauthorizedError
        validation.py           # ValidationError
        conflict.py             # ConflictError
      types/
        __init__.py
        pagination.py           # PaginationParams, Page
        auth.py                 # UserPayload (JWT payload)
      utils/
        __init__.py
        format.py
        logging.py              # Structured logging setup
    config/
      __init__.py
      settings.py               # Pydantic Settings (env vars)
      logging.py                # Logging configuration
  tests/
    __init__.py
    conftest.py                 # Fixtures: test_db, test_client, auth_headers
    unit/
      domain/
        test_train_service.py
        test_auth_service.py
        test_booking_service.py
    integration/
      api/
        v1/
          test_auth_api.py
          test_trains_api.py
          test_bookings_api.py
          test_stations_api.py
      repositories/
        test_train_repository.py
        test_booking_repository.py
  alembic.ini
  Dockerfile
  docker-compose.yml
  requirements.txt
  pyproject.toml
```

## API Route Table

| Method | Path | Auth | Description |
|--------|------|:----:|-------------|
| POST | `/api/v1/auth/register` | No | Create account |
| POST | `/api/v1/auth/login` | No | Login → access + refresh tokens |
| POST | `/api/v1/auth/refresh` | No | Refresh access token |
| POST | `/api/v1/auth/logout` | Yes | Invalidate refresh token |
| GET | `/api/v1/auth/me` | Yes | Current user profile |
| GET | `/api/v1/stations?q=` | No | Station autocomplete |
| GET | `/api/v1/trains?from=&to=&date=&page=&per_page=` | No | Search trains |
| GET | `/api/v1/trains/:id` | No | Train detail |
| POST | `/api/v1/bookings` | Yes | Create booking |
| GET | `/api/v1/bookings` | Yes | User's bookings |
| GET | `/api/v1/bookings/:id` | Yes | Booking detail |
| PATCH | `/api/v1/bookings/:id/cancel` | Yes | Cancel booking |

## Core Modules

| Module | Responsibility |
|--------|---------------|
| `auth` | User registration, authentication, token management |
| `trains` | Train search, detail, schedule management |
| `bookings` | Booking CRUD, seat availability, cancellation |
| `stations` | Station search/autocomplete, route info |

## Dependency Injection Pattern

```python
# api/deps.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.orm import Session

from infrastructure.database.session import SessionLocal
from infrastructure.repositories.train_repository import TrainRepository
from domain.trains.service import TrainService

security = HTTPBearer()

def get_db():
    """Dependency that provides a database session."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db),
) -> UserPayload:
    """Dependency that validates JWT and returns current user."""
    token = credentials.credentials
    payload = verify_access_token(token)
    if payload is None:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
    return payload

def get_train_service(db: Session = Depends(get_db)) -> TrainService:
    repo = TrainRepository(db)
    return TrainService(repo)
```

## Error Handling (FastAPI Global)

```python
# api/middleware/error_handler.py
from fastapi import Request, FastAPI
from fastapi.responses import JSONResponse
from shared.exceptions.app_error import AppError
import logging

logger = logging.getLogger(__name__)

def add_error_handlers(app: FastAPI):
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
    async def unhandled_error_handler(request: Request, exc: Exception):
        logger.critical(f"Unhandled exception: {exc}", exc_info=True)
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

## Mandatory Gates

| Gate | Check |
|------|-------|
| Auth | Every protected endpoint tested: valid token, expired token, no token |
| Validation | All inputs validated at API boundary |
| Error handling | Typed domain errors, no raw 500s |
| DB migrations | Backward compatible, reversible |
| Rate limiting | Auth endpoints limited (10/min), standard (100/min) |
| CORS | Configured for frontend origin only |
| Logging | Structured JSON, request_id in every log |
| Tests | Unit + integration for ALL new endpoints |
