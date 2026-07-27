# iThink Logistics — CRO Sales Dashboard

Live sales dashboard for iThink Logistics, powered by Google Sheets.

## Live URL
Once deployed: `https://YOUR_GITHUB_USERNAME.github.io/ithink-dashboard`

## How it works
- Data source: Google Sheets (Daily Log tab)
- Hosting: GitHub Pages (free, permanent URL)
- No backend, no API keys, no server required
- Refreshes live from Google Sheets on every page load

## Setup
1. Open your Google Sheet → Share → "Anyone with the link" → Viewer
2. Open the dashboard URL
3. Paste your Google Sheet URL → Connect
4. Done — bookmark the URL and share with your team

## Updating data
Reps fill the `Daily Log` tab in Google Sheets each evening.
Open the dashboard URL and hit Refresh — data updates instantly.

## Columns expected in Daily Log tab
| Column | Description |
|--------|-------------|
| Date | DD/MM/YYYY |
| Rep name | Full name of the rep |
| Calls made | Number of calls |
| WhatsApp msgs | Number of WhatsApp messages |
| Emails sent | Number of emails |
| Demos booked | Number of demos booked |
| Follow-ups done | Number of follow-ups completed |
| Deals updated in CRM | Number of CRM updates |
| New registrations | New accounts registered |
| Pipeline coverage (x) | Pipeline coverage multiple |
| Notes / blockers | Any notes or blockers |
