# HouseMe! — security

**Owner:** Adam, Andrei
**Project board:** https://github.com/users/Yayky/projects/1
**Documents:** https://github.com/Yayky/houseme-docs

Requirement IDs below refer to `docs/ANALYSIS.md` section 6 in the docs repo. How each one is meant to
work is in `docs/DESIGN.md`. When something here disagrees with the design, fix the design too — a
design document nobody updates stops being evidence.

**Requirements owned here:** M15, M16, M17, M19, S9, S10, S13

## What lives here

```
threat-model/   asset list, OWASP mapping, findings
firewall/       pfSense rule tables and exports
waf/            ModSecurity config and CRS tuning notes
testing/        scan logs, reports, rules of engagement
privacy/        the written privacy position
```

## Where to start

Two published lists, worked through item by item, saying which apply to us and which do not:

- **OWASP Top 10** — the website, the API, the dashboard
- **OWASP IoT Top 10** — the ESP32 nodes and the broker. Default credentials, insecure network
  services, no transport encryption, insecure firmware update

A threat ruled out with a written reason is worth as much as one found and fixed. That is the part
that usually gets skipped.

## pfSense is not a WAF

pfSense filters by address, port and protocol — that is M15 and M16. It does not read HTTP bodies, so
it cannot stop SQL injection or XSS. ModSecurity with the OWASP Core Rule Set is the layer that does.
**Run it in detection-only mode first** and tune against the log; the CRS in blocking mode will reject
legitimate dashboard requests until it is tuned.

## Rules of engagement

Testing covers our own deployed site and our own GNS3 environment. No Fontys infrastructure, no third
party, no network we do not own. Write that down in `testing/` even though everyone agrees — an
assessor will ask, and a written answer beats a remembered one.

## The demonstration that matters

M16, and it takes thirty seconds: open the website from the user PC, fail to reach the data server,
show the denied packet in the firewall log.
