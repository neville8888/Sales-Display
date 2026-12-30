# Leverage Homes · Sales Display

A no-login copy of the two Salesforce dashboards (Daily/Weekly and Monthly/Quarterly Sales Dashboard (Display)) for the sales TV and for Rocco.

- Data: Google Sheet "Homes Dashboard PT1 (Sales Display)" (1PHs79fyTNXbkDYRtv1Q4zK_coNx4LCfuPICt5vtHV4s). One tab per Salesforce report, imported by Coefficient every hour.
- The sheet must be shared "Anyone with the link → Viewer".
- The page re-reads the sheet every 10 minutes.
- Views: `?view=monthly` opens Monthly/Quarterly; `?rotate=1` switches views every 45 seconds (for a TV).
- Targets and colors match the Salesforce dashboard components (edit `BANDS` and `GAUGES` in index.html).
