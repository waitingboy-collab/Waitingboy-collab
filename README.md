# Hi, I'm Radoslav 👋

### QA Engineer (in progress) & Full-Stack Developer 🚀

I'm a freelance developer building digital solutions for small businesses (bars, restaurants, local shops), currently transitioning into QA Engineering.

- 🔭 **Currently building:** an Android heuristic scanner for stalkerware detection, a Telegram bot (TG Fake Checker) that catches AI-generated fake/romance-scam profiles using behavioral heuristics, and the SEV&BRO car wash booking system
- 🌱 **Currently studying:** AI-First Programming (SoftUni) → QA Automation → DevOps
- 🎯 **Goal:** Junior QA Engineer role in Bulgaria
- 🛠️ **Stack:** Kotlin/Jetpack Compose · C#/.NET · Python · JavaScript/Tailwind · Supabase · Vercel · Playwright (C#) for QA automation
- 🧪 **QA background:** black-box testing, boundary value analysis, equivalence partitioning, regression testing
- ✈️ **Also:** drone pilot & aerial videographer — [Radoslav Aerial Videography](https://www.youtube.com/)

---

## 📌 Featured Projects

| Project | Description |
|---|---|
| **SEV&BRO** | Car wash booking system — Kotlin/Jetpack Compose + Supabase + Vercel, geolocation gating, real-time notifications |
| **Digital Menu** | White-label QR digital-menu platform (JS/Tailwind/Supabase), multi-tenant config, sold on Gumroad |
| **StalkerwareScanner** | Android app detecting stalkerware via known-package matching, hidden app & permission-abuse heuristics |
| **TG Fake Checker** | C# Telegram bot (WTelegramClient) detecting fraudulent/AI-generated profiles, with reverse-image search |
| **BG-RouteMaster Pro** | Route & fuel calculator, fully documented with QA test cases, root-cause analysis, and regression testing |
| [**radoslav-portfolio**](https://waitingboy-collab.github.io/radoslav-portfolio) | Portfolio site for freelance digital solutions |

---

## BG-RouteMaster Pro | QA Documentation & Methodology

### GPS Localization & Road Route Validation Report

#### 1. Test Process Summary & Root Cause Analysis

During development of the geo-localization module in **BG-RouteMaster Pro**, a critical logical defect was identified: the software miscalculated total distances compared to real-world navigation systems.

- **Root Cause:** The initial model assumed a fixed zero point (Kardzhali) and returned straight-line distance instead of actual road distance when tested 46 km away.
- **Resolution:** Implemented a dynamic algorithm using the **Haversine formula** with a **Road Curvature Coefficient (1.28)** optimized for the Bulgarian road network.

#### 2. Executed Test Cases

| ID | Test Description | Expected Result | Initial Status | Final Status |
|---|---|---|---|---|
| TC-01 | Base destinations (start: Kardzhali center) | Match Google Maps (e.g., Burgas: 245 km) | 🔴 MISMATCH | 🟢 SUCCESS |
| TC-02 | Browser GPS module test | Accurate Lat/Lng via Geolocation API | 🟢 SUCCESS | 🟢 SUCCESS |
| TC-03 | 46 km deviation from center | Recalculate route without Kardzhali mask | 🔴 WRONG KM | 🟢 FIXED |
| TC-04 | Road Coefficient (1.28) model | Straight-line → real road curve conversion | 🟢 SUCCESS | 🟢 SUCCESS |
| TC-05 | Boundary Value Analysis (speed limits) | Warning triggers exactly at legal threshold | 🟢 SUCCESS | 🟢 SUCCESS |

#### 3. QA Methodology Applied

**Black-Box Testing**
- Equivalence Partitioning: grouped destinations by region to validate UI clustering
- Boundary Value Analysis: tested speed inputs exactly at legal thresholds (90/91 km/h)

**Integration Testing**
- Validated data flow between the browser GPS sensor and the internal route database

**Regression Testing**
- Re-ran the full test suite after the formula fix to confirm no breakage in arrival-time and fuel-cost calculations

#### 4. How to Verify This Project (Manual Testing)

1. Open the live app (link in repo "About")
2. **Happy Path (TC-01):** select a destination, enter fuel consumption, verify km/cost match real navigation data
3. **Boundary Value (TC-05):** input 140 km/h then 141 km/h, verify warning triggers correctly
4. **Integration Check:** open DevTools console, allow location access, verify Geolocation API populates fields without errors

#### 5. Conclusion

Following the shift from offset-based to direct terrestrial triangulation, the application meets accuracy standards and is stable for production.

---

📫 Reach me via [GitHub](https://github.com/waitingboy-collab) or my [portfolio](https://waitingboy-collab.github.io/radoslav-portfolio)
