# SmartBus UI Update Notes

## Changes made
- Updated the shared sidebar to a premium navy + blue/cyan gradient style.
- Added the Live Tracking sidebar link back; it remains available as a menu item and is not shown as a fake live map on the dashboard.
- Added the shared sidebar to selected standalone admin create/edit/delete/detail pages that previously lacked it.
- Redesigned the dashboard to match the provided reference layout: welcome banner, glossy gradient KPI cards, Transport Operations Center, today's summary, bus occupancy, real weekly attendance chart, recent saved attendance, and alerts/exceptions.
- Dashboard statistics, occupancy/roster, attendance summaries, and recent records are calculated from the Django database; no fake GPS or hard-coded weekly chart values are used.
- Kept existing attendance submenus and Settings/Route Planning entries.

## Run
```bat
venv\Scripts\activate
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/

## Validation
- Python source syntax compilation was checked.
- ZIP contents/integrity were checked.
- Django runtime checks were not run in this environment because Django is not installed here; verify locally after activating your project environment.
