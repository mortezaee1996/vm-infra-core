# DNS Server (BIND9)

## Image

internetsystemsconsortium/bind9:9.18

---

## Configuration Files

config/

named.conf

named.conf.local

named.conf.options

db.tahlil.local

---

## Published Ports

53/tcp

53/udp

---

## Container Name

dns-server-v01

---

## Zone

tahlil.local

---

## Start

docker compose up -d dns

---

## Stop

docker compose stop dns

---

## Restart

docker compose restart dns

---

## Logs

docker logs dns-server-v01

---

## Enter Container

docker exec -it dns-server-v01 bash

---

## Check named Configuration

named-checkconf /etc/bind/named.conf

---

## Check Zone

named-checkzone tahlil.local /etc/bind/db.tahlil.local
