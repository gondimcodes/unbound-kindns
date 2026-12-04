# Containerized Deployment - Recursive DNS (Unbound, FRR, Chrony, Zabbix Agent 2)

![unbound_kindns](unbound_kindns.png)

This repository contains the tools for deploying a Recursive DNS server (ISP Production Grade) using **Docker** or **Podman** (Docker Compose / Podman Compose), optimizing performance, isolation, and ease of binary updates without compromising host state.

Starting with **v1.1.0**, the deployment script is fully agnostic, allowing you to choose between standard **Docker** or native daemonless **Podman** via command line flag (`--engine podman` or `--engine docker`).

---

### ☕ Support the Project

If **unbound-kindns** is useful for your DNS infrastructure, consider supporting the continuous development and maintenance of the project:

#### 🌐 Donate via PayPal (International / Credit Card)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=7LD8SPXNF2KH2&no_recurring=0&item_name=Support+unbound-kindns+development&currency_code=BRL)

#### ⚡ Donate via PIX (Brazil - Instant Payment)

<img src="pix_qr.png" width="220" alt="PIX QR Code — gondim@gmail.com" />

* **PIX Key (Email):** `gondim@gmail.com`
* **Beneficiary:** Marcelo Gondim

<details>
<summary>📋 <i>Click to reveal and copy the raw <b>PIX Copy and Paste code</b> (EMV payload)</i></summary>

```text
00020126380014br.gov.bcb.pix0116gondim@gmail.com5204000053039865802BR5914MARCELO GONDIM6014RIO DE JANEIRO62070503***6304AF6F
```
</details>

---

## Requirements

*   **Operating System**: **Debian 13 (Trixie)** or newer.
*   **Container Engine**: **Docker** (Docker CE + Compose Plugin) or **Podman** (Podman + Podman Compose + buildah). The script installs the chosen engine automatically from official repositories if not already present.
*   **Privileges**: Root access (`sudo`) is required to run host sysctl/limit tuning, install packages, and configure container daemons and sockets.

---

## Deployment Structure

The script installs and configures build and orchestration files in `/usr/local/src/`, while persistent configurations and dynamic data are stored directly inside **Engine Named Volumes**:
* **Docker Volumes Path**: `/var/lib/docker/volumes/<volume_name>/_data/`
* **Podman Volumes Path**: `/var/lib/containers/storage/volumes/<volume_name>/_data/`

### Orchestration Tree (`/usr/local/src/`)
```text
/usr/local/src/
├── chrony/
│   ├── docker-compose.yml
│   └── Dockerfile
├── frr/
│   └── docker-compose.yml
├── zabbix-agent2/
│   └── docker-compose.yml
└── unbound/
    ├── docker-compose.yml
    ├── Dockerfile
    └── entrypoint.sh
```

### Configuration and Data Tree in Named Volumes
```text
<VOLUME_BASE>/
├── chrony_config/_data/
│   ├── chrony.conf
│   ├── sources.d/
│   │   └── nic.sources
│   └── conf.d/
│       └── ntp_acl.conf
├── frr_config/_data/
│   ├── daemons
│   ├── frr.conf
│   └── vtysh.conf
├── zabbix_agent2_config/_data/
│   └── (automatically populated by agent)
├── unbound_config/_data/
│   ├── unbound.conf
│   └── unbound.conf.d/
│       ├── local.conf
│       ├── controle-acesso.conf
│       ├── root-auto-trust-anchor-file.conf
│       └── remote-control.conf
└── unbound_lib/_data/
    ├── root.key
    └── root.zone
```

---

## Components and Host Network Optimizations

All containers run under network mode `network_mode: host` to listen directly on the physical interfaces and manipulate host kernel routes without NAT or bridging overhead.

*   **Unbound (Custom Compiled)**: Dockerfile with multi-stage compilation based on `alpine:latest` natively compiling the latest stable version of Unbound from NLnet Labs official source code.
    *   **Active Features**: DoH (`libnghttp2`), DoT/DNSSEC (`libssl`), multithreading, socket optimization (`libevent`), subnet (ECS), `dnstap`, `cachedb` (Redis), `python` module, and TCP Fast Open.
    *   **Capabilities**: `cap_add: [NET_ADMIN]` to optimize receive/send buffers (`so-rcvbuf` / `so-sndbuf`).
