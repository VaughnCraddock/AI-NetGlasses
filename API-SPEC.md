# AI NetGlasses — API Specification

Status: Draft v0.1 — 2026-11-28
Owner: Vaughn Craddock (VaughnCraddock/AI-NetGlasses)
Base project: fork of NetLens (bearyjd/netlens-android), AGPL-3.0

## 1. Purpose

AI NetGlasses adds a general-purpose, authenticated API to the NetLens Android
network diagnostics toolkit. ANY AI assistant or automation the phone's owner
chooses — their Muse, a local model, Home Assistant, a script — can connect
to the app and run network scans and diagnostics on whatever network the
phone is currently connected to.

The API is not tied to any one AI vendor. It is a plain, documented,
versioned HTTP/JSON API with a published OpenAPI description, so any client
that can make an HTTPS request and present a token can use it.

## 2. Design principles

1. **Local first.** The API server runs on the phone. It is reachable only on
   the local network and on the owner's Tailscale network. It never listens
   on the public internet, and there is no cloud relay and no account system.
2. **Off by default.** The owner turns the API on in the app and creates each
   client explicitly. Nothing is reachable before that.
3. **Owner stays in control.** Every client has a name, a token, and scopes
   chosen by the owner, and can be revoked instantly. Every API-triggered
   scan is visible in the app, attributed to the client that asked for it.
4. **Same engines as the UI.** The API calls the same scan engines the app's
   screens use. No separate, divergent scanning code.
5. **Results are data.** Every job returns one clean JSON document, stable
   enough for a client to diff against earlier scans of the same network.

## 3. Reaching the API

Two supported paths, same API either way:

- **Local network:** the app advertises itself via mDNS/Bonjour as
  `_netglasses._tcp` on the LAN, including the API port and API version in
  the TXT record. A client on the same network can discover the phone
  without knowing its IP address.
- **Tailscale:** the client calls the phone's tailnet address (100.x or its
  MagicDNS name) on the API port. This works from anywhere the owner's
  tailnet reaches, with Tailscale's encryption and device identity as an
  outer layer. The API token is still required — tailnet membership alone
  does not grant access.

Transport: HTTPS from v1 (decided by the owner, 2026-11-28). The app
generates its own certificate on first enable; the certificate fingerprint
is shown in the app, included in the pairing QR code, and published in the
mDNS TXT record so clients can pin it instead of blindly trusting it.
Tailscale traffic is additionally encrypted end to end by Tailscale itself.

Default port: 8734 (configurable in the app; the chosen port is what mDNS
advertises).

## 4. Authentication and scopes

- The owner creates **API clients** in the app: a display name (e.g. "My
  Muse", "Home Assistant"), a generated token (shown once, stored hashed
  on the phone), and a set of scopes.
- Clients authenticate with `Authorization: Bearer <token>`.
- Pairing shortcut: the app can show the token as a QR code for the owner to
  hand to their own setup flow. Tokens are never transmitted anywhere by the
  app itself.
- Scopes:
  - `status` — read-only state: API status, current network info, public IP
    info, VPN/DNS-leak status, security posture, cell info.
  - `scan` — everything in `status`, plus diagnostics and scanning: ping,
    DNS lookup, traceroute, speed test, HTTP tester, TLS inspector, LAN
    scan, device inventory reads, mDNS browser, port scans, Wi-Fi analyzer,
    Wi-Fi audit, IP reputation, Wake-on-LAN, endpoint monitor results,
    history and network log reads.
  - `vuln` — everything in `scan`, plus vulnerability checks (section 6.4)
    and deep/full-range port scans of a single host.
- A request outside a client's scope returns `403` with the missing scope
  named. A request with no or an unknown token returns `401`.
- **Notes sharing switch (owner decision, 2026-11-28):** device names and
  tags are shared with any `scan`-scope client, but a device's free-text
  notes are private by default. The owner controls notes access per client
  AND per device — a switch on each device, for each API client: yes for
  this client to see this device's notes, no for the others. The `notes`
  field is simply absent from API responses unless that switch is on for
  the requesting client and that device. Where the switch is on, the
  client receives the device's complete, full notes — there is no
  partial or redacted tier (owner decision, 2026-11-28).

