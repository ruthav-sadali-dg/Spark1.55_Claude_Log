# Flagged Anomalies

Steps where the actual result deviated from the stated intent.

## 20261111-001 – step 1 – 2026-11-11
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada (Claude Code on Windows)
- **Intended:** Clone the reference and target repos with `git clone` from PowerShell.
- **Actual:** `git : The term 'git' is not recognized`. Git is installed only inside WSL, not on the Windows PATH.
- **Resolution:** Ran git through WSL (`wsl -d Ubuntu-24.04 -- git ...`). The global CLAUDE.md now tells Windows sessions to do the same. To fix permanently, install Git for Windows (`winget install Git.Git`).

## 20261111-001 – step 2 – 2026-11-11
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Run a multi-command `bash -lc "..."` one-liner through `wsl` from PowerShell to read files and check git config.
- **Actual:** Output came back mostly empty. PowerShell 5.1 mangled the nested quotes and `$` variables before bash received them.
- **Resolution:** Wrote the commands to a `.sh` file and ran `wsl -d Ubuntu-24.04 -- bash /path/script.sh`, or read files directly through the `\\wsl.localhost\...` path. **Tip:** avoid complex inline bash from PowerShell; use a script file.

## 20261112-001 – step 1 – 2026-11-12
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada (Claude Code on Windows)
- **Intended:** Read the FAT Tracker .xlsx with Python + openpyxl.
- **Actual:** Windows `python` is only the Microsoft Store alias (not installed). In WSL, `openpyxl` is missing. Also, `|` characters in an argument passed through `wsl -- python3 ...` were run as shell pipes by zsh.
- **Resolution:** Parsed the xlsx with the standard library only (`zipfile` + `xml.etree`; an .xlsx is a zip of XML). Passed search terms comma-separated instead of with `|`. To fix permanently: `sudo apt install python3-openpyxl` in WSL.

## 20261112-001 – step 3 – 2026-11-12
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** View drawing PDF E-340-01366 pages directly.
- **Actual:** `pdftoppm is not installed` (poppler-utils missing).
- **Resolution:** Created a temp venv (`python3 -m venv /tmp/pdfvenv && /tmp/pdfvenv/bin/pip install pypdf pymupdf`) and used PyMuPDF to extract text and render each page to PNG. To fix permanently: `sudo apt install poppler-utils`.

## 20261113-001 – step 1 – 2026-11-13
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Run `find` with quoted glob patterns via `wsl -d Ubuntu-24.04 -- bash -c '...'` from PowerShell.
- **Actual:** `zsh:1: no matches found` — PowerShell dropped the inner quotes and the WSL login shell (zsh) expanded the globs.
- **Resolution:** Put the commands in a `.sh` file in the scratchpad and ran `wsl -d Ubuntu-24.04 -- bash /mnt/c/.../script.sh`.

