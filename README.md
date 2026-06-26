# SOC Homelab — Attack Detection & Incident Response Lab

> A self-contained Security Operations Center (SOC) lab built on 3 virtual machines, simulating real-world attack detection, triage, and automated response workflows.

---

## Overview

This project implements a hands-on SOC environment for learning and practicing:

- **Intrusion Detection** using Suricata IDS
- **Incident Case Management** using TheHive 5
- **Threat Intelligence** using MISP
- **Security Automation (SOAR)** using Shuffle
- **Attack Simulation** against DVWA (Damn Vulnerable Web Application)

The lab is intentionally resource-constrained (memory limits on all containers) to run on a modest homelab or single physical host with nested VMs.

---

## Lab Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LAB NETWORK                                  │
│                                                                     │
│  ┌──────────────────────┐          ┌──────────────────────────────┐ │
│  │    VM3 — Kali Linux  │────────▶│   VM2 — Debian (DVWA)        │ │
│  │   (Attacker)         │  HTTP    │   (Vulnerable Target)        │ │
│  └──────────┬───────────┘  Attack  └──────────────────────────────┘ │
│             │                                    ▲                  │
│             │ Traffic                            │ Traffic          │
│             ▼                                   │ Mirrored          │
│  ┌──────────────────────────────────────────────┴────────────────┐  │
│  │                     VM1 — Ubuntu Server                       │  │
│  │                                                               │  │
│  │   ┌────────────┐   Alerts   ┌───────────┐  Intel  ┌───────┐   │  │
│  │   │  Suricata  │──────────▶│  TheHive  │◀──────▶│ MISP  │   │  │
│  │   │   (IDS)    │            │  (Cases)  │         │       │   │  │
│  │   └────────────┘            └─────┬─────┘         └───────┘   │  │
│  │                                   │ Triggers                  │  │
│  │                              ┌────▼────┐                      │  │
│  │                              │ Shuffle │                      │  │
│  │                              │ (SOAR)  │                      │  │
│  │                              └─────────┘                      │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🖥️ Virtual Machines

| VM  | OS             | Role               | IP Address       |
|-----|----------------|--------------------|------------------|
| VM1 | Ubuntu Server  | SOC Platform       | `10.10.100.100`  |
| VM2 | Debian Server  | Attack Target      | *(configure)*    |
| VM3 | Kali Linux     | Attacker           | *(configure)*    |

---

## 🔧 Services on VM1 (SOC Server)

All services run as Docker containers. Managed via `docker-compose.yml`.

### Service Map

| Service              | Role                          | Port         | Stack      |
|----------------------|-------------------------------|--------------|------------|
| **Suricata**         | Network IDS/IPS               | *(host mode)*| Detection  |
| **TheHive**          | Incident case management      | `9000`       | TheHive    |
| **Cassandra**        | TheHive primary database      | internal     | TheHive    |
| **Elasticsearch**    | TheHive index & search        | internal     | TheHive    |
| **MISP Web**         | Threat intelligence platform  | `8443`       | MISP       |
| **MISP DB**          | MISP MariaDB database         | internal     | MISP       |
| **Redis**            | MISP cache                    | internal     | MISP       |
| **Shuffle Frontend** | SOAR workflow UI              | `3001`/`3443`| Shuffle    |
| **Shuffle Backend**  | SOAR workflow engine          | internal     | Shuffle    |
| **Shuffle Orborus**  | Shuffle worker node           | internal     | Shuffle    |
| **Shuffle OpenSearch**| Shuffle data store           | internal     | Shuffle    |

### Web Access

| Service        | URL                                | Default Credentials             |
|----------------|------------------------------------|---------------------------------|
| TheHive        | `http://10.10.100.100:9000`        | `admin@thehive.local` / `secret`|
| MISP           | `https://10.10.100.100:8443`       | `admin@admin.test` / see below  |
| Shuffle        | `http://10.10.100.100:3001`        | Setup on first login            |

> **MISP admin passphrase** is set in `docker-compose.yml` under `MISP_ADMIN_PASSPHRASE`. Change this before any production-like use.

---

## Prerequisites

### Host / Hypervisor
- A physical machine or server capable of running **3 VMs simultaneously**
- Hypervisor: KVM/QEMU, VirtualBox, VMware, or Proxmox

| Spec    | Minimum *(lab bisa jalan)* | Recommended *(stabil & nyaman)* |
|---------|----------------------------|---------------------------------|
| RAM     | 24 GB                      | 32 GB                           |
| CPU     | 6 cores                    | 8+ cores                        |
| Disk    | 80 GB                      | 150 GB+                         |

