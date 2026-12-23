# Busclear

Technical documentation of Busclear. Users of the Home Assistant add-on find
their guide in [ha-addon/knx_monitor/DOCS.md](https://github.com/regetskcob/Busclear-Code/blob/main/ha-addon/knx_monitor/DOCS.md).
The same documents are published as the
[wiki](https://github.com/regetskcob/Busclear-Code/wiki), generated from
this folder on every release; changes go here.

## Overview

- [architecture.md](Architecture): the app, the server, how they reach the
  bus and where each part lives in the code.

## Runtime

- [addon-recording.md](Add-on-shared-bus-connection-and-continuous-recording): the add-on server, its permanent
  bus connection, recording and the WebSocket protocol to the views.
- [event-channel.md](Event-channel): the event channel `/ws/events` for
  automations without Supervisor (Home Assistant Container, ioBroker): format,
  access, sequence numbers, slow clients.
- [watchers.md](Watchers): watcher rules shared by app, add-on and box: the
  kinds (group address, flags, new senders), the file `watch_rules.json` and
  how older versions stay quiet.
- [health-check.md](Health-check-on-the-server): the health check the server runs for
  Home Assistant without the app: switching it on, the rules, the routes below
  `/api/ha/health`, the result format.
- [knx-box.md](Busclear-Box): the Raspberry Pi image: first boot, storage and
  compression, time without RTC, networking, services.
- [kberry.md](KNX-TP-on-a-Raspberry-Pi-with-the-Weinzierl-kBerry): KNX TP through the Weinzierl kBerry: Pi setup,
  FT1.2, cEMI, sending and receiving. Written to be reused in other projects.
- [desktop-platforms.md](Desktop-platforms-macOS-Linux-and-Windows): what differs on macOS, Linux
  and Windows.
- [tap-points.md](Tap-points): several connections to one installation:
  merging, the self-measuring window, gaps, Data Secure, sending, limits.
- [performance.md](Performance-under-bus-load): behaviour under bus load.
- [resilience-tests.md](Resilience-tests-on-real-hardware): tests on real hardware
  (add-on watchdog, rollback of the box setup, add-on upgrade).

## Data and security

- [security.md](Security): encryption at rest, backups, app lock, KNX IP
  Secure and Data Secure, access to add-on and box, read-only mode, outbound
  connections, reporting vulnerabilities.
- [keys.md](Keys): the keys that tell installations, boxes and app
  instances apart, who creates them and where they travel.
- [backup-format.md](Backup-file-format-.knxbackup): the `.knxbackup` file format, with a
  decryption example, and the box backup (whole box or container, restore,
  encrypted KNX Secure keys).
- [diagnostics-package.md](Diagnostics-package): what the diagnostics
  package contains and how it is anonymised.
- [handover-format.md](Handover-package-fault-report-and-customer-files-.knxhandover-.knxreport-.knxcustomers): the file formats `.knxhandover`
  (handover package), `.knxreport` (fault report) and `.knxcustomers`
  (customer files for a second own device), with a decryption example,
  limits and compatibility rules.
- [floor-view.md](Bus-on-the-floor-plan): the bus on a floor plan: states, the open
  file format `floor_view.json`, the server endpoints and the dashboard card.

## KNX and ETS

- [group-addresses.md](Group-address-schemes): naming schemes the app recognises.
- [switch-cycles.md](Switching-cycles-per-relay-channel): switching cycles per relay channel:
  which channels count, how changes are counted, the assumed relay life and
  the wear hints.
- [device-operation.md](Operating-devices-from-their-drawing-channel-check): operating actuators and push
  buttons from their drawing, the channel check and the rooms page: what is
  sent, how success is confirmed, what is never sent, why a display may be wrong.
- [locks.md](Locks-who-locked-what-when): locks: which addresses count, how lock periods are
  read from the recording, turning the reading around, limits.
- [before-after.md](Beforeafter-comparing-the-state-of-an-installation): freezing the state of an installation
  and comparing it later: changed values, silent devices.
- [heating-check.md](Heating-check-per-room): the heating check per room: which
  addresses count, the verdicts and their thresholds, limits.
- [dali.md](DALI-lighting-through-KNX): DALI lighting behind a KNX-DALI gateway: decoded datapoint
  types, the model in `dali.json`, alarms, the emergency lighting log, gateway
  profiles.
- [mcp-server.md](MCP-server-for-AI-tools): the MCP server for AI tools: read-only
  access to history, findings and the project check.
- [xknx-editor.md](Working-with-the-XKNX-Editor): working with the XKNX Editor: importing
  `.xknx` projects and handing findings over.
- [ets-round-trip.md](Changes-from-Busclear-back-into-the-ETS-project): taking changes from Busclear
  back into the ETS project.

## Project

- [purchases.md](Purchases): Plus and Pro in the App Store and on Google
  Play without an account or server: products, expiry, what counts offline.
- [releasing.md](Releasing): how add-on, box and app releases are built and
  published.
- [release-security.md](Release-and-supply-chain-security): supply chain, signed images and
  how to verify them.
- [third-party-notices.md](Third-party-notices): code and data from other
  projects.
- Contributing: [../CONTRIBUTING.md](https://github.com/regetskcob/Busclear-Code/blob/main/CONTRIBUTING.md). Licence:
  [../LICENSE](https://github.com/regetskcob/Busclear-Code/blob/main/LICENSE), trademarks: [../TRADEMARKS.md](https://github.com/regetskcob/Busclear-Code/blob/main/TRADEMARKS.md).
