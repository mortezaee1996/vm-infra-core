# NTP (Chrony) Troubleshooting Guide

This guide provides common commands and troubleshooting steps for the NTP service running in Docker.

---

# Check Container Status

```bash
docker ps
docker compose ps
```

---

# Verify the NTP Container

```bash
docker ps | grep ntp
```

---

# View Container Logs

```bash
docker logs ntp
```

Last 100 lines:

```bash
docker logs --tail 100 ntp
```

Live logs:

```bash
docker logs -f ntp
```

---

# Enter the Container

```bash
docker exec -it ntp bash
```

---

# Check Chrony Service

```bash
chronyc tracking
```

---

# Check Synchronization Sources

```bash
chronyc sources
```

Verbose output:

```bash
chronyc sources -v
```

---

# Display Tracking Information

```bash
chronyc tracking
```

Example output:

```
Reference ID
Leap status
Stratum
System time
Last offset
RMS offset
Frequency
Root delay
Root dispersion
```

---

# Check NTP Clients

```bash
chronyc clients
```

---

# Check NTP Activity

```bash
chronyc activity
```

---

# Show Current Time

```bash
date
```

UTC:

```bash
date -u
```

---

# Verify NTP Port

```bash
ss -lun | grep 123
```

or

```bash
netstat -lun | grep 123
```

---

# Test NTP Server from Another Machine

```bash
ntpdig <server-ip>
```

Example:

```bash
ntpdig 192.168.31.136
```

---

# Check Reachability

```bash
ping <server-ip>
```

---

# Restart the Container

```bash
docker restart ntp
```

---

# Restart the Entire Stack

```bash
docker compose restart ntp
```

---

# Verify Configuration

```bash
cat /etc/chrony/chrony.conf
```

or

```bash
cat /etc/chrony.conf
```

(depending on the image)

---

# Common Problems

## No Synchronization Sources

Check:

```bash
chronyc sources
```

Possible causes:

- No Internet connectivity
- DNS resolution failure
- Firewall blocking UDP/123
- Incorrect server configuration

---

## ntpdig Reports "no eligible servers"

Possible causes:

- UDP port 123 is blocked
- Chrony is not running
- NTP server is unreachable
- Firewall rules

Verify:

```bash
docker logs ntp
```

---

## Port 123 Not Listening

Check:

```bash
ss -lun | grep 123
```

Restart the container if necessary:

```bash
docker restart ntp
```

---

## DNS Resolution Issues

Test:

```bash
nslookup pool.ntp.org
```

or

```bash
dig pool.ntp.org
```

---

## Verify Firewall

Ubuntu:

```bash
sudo ufw status
```

iptables:

```bash
sudo iptables -L -n
```

---

# Docker Health

```bash
docker inspect ntp
```

---

# Resource Usage

```bash
docker stats ntp
```

---

# Useful Commands

Current time:

```bash
date
```

Timezone:

```bash
timedatectl
```

Container logs:

```bash
docker logs ntp
```

Restart service:

```bash
docker restart ntp
```

---

# Testing from a Remote Client

The most important validation is to verify that another machine can synchronize with the NTP server.

## Query the NTP Server

```bash
ntpdate -q <NTP_SERVER_IP>
```

Example:

```bash
ntpdate -q 192.168.31.136
```

Expected output:

```
2026-07-18 13:39:17 (+0330) +0.007073 +/- 0.000239 192.168.31.136 s4 no-leap
```

A successful response indicates that:

- The NTP server is reachable.
- UDP port 123 is accessible.
- The server is responding correctly.
- Time synchronization is working.

---

## Using ntpdig

```bash
ntpdig <NTP_SERVER_IP>
```

Example:

```bash
ntpdig 192.168.31.136
```

---

## Verify UDP Port

```bash
nc -zvu 192.168.31.136 123
```

---

## Sync the Client Clock

> **Warning:** This command updates the client's system time.

```bash
sudo ntpdate 192.168.31.136
```

---

## Verify Current Time

```bash
date
```

or

```bash
timedatectl
```
