# DNS Server Documentation (BIND9 on Docker)

## Project Information

DNS Server deployed using Docker and BIND9.

Server IP:
192.168.31.136

Container Name:
dns-server-v01

Docker Image:
internetsystemsconsortium/bind9:9.18

---

## Objective

Provide internal DNS name resolution for infrastructure services.

Examples:

* dns.tahlil.local
* gitlab.tahlil.local
* jfrog.tahlil.local
* ntp.tahlil.local

---

## Directory Structure

```text
vm1-dns/
├── docker-compose.yml
└── config/
    ├── named.conf
    ├── named.conf.options
    ├── named.conf.local
    └── db.tahlil.local
```

## Docker Compose Deployment

```yaml
services:
  dns:
    image: internetsystemsconsortium/bind9:9.18
    container_name: dns-server-v01
    restart: always

    ports:
      - "53:53/tcp"
      - "53:53/udp"

    volumes:
      - ./config:/etc/bind
```

## Main Configuration

### named.conf

```conf
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

### named.conf.local

```conf
zone "tahlil.local" {
    type master;
    file "/etc/bind/db.tahlil.local";
};
```

## Zone File

```dns
$TTL 86400

@ IN SOA dns.tahlil.local. admin.tahlil.local. (
    2026061701
    3600
    1800
    604800
    86400
)

@      IN NS dns.tahlil.local.

dns    IN A 192.168.31.136
gitlab IN A 192.168.31.136
jfrog  IN A 192.168.31.136
ntp    IN A 192.168.31.136
```

## Start Service

```bash
docker compose up -d
```

## Stop Service

```bash
docker compose down
```

## Verification

Check running container:

```bash
docker ps
```

DNS Query Test:

```bash
dig @127.0.0.1 gitlab.tahlil.local
```

Expected Result:

```text
gitlab.tahlil.local. IN A 192.168.31.136
```

Client Side Test:

```bash
dig @192.168.31.136 jfrog.tahlil.local
```

## Zone Validation

```bash
docker exec -it dns-server-v01 \
named-checkzone tahlil.local \
/etc/bind/db.tahlil.local
```

Expected:

```text
OK
```

## Ports

| Port | Protocol | Purpose |
| ---- | -------- | ------- |
| 53   | TCP      | DNS     |
| 53   | UDP      | DNS     |

## Status

Successfully deployed and tested.
DNS records resolve correctly from server and client machines.