### VM1 Requirements (SOC Server)
- Ubuntu Server 22.04 LTS
- **Docker** dan **Docker Compose** terinstall
- Network adapter pada `enp1s0` (sesuaikan di `docker-compose.yml` jika berbeda)

| Spec | Minimum | Recommended |
|------|---------|-------------|
| RAM  | 12 GB   | 20 GB       |
| CPU  | 4 cores | 6 cores     |
| Disk | 50 GB   | 100 GB      |

> Nilai `mem_limit` di `docker-compose.yml` adalah setting **minimum**. Lihat [`docs/services.md`](docs/services.md) untuk tabel perbandingan lengkap dan cara menaikkan ke setting recommended.

### VM2 Requirements (Target)
- Debian 11/12 Server
- DVWA installed (via Docker or LAMP)

### VM3 Requirements (Attacker)
- Kali Linux (latest)
- Tools: `nmap`, `sqlmap`, `hydra`, `nikto`, `metasploit`

---

## Quick Start

### 1. Clone the repository (on VM1)

```bash
git clone https://github.com/<your-username>/soc-lab.git
cd soc-lab
```

### 2. Generate self-signed TLS certificate for MISP

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout misp.key -out misp.crt \
  -subj "/CN=soc.lab/O=SOC Lab/C=ID"
```

### 3. Verify your network interface name

```bash
ip link show
```

Update the `command` in the `suricata` service if your interface is not `enp1s0`:

```yaml
# docker-compose.yml
suricata:
  command: -i <your-interface>
```

### 4. Start all services

```bash
docker compose up -d
```

### 5. Check service health

```bash
docker compose ps
docker compose logs -f --tail=50
```

> **First startup takes 3–10 minutes.** Cassandra and Elasticsearch need time to initialize before TheHive becomes healthy.

---

## Repository Structure

```
soc-lab/
├── README.md                  # Halaman utama: overview, arsitektur, quick start
├── docker-compose.yml         # ← File utama: semua service SOC + komentar penjelasan
├── .gitignore                 # Exclude misp.key, logs/, .env, dll.
│
├── misp.crt                   # Generate lokal — JANGAN di-commit (sudah di .gitignore)
├── misp.key                   # Generate lokal — JANGAN di-commit (sudah di .gitignore)
│
├── logs/
│   └── suricata/              # Suricata alert output (auto-created, sudah di .gitignore)
│
└── docs/
    ├── setup-vm1.md           # Setup VM1: Docker install, sysctl, startup order
    ├── setup-vm2-dvwa.md      # Setup VM2: Deploy DVWA di Debian
    ├── services.md            # Referensi teknis: memory min vs recommended, volumes
    └── workflow.md            # Skenario serangan + checklist deteksi per fase
```

### Tentang `docker-compose.yml`

File ini adalah **konfigurasi utama** yang di-commit ke repo. Setiap service dilengkapi komentar yang menjelaskan:
- Fungsi dan peran dalam stack SOC
- Nilai `mem_limit` saat ini sebagai **minimum** yang dibutuhkan
- Environment variable penting dan apa efeknya
- Volume yang di-mount dan isinya

> Kalau kamu mau deploy ulang lab di mesin berbeda, cukup clone repo ini, generate `misp.crt`/`misp.key`, lalu jalankan `docker compose up -d`.

---

## Security Notes

- This lab is designed for **isolated lab networks only**. Do **not** expose any services to the internet.
- All credentials in `docker-compose.yml` are intentional defaults for lab use. Do not reuse them elsewhere.
- The `misp.crt` and `misp.key` files are **gitignored** — regenerate them on each fresh setup.
- Suricata runs in `host` network mode with `NET_ADMIN` and `NET_RAW` capabilities. This is necessary for packet capture but increases the container's privilege level.

---

## Roadmap / TODO

- [ ] Add Logstash/Filebeat pipeline to forward Suricata logs to TheHive automatically
- [ ] Create Shuffle workflow: `Suricata alert → TheHive case → MISP enrichment`
- [ ] Document DVWA attack scenarios with expected Suricata signatures
- [ ] Add TheHive & MISP configuration-as-code (backup/restore scripts)
- [ ] Add `healthcheck` directives to all compose services
- [ ] Evaluate replacing Elasticsearch with OpenSearch for TheHive (cost & license)

---

## Resources

| Topic | Link |
|-------|------|
| Suricata Docs | https://docs.suricata.io |
| TheHive Project | https://strangebee.com/thehive |
| MISP Project | https://www.misp-project.org |
| Shuffle SOAR | https://shuffler.io/docs |
| DVWA | https://dvwa.co.uk |
| Emerging Threats Rules | https://rules.emergingthreats.net |

---

## License

This project is for **educational purposes only**. All tools used are open-source and licensed under their respective licenses.
