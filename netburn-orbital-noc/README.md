# NetBurn Orbital NOC v3

Hosted dashboard: https://akash870547-hue.github.io/netburn-orbital-noc/ (requires GitHub Pages to publish the main branch root).

This revised static dashboard preserves the simple/hacker modes, orbital view, four telemetry panels, throughput chart, session ledger and CSV export. The original continuous public CDN download engine has been replaced with a 60-second offline simulation that generates no network traffic. Simulated bytes never enter the real monthly ledger.

## Real usage records
Enter measured usage manually, import a JSON file, or record the current document's browser-reported transfer size if available. Import format:

```json
{"records":[{"id":"phone-session-001","timestamp":"2026-12-25T10:00:00+05:30","label":"Example app","bytes":"12500000","durationMs":10000,"source":"device export"}]}
```

Use only measured data from devices you own. `durationMs` can be null if unknown. Bytes are exact integer strings. Duplicate IDs are deduplicated; conflicting IDs are rejected. The calendar month uses local timezone. Decimal unit definitions are used; throughput in Mbps equals bytes × 8 / elapsed seconds / 1,000,000. The aggregate speed is a duration-weighted average of timed records, not the physical line speed.

## Limitations
No native OS collector, automatic cross-device sync, packet capture, or public CDN burner. Records stay in browser storage; do not commit private telemetry to GitHub. The offline replay is for visualization and calculation validation only. The calculation engine passed 12 direct unit checks; browser/device integration has not been verified.
