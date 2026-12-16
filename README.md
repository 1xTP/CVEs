# CVE Reproduction Labs

> **Authorized Security Research & Educational Use Only.**
> Every container in this repository is intentionally vulnerable, and all PoC scripts are provided strictly for isolated local testing or systems where you hold explicit written authorization. Review the [Legal Disclaimer](#legal-disclaimer) before running any code.

Self-contained Docker reproduction environments and proof-of-concept scripts for high-impact CVEs. Each lab is built for local vulnerability research, exploit verification, and purple-team detection testing, paired with full root-cause, adversary-profiling, and detection writeups on [1xtp.github.io](https://1xtp.github.io).

## Lab Index

| CVE ID | Target | Affected Versions | Vulnerability Class | Writeup |
| :--- | :--- | :--- | :--- | :--- |
| [CVE-2026-152679](./CVE-2026-152679/) | XWiki Platform | `< 16.10.18` · `< 17.10.9` · `< 18.4.0` | Unauthenticated RCE via code injection (`CWE-94`) | [Full Analysis](https://1xtp.github.io/writeups/cves/2026-12-15-cve-2026-152679-xwiki-wikimanager-rce/) |
| [CVE-2026-144879](./CVE-2026-144879/) | Azul Payara Server | Community: `< 7.2026.12` (incl. 5.x–6.x EOL)<br>Enterprise: `< 7.5.0` · `< 6.43.0` · `< 5.92.0` · `< 4.1.2.191.60` | EL Injection RCE (`CWE-917`) | [Full Analysis](https://1xtp.github.io/writeups/cves/2026-12-13-cve-2026-144879-payara-gadget-el-rce/) |
| [CVE-2026-149771](./CVE-2026-149771/) | OpenNMS Horizon / Meridian | Horizon: `36.0.0` – `< 37.0.0`<br>Meridian: `< 2024.3.16` · `< 2025.0.13` · `< 2026.0.3` | Unauthenticated RCE & SSRF (`CWE-306`, `CWE-918`) | [Full Analysis](https://1xtp.github.io/writeups/cves/2026-12-12-cve-2026-149771-opennms-hawtio-rce/) |
| [CVE-2026-9198](./CVE-2026-9198/) | IBM Langflow OSS | `1.0.0` – `1.10.0` (`< 1.10.1`) | Unauthenticated RCE (`CWE-94`) | [Full Analysis](https://1xtp.github.io/writeups/cves/2026-12-11-cve-2026-9198-langflow-rce/) |

## Repository Layout

Each CVE is isolated in its own directory with pinned container image tags so labs stay reproducible without ongoing maintenance:

```text
CVEs/
├── README.md
└── CVE-YYYY-XXXXX/
    ├── docker-compose.yml  # Pinned vulnerable target (loopback-only)
    ├── <poc>.py            # Standalone proof-of-concept script
    ├── detections/         # Detection rules and sample captures
    └── README.md           # Target details, exact PoC usage, and writeup link
```
*Note: Some CVE folders may move the docker-compose file into a `lab` subfolder due to some external requirements.*

## Prerequisites

* **Docker** and **Docker Compose** (v2)
* **Python 3.8+** (with `requests`: `pip install requests`)
* **Git 2.25+** (for sparse-checkout of individual labs)

## Usage

### Clone a Single Lab (Recommended)

Download only the target CVE folder without pulling the rest of the repository:

```bash
git clone --filter=blob:none --sparse https://github.com/1xTP/CVEs.git
cd CVEs
git sparse-checkout set CVE-2026-9198
```

### Clone the Full Repository

```bash
git clone https://github.com/1xTP/CVEs.git
cd CVEs
```

### Run a Lab

1. Move into the target CVE folder:
   ```bash
   cd CVE-2026-9198
   ```
2. Start the vulnerable container:
   ```bash
   docker compose up -d
   ```
3. Follow the lab-specific `README.md` to confirm service health and run the PoC or detection checks.
4. Stop and remove containers and ephemeral volumes when finished:
   ```bash
   docker compose down -v
   ```

## Isolation & Safety

* **Loopback binding:** All `docker-compose.yml` files bind exposed ports strictly to `127.0.0.1` so vulnerable services are never reachable over your LAN or public interfaces.
* **Ephemeral state:** Containers run without persistent host mounts so `docker compose down -v` resets the environment cleanly.
* Do not change port bindings to `0.0.0.0` or deploy these environments on shared, production, or internet-facing hosts.

## Legal Disclaimer

All configurations, exploit scripts, and documentation in this repository are published strictly for **educational purposes, authorized penetration testing, vulnerability research, and defensive/purple-team validation**.

* **Do not** run any PoC or technique from this repository against systems, networks, or applications without prior explicit written authorization from the owner.
* The author assumes **no liability** and is not responsible for any misuse, unauthorized access, or damage caused by the use of this material.
* You are solely responsible for complying with all applicable local, state, federal, and international laws.