# 0xByte Forensics — hosted dashboard

Open the GitHub Pages site at https://akash870547-hue.github.io/0xbyte-forensics/ once Pages has published the main branch root.

The hosted dashboard provides a synthetic demo, application ledger, forensic timeline, read-only telemetry terminal, anomaly findings and JSON export. Use Import evidence to load a `0xbyte.evidence.v1` JSON export from the separate Android collector. Imported records remain in browser memory and are not uploaded; reload clears them. Demo records are not measured network usage.

The hosted dashboard does not collect device-wide network traffic, does not synchronize devices, and cannot determine exact domain or packet-level activity. Android collection requires the native app and Usage Access permission; Windows collection requires a future native agent. Do not publish personal telemetry or evidence exports to this public repository.
