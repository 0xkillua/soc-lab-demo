# SOC Lab Demo

A clean demo version of the SOC home lab notebook, built to walk an interviewer through the lab live: VM start order and health checks, a 12-minute demo script, live SQLi/XSS blocks, and the proven detections with real screenshots.

## What's inside

- **Demo runbook** — start the VMs in order (Splunk 192.168.1.4, ubntu 192.168.1.6, Zeek 192.168.1.13, Windows 10 192.168.1.7), check each service, then run the two live web attacks from Windows with copyable commands.
- **Live blocks** — ModSecurity rule 949110: SQLi blocked 403 (score 8), XSS blocked 403 (score 23).
- **Proven detections** — 101,600 events in 24h; D-04 Zeek HTTP SQLi search, 207 events; D-05 failed logons, 16 events; D-06 suspicious PowerShell, 2 events; Zeek capture-loss health detection.
- **Expected questions + fallback plan** if something fails during the demo.

## Stack

Splunk Enterprise 10.6.2.5, Zeek, nginx 1.28.3 + ModSecurity + OWASP CRS 4.7.0, Sysmon v15.22, Splunk Universal Forwarder.

## Note

This is a demo copy of the SOC Home Lab notebook, edited for presentation: troubleshooting diary items, unproven proposals, the SPL appendix, roadmap items, and the implemented pfSense section were removed. pfSense is listed only as a future proposal. See the full lab notebook at https://0xkillua.github.io/soc-home-lab/.
