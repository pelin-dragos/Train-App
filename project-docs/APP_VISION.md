# Fitness Trainer App — Vision & Requirements

## Ce este aplicația?

Platformă pentru **antrenori de fitness** și **clienții lor**, care permite:
- Gestionarea clienților
- Crearea de antrenamente personalizate și cure de alimentație
- Urmărirea în timp real a exercițiilor (clientul bifează, antrenorul vede live)
- Abonamente și plăți (antrenori plătesc pentru platformă + per client)

---

## Cele 2 Mari Secțiuni

### 1. Secțiunea Antrenori (Trainers)
Antrenorii se abonează la platformă și își aduc clienții.

**Ce pot face antrenorii:**
- Își fac cont + abonament lunar/platformă
- Adaugă clienți (cu abonament per client)
- Creează antrenamente personalizate per client (exerciții, seturi, reps, greutăți)
- Creează cure de alimentație / planuri nutriționale
- Văd în **timp real** ce bifează clientul la sală
- Văd progresul clientului (istorice, măsurători, greutăți)
- Pot comunica cu clientul (chat?)

### 2. Secțiunea Persoane Fizice (End Users / Clienți)
Persoane care vor să slăbească / se antrenează și plătesc abonament pentru programe.

**Ce pot face clienții:**
- Plătesc abonament pentru programe de slăbit / antrenamente
- Văd antrenamentele asignate de antrenor
- Bifează exercițiile făcute (seturi, reps, greutăți)
- Antrenorul vede în timp real ce s-a bifat
- Văd istoricul și progresul personal
- Poate au și antrenamente predefinite (fără antrenor?)

---

## Model de Abonament

| Cine plătește | Ce plătește | Frecvență |
|--------------|-------------|-----------|
| **Antrenor** | Abonament platformă (dreptul de a folosi aplicația) | Lunar |
| **Antrenor** | Abonament PER CLIENT adus | Lunar |
| **Client** | Abonament program slăbit / antrenamente | Lunar |

---

## Funcționalități Tehnice

### Necesare
- **Autentificare** — antrenori + clienți (JWT)
- **RBAC** — roluri: admin, trainer, client
- **Plăți Stripe** — abonamente (trainer, trainer+client, client direct)
- **Real-time WebSockets** — antrenorul vede live exercițiile bifate
- **Notificări** — clientul bifează → antrenorul e notificat
- **Progres & Statistici** — evoluție în timp (greutăți, măsurători, volume)

### Date Principale

| Entitate | Descriere |
|----------|-----------|
| **User** | Antrenor sau client (cu rol) |
| **Trainer** | Profil antrenor, abonament, clienți |
| **Client** | Profil client, abonament, măsurători |
| **Workout Program** | Plan de antrenament (exerciții, zile, seturi) |
| **Exercise** | Exercițiu individual (nume, video, descriere) |
| **Workout Session** | Ședința curentă (ce bifează clientul acum) |
| **Diet Plan** | Plan alimentar / cură |
| **Measurement** | Măsurători client (greutate, %, etc.) |
| **Subscription** | Abonament (platformă sau per client) |
| **Payment** | Tranzacție Stripe |

---

## Stack Tehnic (ales)

| Componentă | Tehnologie |
|-----------|-----------|
| **Backend API** | FastAPI + PostgreSQL + Redis |
| **Mobile (clienți)** | Flutter |
| **Web (antrenori)** | Next.js + TypeScript + Tailwind |
| **Real-time** | FastAPI WebSockets |
| **Plăți** | Stripe |
| **Auth** | JWT (access + refresh tokens) |
| **OR/M** | SQLAlchemy + Alembic |

**Vezi:** `Seed/docs/planning/PROJECT_PROFILE.yaml` pentru configurația completă.

---

## Arhitectura Generală

```
Client (Flutter) ──┐
                   ├── REST API ──→ FastAPI ──→ PostgreSQL
Client (Web) ──────┘       │                   
                            ├── WebSocket ──→ Redis (pub/sub)
                            │       │
                            └───────┘ ← antrenorul vede live
                            
Stripe ───────────→ Webhook ──→ FastAPI ──→ PostgreSQL (abonamente)
```

---

## Observații / Idei Adiționale

- Clientul poate să nu fie în prezența antrenorului — bifează singur la sală
- Antrenorul poate vedea în timp real de acasă / din alt oraș
- Antrenorii pot avea mai mulți clienți activi simultan
- Clienții pot avea antrenamente predefinite (fără antrenor personal) — abonament direct
- Ideal: aplicația să meargă și offline (clientul bifează, se sincronizează când revine online)
