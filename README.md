# SmartBus Advanced – Development Build

SmartBus is a Django transport-management application with existing FastAPI services. This ZIP contains the original project plus the implemented development enhancements documented in `documentation/CHANGELOG.md`.


## What's implemented in this build

- Digital-pass student autocomplete by partial student name or Student ID; selecting a student auto-fills ID, registered phone/email, class, course/year, route and registered pickup stop.
- Authenticated common student-search API for admin workflows.
- Standalone full-screen user live-tracking map (`/bus-tracker/` and `/live-tracking/`) without dashboard sidebar.
- Actual GPS only: no fabricated fallback coordinates. A bus appears LIVE only while its latest GPS update is fresh.
- Mobile driver GPS console (`/driver-tracker/`), login protected, browser GPS permission and coordinate validation.
- Optional Bearer token for GPS ingestion.
- Assigned occupancy baseline, manual occupancy snapshots, and attendance-derived occupancy snapshots.
- Historical occupancy prediction API baseline (transparent statistical fallback, not a trained model).
- Route-management view uses the existing routes template.
- AI/ML occupancy training pipeline included (requires a suitable dataset).
- Experimental next-stop ETA proxy model training and optional integration; source GPS dataset is synthetic and has no observed arrival labels, so it is not validated operational ETA.

## Windows setup

Open CMD in the project root (the directory containing `manage.py` and `requirements.txt`):

```cmd
python -m venv venv
venv\Scripts\activate
set SSL_CERT_FILE=
set REQUESTS_CA_BUNDLE=
set CURL_CA_BUNDLE=
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python manage.py check
```

The original settings target PostgreSQL by default. Configure the `SMARTBUS_DB_*` environment variables shown in `.env.example` for the PostgreSQL database you use. `.env` is not automatically loaded. The included `db.sqlite3` is preserved from the source package but is an older, empty schema and is not the configured default.

**Database safety:** back up your operational database before migrations. Do not delete/reset/replace the included or operational database. Migration/schema compatibility must be verified against the target database.

Run:

```cmd
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

- Public pass application: `/apply-bus-pass/`
- User live tracking: `/bus-tracker/` (also `/live-tracking/`)
- Driver GPS console: sign in and open `/driver-tracker/`
- Admin dashboard: `/dashboard/`

## GPS

Browser GPS is available only after device location permission and (for non-localhost deployment) HTTPS. The API validates coordinate and speed ranges and accepts only active buses. Optional `SMARTBUS_GPS_API_TOKEN` must be set to a long random secret in production. See `documentation/GPS_TRACKING_GUIDE.md`.

## AI/ML

The occupancy API uses an explicitly labeled historical statistical baseline. The training script in `AI_ML/training/` is a Random Forest regression pipeline and requires a real CSV dataset described in `AI_ML/datasets/README.md`. No downloaded dataset or trained model is included; no model accuracy is claimed.

## Documentation

- `documentation/PROJECT_SETUP.md`
- `documentation/DIGITAL_PASS_WORKFLOW.md`
- `documentation/GPS_TRACKING_GUIDE.md`
- `documentation/AI_ML_DOCUMENTATION.md`
- `documentation/CHANGELOG.md`
- `documentation/PHASE_STATUS.md`
- `documentation/TEST_REPORT.md`

## Known unfinished work

This is a development build, not a finished production release. Runtime Django tests/migrations and browser end-to-end tests were not executed in the build environment. Historical bus assignment backfill dates are inferred from student creation dates when available and are not verified transfer history. Driver-to-bus authorization, full pass/QR security review, notifications, road-network map matching, real traffic feeds, actual-arrival ETA dataset/model validation, and comprehensive API security review remain pending. See `documentation/PHASE_STATUS.md`.

## Weekly bus-wise attendance (updated)

The Attendance page now uses the shared SmartBus layout/sidebar and provides a fixed Monday–Sunday bus sheet. Select a bus and week, mark each applicable student/date Present or Absent, use bulk mark buttons for the selected date, save, print, or export CSV. Sunday is displayed as a holiday by default. Saved attendance is sourced from Django's database, not a hardcoded FastAPI URL.


### Bus assignment history and demo records

Bus assignment history is recorded so previous weekly attendance can remain visible when a student changes buses. Existing bus assignment records are backfilled by migration `0012`; the backfill date is based on the student's created date where available and should not be interpreted as verified historical transfer data.

To safely top up class records to 60 students (only missing records are created):

```cmd
python manage.py generate_demo_students --target 60
```

To target a class only:

```cmd
python manage.py generate_demo_students --target 60 --class LKG
```

Generated IDs are prefixed `DEMO-`; generated students and parents use unique student/parent phone numbers and student emails. Existing records are preserved. Demo records are not automatically assigned to a bus unless an active bus has spare capacity.

## ETA dataset experiment

The referenced repository dataset is synthetic. Its GPS CSV includes bus/route IDs, latitude, longitude, timestamp and speed; its route CSV contains route stop names and coordinates. It does not include observed next-stop arrival labels. The new experimental trainer therefore derives a distance/speed proxy target, compares a Random Forest with the distance/speed baseline, and reports the limitation explicitly.

Place the downloaded CSVs in `AI_ML/datasets/` and run:


```cmd
python AI_ML/training/train_eta_proxy_model.py --gps AI_ML/datasets/bus_gps_data.csv --routes AI_ML/datasets/route_data.csv
```

The model artifact is optional. Live tracking uses route stop coordinates and the current real GPS point to estimate next-stop distance/ETA; it falls back to a transparent distance/speed estimate when no model artifact is available. Route direction is inferred from stop order and is not road-network map matching.
