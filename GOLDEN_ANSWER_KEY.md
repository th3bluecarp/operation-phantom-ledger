# Operation Phantom Ledger — Golden Answer Key

Start from the two phishing messages and identify which recipient produced a matching endpoint execution chain. Windows Security/EDR and disk/memory timelines establish the affected workstation and distinguish delivery from execution. Successful authentication and explicit-credential events then identify lateral movement toward the jump/file/database systems; failed logins are attempts, not compromise.

Network evidence must be layered: DNS/Zeek/Snort provide discovery and detection, Palo Alto traffic and netflow prove sessions/volume, proxy logs identify application requests, and Linux/web/database logs establish server-side actions. A database connection does not prove query execution or data theft. CloudTrail determines which cloud calls succeeded and which identity made them. The CI/package diff is a separate supply-chain hypothesis unless its timestamps and credentials connect to the endpoint chain.

Routine firewall traffic, generic DNS, scanner alerts, and the decoy phishing message are false signals unless corroborated by host execution. Report scope per host and per principal, including what evidence is missing for any claimed database or cloud impact.

Containment: revoke the confirmed account/session, isolate the execution and lateral-movement hosts, rotate credentials, remove persistence, block actor infrastructure, review database queries and cloud object access, and preserve network captures/logs for exact exfiltration measurement.