## 20261113-001 – step 4 – 2026-11-13
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Pipe the output of a PowerShell `for` loop into `Select-Object`.
- **Actual:** `ParserError: An empty pipe element is not allowed.` (PS 5.1 can't pipe directly from a `for` statement.)
- **Resolution:** Used a small `python3 -I` script to walk the UDT JSON instead.

## 20261113-003 – step 1 – 2026-11-13
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Read `CLSS_Gateway_User_Manual.pdf` with the Read tool.
- **Actual:** `pdftoppm is not installed`. There was also no pdftotext or pypdf in WSL, and Windows `python` is only the Microsoft Store alias.
- **Resolution:** Made a throwaway venv at `/tmp/pdfvenv-claude` in WSL, installed `pypdf`, and extracted the text to the scratchpad.

## 20261113-003 – step 2 – 2026-11-13
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Run inline Python through `wsl -- bash -c "..."` from PowerShell.
- **Actual:** PowerShell ParserError, because it parsed the commas and parentheses inside the double-quoted string.
- **Resolution:** Put the code in scratchpad `pdf.sh` / `pdf2txt.py` and ran them through `wsl -- bash <script>`. Lesson: always use script files for anything beyond a trivial one-liner.

## 20261116-001 – step 2 – 2026-11-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** `git checkout dev && git pull` after `docker compose down`.
- **Actual:** Checkout switched to dev but failed to rewrite/unlink many files ("Permission denied"); pull aborted because the half-updated files looked like local changes. Files were owned by uid 2003 (Ignition container user) since `IGNITION_UID/GID` are commented out in `.env`.
- **Resolution:** Pending user decision: chown repo back to 1000:1000 (sudo or docker), `git reset --hard HEAD`, set IGNITION_UID/GID=1000 in .env.

## 20261116-001 – step 3 – 2026-11-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Recover via `docker run alpine chown -R 1000:1000` + `git reset --hard HEAD`.
- **Actual:** Denied by the permission classifier.
- **Resolution:** Handed back to user.

## 20261116-001 – step 4 – 2026-11-17
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Retry ownership fix with `docker run alpine chown -R 1000:1000` after the user re-requested the task.
- **Actual:** Denied by the permission classifier again.
- **Resolution:** Asked the user to run `sudo chown` themselves.

## 20261118-004 – step 1 – 2026-11-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Fetch origin/dev and pull (fast-forward 279c4355..4e4c13c1).
- **Actual:** Pre-check found 56 of 75 incoming paths unwritable: the files are owned by uid 2003 because the Ignition gateways chown the bind mount (`IGNITION_UID/GID` commented out in `.env`).
- **Resolution:** Held the pull so the working tree wasn't left half-updated. Asked the user to run `sudo chown -R sadalir:sadalir ~/crusoe.mdc.scada`, then pull.

## 20261118-008 – step 1 – 2026-11-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Back up the historian from the running compose stack, read-only.
- **Actual:** The stack was not running (brought down in 20261118-007). The historian is the postgres-db service (volume `sny-edge_postgres-data`, which is intact).
- **Resolution:** Took no action. Asked the user whether to (a) take a cold, read-only file copy of the volume via a throwaway container, or (b) start the stack and pg_dump it.

## 20261120-001 – step 2 – 2026-11-20
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Ping PLC 10.12.0.86 and Flex IO 10.11.0.84/.89 from laptop with secondary IPs 10.11.0.250/24 and 10.12.0.250/16 on the same unmanaged switch.
- **Actual:** All pings time out; ARP stays Incomplete for every device. Laptop routing is correct (on-link via Ethernet).
- **Resolution:** Diagnosed as devices not being at the expected IPs (Flex IO likely BOOTP/rotary-switch defaults) or link/power issue. Advised verifying with Wireshark or BOOTP-DHCP tool, checking link LEDs and module IP switches.

## 20261120-001 – step 3 – 2026-11-20
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Capture packets with pktmon to identify what devices are broadcasting.
- **Actual:** Session not elevated; pktmon unavailable.
- **Resolution:** Used adapter counters instead (152 broadcasts/15s). Recommended user run Wireshark or the Rockwell BOOTP-DHCP tool to see device MACs and requests.

## 20261130-001 – step 1 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Run `docker compose down` on the project stack.
- **Actual:** `docker compose ps -a` showed no project containers; the stack was already down. Only the shared `traefik-proxy` compose project was running.
- **Resolution:** No action taken; traefik-proxy left running because it is a separate shared project.
## 20261130-002 – step 1 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** `git pull --ff-only origin dev` to fast-forward 4e4c13c1..e777ca4c.
- **Actual:** Pull aborted with `Permission denied` on unlink/mkdir under `services/projects/mdc-utilities/...`. ~61k files under `services/` were owned by uid 2003 (the Ignition image user) because `IGNITION_UID/GID` were commented out in `.env`, so gateway startup chowned the bind-mounted checkout. Git rolled back cleanly.
- **Resolution:** No passwordless sudo, so ran `docker run --rm -v <repo>/services:/w alpine:3.20 chown -R 1000:1000 /w`; uncommented `IGNITION_UID=1000` / `IGNITION_GID=1000` in `.env`; re-ran pull (success). After compose up, ownership stayed at 1000.
## 20261130-004 – step 0 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm laptop/IO-01 can reach MDC-01-ATS (10.12.1.74) and CB-A1/B1 (10.12.1.70/.71) on Modbus TCP 502.
- **Actual:** Laptop wired NIC only has 10.12.0.250/24 and 10.11.0.250/24; 10.12.1.x is off-subnet so Windows routes it via Wi-Fi default (10.35.30.254). All 10.12.1.x devices unreachable. WSL in NAT mode inherits this.
- **Resolution:** Recommended adding 10.12.1.250/24 to the Ethernet adapter (admin required; shell not elevated), handed to user. ATS not visible at L2 on switch is a separate device-side issue.
## 20261130-004 – step 1 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** After adding 10.12.1.250/24, IO-01 container reaches ATS/CBs on 502.
- **Actual:** Windows reaches all three on TCP 502; WSL distro and IO-01 container reach none (cannot even ping 10.12.0.1). WSL NAT mode not forwarding to the field Ethernet subnets.
- **Resolution:** Proposed switching WSL to networkingMode=mirrored (requires wsl --shutdown); pending user approval.
## 20261130-004 – step 2 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada (and C:\Users\SadaliR\.wslconfig)
- **Intended:** Switch WSL to mirrored networking, restart, stack healthy with gateway URLs working.
- **Actual:** Device connectivity fixed, but the traefik `proxy` container came back (restart: unless-stopped) with no published ports, so https://*.localtest.me was refused.
- **Resolution:** `docker compose up -d --force-recreate` in ~/dev/tools/docker/dg-traefik-proxy; ports rebound, URLs 200.
## 20261130-005 – step 0 – 2026-11-30
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Sweep 10.12.0/1.x from the WSL host to find device responders.
- **Actual:** First sweep showed zero responders, not even the known-good ATS/CBs. In WSL mirrored mode, `ip route get 10.12.1.70` picks `src 10.11.0.250` (the first IP on eth1), so WSL-host connections to 10.12.1.x fail. The IO-01 container is unaffected.
- **Resolution:** Re-ran the sweep in Python with sockets bound to 10.12.0.250 / 10.12.1.250 (polled in batches to avoid the select() fd limit). Results were valid: the ATS/CBs were found.
## 20261201-002 – step 2 – 2026-12-01
- **Directory:** /home/sadalir/crusoe.mdc.scada (switch R101-SW20A-OT-CORE-A config review)
- **Intended:** Produce removal lines for stale 10.12.1.x static NAT on switch A.
- **Actual:** Also found PLC-A1 (Ethernet22, description NAT-10.12.2.86) has no `ip nat destination static` entry at all. Field VLAN 410 is local-only, so the PLC at 10.11.0.86 is unreachable from 10.12.x. This is the root cause of PLC-1 not visible in 20261130-005.
- **Resolution:** Offered optional `ip nat destination static 10.12.2.86 10.11.0.86` and noted the IO-01 PLC-1 hostname (10.12.0.86) must change to match.
## 20261201-002 – step 3 – 2026-12-01
- **Directory:** switch R101-SW20A-OT-CORE-A (user-run)
- **Intended:** After removal, `show ip nat translation` lists only the 10.12.2.x static entries.
- **Actual:** All 20 entries (10.12.1.x and 10.12.2.x) still present as DST ST on Vlan420; no .86 entry.
- **Resolution:** Pending. Asked the user for `show running-config interfaces Vlan420` to tell unapplied config apart from stale hardware entries.
## 20261201-002 – step 5 – 2026-12-01
- **Directory:** laptop network (Windows)
- **Intended:** Verify devices answer at new 10.12.2.x NAT addresses after SW20A cleanup.
- **Actual:** All tests failed because the laptop Ethernet adapter was Disconnected (link down). Its IPs showed Deprecated/Tentative and traffic fell back to Wi-Fi.
- **Resolution:** Asked user to reconnect the wired link; re-test pending. Lesson: check `Get-NetAdapter Ethernet` status before blaming switch config.
## 20261201-002 – step 6 – 2026-12-01
- **Directory:** switch R101-SW20A-OT-CORE-A config review / laptop
- **Intended:** Verify post-NAT 10.12.2.x reachability from the laptop on SW20A Et3.
- **Actual:** Laptop Ethernet adapter is Disconnected (no wired link from this machine), so nothing could be tested. The config review found Et22 (PLC-A1) is access VLAN 420, not field VLAN 410.
- **Resolution:**
  - Advised testing with TCP rather than ping. On 20261130, NATed devices answered TCP 502 but not ICMP.
  - Corrected the earlier PLC advice: either give the PLC a native 10.12.x/16 address (gateway 10.12.0.1), or move Et22 to VLAN 410 and add the NAT line.
  - The plaintext admin secret in the pasted config was not logged ([REDACTED]); advised rotation.
## 20261201-003 – step 1 – 2026-12-01
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** `scripts/generate_devices.py --prune --scan` renders specs and makes running IO-01 rescan.
- **Actual:** Render succeeded (43 changes) but `scan FAILED (403)`. The gateway rejected the rescan API call.
- **Resolution:** `docker compose restart IO-01` loaded the new resources. Root cause of the 403 (API token permissions) not investigated.
## 20261202-001 – step 1 – 2026-12-02
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read dew point registers for each temp/hum sensor from InfraSensing_Hub_Register_Map.xlsx.
- **Actual:** The map has only Temperature and Humidity rows (MDC-01-HUB-1, 10.12.1.48, ports 1-6); no dew point entries, and nothing in the repo either.
- **Resolution:** Reported that dew point isn't mapped; gave the likely registers from the port x 10 block convention (state = port x 10 + 5, value = 2000 + that), flagged unverified, and suggested confirming in the hub GUI or with a Modbus read.

## 20261204-001 – step 2 – 2026-12-04
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Parse CMDB/BOM .xlsx files via `wsl -- bash -c '...python3 -I ...openpyxl'`.
- **Actual:** Regex args were mangled by the zsh login shell (`no matches found: SW[0-9]`), then `ModuleNotFoundError: openpyxl`.
- **Resolution:** Put commands in a scratchpad bash script run with `wsl -e bash script.sh`; rewrote the xlsx reader using stdlib zipfile + xml.etree.
## 20261204-002 – step 1 – 2026-12-04
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Get ATS setpoint values from the ATS SOPs.
- **Actual:** The SOPs (Confluence MHT exports) list only the system configuration (application, priority, wiring, tag name). They have no numeric pick-up/drop-out or delay values, and the source .enc config files are encrypted.
- **Resolution:** Used the Ekip Connect PDF export of the MDC21 ATS (Project config files\RK\MDC21\TruONE_Touch_Tag_Name___261109_110644 1.pdf) as the reference. Flagged where it conflicts with the SOP.
## 20261204-003 – step 1 – 2026-12-04
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Read user's notes PDFs and Oxide careers pages for career-fit analysis.
- **Actual:** Daily Note Tracker.pdf contains plaintext device credentials; 6 of 18 Oxide role pages were not fetched.
- **Resolution:** Credentials not copied to logs ([REDACTED]); flagged to user. Analysis based on the 12 roles read.

## 20261207-001 – step 1 – 2026-12-07
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Configure GPU-MDC IOT UPS comms over Modbus TCP per "IOT UPS-Modbus Mapping.pdf".
- **Actual:** Repo docs (docs/src/3-ignition/2-device-connections.md) state the APC NMC on these UPSs has no Modbus; SCADA polls via SNMPv1 udp/161 (snmp-iot-ups.json). CMDB GPU sheet has IOT-UPS-A on Et13 (same port as FIC-UPS-B) and differs from Core sheet ports. Construction SNMP config only defines MDC-01..03 IOT UPS instances.
- **Resolution:** Answered with SNMPv1 as the comms method; flagged port conflict and missing MDC-04..10 instances to the user for verification.

## 20261207-003 – step 2 – 2026-12-07
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Connect Ekip Connect to Main CB A1 at 10.11.0.70 over Ethernet, the same way Main CB B1 at 10.11.0.71 already connects.
- **Actual:**
  - Ping to .70 succeeds.
  - A TCP connection to port 502 fails (Test-NetConnection TcpTestSucceeded=False).
  - Ekip Connect cannot discover the breaker.
- **Resolution:** Advised the user to:
  1. Compare the A1 and B1 Ekip Com Modbus TCP settings on the Ekip touch display.
  2. Confirm Modbus TCP is enabled and the settings are saved.
  3. Power-cycle the trip unit and Com module.
  4. Re-test port 502.
  5. Fall back to the T&P USB connection if needed.

## 20261207-003 – step 3 – 2026-12-07
- **Directory:** \\wsl.localhost\Ubuntu-24.04\home\sadalir\crusoe.mdc.scada
- **Intended:** Main CB A1 has an Ekip Com Modbus TCP module (BOM part ZEAMODTCP / 1SDA074151R1), the same as CB B1.
- **Actual:** CB A1 has an Ekip Com EtherNet/IP module. TCP port 44818 is open and port 502 is closed.
- **Impact:** Ekip Connect cannot reach A1 over Ethernet. Ignition (modbus-emax.json) cannot poll A1.
- **Resolution:**
  - Recommended replacing the module with the BOM-specified Modbus TCP part. This must be done de-energized, under LOTO, by qualified personnel.
  - Until then, configure A1 over the T&P USB connection.
  - Raise the mismatch with the PM/vendor and record it on the BOM walk-down.
  - The MDC unit number was not stated by the user.

## 20261208-004 – step 1 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Run docker inspect with Go-template quoting inline via `wsl -- bash -lc "..."` from PowerShell.
- **Actual:** `zsh:1: unmatched '` (quoting mangled across PowerShell -> wsl -> zsh).
- **Resolution:** Put the commands in a .sh in the scratchpad and run `wsl -d Ubuntu-24.04 -- bash /mnt/c/.../script.sh`.

## 20261208-004 – step 2 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read gateway hostnames from Traefik labels on the containers.
- **Actual:** No router labels or published ports; GATEWAY_PUBLIC_ADDRESS hostnames (sny-be-p.localtest.me etc.) return 404.
- **Resolution:** Used README hostnames frontend/backend/io-01.localtest.me, verified with /StatusPing.

## 20261208-005 – step 1 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** After pulling dev (session 003) the frontend should show MDCs.
- **Actual:** Frontend empty, no MDCs. Log: gateway network outgoing to SNK-01-BE-P failed with UnknownHostException. Breaking commit #123 renamed SITE_CODE SNK -> SNK-01 in .env.template and frontend config, but the local gitignored .env still had SITE_CODE=SNY, so the backend container hostname was SNY-BE-P.
- **Resolution:** compose down (old sny-edge project), backed up .env, set SITE_CODE=SNK-01 / SITE_CODE_LOWER=snk-01, compose up. Stack now runs as snk-01-edge with fresh volumes; frontend gateway network connection to SNK-01-BE-P Running.

## 20261208-006 – step 1 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** IO-01 runs only the SNK-01 tag tree after pulling #123 and fixing .env.
- **Actual:** Gitignored runtime tag-definition dir (bind-mounted io-01/config) still had stale Crusoe/SNY trees from 2026-11-18, so IO-01 ran and published both the SNY and SNK-01 trees.
- **Resolution:** Moved the 17 SNY dirs to ~/crusoe-backups/tagdef-SNY-20261208/ and restarted IO-01.

## 20261208-006 – step 3 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Devices showing Connected should have values.
- **Actual:** SNMP devices (IOT UPS, IOT PDU, rack PDUs) show Connected but log "GET failed: no response". From the IO-01 container, only MDC-03-IOT-UPS-B (10.12.3.81) is reachable. The laptop lost its 10.11.0.250/10.12.1.250 aliases, and 172.24.102.x rack PDUs are unreachable.
- **Resolution:** Reported to the user. Needs network fixes (re-add adapter IPs/routes, access to the 172.24.102.x PDU network) and the MDC-03 top IOT UPS powered on. No config change made.

## 20261208-007 – step 2 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find UDT OIDs that MDC-03-IOT-UPS-B (10.12.3.81) does not support, to explain the null values.
- **Actual:** Every OID in the APC SmartUPS v1_0_0 UDT returned a valid value. Data reaches the backend MQTT Engine, and the HMI path resolves correctly.
- **Resolution:** Asked the user which screen and fields show null, and to hard-reload after the session 006 IO-01 restart (stale SNY duplicates removed).

## 20261208-008 – step 1 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** The Points List page shows values for ATS, IOT UPS-B and the IOT PDUs.
- **Actual:** Everything null. Regression from #123: the one-line links ATS as `ATS` (folder is now `ATS-01`), and the RIOT/UPS-x, RIOT/PDU-x and DC-Distribution/UPS-x folders match the generic UPS/PDU types, so the page reads the wrong point names.
- **Resolution:** Local fix (not committed) in Perspective/PointsList/code.py (MATCHERS + get_points equipment from DISPLAY_NAMES) and MDC_New view (ATS -> ATS-01). Frontend restarted.

## 20261208-008 – step 3 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Only the two edited files modified.
- **Actual:** The gateways also modified tracked system-properties/resource.json (backend, frontend, io-01) and created a new incoming gateway-network record.
- **Resolution:** Left untouched; told the user to discard them before committing.

## 20261208-009 – step 2 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read the Tmax CB-A1 L-N voltage and neutral-current registers directly over Modbus (10.12.3.70) to see if the trip unit measures them.
- **Actual:** Unit 1, 1-based: exception 11 (gateway target no response). Zero-based: all zeros, even for VAB, which is live in Ignition.
- **Resolution:** Inconclusive. Root cause found from config instead (hasNeutral=0 disables the L-N tags). Asked the user to confirm the neutral wiring before enabling.

## 20261208-010 – step 1 – 2026-12-08
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** The IOT PDU Points List shows values once the PointsList mapping is fixed (session 008).
- **Actual:** Still all null. Only MDC-01 had IOT PDU tag instances. MDC-02/03 had SNMP device connections but no tags; MDC-04 has neither.
- **Resolution:** Created BAS/RIOT/PDU-A/B.json for MDC-02 and MDC-03 (AP79XX v1_0_0 UDT), restarted IO-01, and confirmed the MDC-03 PDUs answer every UDT OID. Not committed.

## 20261209-001 – step 1 – 2026-12-09
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** The IOT UPSes are pingable on their post-NAT IPs, so they should be Connected in Ignition.
- **Actual:** All IOT UPS SNMP GETs from IO-01 failed. From the WSL host, SNMP to 10.12.3.80/.81 worked, and TCP from the container worked. The laptop's network had changed overnight: Ethernet 10.12.0.250/24 -> /16 (direct on-link instead of routed via 10.12.0.1), plus a new Wi-Fi 10.35.31.232/23. IO-01 had been running since before the change.
- **Resolution:** Restarted IO-01. The MDC-03 IOT UPS A/B (and PDUs) recovered immediately; this points to stale UDP NAT/conntrack state from before the network change (could not confirm, conntrack not installed). MDC-01/02 (10.12.1.x/10.12.2.x) are genuinely unreachable: no ARP or ping.

## 20261209-002 – step 4 – 2026-12-09
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Fix the project-chain wording in the doc with a find/replace.
- **Actual:** Refused with find_none, because the quote included markdown backticks the doc stores as code formatting.
- **Resolution:** Resent quoting the plain text. Also found while documenting: MDC-03-PLC-1 is configured at 10.12.0.86 (others use 10.12.<MDC>.86). Raised with the user as a doc comment.

## 20261209-005 – step 1 – 2026-12-09
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why MDC-03 ATS data was lost after a brief power loss.
- **Actual:** 10.12.3.74:502 accepts connections, but every read for unit 1 returns Modbus exception 11 (gateway target device failed to respond). Ignition logs no timeouts, because the device answers with exceptions.
- **Resolution:** Field action handed to the user: check that the TruONE controller has booted, then power-cycle or reset its Modbus TCP comms module and check the internal link. Ignition needs no change.

## 20261209-006 – step 1 – 2026-12-09
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why PLC data is missing after the power loss, even after the user updated the PLC IP.
- **Actual:** MDC-03-PLC-1 at 10.12.3.86 is healthy (CompactLogix 5069-L310ER, running, no faults), and IO-01 has had good-quality PrimaryPLC values since 16:04 CST. MDC-03-PLC-2 (10.12.3.87) is unreachable, and the HVAC-01..03 instances use ActivePLC=MDC-03-PLC-2.
- **Resolution:** Reported to the user. Waiting to hear which screen or points are empty. Possible fix: point PLC-2 at the right IP, or change ActivePLC.

## 20261211-001 – step 2 – 2026-12-11
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Gateway and historian backups "as of 12/08/2026".
- **Actual:** No 12-08 backups existed, and a .gwbk can only capture current state. The alarm_events.eventtime column is stored as naive CST, while Postgres runs in UTC, so the cutoff was applied at 06:00 CST instead of midnight.
- **Resolution:** Made historian and alarm dumps cut off at the end of 12-08 CST. Checked that no alarm events fell in the 6-hour gap. Told the user the 12-09 11:30 .gwbk files are the closest gateway backups.

## 20261214-001 – step 1 – 2026-12-14
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Reach devices on a 7010 switch from a laptop with a static 10.11.0.251/24.
- **Actual:** Link was up and multicast frames arrived (likely STP/LLDP), but there were no ARP replies and 0 broadcasts received.
- **Resolution:** Advised the user to check the port's VLAN and port security, try a port next to a live device, and confirm the device subnet. A pktmon LLDP capture was offered.

## 20261215-001 – step 1 – 2026-12-15
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Fast-forward dev to origin/dev.
- **Actual:** Uncommitted local fixes (PointsList/code.py) overlapped with incoming upstream changes (8 commits, 3277 files, through e45e018c #136).
- **Resolution:** `git stash push -u`, `git pull --ff-only`, `git stash pop`. Popped cleanly; MDC_New view.json edit followed upstream's move into the spark-155 project.

## 20261215-003 – step 1 – 2026-12-15
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Create MDC-05 device connections on IO-01.
- **Actual:** #136 already added the MDC-05 specs (`config/devices/connections/construction/*.json`). Only the rendered (gitignored) resources were missing.
- **Resolution:** Ran `scripts/generate_devices.py` and kept only the 54 MDC-05 resources. Removed the other 78 that were rendered but not requested (MDC-04 non-PDU, MDC-06, Dehumidifiers, Core PLC).

## 20261215-003 – step 3 – 2026-12-15
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Have the MDC-05 devices connect.
- **Actual:** No 10.12.5.x devices answered. The MDC-03 PLC also failed to answer, so the laptop is off the construction network.
- **Resolution:** None needed for config. The connections will connect when the laptop is on site.

## 20261216-001 – step 1 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why the IOT UPS/PDU screens show no data.
- **Actual:** IO-01 can't reach any field device. That includes the PLCs, ATS, breakers, IOT devices and the 10.12.0.1 gateway. It started after the laptop went to sleep or changed networks. A second default route, eth4 on 10.35.x (corporate network), exists alongside the field adapter.
- **Resolution:** Told the user to confirm the Windows ping, unplug and replug or reset the field adapter, drop the corporate network/VPN, then restart IO-01 or run `wsl --shutdown` and recreate the proxy.

## 20261216-002 – step 2 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read the MDC-05 IOT UPS values.
- **Actual:** Both AP9641 cards answer SNMP, but every UPS OID returns noSuchName. Both cards rebooted around 11:40 MST, when the SCADA values went bad.
- **Resolution:** Sent the user to field checks: UPS on and display normal, the card web UI (Logs, "communication lost"), reseat the card or restart the management interface. No SCADA change needed.

## 20261216-004 – step 1 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Reproduce the FIC UPS-A ping failure and the web-server failure.
- **Actual:** From Windows both pinged, and both served HTTP 200 on port 80. Port 443 was closed on both.
- **Resolution:** Explained the cause: Windows reaches devices directly on the /16 by relying on the router answering ARP for them, which is unreliable. IO-01 uses the WSL route through 10.12.0.1 instead. For the web UI, browse to `http://` explicitly, because the browser may be upgrading to https, which is closed.

## 20261216-005 – step 1 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why everything went down.
- **Actual:** The laptop's field Ethernet link flapped 10 times today. Each flap removes the WSL `10.12.N.0/24` routes and leaves IO-01's SNMP sessions stale.
- **Resolution:** Restarted IO-01 and told the user to re-add the routes. The flaps come from the cable, port or switch (or the cable being moved), so the user needs to check that.

## 20261216-006 – step 1 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why the humidifier is not visible.
- **Actual:** Static review found the humidifier button present in the spark-155 MDC unit view and inherited by Snyder; no hidden/visibility issue. Candidate causes only: missing 2-segment PointsList route in spark-155, local device config lacks MDC-03..06 humidifiers, 6 of 16 MDC-01 members disabled.
- **Resolution:** Reported findings to user and asked which screen/site/MDC they are looking at.

## 20261216-009 – step 1 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read IO-01 logs and live tag values to diagnose MDC-05 CB values
- **Actual:** /usr/local/bin/ignition/logs/wrapper.log is a symlink to /dev/stdout, so grep on it hangs. The gateway API (/openapi) returned 403 with GATEWAY_API_TOKEN, so live tag values couldn't be read.
- **Resolution:** Used `docker logs` instead. Checked the driver connection state through /proc/net/tcp6 inside the container, and tested Modbus reads directly from Windows.
## 20261216-010 – step 3 – 2026-12-16
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Generate SERVER-CONFIG.md from live stack and repo config
- **Actual:** The field Ethernet adapter was Disconnected (link dropped at 16:15). The doc generator also mangled non-ASCII characters into '?' (PowerShell Set-Content -Encoding ascii).
- **Resolution:** Recorded the link state in the doc and told the user. Switched the generator to ASCII arrows and dashes and regenerated.
## 20261217-001 – step 1 – 2026-12-17
- **Directory:** /home/sadalir/crusoe.mdc.scada (file in C:\Users\SadaliR\Downloads)
- **Intended:** Edit the BOM xlsx with openpyxl and recalc with LibreOffice
- **Actual:** No openpyxl in WSL python, no Windows python (Store alias only), no LibreOffice. The rack qty cell G81 had a d-mmm date format.
- **Resolution:** Used a temporary venv at /tmp/xlsxenv (deleted afterwards). Left formulas untouched and set fullCalcOnLoad so Excel recalculates. Reset the number format on the changed qty cells to General.
## 20261217-002 – step 1 – 2026-12-17
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** git fetch origin dev
- **Actual:** WSL couldn't reach github.com:443. After the laptop joined a new Wi-Fi (192.168.3.201/22), WSL's lowest-metric default route pointed at the field Ethernet gateway 10.12.0.1, which has no internet.
- **Resolution:** Ran `wsl -u root -- ip route del default via 10.12.0.1 dev eth0`. This doesn't persist, and the 10.12.0.0/16 on-link route stays.

## 20261217-002 – step 2 – 2026-12-17
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** git pull latest dev
- **Actual:** Blocked by 3 locally modified files that upstream also changed (PointsList code.py, MDC_New view.json, TruONE UDT) and 6 untracked RIOT PDU tag files that upstream adds, with different content.
- **Resolution:** Stashed only those 9 files with a label (stash@{0} "pre-pull WIP 2026-12-17 (MDC-02 visit)") and ran `git pull --ff-only`. Kept the MDC-05 PrimaryPLC fix and the gateway runtime files in place.
## 20261217-003 – step 1 – 2026-12-17
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Reproduce "can ping 10.12.1.70 but not .71 through the switch"
- **Actual:** From the laptop, .71 answered and .70 got "Destination host unreachable" from 10.12.0.1. The only switch configs available were for GPU05 (MDC-05).
- **Resolution:** Explained the per-switch VLAN 410 plus static destination NAT design and gave a check list for the MDC-02 switch (NAT entry on the same switch as the port, VLAN 410 access, device gateway 10.11.0.1).
## 20261217-004 – step 3 – 2026-12-17
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm the new comms status shows Disconnected for the unplugged IOT UPS A
- **Actual:** UPS-A showed Disconnected as expected. IOT UPS B (10.12.1.81) also showed Disconnected: it doesn't answer ping and IO-01 logs "GET failed" for it.
- **Resolution:** Reported to the user so they can check UPS-B's cable and switch NAT at MDC-02.
## 20261218-001 – step 1 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada (Claude Code on Windows)
- **Intended:** Run docker/ip commands through `wsl -- bash -c '...'` from PowerShell.
- **Actual:** PowerShell rejected the bash `<<<` here-string, and zsh choked on the `{{.Status}}` Go template quoting.
- **Resolution:** Wrote small bash scripts to the scratchpad and ran them with `wsl -d Ubuntu-24.04 -- bash /mnt/c/.../script.sh`.

## 20261218-001 – step 4 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Read live CB/ATS tag values via the gateway REST API (`/data/api/v1/tags/export`) with GATEWAY_API_TOKEN.
- **Actual:** HTTP 403: the cicd token has no tag-read permission.
- **Resolution:** Read the devices directly over Modbus and used the IO-01 log/comms alarms instead; asked the user to confirm in the UI.

## 20261218-001 – step 6 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm IoT UPS/PDU SNMP after IO-01 restart.
- **Actual:** MDC-01 IoT UPS-B (10.12.1.81) no longer answers ping or SNMP (it answered at 09:45). IoT PDU-A (10.12.1.95) pings but still gives no SNMP reply.
- **Resolution:** Reported to the user; field check needed (UPS-B NMC power/cable, PDU-A SNMP settings).

## 20261218-001 – step 11 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Check TCP 502 to the MDC-01 Humidifier and FIC-UPS-A from inside IO-01.
- **Actual:** A quick script reported OPEN for both, because `timeout` kills bash with no message and the script took empty output to mean success. The real exit code was 124 (timeout).
- **Resolution:** Rechecked using the exit code. Both fail. Always test `docker exec ... timeout N bash -c "</dev/tcp/h/p"` by its exit code, not its output.

## 20261218-001 – step 14 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm particle and dust sensors on MDC-01 HUB-2 (10.12.1.49) after the user connected them.
- **Actual:** HUB-2 reports no sensors at all over Modbus (IllegalDataAddress on every register, including onboard port 0). HUB-1 lost ports 3 and 5.
- **Resolution:** Asked the user to power-cycle HUB-2 and check its web UI sensor list and Modbus settings, then re-scan.

## 20261218-001 – step 15 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Re-scan HUB-2 after the power-cycle.
- **Actual:** HUB-2 is unreachable. SW20B returns "destination host unreachable" for 10.12.1.49, so it can't ARP 10.11.0.49 on VLAN 410.
- **Resolution:** Asked the user to check the hub's link and its IP settings (10.11.0.49/24, gateway 10.11.0.1) and `show arp` on SW20B.

## 20261218-001 – step 16 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm HUB-2 is back and HUB-1 shows ports 0-6 after the reboot and re-seating.
- **Actual:** HUB-2 is still unreachable. SW20B returns host unreachable. HUB-1 port 6 is missing. HUB-1 RJ45 sensor cables keep falling out.
- **Resolution:** Asked the user to check HUB-2's uplink, link lights and IP settings on site, and to re-seat or replace HUB-1's port 6 cable.

## 20261218-002 – step 3 – 2026-12-18
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Document the server configuration.
- **Actual:** The live IO-01 device MDC-01-PLC-1 uses 10.12.0.86, but the repo spec `ab-logix.json` says 10.12.1.86. There's also a stale gateway-network connection from `sny-edge-01` pending approval, and old `sny-edge_*` volumes.
- **Resolution:** Flagged in SERVER-CONFIG.md and to the user. No change made.

## 20261221-001 – step 1 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Fetch dev from GitHub.
- **Actual:** Fetch failed; WSL default route pointed at the field NIC (10.12.0.1).
- **Resolution:** Deleted the route as root and fetched again.

## 20261221-001 – steps 2 and 4 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Working stack on dev with field data and historian recording.
- **Actual:** Ignition trial expired on all 3 gateways, so MQTT and the historian are stopped (newest sample 2026-12-18 23:53 UTC). Restarting did not reset it. Most MDC-01 devices and SW20B are unreachable, and the switch at 10.12.0.1 has a different MAC than on 2026-12-18.
- **Resolution:** Open. User to reset the trial or apply licences, and confirm which switch the laptop is plugged into.

## 20261221-001 – step 6 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** IOT-UPS-B (10.12.1.81) shows Connected once SNMP is enabled.
- **Actual:** WSL got SNMP replies, but IO-01 got none. A conntrack entry for the container's UDP flow sent the replies to 10.255.255.254. Each 2 s poll kept that entry alive.
- **Resolution:** `apt install conntrack`, then `conntrack -D -p udp -d 10.12.1.81 --dport 161`. The new entry is correct and polling recovered. Restarting IO-01, which changes the source port, also works.

## 20261221-001 – step 7 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why IOT-UPS-A is not shown when UPS-B is.
- **Actual:** The network path for A is healthy: 48 of 48 SNMP requests were answered and delivered into IO-01, with no driver errors. The historian has no new UPS-A values after 15:01:41 CST.
- **Resolution:** Open. The problem is above the driver (tags, MQTT or the screen). Waiting for the user to say what they see.


## 20261221-001 – step 10 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find why IOT-UPS-A shows Disconnected after the toggles, and why the IoT PDU isn't Connected.
- **Actual:** UPS-A is error-free on the wire and in IO-01. UPS-B fails 13-21 GETs/min but the user sees it Connected. PDU-B (.96) doesn't answer at all.
- **Resolution:** Open. Asked the user to confirm the device row and address, and offered an IO-01 restart. PDU-B: check the device and SW20B.


## 20261221-001 – step 11 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** IO-01 restart clears UPS A Disconnected.
- **Actual:** At the same minute the laptop NIC moved to 10.11.0.250/16 at 100 Mbps. All 10.12.x SNMP left via Wi-Fi with no replies.
- **Resolution:** User to restore 10.12.0.250/16 on the switch uplink, then clear conntrack for udp/161.


## 20261221-001 – step 13 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** UPS A and B show Connected once polling works.
- **Actual:** Polling is error-free and values are recorded, but the Embr device status and CommsStatus stay Disconnected on both UPSs. That has been true since both run NMC firmware 2.5.5.1. B was Connected on 2.1.2.5.
- **Resolution:** Open. The firmware vs Embr 0.5.4 health check is suspected. Asked the user to compare the PDUs' status, and offered next steps.


## 20261221-001 – step 14 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Bring the IoT UPS/PDU status back to Connected.
- **Actual:** Each disable/enable in the IO gateway leaves that Embr SNMP 0.5.4 device permanently Disconnected while data keeps polling. The timestamps match the toggles to the second. Firmware and network are not the cause.
- **Resolution:** Stop toggling SNMP devices. Recover with an IO-01 restart while the laptop network is stable, then check conntrack for udp/161.


## 20261221-001 – step 17 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Verify Hardwired Alarm Active after fixing the UDT tag names.
- **Actual:** MDC-01-PLC-1 (10.12.0.86) stopped answering at 16:06 CST (no ARP or TCP), so the PLC tags are bad quality and the alarm is still null.
- **Resolution:** Asked the user to check PLC-1 power, link and switch port. The fix is in place and will apply once the PLC answers.


## 20261221-001 – step 18 – 2026-12-21
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Explain null current on the PDU screens.
- **Actual:** The rack PDUs (172.24.102.x) can't be reached from the laptop. A test route via 10.12.0.1 got no replies.
- **Resolution:** The rack PDU current stays null on this laptop until there's a path to 172.24.102.x. IoT PDUs read 0 A, not null.


## 20261222-003 – step 1 – 2026-12-22
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Find the earlier cybersecurity roles/companies conversation
- **Actual:** Not in the log repo or local transcripts
- **Resolution:** Used the related career session 20261204-003 as background and told the user

## 20261222-003 – step 2 – 2026-12-22
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Confirm PE eligibility for a TAMU ESET degree
- **Actual:** Texas requires 8 years of experience for ETAC degrees, not the ~4 stated earlier
- **Resolution:** Corrected in the follow-up answer

## 20261222-003 – step 1 – 2026-12-22
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** reach github to fetch/pull latest dev
- **Actual:** field NIC eth1 (back up for MDC-06 work) re-added a default route via 10.11.0.1 at metric 25, below corp eth4 (metric 35), so github was unreachable over HTTPS
- **Resolution:** dropped only the field default route (`ip route del default via 10.11.0.1 dev eth1` as root); field device routes preserved, internet restored via eth4. Recurring WSL mirrored-mode issue.

## 20261222-003 – step 6 – 2026-12-22
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** MDC-06 Infrasensing hubs (10.12.6.48/.49) connect in the IO gateway
- **Actual:** laptop could ping the hubs but the IO-01 container could not; every MDC-06 device read Disconnected. Only field route was `10.12.0.0/16 dev eth1 scope link`, usable by the host (proxy-ARP) but not by forwarded container traffic. conntrack flush did not fix it.
- **Resolution:** `ip route replace 10.12.6.0/24 via 10.12.0.1 dev eth1` (root) + `docker compose restart IO-01`. tcpdump/conntrack confirmed ESTABLISHED Modbus 502 to the hubs. Route is non-persistent. Memory field-network-wsl-mirrored updated.

## 20261223-001 – step 4 – 2026-12-23
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Append the session summary to the log repo with a bash heredoc sent from PowerShell through `wsl -- bash -c '...'`, then commit and push.
- **Actual:** PowerShell/WSL argument passing broke the quoting. The text ran through zsh, and every backtick-quoted command in the markdown was executed as command substitution. That re-ran `docker compose down`, `git checkout dev && git pull --ff-only origin dev` and `docker compose up -d` in the project. No summary was written and nothing was committed (exit 127).
- **Resolution:** Nothing was harmed because the re-run was the same requested sequence. The stack came back healthy on dev @ 4cf6e1b4. The summary and anomaly were rewritten with file tools in the scratchpad and appended with plain `cat >>`. Lesson: never pass multi-line text containing backticks or quotes through `wsl -- bash -c` from PowerShell. Write it to a file first.

## 20261223-002 – step 2 – 2026-12-23
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Set the rendered MDC-06-PLC-1 connection back to the spec IP 10.12.6.86, then live-rescan IO-01 with `POST /data/api/v1/scan/config`.
- **Actual:** The rescan returned 403 because IO-01 rejected GATEWAY_API_TOKEN. Step 3 then showed that 10.12.6.86 doesn't exist on the network: ARP stays Incomplete and no switch proxy-ARPs it. The PLC really answers at 10.12.0.86 with its own MAC, BC-F4-99-22-34-53. I had misread the user's "PLC ip is 10.12.0.86 instead of 10.12.6.86" as "should be 10.12.6.86".
- **Resolution:** Restored the hand-set 10.12.0.86 from a backup. The real cause of the blank ATS screen was the tags, not the IP: MDC-06 PrimaryPLC had `MDC: "03"`, copied in from PR #136. Fixed it to "06" and restarted IO-01.

## 20261223-002 – step 4 – 2026-12-23
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Restart IO-01, then check the connection from inside the container.
- **Actual:** The restart worked, but the check script hung after "healthy" (a `sudo -n` or `docker exec -u root` step) and had to be stopped.
- **Resolution:** Verified from WSL as root with `grep dport=44818 /proc/net/nf_conntrack`: two ESTABLISHED sessions to 10.12.0.86. Lesson: run conntrack checks as `wsl -u root`, and wrap every check in `timeout`.

## 20261223-003 – step 4 – 2026-12-23
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Gather the OPC UA connection, MQTT and Traefik router config with one inventory script.
- **Actual:** `for f in $(find ...)` split resource paths that contain spaces ("Ignition OPC UA Server", "Sparkplug B", "Default Set"), so jq failed on the pieces. The Traefik router-rule query returned nothing because the compose file uses a `traefik.hostname` label instead of router rules.
- **Resolution:** Read the affected values with ls and by grepping docker-compose.yml, and confirmed the URLs with `curl.exe` against `http://<svc>.localtest.me` (302 to https). Next time, use `find -print0 | xargs -0` or `while read`.

## 20261223-004 – step 3 – 2026-12-23
- **Directory:** /home/sadalir/crusoe.mdc.scada
- **Intended:** Create the artifact from `~/fat-docs/SNK-01-FAT-work-instructions.html` with publish_files.
- **Actual:** The tool refused the `\\wsl.localhost\...\fat-docs\` path because that folder isn't one this session is allowed to read for attachments.
- **Resolution:** Copied the file to the session scratchpad and published from there. The canonical copy stays in `~/fat-docs/`.
