# 🚗 RideSync — Smart Ride Coordination

> **Share your route. Split your cost. Travel safer.**

RideSync is a full-stack ride coordination platform for urban commuters in Indian cities. Instead of everyone booking separate rides to the same destination, RideSync matches nearby users heading the same way — letting them pre-coordinate, split costs, and travel together via Uber or Ola.

> 🚧 **Status: In active planning & early development.** Architecture, schema, and core matching logic are being designed. This README reflects intended scope and design decisions.

---

## 🧩 The Problem

Urban commuters in cities like Pune, Mumbai, and Bangalore face a daily frustration: rising ride costs, surge pricing, and long wait times — even when multiple people nearby are heading the exact same way.

Existing solutions fall short:

| Service | Limitation |
|---|---|
| Uber Pool / Ola Share | Limited user control, algorithmically assigned |
| sRide / Quick Ride | Carpool-focused, low adoption for short daily rides |
| BlaBlaCar | Intercity only |

**The gap:** No product offers intentional, pre-booking coordination where users choose their co-riders, control timing, and set safety preferences.

---

## 💡 What I'm Building

RideSync is a coordination layer *on top of* existing ride services — not a competitor to Uber or Ola. Users find and agree on a shared ride through RideSync, then book it together through their existing app.

Core user flow:
```
Enter pickup + destination + time window
        ↓
Get matched with nearby riders on the same route
        ↓
See fare split estimate + matched rider profiles
        ↓
Coordinate via temporary in-app group chat
        ↓
Book together on Uber / Ola
```

---

## ✨ Planned Features

| Feature | Description |
|---|---|
| 🔍 Route Matching Engine | Matches users by proximity, destination overlap, and time window |
| 👤 Verified Profiles | OTP + college email / government ID verification |
| 💬 Temporary Group Chat | Riders coordinate before the ride is booked |
| 🚺 Women-Only Mode | Opt-in filter backed by verified gender identity |
| ⭐ Ratings & Reports | Post-ride rating system with one-tap reporting |
| 💰 Fare Split Estimate | Per-person cost shown before confirming a match |

---

## 🏗️ Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Frontend | Next.js + Tailwind CSS | SSR for fast load, clean deployment on Vercel |
| Backend | Node.js + Express | Lightweight REST API, consistent JS ecosystem end-to-end |
| Database | PostgreSQL | Relational structure suits users, rides, and match relationships |
| Auth | Firebase Auth | OTP-based phone verification out of the box |
| Maps | Google Maps API | Route geometry and distance calculations |
| Real-time | Socket.io | Temporary group chat between matched riders |
| Deployment | Vercel (frontend) + Render (backend) | Free tier, CI/CD friendly |

---

## 🧠 Matching Algorithm — Design Thinking

The route-matching engine is the most technically interesting part of this project. Planned approach:

**Step 1 — Proximity filter**
Use the Haversine formula to check whether two users' pickup points are within a configurable radius (e.g. 1.5 km).

**Step 2 — Destination overlap**
Check if destinations fall within the same geographic zone, or lie along a shared corridor using Google Maps waypoint data.

**Step 3 — Time window overlap**
Only match users whose requested departure windows overlap by a minimum threshold (e.g. 15 minutes).

**Step 4 — Preference filters**
Apply safety preferences (women-only mode, verified-only flag) before surfacing results.

**Step 5 — Composite scoring**
Rank matches by a weighted score:
```
match_score = (route_similarity × 0.5) + (time_overlap × 0.3) + (user_rating × 0.2)
```

Kept simple at MVP stage. Future iterations would use real route geometry from the Directions API and potentially ML-based pattern recognition for repeat commuters.

---

## 🛡️ Safety — A First-Class Concern

Safety features are designed into the data model, not bolted on:

- Profile info (name, age range, rating, workplace) is only visible **after** a match is confirmed
- **Women-only matching** is verified at the account level, not self-reported
- **One-tap reporting** triggers an automatic review queue
- No phone numbers or personal contact details are ever exposed

---

## 🗂️ Planned Project Structure

```
ridesync/
├── client/                  # Next.js frontend
│   ├── app/
│   ├── components/
│   └── lib/
├── server/                  # Express API
│   ├── routes/
│   ├── controllers/
│   ├── models/              # PostgreSQL schemas (via Prisma)
│   └── utils/
│       └── matchEngine.js   # Core matching algorithm
├── docs/
│   ├── schema.md            # Database design
│   └── decisions.md         # Architecture decision records
└── README.md
```

---

## 🗺️ Roadmap

- [x] Problem definition & market research
- [x] Feature scoping & competitive analysis
- [ ] Database schema design
- [ ] Auth flow — OTP signup + profile verification
- [ ] Ride request form + matching API
- [ ] Matching algorithm v1 (Haversine + time overlap)
- [ ] Match display UI with rider profiles
- [ ] Temporary group chat (Socket.io)
- [ ] Women-only filter + gender verification flow
- [ ] Fare split estimation
- [ ] Rating & reporting system
- [ ] Landing page + early access waitlist
- [ ] WhatsApp-based pilot at one college campus

---

## 📊 MVP Success Targets

- 50 active users in pilot
- ≥ 3 shared rides per user per week
- ≥ 40% repeat usage rate

---

## 💭 Why This Project

I built this to solve a problem I see every day — students and professionals in Pune spending more than they need to on rides while heading to the exact same places. The interesting engineering challenge isn't just the matching algorithm; it's designing a system where trust is built structurally through verification and transparency, rather than assumed.

---

## 👩‍💻 Author

**Hrishika Sugandhi**
[LinkedIn](#) · [GitHub](#) · [Portfolio](#)

---

MIT — feel free to fork and build on this.
