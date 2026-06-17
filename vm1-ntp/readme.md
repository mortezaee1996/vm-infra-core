# NTP Server Documentation (Chrony on Docker)

## Project Information

NTP Server deployed using Docker and Chrony.

Server IP:
192.168.31.136

Container Name:
ntp-server

---

## Objective

Provide centralized time synchronization service for internal infrastructure.

Client systems synchronize their clocks with this server.

---

## Directory Structure

```text
vm1-ntp/
├── Dockerfile
├── docker-compose.yml
├── chrony.conf
└── README.md
```

## Docker Compose

```yaml
services:
  ntp:
    build: .
    container_name: ntp-server
    restart: unless-stopped

    ports:
      - "123:123/udp"
```

## Dockerfile

```dockerfile
FROM alpine:latest

RUN apk add --no-cache chrony

COPY chrony.conf /etc/chrony/chrony.conf

CMD ["chronyd","-d","-x"]
```

## Chrony Configuration

```conf
pool time.google.com iburst
pool time.cloudflare.com iburst

allow 192.168.0.0/16
allow 10.0.0.0/8

local stratum 10
```

## Build Service

```bash
docker compose up -d --build
```

## Stop Service

```bash
docker compose down
```

## Verify Container

```bash
docker ps
```

## Verify UDP Port

```bash
ss -ulnp | grep 123
```

Expected:

```text
0.0.0.0:123
```

## Server Validation

```bash
chronyc tracking
```

Expected Output:

```text
Stratum : 3
Leap status : Normal
```

## Client Validation

Install tools:

```bash
sudo apt update
sudo apt install ntpsec-ntpdate
```

Test NTP response:

```bash
ntpdate -q 192.168.31.136
```

Expected Result:

```text
192.168.31.136 s4 no-leap
```

Actual Successful Test:

```text
2026-06-17 17:10:02 (+0330)
+0.000773 +/- 0.000175
192.168.31.136 s4 no-leap
```

## Timezone Configuration

```bash
sudo timedatectl set-timezone Asia/Tehran
```

Verify:

```bash
timedatectl
```

Expected:

```text
System clock synchronized: yes
NTP service: active
```

## Ports

| Port | Protocol | Purpose |
| ---- | -------- | ------- |
| 123  | UDP      | NTP     |

## Architecture

```text
Internet Time Sources
       |
       v
Chrony Container
       |
       v
192.168.31.136
       |
       v
Infrastructure Clients
```

## Status

Successfully deployed and tested.

Verified from external client machine using:

```bash
ntpdate -q 192.168.31.136
```

Server responds correctly and provides time synchronization service.
