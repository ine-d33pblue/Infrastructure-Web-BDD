# Sécurisation d'une Infrastructure Web & Base de Données

## À propos

Projet réalisé en 2e année à l'EFREI dans le cadre du cours de cybersécurisation des infrastructures. L'idée était de construire from scratch une infrastructure web complète et de la sécuriser comme on le ferait en entreprise : segmentation réseau, haute disponibilité, isolation de la base de données.

## Ce qu'on a construit

Une architecture multi-zones avec 4 segments réseau distincts :

| Zone | Rôle |
|------|------|
| DMZ | Point d'entrée – HAProxy load balancer |
| FRONTEND | Serveurs web Apache |
| DATA | Base de données MySQL isolée |
| ADMIN | Bastion SSH |

## Notre approche – Défense en profondeur

On a appliqué une stratégie en 3 couches :

- **Réseau** : pfSense en point central, VLANs séparés, deny by default
- **Système** : hardening AlmaLinux, SSH sécurisé, services inutiles désactivés
- **Applicatif** : permissions MySQL minimales, journalisation active

## Modélisation des menaces

On a utilisé la méthode **STRIDE** pour identifier et prioriser les risques avant de déployer les contre-mesures.

## Outils utilisés

- **pfSense** – firewall et segmentation réseau
- **HAProxy + Keepalived** – haute disponibilité
- **AlmaLinux** – serveurs web et BDD
- **VMware** – virtualisation

## Auteures

**EDEL Sherine, ABDELBASSET Syrine, FASSI Lina, DJADAOUADJI Mounia** – B2CS1 – EFREI Paris
