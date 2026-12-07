# Prometheus Monitoring on a Google Cloud VM

Cloud class assignment (UVU): add Prometheus monitoring to an existing Dockerized web app running on a Linux VM in the cloud.

I extended my previous deployment (a containerized app called `student-app`) by running Prometheus in Docker on the same Google Cloud VM, then confirmed it was scraping metrics.

## What's in this repo

```
.
├── README.md
├── prometheus/
│   └── prometheus.yml      # Prometheus config
└── screenshots/            # Proof that everything works
```

## Final Environment

- Google Compute Engine VM (`webinabox`, zone `us-central1-a`)
- `student-app` running in Docker (port 3000)
- `prom/prometheus` running in Docker (port 9090)
- `prometheus.yml` defining what gets scraped
- Prometheus web UI reachable from my browser
- Firewall rule allowing TCP 9090

```
Your Computer
      |
   Cloud VM (GCP)
      |
 +---------------------------+
 | Docker                    |
 |   student-app  (:3000)    |
 |   prometheus   (:9090)    |
 +---------------------------+
```

## Prometheus Config

`prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

This tells Prometheus to scrape itself every 15 seconds. The only target is `localhost:9090`, which is Prometheus's own metrics endpoint.

## Setup Steps

### 1. Verify the existing app

```bash
docker --version
docker ps
```

The `student-app` container needs to still be running before adding anything.

### 2. Create the config

```bash
mkdir prometheus
cd prometheus
nano prometheus.yml    # paste in the config above
```

### 3. Run Prometheus in Docker

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

### 4. Check it locally on the VM

```bash
docker ps
curl http://localhost:9090/-/ready
docker logs prometheus
```

### 5. Open port 9090 in GCP

Created a VPC firewall rule allowing TCP 9090, restricted to my own IP instead of `0.0.0.0/0`.

Example with `gcloud`:

```bash
gcloud compute firewall-rules create allow-prometheus-9090 \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:9090 \
  --source-ranges=YOUR.IP.ADDRESS/32
```

### 6. Open the web UI

```
http://YOUR-VM-PUBLIC-IP:9090
http://YOUR-VM-PUBLIC-IP:9090/targets
```

### 7. Run PromQL queries

```
up
prometheus_http_requests_total
```

## Screenshots

### 1. Cloud VM

The `webinabox` VM running in Compute Engine.

![GCP VM instances](screenshots/01-gcp-vm-instances.png)

### 2. Docker containers

`docker ps` showing both `student-app` and `prometheus` running.

![docker ps output](screenshots/02-docker-ps.png)

### 3. Prometheus web interface

![Prometheus web UI](screenshots/03-prometheus-web-interface.png)

### 4. PromQL: `up`

Returns `1` for `job="prometheus"`, meaning the target is reachable.

![up query](screenshots/04-promql-up.png)

### 5. PromQL: `prometheus_http_requests_total`

![prometheus_http_requests_total query](screenshots/05-promql-prometheus-http-requests-total.png)

### 6. Targets page

The `prometheus` target is **UP**.

![Prometheus targets](screenshots/06-prometheus-targets-up.png)

<!-- Firewall rule screenshot goes here once added:
### 7. Cloud networking rule
![Firewall rule](screenshots/07-firewall-rule.png)
-->

## What I Learned

- **Monitoring** gives visibility into what a system is doing while it runs. The app shows what it does, Docker shows how it runs, and Prometheus shows how it's behaving.
- **Prometheus** is a pull-based metrics system: it scrapes configured *targets* on an interval and stores the results as time series.
- **PromQL** is how you query those metrics. `up` is a simple health check: `1` means the last scrape worked, `0` means it failed.
- Mounting `prometheus.yml` into the container with `-v` lets me change the config on the host without rebuilding anything.
- Cloud firewall rules should be scoped to a specific IP, not the whole internet.

## Cleanup

To avoid cloud charges when done:

```bash
docker stop prometheus && docker rm prometheus
```

Then stop or delete the VM, remove unused disks and public IPs, delete the port 9090 firewall rule, and check the billing dashboard.
