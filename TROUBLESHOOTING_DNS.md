# DNS Troubleshooting

---

## Check Running Container

docker ps

---

## Show Logs

docker logs dns-server-v01

---

## Validate named.conf

docker exec dns-server-v01 named-checkconf /etc/bind/named.conf

Expected Result

(no output)

---

## Validate Zone

docker exec dns-server-v01 \
named-checkzone tahlil.local \
/etc/bind/db.tahlil.local

Expected Result

OK

---

## Query from Host

dig @127.0.0.1 gitlab.tahlil.local

---

## Query Specific Record

dig @127.0.0.1 vm-infra-core.tahlil.local

---

## Query MX

dig @127.0.0.1 tahlil.local MX

---

## Query NS

dig @127.0.0.1 tahlil.local NS

---

## Reverse Lookup

dig -x 192.168.31.136

---

## Test with nslookup

nslookup gitlab.tahlil.local 127.0.0.1

---

## Verify Listening Port

ss -lun | grep :53

or

docker ps

---

## Common Problems

### Zone not loading

Check

named.conf.local

db.tahlil.local

Syntax

named-checkzone

---

### Port 53 already used

sudo ss -lunp | grep :53

---

### Permission denied

Verify mounted directory

./dns/config

---

### Container restarts continuously

docker logs dns-server-v01

---

### Client cannot resolve

Check

/etc/resolv.conf

DNS Server IP

Firewall

Port 53