## 5. Feature surface (approved 2026-11-28)

The API exposes the full NetLens toolkit, grouped as follows:

### 5.1 Connection and status (`status` scope)
- API/app status and version
- Current network: SSID, BSSID, IP, subnet/CIDR, gateway, DNS servers,
  link speed, signal strength, band/channel
- Public IP info and geolocation (via the app's existing IP info source)
- WHOIS for a domain or IP
- VPN status and DNS leak test result
- Security posture score with factor breakdown
- Serving cell tower metrics and signal

### 5.2 Diagnostics (`scan` scope)
- Ping — single or continuous, packet count configurable
- DNS lookup — A, AAAA, MX, TXT, CNAME and other record types
- Traceroute with hop geolocation
- Speed test — download, upload, latency
- HTTP tester — custom method/headers/body, full response inspection
- TLS inspector — certificate chain, expiry, cipher suites for any host

### 5.3 Discovery and scanning (`scan` scope)
- LAN scan of the phone's current subnet (MAC vendor identification)
- Device inventory — the app's persistent list with owner names/tags/notes
- mDNS browser — Bonjour/.local services on the network
- Port scan — TCP connect scans: top ports, custom list; full 1–65535 only
  under `vuln` scope and only for a single host
- Wi-Fi analyzer — nearby APs: SSID/BSSID, band, channel and width, signal,
  security type, vendor; channel congestion view

### 5.4 Security checks
- Wi-Fi audit (`scan` scope) — weak ciphers, WPS enabled, open networks,
  duplicate-SSID/possible rogue AP signals
- IP reputation (`scan` scope) — via the owner's own AbuseIPDB key, as in
  the app today
- Vulnerability checks (`vuln` scope) — see 6.4

### 5.5 Actions and records (`scan` scope)
- Wake-on-LAN — send a magic packet to a MAC address (this is an action,
  not a read; it is logged like a scan)
- Endpoint monitor — current status and history of monitored endpoints
- History — past scan results stored by the app
- Network log — connection change history

### 5.6 API-layer additions (not in upstream NetLens)
- Scan job control — start, poll progress, cancel, fetch results (section 6)
- Vulnerability checks (6.4)
- Scheduled scans — later phase; not in API v1

## 6. Job model and endpoints

Long-running work (scans, speed test, traceroute, vuln checks) runs as a
**job**. Short reads (status, network info) answer immediately.

Base path: `/v1`

| Method | Path | Scope | Purpose |
|---|---|---|---|
| GET | `/v1/status` | status | App/API status, version, phone's current network summary |
| GET | `/v1/network` | status | Full current-connection detail |
| GET | `/v1/public-ip` | status | Public IP info |
| POST | `/v1/lookup/whois` | status | WHOIS query |
| POST | `/v1/diag/ping` | scan | Ping job |
| POST | `/v1/diag/dns` | scan | DNS lookup (fast; may answer inline) |
| POST | `/v1/diag/traceroute` | scan | Traceroute job |
| POST | `/v1/diag/speedtest` | scan | Speed test job |
| POST | `/v1/diag/http` | scan | HTTP tester request |
| POST | `/v1/diag/tls` | scan | TLS inspection |
| POST | `/v1/scans/lan` | scan | LAN scan job |
| GET | `/v1/devices` | scan | Device inventory |
| POST | `/v1/scans/mdns` | scan | mDNS browse job |
| POST | `/v1/scans/ports` | scan (vuln for full range) | Port scan job |
| POST | `/v1/scans/wifi` | scan | Wi-Fi survey job |
| POST | `/v1/scans/wifi-audit` | scan | Wi-Fi audit job |
| POST | `/v1/scans/vuln` | vuln | Vulnerability check job |
| POST | `/v1/actions/wake` | scan | Wake-on-LAN |
| GET | `/v1/monitors` | scan | Endpoint monitor status/history |
| GET | `/v1/history` | scan | Past results |
| GET | `/v1/jobs/{id}` | matches job | Job state, progress, and result when complete |
| DELETE | `/v1/jobs/{id}` | matches job | Cancel a running job |

### 6.1 Job object

```json
{
  "id": "job_01J...",
  "type": "lan_scan",
  "state": "running",
  "progress": 0.42,
  "client": "My Muse",
  "started_at": "2026-11-28T23:40:00-05:00",
  "finished_at": null,
  "result": null,
  "error": null
}
```

States: `queued`, `running`, `complete`, `failed`, `cancelled`.

### 6.2 LAN scan result (shape)

```json
{
  "network": { "ssid": "HomeWiFi", "subnet": "192.168.1.0/24", "gateway": "192.168.1.1" },
  "hosts": [
    {
      "ip": "192.168.1.20",
      "mac_vendor": "Sonos, Inc.",
      "hostname": "kitchen-speaker.local",
      "name": "Kitchen speaker",
      "services": ["sonos", "airplay"],
      "first_seen": "2026-11-20T19:02:11-05:00",
      "is_new": false
    }
  ]
}
```

Notes: Android 10+ does not expose other devices' MAC addresses or the ARP
cache to apps; results carry IP, vendor (where derivable), hostname and
advertised services, matching what the app itself can show. `is_new` is set
against the app's device inventory, which is what makes scan diffing useful
to a client.

### 6.3 Wi-Fi survey result (shape)

Per AP: SSID, BSSID, band, channel, channel width, signal (dBm), security
(WPA3/WPA2/WPA/open), WPS flag, vendor OUI. Plus a congestion summary per
channel. Android throttles Wi-Fi scans; surveys are on-demand jobs, never a
continuous stream.

### 6.4 Vulnerability checks (`vuln` scope) — "vuln-lite", no root

- Service/version detection on open ports, matched against known-CVE data
- TLS checks across hosts: expired/self-signed certs, weak ciphers
- Risky-service flags: Telnet, FTP, SMB, RDP, unauthenticated RTSP/HTTP
  admin panels
- Nuclei-style template checks against discovered web services (later phase
  within this scope)

Hard platform limits, stated plainly: without root there are no raw-packet
scans (no SYN/UDP/OS fingerprinting of the nmap kind), no Wi-Fi monitor
mode, and therefore no handshake capture or deauth testing. The API does
not pretend otherwise.

## 7. Safety defaults

- Local subnet is the default scan boundary. Wider targets require the
  `vuln` scope AND the owner's in-app "allow off-subnet targets" setting.
- Rate limits: one running scan job per type at a time; port scans are
  throttled to a polite connect rate, especially important on work or guest
  networks.
- Every API job appears in the app UI and history with the requesting
  client's name. There is no silent mode.
- The API server runs as a foreground service with a persistent
  notification while enabled, and asks for a battery-optimization exemption
  so scans are not killed mid-run.
- Permissions used are the app's existing ones (Nearby Wi-Fi Devices /
  Location for SSID and Wi-Fi results, network access, foreground service).

## 8. Versioning of the API and the app

- API is versioned in the path (`/v1`). Breaking changes get a new version;
  `/v1` never changes shape under a client.
- App releases follow the project versioning rule (set 2026-11-28): every
  milestone is a tagged GitHub Release with the full source archive and the
  signed APK attached, plus a plain-language changelog.
- An OpenAPI 3 description of this spec ships in the repo (`docs/openapi.yaml`,
  to be generated alongside the implementation) so client authors — human or
  AI — can generate clients and mocks.

## 9. Decisions and open questions

Decided by the owner, 2026-11-28:
- HTTPS from v1 (see section 3).
- One token per client, scopes attached to the client (see section 4).
- Device notes: names/tags shared with `scan` clients; notes shared only
  per client, per device, via an owner-controlled switch, default off —
  and where the switch is on, the full notes are shared, with no partial
  tier (see section 4).
- Job results: polling only in v1 — clients hold and poll `GET /v1/jobs/{id}`
  for results. No webhooks in v1; a push option can be added in a later
  version without breaking `/v1`.

All design questions in this section are now decided.
