# Infrastructure Cloud de Supervision Centralisée (Zabbix sur AWS)

## Description
Déploiement d'une solution de monitoring hybride (Linux & Windows) utilisant Zabbix conteneurisé sur AWS EC2.

## Architecture
- VPC: Zabbix-VPC (10.0.0.0/16)
- Serveur: Ubuntu 22.04 + Docker Compose
- Clients: Ubuntu & Windows Server 2022

## Comment utiliser
1. Lancer le docker-compose.yml
2. Configurer les agents sur les clients en utilisant les fichiers dans /configs