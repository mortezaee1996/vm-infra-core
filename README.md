# VM Infrastructure Core

Infrastructure as Code repository for deploying core platform services using Docker Compose.

This repository contains the configuration files required to build the internal infrastructure stack, including DNS, NTP, GitLab, and JFrog Artifactory services.

---

## Architecture Overview

The infrastructure consists of the following components:

| Service | Description | Purpose |
|---|---|---|
| DNS | BIND9 | Internal DNS resolution |
| NTP | Chrony | Time synchronization |
| GitLab | GitLab Omnibus | Source code management and CI/CD platform |
| JFrog Artifactory | Artifact Repository | Package and artifact management |

---

## Directory Structure
