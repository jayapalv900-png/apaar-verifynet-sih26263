# APAAR VerifyNet (Axiom) - prototype source

Team: Axiom. Smart India Hackathon 2026, problem statement SIH26263.
Public demo: https://apaar-verifynet-sih.netlify.app/

## What this is
A working browser prototype of an admission-record verification workflow. The
whole app is ONE file: `index.html` (HTML, CSS and JavaScript together).
There is no build step, no package install and no server code.

## Run it on your computer
Option A (simplest): double-click `index.html` and open it in Chrome, Edge,
Firefox or Safari (a recent version).

Option B (recommended, needed if Option A misbehaves): open a terminal in this
folder and run
    python3 -m http.server 8000
then open http://localhost:8000/ in your browser.
(On Windows you can use `py -m http.server 8000`.)

Internet is only used to load two Google Fonts. Offline, the app still works
with fallback fonts.

## Try it with the fictional test files
Open the "Intake & batch check" tab, choose a CSV file (or paste one) and upload the files in `test-data/`:
01 clean batch, 02 over-intake, 03 messy rows (some are skipped on purpose),
04 special-category, 05 dual enrolment, 06 duplicate rows, 07 missing headers
(rejected on purpose), 08 source pending.
All names and identifiers are made up (names end in "Demo"). Do not upload real
student data anywhere.

## What actually works in this prototype
- Rule-based checks (not AI) on admission records: intake limit, special
  category, duplicate and overlapping enrolment, required fields, identifier,
  dates and policy rules, with a risk score.
- Tabs: Overview, Intake & batch check, Resolution Desk, Verification
  Passport (with a sample certificate), Reports & policy, Consent & privacy (withdraw/grant), Mock sources
  (can be taken offline) and an Evidence ledger (tamper-evident) with a
  signature self-test (Web Crypto: SHA-256 and Ed25519).
- Data and the demo signing key are stored only in your own browser
  (localStorage). Clearing site data resets everything.

## What this is NOT
- No backend, no database, no real login and no server-side security.
- No real APAAR, DigiLocker, NAD or AICTE connection; sources are mocks.
- Intake limits and special-category ceilings are invented demo values.
- It is not an official or government system and has no compliance claim.
- The React / Spring Boot / PostgreSQL design in the pitch deck is a proposed
  plan only. None of it is built or included here.
- No measured accuracy or performance figures exist.

## Notes for the team
- Please do not enter real personal data. Use only the fictional test files.
- The signature self-test needs a recent browser with Web Crypto support;
  the app uses Ed25519 only if the browser supports it.
