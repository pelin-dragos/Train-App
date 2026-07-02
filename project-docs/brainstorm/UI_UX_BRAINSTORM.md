# Brainstorm — UI/UX Fitness Trainer App

## Introducere

Acest document conține întrebări de explorare a designului aplicației.
Vom răspunde la ele împreună, iar apoi vom crea wireframe-uri și design docs
înainte de a începe codarea.

---

## 1. Utilizatorii și platformele

**Antrenorul** — intră pe **Web** (Next.js) de pe laptop:
- Ecrane principale: Dashboard, Clienți, Antrenamente, Diete, Setări
- Ce face: adaugă clienți, creează planuri, urmărește în timp real

**Clientul** — intră pe **Mobil** (Flutter) de pe telefon:
- Ecrane principale: Antrenamentul zilei, Istoric, Progres, Setări
- Ce face: bifează exerciții, își vede programul, măsurători

---

## 2. Întrebări de pornire

### 2.1. Antrenorul — prima experiență

- Când un antrenor intră prima dată, ce vede? Un dashboard gol cu "Adaugă primul client"?
- Sau vrea direct o listă cu clienți și acțiuni rapide?

**Răspuns:**



### 2.2. Adăugarea unui client

- Antrenorul completează un formular (nume, email, telefon, obiective)?
- Sau clientul își face singur cont și antrenorul îl revendică?

**Răspuns:**



### 2.3. Crearea antrenamentelor

- Antrenorul alege exerciții dintr-o bibliotecă și le trage într-un plan?
- Sau completează câmpuri: exercițiu, seturi, reps, greutate, odihnă?
- Antrenamentele sunt pe zile (Luni: Piept, Marți: Spate) sau pe săptămâni?

**Răspuns:**



### 2.4. Clientul la sală

- Deschide aplicația și vede direct "Antrenamentul de azi" cu toate exercițiile?
- Bifează set cu set (ex: 3 seturi x 10 reps → bifează după fiecare set)?
- Sau bifează doar exercițiul complet când termină?

**Răspuns:**



### 2.5. Real-time — ce vede antrenorul?

- O listă cu toți clienții care se antrenează acum?
- Pentru fiecare client: ce exercițiu face, la ce set e, câte reps a făcut?
- O notificare când clientul termină antrenamentul?

**Răspuns:**



### 2.6. Nutriția

- Antrenorul creează o "cură" cu mese și alimente per zi?
- Clientul vede doar ce a asignat antrenorul, sau și bifează ce a mâncat?

**Răspuns:**



### 2.7. Abonamentele

- Antrenorul plătește din aplicație și instant i se deblochează funcțiile?
- Abonamentul per client — antrenorul plătește când adaugă clientul?

**Răspuns:**



---

## 3. Întrebări exploratorii (extra)

- Clientul poate avea antrenamente predefinite (fără antrenor personal) — abonament direct?
- Aplicația trebuie să meargă și offline (clientul bifează, se sincronizează când revine online)?
- Ce măsurători ținem: greutate, % grăsime, circumferințe, poze progres?
- Antrenorul și clientul pot comunica în aplicație (chat)?
- Notificări: clientul primește reminder "Antrenamentul de azi te așteaptă"?
- Există și rol de admin (eu) care vede toți antrenorii și plățile?
- Exercițiile au video demonstrativ / GIF?

---

## 4. Screens / Ecrane posibile

### Web (Antrenor)
- Login / Register
- Dashboard (sumar clienți activi, antrenamente azi, venituri)
- Clienți (listă + adăugare + detalii per client)
- Antrenamente (bibliotecă exerciții + creator programe)
- Diete (creator planuri alimentare)
- Live Tracking (vezi clienții în timp real)
- Setări abonament / plată
- Profil

### Mobil (Client)
- Login / Register
- Home — "Antrenamentul de azi" (primul ecran)
- Antrenament activ (bifează exerciții)
- Istoric antrenamente
- Progres (grafice, măsurători)
- Dieta zilei (dacă are asignată)
- Profil / Setări

---

*Completează răspunsurile când ai timp, iar apoi trecem la wireframe-uri și cod.*
