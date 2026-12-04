# QoS et files d'attente — priorité à la VoIP

Gestion de la congestion sur un lien WAN : classification, marquage DSCP, files d'attente (LLQ, CBWFQ) et prévention de la congestion (WRED), avec labs GNS3 et Packet Tracer.

## Contexte
Module Routage avancé et optimisation des performances réseaux, Master 2 SRT (ESP/UCAD), 2025-2026. Encadrante : Mme Polle.

## Ce qui a été fait
- **Théorie** : congestion et paramètres QoS (débit, délai, gigue, perte), modèles Best-Effort, IntServ et DiffServ, chaîne QoS Cisco et MQC (class-map, policy-map, service-policy).
- **Files d'attente** : FIFO, PQ, WFQ, CBWFQ et LLQ (CBWFQ avec file prioritaire stricte), comparaison des algorithmes.
- **Contrôle du débit** : policing (token bucket) et shaping.
- **Prévention de la congestion** : tail drop, RED, WRED, ECN.
- **Lab GNS3** : trois routeurs. Côté LAN, des PC génèrent de la VoIP, de la vidéo, du HTTP et du FTP ; ils traversent un lien WAN de 10 Mbit/s vers un site distant.
- **Labs Packet Tracer** : EtherChannel avec QoS VoIP, LLQ et CBWFQ (fichiers `.pkt`).

## Résultats
Avec la politique LLQ + WRED sur le lien WAN de 10 Mbit/s, la VoIP passe **sans aucune perte**, même quand un transfert FTP sature le lien.

![Lab QoS](captures/lab-01.png)

## Ce que j'en retiens
La QoS ne crée pas de bande passante : elle décide qui la reçoit en premier. La combinaison MQC + DSCP + LLQ + WRED est aujourd'hui la référence en entreprise.

## Contenu
- `docs/` : rapport (31 pages) et présentation.
- `labs/` : fichiers Packet Tracer.
- `captures/` : captures des labs.

## Co-auteurs
Ibrahima Fall, Mahamat Hamit Amir.

## Licence
Contenu rédactionnel — tous droits réservés.
