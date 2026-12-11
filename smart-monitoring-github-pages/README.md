# Smart Monitoring Dashboard

A responsive monitoring dashboard for factories, food businesses, cold-storage facilities, fuel sites, farms, and other operations that depend on machines, power, tanks, and stored stock.

The dashboard provides a visual prototype for production monitoring, cold-chain alerts, tank levels, generator and power status, maintenance, inventory, commercial packages, and operational reporting.

## Features

- Responsive light and dark themes
- Administrator sign-in with Supabase Auth
- Production output and stoppage monitoring
- Cold-room temperature and limit visualization
- Tank level and runway estimates
- Generator and mains-power status
- Machine-health and work-order views
- Packaging-stock reorder alerts
- Prioritized alert workflow
- AI evidence, safe ranges, and probability-ranked recommendations
- Shift, date, and production-line filters
- Forecasts, anomaly detection, and drill-downs
- CSV exports and printable monthly reports
- Configurable thresholds and audit history
- Customer onboarding, roles, billing previews, incidents, and multi-site workflows
- Commercial package and ROI calculator

## Project files

```text
index.html
supabase-js.js
smart-monitoring-supabase.sql
README.md
```

`index.html` contains the dashboard interface and browser-side application logic. `supabase-js.js` is the local Supabase browser client used by the dashboard.

## Current status

The dashboard currently:

- Supports Supabase administrator authentication
- Uses simulated operational data
- Does not receive readings from physical sensors
- Does not send SMS, WhatsApp, or email alerts
- Does not process real payments
- Uses illustrative commercial metrics and forecasts

The database schema in `smart-monitoring-supabase.sql` is ready for Supabase, but live sensor ingestion and notification integrations remain to be implemented.

## Supabase setup

1. Create a Supabase project.
2. Open **SQL Editor**.
3. Run `smart-monitoring-supabase.sql`.
4. Confirm that Row-Level Security is enabled on the public tables.
5. Confirm these tables are included in the `supabase_realtime` publication:
   - `devices`
   - `sensor_readings`
   - `alerts`
6. Create an administrator in **Authentication → Users**.
7. Add the administrator to `customer_members` with the `owner` role.

The dashboard configuration is in `index.html`:

```javascript
const SUPABASE_URL = "https://YOUR-PROJECT-ID.supabase.co";
const SUPABASE_ANON_KEY = "YOUR-PUBLISHABLE-KEY";
```

Use the Supabase **Project URL** and **Publishable key**.

Never place the Supabase **Secret key** or **service-role key** in `index.html`.

## Authentication configuration

In Supabase, open **Authentication → URL Configuration** and add the deployed dashboard URL.

Example for GitHub Pages:

```text
Site URL:
https://YOUR-GITHUB-USERNAME.github.io

Redirect URL:
https://YOUR-GITHUB-USERNAME.github.io/smart-monitoring-dashboard/**
```

Example for Netlify:

```text
Site URL:
https://smart-monitoring-1090.netlify.app

Redirect URL:
https://smart-monitoring-1090.netlify.app/**
```

## Run locally

The dashboard can be opened directly from `index.html`, but hosting it through a local web server is recommended.

Using Python:

```bash
python -m http.server 8080
```

Open:

```text
http://localhost:8080
```

## Deploy with GitHub Pages

1. Create a repository named `smart-monitoring-dashboard`.
2. Add `index.html` and `supabase-js.js` to the repository root.
3. Commit and push the files.
4. Open **Settings → Pages**.
5. Select:
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
6. Open the generated GitHub Pages URL.

## Deploy with Netlify

Create a deployment folder containing:

```text
index.html
supabase-js.js
```

Upload the folder or ZIP archive through Netlify's manual deployment page.

The entry file must be named `index.html` and must be at the root of the deployment package.

## Live sensor integration

The production data pipeline should be:

```text
ESP32 / sensor device
        ↓
HTTPS ingestion or MQTT gateway
        ↓
Supabase Edge Function
        ↓
PostgreSQL sensor_readings table
        ↓
Supabase Realtime
        ↓
Dashboard
```

The dashboard should eventually:

1. Authenticate the current user.
2. Load the user's permitted customer and sites.
3. Load recent readings from `sensor_readings`.
4. Subscribe to new readings and alert changes.
5. Mark devices offline when their latest reading becomes stale.
6. Display the actual sensor timestamp and data quality.
7. Replace the simulated `setInterval()` update with live data events.

## Alert delivery

Production alerts require a secure backend or Edge Function that:

- Validates threshold breaches
- Applies alert duration and escalation rules
- Creates alert records
- Sends SMS, WhatsApp, or email notifications
- Records delivery success or failure
- Prevents duplicate alerts

The service-role key must remain only in server-side code.

## Security notes

- Use Row-Level Security for every customer-facing table.
- Use customer-scoped database policies.
- Never expose the service-role or Secret key in browser code.
- Validate all sensor readings server-side.
- Use unique device credentials.
- Encrypt communications with HTTPS and WSS.
- Keep an offline reading buffer on devices.
- Review audit logs and access permissions regularly.
- Test backup restoration before production use.

## Recommended next milestones

1. Connect one temperature sensor to Supabase.
2. Display its readings in the dashboard.
3. Add realtime updates.
4. Add threshold alert creation.
5. Send one SMS or WhatsApp alert.
6. Add offline-device detection.
7. Add tank, power, vibration, and production sensors.
8. Add real customer billing and automated reports.
9. Complete security and production testing.

## Disclaimer

All operational figures, forecasts, commercial metrics, service levels, and recommendations in the current prototype are illustrative. Replace them with verified data before presenting them to customers or investors.
