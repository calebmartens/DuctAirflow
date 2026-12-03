# Duct Airflow Calculator

Phone app for air balancing: enter duct traverse readings (m/s or Pa), get the flow in L/s and % of design, save each drop to a session log for the CAV, and export a PDF summary for the report.

## Install on your phone

1. Open the app link in **Chrome** (Android) or **Safari** (iPhone).
2. Android: tap the ⋮ menu → **Add to Home screen** / **Install app**.
   iPhone: tap **Share** → **Add to Home Screen**.
3. It opens full-screen like a normal app and works without signal once opened.

## How it works

- **Area** is rounded to 3 decimal places (round: π·d²/4, rectangular: W×H).
- **Flow (L/s)** = average velocity × area × 1000, rounded to the nearest L/s. Totals add up the rounded drop flows.
- **Pa readings** are velocity pressures, converted per point with v = 1.291 × √Pv (air at 1.2 kg/m³) before averaging.
- **% of design** is green within the tolerance band (default 100–110%), amber within 5% of it, red outside. The band can be changed in Settings.
- **Balance spread** = highest drop % − lowest drop % on the CAV, in percentage points.
- **Scan readings** is only in the Claude version: on-phone text recognition cannot read handwritten sheets reliably, so it is hidden in this version.

Logs are saved on each phone (in the browser), so each person keeps their own.
