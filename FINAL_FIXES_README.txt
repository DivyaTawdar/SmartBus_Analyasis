SMARTBUS FINAL UI / ANALYTICS FIXES
===================================

Scope intentionally limited to the requested items:

1. Shared sidebar theme updated to SmartBus Teal + Coral:
   - Deep navy sidebar background
   - Teal active navigation highlight and section headings
   - Coral brand accent
   - Consistent icon/menu spacing and hover states
   - Existing menu groups and Attendance's three submenus preserved
2. Replaced the Live Tracking sidebar item with Route Planning, linking to the existing Route Management page.
3. Analytics no longer depends on FastAPI running on port 8001 for occupancy summaries/charts.
   - Occupancy KPI values and bus-wise analytics are calculated directly from Django database records.
   - Weekly attendance selector allows selecting any week; weekly and date-wise attendance views recalculate from saved attendance records for that selected week.
4. Occupancy page redesigned:
   - Occupancy Control Center summary cards
   - 7-day recorded occupancy trend chart
   - Assigned-roster utilization shown separately from actual recorded onboard utilization
   - Capacity warning statuses
   - Daily manual snapshot save/update
5. Saving manual occupancy for the same bus/date now updates the existing daily manual snapshot and consolidates duplicates.
   Attendance-derived daily snapshots also consolidate duplicates.

No unrelated pages, features, models, or migrations were intentionally changed.

RUN:
From the SmartBus_Advanced folder:
  venv\Scripts\activate
  python manage.py migrate
  python manage.py runserver

Open:
  http://127.0.0.1:8000/

Notes:
Django runtime testing was not available in the editing environment because Django is not installed there.
All Python files passed syntax compilation. Please run the project locally and verify the updated Analytics and Occupancy pages against your local database.