*   **FRRouting (OSPF Routing)**: Ospf v2/v3 enabled natively to announce DNS Anycast loopbacks.
    *   **Capabilities**: `cap_add: [NET_ADMIN, NET_RAW, SYS_ADMIN]`.
*   **Chrony (NTP)**: Robust time synchronization pointed to the `ntp.br` pool.
    *   **Capabilities**: `cap_add: [SYS_TIME]`.

---

## System Optimizations Applied on the Host

In addition to the containers, the installer configures and optimizes the Debian Host server to guarantee maximum performance at network/concurrency level:

1.  **Network and Kernel Parameters (`sysctl`)**:
    *   Network queue and buffers expanded to 16MB (`net.core.rmem_max`/`wmem_max`).
    *   Activation of **TCP BBR** congestion control and **FQ** packet scheduler.
    *   Native IPv4/IPv6 packet routing enablement (`forwarding=1`) for FRR OSPF.
    *   Netfilter/conntrack limit optimizations (`8,000,000` connections).
2.  **System Limits (`ulimits`)**:
    *   Simultaneous open files (`nofile`) raised to `65,536` for users and root.
3.  **Disabling Transparent Huge Pages (THP)**:
    *   Creation and activation of the `disable-thp.service` on the host to avoid latency in memory cache accesses.
4.  **IRQBalance and Utilities**:
    *   Installation and activation of `irqbalance` on the host to distribute network card processing among CPU cores.
    *   Installation of utilities like `grc`, `dnstop`, `tcpdump`, `expect`, and `logwatch`.
5.  **Grub Tuning (Disabling Security for Performance)**:
    *   **`APPARMOR="0"`**: Default disablement of AppArmor to avoid profile conflicts with container volumes and networks.
    *   **`MITIGATIONS="off"`**: Default disablement of CPU silicon mitigations (direct processing gain).

---

## Configuration Settings

Before running the installer script `unbound_kindns.sh`, you can review and adjust the deploy settings defined at the top of the script (or override them via CLI options):

