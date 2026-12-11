# SOC Lab Demo

A clean demo version of the SOC home lab notebook, written to walk an interviewer through the lab: architecture, Splunk onboarding, the ModSecurity WAF, Zeek detections, the proven detections with real screenshots, and the deployed MISP threat-intelligence integration (chapter 09). Notebook form — no run commands and no demo script.

## What's inside

- **Architecture** — Splunk (last seen 192.168.1.4 in 2026-12-07 snapshots; its web UI on 192.168.1.7:8000 in 2026-12-09 screenshots), ubntu (nginx + ModSecurity) 192.168.1.6, MISP on a separate VM (misp-lab) 192.168.1.5, Zeek 192.168.1.13, Windows 10 192.168.1.7, and the log flow between them. Lab IPs are DHCP and change after restarts — every address is dated.
- **Live blocks** — ModSecurity rule 949110: SQLi blocked 403 (score 8), XSS blocked 403 (score 23).
- **Proven detections D-01–D-04** — 101,600 events in 24h; D-02 Zeek HTTP SQLi search, 207 events; D-03 failed logons, 16 events.
- **MISP Threat Intelligence (chapter 09)** — MISP 2.5.54 deployed on a separate VM (misp-lab), connected to Splunk through the MISP42 app (hourly MISP_IOC_Ingest, matched=3 on the test event), CIRCL OSINT feed cached, a lookup table of 500 IOCs, and the Redis/CakeResque/Supervisor background engine with the Job-queued troubleshooting (09.4).
- **Zeek health** — capture-loss monitoring with the real numbers from the lab.

## Stack

Splunk Enterprise 10.6.2.5, Zeek, nginx 1.28.3 + ModSecurity + OWASP CRS 4.7.0, Sysmon v15.22, Splunk Universal Forwarder.

## Note

This is a demo copy of the SOC Home Lab notebook, edited for presentation: the SSL Invalid Server Cert section, the tuning/throttling paragraph, local.zeek and log-disappearance diary items, the /lab/sqli.php database-error item, the Zeek restart item, the SPL appendix, unproven proposals, deeper detection use cases, roadmap items P1/P2, the implemented pfSense/TA-pfsense sections, the "why Zeek instead of Suricata" section, chapter 01 (SOC Engineer five pillars), the ubntu IP-change note, and the Zeek Capture Loss rule were removed. The future roadmap and proposed-tools chapters were also removed. Four explanatory diagrams were added (WAF/Zeek telemetry with the JSON audit log, the ModSecurity request-counter lifecycle, MISP→Splunk pipeline, Redis job lifecycle). The WAF audit-log problem was solved on 2026-12-11: an ABI/struct-layout mismatch between Ubuntu's patched nginx and the ModSecurity connector meant the connector decremented the listen-port field (count=8082) instead of the request counter, so requests never finalized and neither the access log nor the audit log was written for phase-2-blocked and passing requests. Building nginx and the connector from the same upstream source tree fixed it; the JSON audit log now flows to Splunk as index=waf (sourcetype modsecurity:json), with nginx error.log kept as a backup source. Full story and scripts: https://github.com/0xkillua/nginx-modsecurity-abi-fix. The page is bilingual (English by default, Arabic via the عربي | EN toggle) and images open in a lightbox on click.
