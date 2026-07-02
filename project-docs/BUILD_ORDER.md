# BUILD ORDER — Fitness Trainer App

## Phase: MVP

### Faza 1: Fundația (proiect gol)
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-001 | Backend skeleton (FastAPI + DB + Auth) | 🟡 planned | — |
| F-002 | Flutter mobile skeleton (navigation, theme, auth screens) | 🟡 planned | F-001 |
| F-003 | Next.js web skeleton (layout, auth pages) | 🟡 planned | F-001 |

### Faza 2: Auth & Users
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-004 | User registration + login (backend) | 🟡 planned | F-001 |
| F-005 | Trainer profile (create, edit, view) | 🟡 planned | F-004 |
| F-006 | Client profile (create by trainer, view) | 🟡 planned | F-004 |

### Faza 3: Abonamente & Plăți
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-007 | Stripe integration + subscription plans | 🟡 planned | F-004 |
| F-008 | Trainer subscribes + adds clients per subscription | 🟡 planned | F-007 |

### Faza 4: Antrenamente
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-009 | Exercise library (CRUD exercises) | 🟡 planned | F-004 |
| F-010 | Workout program creation (trainer → client) | 🟡 planned | F-009, F-006 |
| F-011 | Client views assigned workouts + marks exercises | 🟡 planned | F-010, F-002 |

### Faza 5: Real-time
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-012 | WebSocket: live exercise tracking (trainer sees client marking) | 🟡 planned | F-011 |

### Faza 6: Nutriție & Progres
| # | Feature | Status | Depends on |
|---|---------|--------|------------|
| F-013 | Diet plan creation (trainer → client) | 🟡 planned | F-006 |
| F-014 | Client measurements & progress tracking | 🟡 planned | F-006 |
| F-015 | Trainer dashboard (all clients overview) | 🟡 planned | F-006, F-012 |

---

## Legend
- **🔴 blocked** — dependență neîndeplinită
- **🟡 planned** — de implementat
- **🟢 in progress** — în lucru
- **✅ done** — finalizat
