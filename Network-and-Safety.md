# Network and Safety

## Local dashboard

v0.3.0 serves its compiled browser files and WebSocket telemetry from `127.0.0.1:8090` by default. Both the UI and telemetry remain on the local computer.

The WebSocket has no authentication or encryption. Do not modify the server to bind to a public interface or expose port `8090` to the internet or an untrusted network.

## Read-only boundaries

The browser dashboard, Mission Control overview, alarms, and Notes integration are read-only. They do not create maneuvers, change alarms, edit notes, select vessels, or control the craft.

The optional ESP32 bridge is different: it can stage and activate the abort action group. Its physical arm gates are safety controls, not a substitute for testing. Verify the complete path on a disposable craft.

## Update checks

The launcher can make a cached HTTPS request to GitHub's public Releases API. It sends no Mission Control telemetry or GitHub authentication token. Automatic checks can be disabled and **Check now** remains available.

## Local data

Mission Control can store settings, Notes favorites, update state, and DLL backups under `%LOCALAPPDATA%\WoobiesMissionControl`. The extracted Dashboard folder also holds its package-local Python environment and runtime logs.

Logs and settings can include local filesystem paths. Review and sanitize them before posting publicly.

## DLL repair

Install / Repair is deliberately limited to the three Mission Control service paths. It refuses to run while KSP is open, creates backups, and verifies replacements. Do not bypass those checks by manually copying unrelated DLL collections into GameData.
