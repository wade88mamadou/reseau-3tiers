# Architecture 3-tiers sur VirtualBox

## Description
Déploiement d'une architecture réseau 3-tiers virtualisée sur Oracle VirtualBox — Ubuntu 20.04 LTS.

## Architecture
```
Internet (NAT)
      |
   VM1 — Passerelle/Firewall (iptables)
   |                    |
  DMZ                  LAN
192.168.100.0/24    192.168.10.0/24
   |                    |
VM2 — Web           VM3 — BDD
Nginx+Node.js        MySQL
```

## VMs
| VM | Rôle | IP | Stack |
|---|---|---|---|
| VM1 | Passerelle | 192.168.100.1 / 192.168.10.1 | Ubuntu 20.04 + iptables |
| VM2 | Serveur Web | 192.168.100.10 | Ubuntu 20.04 + Nginx + Node.js 18 + PM2 |
| VM3 | Base de données | 192.168.10.10 | Ubuntu 20.04 + MySQL |

## Règles de sécurité
- Internet vers Web (port 80) : AUTORISÉ
- Internet vers BDD (port 3306) : BLOQUÉ
- Web vers BDD (port 3306) : AUTORISÉ
- VM3 vers Internet : BLOQUÉ (isolée par sécurité)

## Application déployée
nodejs-ex : https://github.com/sclorg/nodejs-ex
