# MissionEV

**A Strava for carbon.** Reward the journey you chose, not the car you own.

MissionEV measures each commute, verifies it, calculates the CO₂ it avoided against a fair reference journey, and rewards the commuter. An EV owner who takes a petrol cab earns nothing; a metro rider with no vehicle earns.

- **Live demo:** https://mission-ev.vercel.app
- **Try it in one minute:** open the site → Launch app → Explore with a demo account
- **Status:** working prototype (demo). Simulated results are labelled in the app.

Built for the National Startup Awards 6.0 (Student Innovator / Aspiring Entrepreneur) and the Portaldot Hacker House 2026.

---

## Team

| Name | Role |
| --- | --- |
| Suneet Bhardwaj | Full-stack and smart contract developer: web app, verifier server, carbon engine, Solidity contract |
| Deepika Shekhawat | Research, design and outreach: emission-factor research, user experience and survey, pilot partnerships, pitch |

---

## The problem

- Delhi commuters lost 104 hours to rush-hour traffic in 2025 (TomTom Traffic Index 2025).
- Vehicles are about half of Delhi's local PM2.5 emissions (CSE, Dec 2025).
- Delhi has 87.6 lakh vehicles, up 7.9% in one year (Economic Survey of Delhi 2025-26).
- India imported 88.7% of its crude oil in 2025-26 (Govt reply in Rajya Sabha).

Most green incentives reward owning a clean vehicle. MissionEV rewards the clean trip.

---

## How it works

1. **Record:** choose how you travelled (metro, e-bus, walk or cycle, EV, ride-hail) and record the trip with real GPS or a clearly labelled simulation.
2. **Verify:** four checks run (vehicle profile, EV maker ride log, motion and GPS, route). Each trip gets a trust tier (Gold, Silver, Bronze) or is rejected.
3. **Calculate:** the trip's CO₂ is compared with a reference journey of the same distance.
4. **Reward:** 20 $MEV per kg of CO₂ avoided, with a streak multiplier (1×, 1.5× at 5 days, 2× at 10, 3× at 20) and a mode bonus.

The verifier server recalculates distance and CO₂ itself, then signs the trip (EIP-712). The commuter's own wallet sends the transaction, so MissionEV never holds funds.

### Honest carbon maths

- EVs are not zero-emission: electricity is counted at India's grid factor of **0.6751 kg CO₂ per kWh** (CEA CO₂ Baseline Database, FY 2025-26).
- Avoided emissions = reference journey − your journey, **rounded down** to whole grams.
- The formula and sources are shown to the user on every trip.
- $MEV is a prototype reward token, **not a certified carbon credit**.

### Fraud checks

- **Replayed trips:** an old trip's GPS data sent again fails the duplicate/replay check and cannot be recorded.
- **Impossible vehicle data:** EV efficiency outside 8–35 kWh/100 km, or a range outside 60–900 km, is refused.
- Also checked: sample completeness, movement consistency, distance plausibility and route consistency.

---

## Smart contract

| | |
| --- | --- |
| Contract | `MissionEVv2` |
| Network | Portal V3 testnet (chain ID 420420777) |
| Address | `0x0904244017324dc1bf7c611fe1236936ee65fc82` |
| Verify | `npm run contract:verify` (read-only check of on-chain code against the compiled artifact) |

No real `recordCommute` transaction has been sent yet; the web app runs in demo mode until the verifier key is configured.

---

## Tech stack

- **Web app:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS
- **Maps:** Leaflet with OpenStreetMap and OpenRailwayMap
- **Web3:** viem, MetaMask, EIP-712 signatures
- **Contract:** Solidity 0.8
- **Receipts:** Tesseract.js, run in the browser (images are never uploaded)
- **Charts:** Recharts
- **Tests:** Vitest (100+ tests, including the compiled contract in an in-process EVM) and browser end-to-end tests

---

## Getting started

```bash
git clone https://github.com/suneetbhardwaj-art/Mission_EV.git
cd Mission_EV
npm install
cp .env.example .env.local   # fill in values; never commit real keys
npm run dev                  # open http://localhost:3000
```

Other commands (check `package.json` for the exact names):

```bash
npm test                 # run the test suite
npm run build            # production build
npm run contract:verify  # verify the deployed contract
```

---

## Repository map

| Path | What it holds |
| --- | --- |
| `src/app` | Pages and API route handlers |
| `src/lib/carbon` | Emissions engine and emission factors |
| `src/server` | Verifier (oracle) logic |
| `contracts/` | Solidity contracts (deployed version in `contracts/proposed/MissionEVv2.sol`) |
| `tests/`, `e2e/` | Unit, contract and browser tests |
| `docs/` | Architecture and deployment notes |

---

## Privacy

- Location is read only after you press Start Trip.
- Trip coordinates are rounded to about 110 m.
- Ride receipts are read on your device and never uploaded.
- A vehicle registration number is optional and only a masked form is kept.

---

## What is real and what is simulated

**Real today:** deployed and verified contract on testnet, carbon engine with cited factors, verifier that recalculates before signing, MetaMask sign-in, on-device receipt reading, 100+ automated tests.

**Simulated and labelled:** demo accounts, simulated trips, redemptions (the contract has no redeem function yet), community analytics (synthetic data), metro and e-bus emission factors (placeholders).

---

## Roadmap

1. **Ride sharing with Proof-of-Ride:** car and bike owners fill empty seats and riders share only the fuel cost. Both phones must prove they travelled together (matching GPS, Bluetooth proximity, motion).
2. **Stronger checks:** match metro trips to metro lines and stations; detect fake locations in a native Android app.
3. **Fairer rewards:** rewards in proportion to CO₂ saved, measured against each person's usual travel, with capped bonuses.
4. **More Indian modes:** autos, e-rickshaws, shared autos, local trains.
5. **Easier for everyone:** Google sign-in, Hindi, no blockchain fees for users.
6. **Pilot:** 20–50 commuters in Delhi, real trips recorded on-chain, and a published calculation method.

---

## Acknowledgements

[Optional: earlier development history is in github.com/ManavNegi2807/missionev-app. Keep or remove this line as agreed with Manav.]

## Licence

MIT. See `LICENSE`.
