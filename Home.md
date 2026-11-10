# Busclear

Technical documentation of Busclear. Users of the Home Assistant add-on find
their guide in [ha-addon/knx_monitor/DOCS.md](https://github.com/regetskcob/KNX-Monitor-Code/blob/main/ha-addon/knx_monitor/DOCS.md).
The same documents are published as the
[wiki](https://github.com/regetskcob/KNX-Monitor-Code/wiki), generated from
this folder on every release; changes go here.

## Overview

- [architecture.md](Architecture): the app, the server, how they reach the
  bus and where each part lives in the code.

## Runtime

- [addon-recording.md](Add-on-shared-bus-connection-and-continuous-recording): the add-on server, its permanent
  bus connection, recording and the WebSocket protocol to the views.
- [knx-box.md](Busclear-Box): the Raspberry Pi image: first boot, storage and
  compression, time without RTC, networking, services.
- [kberry.md](KNX-TP-on-a-Raspberry-Pi-with-the-Weinzierl-kBerry): KNX TP through the Weinzierl kBerry: Pi setup,
  FT1.2, cEMI, sending and receiving. Written to be reused in other projects.
- [desktop-platforms.md](Desktop-platforms-macOS-Linux-and-Windows): what differs on macOS, Linux
  and Windows.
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
  decryption example.
- [diagnostics-package.md](Diagnostics-package): what the diagnostics
  package contains and how it is anonymised.

## KNX and ETS

- [group-addresses.md](Group-address-schemes): naming schemes the app recognises.
- [mcp-server.md](MCP-server-for-AI-tools): the MCP server for AI tools: read-only
  access to history, findings and the project check.
- [xknx-editor.md](Working-with-the-XKNX-Editor): working with the XKNX Editor: importing
  `.xknx` projects and handing findings over.
- [ets-round-trip.md](Changes-from-Busclear-back-into-the-ETS-project): taking changes from Busclear
  back into the ETS project.

## Project

- [releasing.md](Releasing): how add-on, box and app releases are built and
  published.
- [release-security.md](Release-and-supply-chain-security): supply chain, signed images and
  how to verify them.
- [third-party-notices.md](Third-party-notices): code and data from other
  projects.
- Contributing: [../CONTRIBUTING.md](https://github.com/regetskcob/KNX-Monitor-Code/blob/main/CONTRIBUTING.md). Licence:
  [../LICENSE](https://github.com/regetskcob/KNX-Monitor-Code/blob/main/LICENSE), trademarks: [../TRADEMARKS.md](https://github.com/regetskcob/KNX-Monitor-Code/blob/main/TRADEMARKS.md).
