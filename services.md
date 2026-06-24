# Services Reference

Technical notes on each service in the `docker-compose.yml`.

---

## Network Layout

```
┌──────────────────────────────────────────────────────────────┐
│  HOST NETWORK (network_mode: host)                           │
│  ┌──────────┐                                                │
│  │ Suricata │  ← Directly sniffs enp1s0 (host NIC)           │
│  └──────────┘                                                │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  BRIDGE NETWORK: soc-net                                     │
│                                                              │
│  TheHive Stack         MISP Stack       Shuffle Stack        │
│  ┌───────────┐         ┌──────────┐     ┌────────────────┐   │
│  │ thehive   │         │ misp_web │     │shuffle-frontend│   │
│  │ cassandra │         │ misp_db  │     │shuffle-backend │   │
│  │ elastic.. │         │ redis    │     │shuffle-orborus │   │
│  └───────────┘         └──────────┘     │shuffle-opensrch│   │
│                                         └────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

All `soc-net` containers can reach each other by **container name** (Docker DNS).  
Example: TheHive connects to Cassandra at `cassandra:9042` internally.

---

## Memory Allocation Summary

Nilai `mem_limit` di `docker-compose.yml` adalah **batas minimum** agar semua service bisa berjalan. Untuk stabilitas dan performa lebih baik, gunakan nilai **Recommended** di bawah.

| Container             | Minimum *(docker-compose)* | Recommended | Alasan Rekomendasi                                             |
|-----------------------|----------------------------|-------------|----------------------------------------------------------------|
| suricata              | 768 MB                     | 1,536 MB    | Buffer lebih untuk rule set besar & traffic burst              |
| cassandra             | 1,200 MB                   | 2,048 MB    | Cassandra butuh headroom untuk compaction & GC                 |
| elasticsearch_thehive | 1,100 MB                   | 2,048 MB    | Heap 1 GB = indeks lebih stabil, hindari OOM saat query banyak |
| thehive               | 1,000 MB                   | 1,536 MB    | JVM headroom untuk GC, terutama saat ingest alert masif        |
| misp_db               | 512 MB                     | 1,024 MB    | MariaDB buffer pool lebih besar → query MISP lebih cepat       |
| misp_web              | 1,000 MB                   | 1,536 MB    | PHP-FPM + Apache butuh ruang saat banyak background worker     |
| redis                 | 256 MB                     | 512 MB      | Aman untuk lab, hindari eviction saat MISP cache penuh         |
| shuffle-frontend      | 512 MB                     | 512 MB      | Nginx static, tidak perlu lebih                                |
| shuffle-backend       | 1,000 MB                   | 1,536 MB    | Workflow engine bisa spike saat eksekusi paralel               |
| shuffle-orborus       | 256 MB                     | 512 MB      | Orborus ringan, tapi butuh buffer saat spawn worker            |
| shuffle-opensearch    | 1,200 MB                   | 2,048 MB    | Sama seperti Elasticsearch, heap 1 GB lebih stabil             |
| **Total**             | **~8.8 GB**                | **~15 GB**  |                                                                |

### RAM yang dibutuhkan VM1

| Mode        | Container Total | + OS Overhead | **VM1 RAM Minimum** |
|-------------|-----------------|---------------|---------------------|
| Minimum     | ~8.8 GB         | ~3 GB         | **12 GB**           |
| Recommended | ~15 GB          | ~3 GB         | **20 GB**           |

---

## Cara Menerapkan Setting Recommended

Salin blok di bawah ini ke `docker-compose.yml` untuk mengganti nilai minimum:

### Suricata
```yaml
suricata:
  mem_limit: 1.5g
```

### Cassandra
```yaml
cassandra:
  environment:
    - "MAX_HEAP_SIZE=1024M"   # naik dari 768M
    - "HEAP_NEWSIZE=256M"     # naik dari 200M
  mem_limit: 2g
```

### Elasticsearch (TheHive)
```yaml
elasticsearch:
  environment:
    - "ES_JAVA_OPTS=-Xms1g -Xmx1g"   # naik dari 768m
  mem_limit: 2g
```

### TheHive
```yaml
thehive:
  environment:
    - JVM_OPTS="-Xms1g -Xmx1g"       # naik dari 768m
  mem_limit: 1.5g
```

### MISP
```yaml
misp_db:
  mem_limit: 1g

misp_web:
  mem_limit: 1.5g

redis:
  mem_limit: 512m
```

### Shuffle
```yaml
shuffle-backend:
  mem_limit: 1.5g

shuffle-orborus:
  mem_limit: 512m

shuffle-opensearch:
  environment:
    - "OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g"   # naik dari 768m
  mem_limit: 2g
