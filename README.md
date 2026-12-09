# Tà Xùa 2026 — Trip Planner V3

Static HTML/CSS/JavaScript, no build required. Data snapshot 2026-12-09, 23 activities, 11,575,000 VND before contingency. Missing end times default to 30 minutes; overnight events cross midnight.

## GitHub Pages
Settings → Pages → Deploy from a branch → develop → / (root) → Save. Expected URL: https://tranhoandz98.github.io/ta-xua-2026/ (verify after deployment).

## Google Calendar
Individual events use Google Calendar links. Download the ICS file and import it into Google Calendar on desktop for all 23 events. Direct bulk insert requires Google OAuth: enable Calendar API and Sheets API, configure consent screen and test users if applicable, create Web application OAuth client with authorized JavaScript origin https://tranhoandz98.github.io (no path), then enter its client ID in Cài đặt Google. No client secret is needed. Bulk inserts use stable event IDs; existing events are skipped, not updated. ICS reimports may duplicate events.

## Privacy and data
The public site contains itinerary, budget totals, room and cabin first names and packing assignments; no private phone numbers or Wi-Fi passwords. Contacts are retrieved only with the visitor's Google Sheets read authorization and existing sheet access. The source spreadsheet must stay restricted. Checklist and journal are local to each browser. Other pages use static snapshots, not live sync. Google OAuth tokens are not persisted. Review public information before sharing the site.

## Testing
Open index.html using a local HTTP server. Browser and real Google API tests require deployment and an OAuth client.