*   **`CONTAINER_ENGINE`**: Container runtime to deploy. Options: `docker` (default) or `podman`. Can also be passed via `-e <engine>` / `--engine <engine>`.
*   **`CORES`**: Number of CPU cores dedicated to Unbound (defines `num-threads` in Unbound's configuration, default: `4`).
*   **`OSPF_INTERFACE`**: Physical network interface for OSPF routing (e.g. `ens20`). If left empty, OSPF/Anycast deployment (FRR container, health checks, cron job) is skipped (running in stand-alone mode).
*   **`APPARMOR`**: Set to `0` to disable AppArmor for raw performance, or `1` to keep it enabled.
*   **`MITIGATIONS`**: Set to `off` to disable CPU mitigations for maximum performance, or `auto` to leave it automatic.
*   **`ZBX_HOSTNAME`**: Identifier for the host in Zabbix Server. If left empty, the script uses the system's hostname.
*   **`CERT_DOMAIN`**: Domain name for Let's Encrypt SSL certificates (DoH/DoT validation, default: `doh.brasil.com.br`).
*   **`ZBX_SERVER_HOST`**: IP address of the Zabbix Server.
*   **`ZBX_SERVER_ACTIVE`**: IP address of the active Zabbix Server.
*   **`ZBX_LISTENIP`**: Binding IP for the Zabbix Agent 2 container to listen on (default: `0.0.0.0`).

---

## How to Install and Run

### 1. Default Installation with Docker
```bash
sudo ./unbound_kindns.sh <HOSTNAME>
```

### 2. Installation with Podman
```bash
sudo ./unbound_kindns.sh --engine podman <HOSTNAME>
```
*(or using short flag: `sudo ./unbound_kindns.sh -e podman <HOSTNAME>`)*

### Command-line Options Reference:
| Option | Description |
| :--- | :--- |
| `-e, --engine <docker\|podman>` | Select container engine (`docker` or `podman`). Default: `docker`. |
| `-h, --help` | Display usage instructions and options. |
| `<HOSTNAME>` | **Required.** Hostname to set on the server and use in monitoring. |

*Note: Rebooting the server after installation will be required only for the Grub flags (AppArmor and Mitigations) and new sysctl changes to take full effect.*

---

## How to Alter Configurations and Restart Containers

All configuration changes must be made in the mapped host files. The installer will **never** overwrite custom configuration files that already exist in directories.

> **Tip:** Replace `docker` with `podman` in the commands below if you chose the Podman engine during installation.

### 1. Unbound
*   **Files**: `<VOL_BASE>/unbound_config/_data/unbound.conf` and subdirectories under `/unbound.conf.d/`.
*   **How to check syntax without taking down the service**:
    ```bash
    docker exec -it unbound unbound-checkconf /etc/unbound/unbound.conf
    # or with Podman:
    podman exec -it unbound unbound-checkconf /etc/unbound/unbound.conf
    ```
*   **How to reload configurations keeping cache in memory**:
    ```bash
    docker exec -it unbound unbound-control reload_keep_cache
    # or with Podman:
    podman exec -it unbound unbound-control reload_keep_cache
    ```
*   **How to restart completely**:
    ```bash
    cd /usr/local/src/unbound && docker compose restart unbound
    # or with Podman:
    cd /usr/local/src/unbound && podman compose restart unbound
    ```

### 2. FRRouting (FRR)
*   **Files**: `<VOL_BASE>/frr_config/_data/frr.conf` and `<VOL_BASE>/frr_config/_data/daemons`.
*   **How to change dynamically via vtysh console (recommended)**:
    ```bash
    docker exec -it frr vtysh
    # or with Podman:
    podman exec -it frr vtysh

    # Inside vtysh:
    frr-host# write memory (or wr)
    ```
    *Note: Thanks to chown `92:92` and permissions `750/640` applied to the folder, the `wr` command will persist changes directly on the host.*
*   **How to restart completely**:
    ```bash
    cd /usr/local/src/frr && docker compose restart frr
    # or with Podman:
    cd /usr/local/src/frr && podman compose restart frr
    ```

### 3. Chrony (NTP)
*   **Files**: `<VOL_BASE>/chrony_config/_data/chrony.conf` and directories under `/conf.d/` and `/sources.d/`.
*   **How to restart after changes**:
    ```bash
    cd /usr/local/src/chrony && docker compose restart chrony
    # or with Podman:
    cd /usr/local/src/chrony && podman compose restart chrony
    ```

### 4. Zabbix Agent 2
*   **Files**: `<VOL_BASE>/zabbix_agent2_config/_data/zabbix_agent2.conf`.
*   **How to restart after changes**:
    ```bash
    cd /usr/local/src/zabbix-agent2 && docker compose restart zabbix-agent2
    # or with Podman:
    cd /usr/local/src/zabbix-agent2 && podman compose restart zabbix-agent2
    ```

---

## Updating the System (Individual Upgrades)

If you need to update the container image of a service, compile the latest code version, or reapply host environment variables independently (without running the main installer script completely), use the following commands in each service directory (using `docker compose` or `podman compose` depending on your engine):

### 1. Unbound (DNS Resolver)
Since the Unbound image is compiled locally and configured to fetch the latest stable version from NLnet Labs, force recompilation by running:
```bash
cd /usr/local/src/unbound
docker compose down             # or: podman compose down
docker compose up -d --build    # or: podman compose up -d --build
```

### 2. Zabbix Agent 2
To get the latest official stable version from the registry or apply new IP/Hostname variables modified in `/etc/environment` on the host:
```bash
cd /usr/local/src/zabbix-agent2
docker compose pull             # Optional: downloads the latest official image
docker compose down
docker compose up -d            # Recreates the container injecting env_file variables
```

### 3. FRRouting (FRR / OSPF)
To get the latest official stable version from the registry and update the service:
```bash
cd /usr/local/src/frr
docker compose pull             # Optional: downloads the latest official image
docker compose down
docker compose up -d
```

### 4. Chrony
Since it has a local Dockerfile compiled in a custom way over Alpine:
```bash
cd /usr/local/src/chrony
docker compose down
docker compose up -d --build
```

---

## Validation and Service Query Examples

### 1. Test local queries and recursion on Unbound (IPv4 and IPv6)
```bash
# Standard local query
dig @127.0.0.1 google.com

# Local query using IPv6 loopback
dig @::1 google.com

# Inspect flags and active compiled modules in Alpine
docker exec -it unbound unbound -V      # or: podman exec -it unbound unbound -V

# View real-time logs
tail -f /var/log/unbound/unbound.log
```

### 2. Query OSPF routing in FRR
```bash
# Show active OSPFv2 (IPv4) neighbors
docker exec -it frr vtysh -c "show ip ospf neighbor"

# Show active OSPFv3 (IPv6) neighbors
docker exec -it frr vtysh -c "show ipv6 ospf6 neighbor"

# Show routes learned via OSPF
docker exec -it frr vtysh -c "show ip route ospf"
```

### 3. Query time sync in Chrony
```bash
# Clock synchronization status
docker exec -it chrony chronyc tracking

# Active NTP servers and sources
docker exec -it chrony chronyc sources -v
```

### 4. Validate Zabbix Agent 2 locally
```bash
# Test the agent directly from inside the container (Expected output: agent.ping [s|1])
docker exec -it zabbix-agent2 zabbix_agent2 -t agent.ping

# Verify if port 10050 is open/listening on the host using netcat (Expected: Connection to ... succeeded!)
nc -zv 127.0.0.1 10050
nc -zv ::1 10050
```

---

## Troubleshooting (Common Issues Resolutions)

### 1. DNS Errors / Name Resolution during build (transient error)
*   **Symptom**: When compiling images (like `unbound`), the following error occurs:
    `WARNING: fetching https://.../APKINDEX.tar.gz: DNS: transient error (try again later)`
*   **Cause**: The Debian host uses local recursive DNS (`127.0.0.1`). The Docker/Podman builder inherits this resolv.conf and attempts to fetch DNS inside the build container on its own internal loopback, where nothing responds.
*   **Resolution**: The deployment script automatically generates the `/etc/docker/daemon.json` file pointing to public fallback DNS (`1.1.1.1`, `8.8.8.8`) for Docker, and enables `podman.socket` with host network resolution for Podman. Make sure the container service is active:
    ```bash
    sudo systemctl restart docker        # If using Docker
    sudo systemctl restart podman.socket # If using Podman
    ```

### 2. Failure in `write memory` (`wr`) command of FRR (vtysh)
*   **Symptom**: When saving route configurations inside vtysh (`wr`), permission denied error occurs.
*   **Cause**: Folder configuration permissions on the host belong to an incorrect user.
*   **Resolution**: Re-establish appropriate permissions on the host (owner `92:92` corresponding to the UID/GID of the internal `frr` user in the container):
    ```bash
    # For Docker:
    sudo chown -R 92:92 /var/lib/docker/volumes/frr_config/_data
    sudo chmod 750 /var/lib/docker/volumes/frr_config/_data
    sudo chmod 640 /var/lib/docker/volumes/frr_config/_data/*

    # For Podman:
    sudo chown -R 92:92 /var/lib/containers/storage/volumes/frr_config/_data
    sudo chmod 750 /var/lib/containers/storage/volumes/frr_config/_data
    sudo chmod 640 /var/lib/containers/storage/volumes/frr_config/_data/*
    ```

### 3. Permission Denied on Unbound logs
*   **Symptom**: Unbound does not start and displays `Permission denied` when trying to open `/var/log/unbound/unbound.log`.
*   **Cause**: The owner of the log folder/file on the host does not match the UID of the internal `unbound` user in Alpine (UID `88`).
*   **Resolution**: Adjust ownership on the host:
    ```bash
    sudo chown -R 88:88 /var/log/unbound
    sudo chmod 750 /var/log/unbound
    sudo chmod 640 /var/log/unbound/unbound.log
    ```

---

## 🌐 Hosting & Mirroring

This repository is mirrored between GitHub and Codeberg:
*   **Codeberg (Primary)**: [gondim/unbound-kindns](https://codeberg.org/gondim/unbound-kindns)
*   **GitHub**: [gondimcodes/unbound-kindns](https://github.com/gondimcodes/unbound-kindns)