```

> **Aturan heap JVM**: Selalu set `mem_limit` minimal **2× nilai `-Xmx`** agar container tidak di-OOM-kill oleh kernel. Contoh: `-Xmx1g` → `mem_limit: 2g`.

---

## Service Details

### Suricata

| Property      | Value                     |
|---------------|---------------------------|
| Image         | `jasonish/suricata:latest`|
| Network Mode  | `host`                    |
| Interface     | `enp1s0` *(configurable)* |
| Log Output    | `./logs/suricata/`        |
| Alert Format  | `eve.json` (JSON)         |

**Capabilities required:**
- `NET_ADMIN` — modify network settings
- `SYS_NICE` — set CPU scheduling priority
- `NET_RAW` — raw socket access for packet capture

**Key log files inside the container:**
```
/var/log/suricata/eve.json     ← All events in JSON (alerts, DNS, HTTP, flows)
/var/log/suricata/fast.log     ← Human-readable alert summary
/var/log/suricata/suricata.log ← Daemon log
```

---

### TheHive 5

| Property     | Value                                   |
|--------------|-----------------------------------------|
| Image        | `strangebee/thehive:5.2`                |
| Port         | `9000`                                  |
| JVM Heap     | 768 MB min / 768 MB max                 |
| Database     | Cassandra 4 (internal)                  |
| Search Index | Elasticsearch 7.17.9 (internal)         |

**Dependencies**: Both `cassandra` and `elasticsearch` must be healthy before TheHive starts.

**First login**: `admin@thehive.local` / `secret` (change immediately)

---

### Cassandra

| Property     | Value            |
|--------------|------------------|
| Image        | `cassandra:4`    |
| Cluster Name | `TheHive`        |
| Heap         | 768 MB max / 200 MB new gen |
| Volume       | `cassandradata`  |

Used exclusively as TheHive's primary data store (cases, alerts, observables).

---

### Elasticsearch (for TheHive)

| Property      | Value                                           |
|---------------|-------------------------------------------------|
| Image         | `docker.elastic.co/elasticsearch/elasticsearch:7.17.9` |
| Container Name| `elasticsearch_thehive`                         |
| Heap          | 768 MB min / 768 MB max                         |
| Volume        | `elasticsearchdata`                             |
| Security      | Disabled (`xpack.security.enabled=false`)       |

> Note: xpack security is disabled intentionally for the lab. In production, always enable it.

---

### MISP

| Property       | Value                                   |
|----------------|-----------------------------------------|
| Image          | `ghcr.io/misp/misp-docker/misp-core:latest` |
| Port           | `8443` → `443` (HTTPS)                 |
| Admin Email    | `admin@admin.test`                      |
| Database       | MariaDB 10.11 (`misp_db`)              |
| Cache          | Redis 7 (`redis`)                       |
| TLS            | Self-signed cert (mounted from host)    |

**TLS Files** (must be present before `docker compose up`):
```
./misp.crt → /etc/ssl/private/misp.crt
./misp.key → /etc/ssl/private/misp.key
```

**Environment variables of note:**
| Variable            | Description                        |
|---------------------|------------------------------------|
| `BASEURL`           | MISP's self-reported URL           |
| `MISP_ADMIN_PASSPHRASE` | Initial admin password        |
| `REDIS_PASSWORD`    | Must match `redis` service command |

---

### Redis

| Property    | Value                          |
|-------------|--------------------------------|
| Image       | `redis:7-alpine`               |
| Auth        | `requirepass mispredispassword`|
| Used by     | MISP Web                       |

---

### Shuffle

Shuffle consists of 4 containers:

| Container          | Role                                | Port         |
|--------------------|-------------------------------------|--------------|
| `shuffle-frontend` | Web UI (React)                      | `3001` (HTTP), `3443` (HTTPS) |
| `shuffle-backend`  | API server, workflow engine         | internal `5001` |
| `shuffle-orborus`  | Worker/executor for workflow nodes  | internal     |
| `shuffle-opensearch`| Data store for workflows & results | internal `9200` |

**Orborus** has access to `/var/run/docker.sock` — it launches sub-containers to execute workflow app nodes. This is required for Shuffle's app execution model.

**First setup**: Open `http://10.10.100.100:3001` and create an admin account on first visit.

---

## Volumes

| Volume                | Used By            | Contents                    |
|-----------------------|--------------------|-----------------------------|
| `cassandradata`       | cassandra          | TheHive case data           |
| `elasticsearchdata`   | elasticsearch      | TheHive search index        |
| `misp_db_data`        | misp_db            | MISP MySQL tables           |
| `misp_web_data`       | misp_web           | MISP app files & config     |
| `shuffle_opensearch_data` | shuffle-opensearch | Shuffle workflows/results |

All volumes are **named Docker volumes** managed by Docker. They persist across `docker compose down` but are removed by `docker compose down -v`.

### Backup volumes

```bash
# Example: backup cassandra volume
docker run --rm \
  -v cassandradata:/source \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/cassandradata_$(date +%Y%m%d).tar.gz -C /source .
```
