# AP FRUIT · Segmentation LAN et DMZ avec pfSense

Deux pare-feu pfSense en cascade pour isoler un réseau privé et publier un serveur web en DMZ.

## Contexte et objectif

Projet noté d’ateliers professionnels, réalisé en binôme (équipe Mangue) du 24 septembre au 8 octobre 2026 sur Proxmox : cinq machines virtuelles réparties entre le réseau de la salle, une DMZ et un LAN. Séparer les réseaux et publier des services en contrôlant leurs communications.

## Architecture

Cinq VM sous Proxmox : deux pare-feu, un serveur public Debian, un serveur privé et un client Windows 11. Le pare-feu externe publie uniquement HTTP. Le pare-feu interne filtre les échanges avec le LAN.

**Technologies pratiquées** · pfSense, Proxmox, DMZ, NAT, BIND, Windows 11.

## Réalisation

Dans le binôme Mangue, j’ai configuré le réseau virtuel, la traduction d’adresses et les règles par source et par port. Le serveur privé héberge BIND et un site Apache réservé au LAN.

## Tests et observations

Depuis Windows, les noms du site public et du site privé ont renvoyé leurs adresses respectives. Le site privé a été consulté depuis le LAN. Le test de filtrage a bloqué Reddit tout en laissant Wikipédia accessible.

## Difficulté rencontrée

Une erreur de routage provenait du raccordement de deux interfaces aux mauvais réseaux virtuels. J’ai vérifié les interfaces et réaffecté le poste au LAN et l’interface externe du pare-feu interne à la DMZ.

## Documentation disponible

Ce dépôt présente le travail réalisé en laboratoire. Les configurations originales et les images de machines ne sont pas fournies ici.

[Fiche du projet dans le portfolio](https://www.imraneboumaza.com/pages/realisations.html#ap-fruit)

### Visuels du compte rendu

- [Console du pfSense externe : WAN 172.31.4.96/21 et LAN 10.3.3.1/8](https://github.com/IB-sio/portfolio-imrane-boumaza/blob/3e0b2824f465e6f5d67f75ed7897381827659c01/assets/img/realisations/ap-fruit-console-pfext.webp)
- [Poste Windows : tests DNS et configuration IP de pcmangue](https://github.com/IB-sio/portfolio-imrane-boumaza/blob/3e0b2824f465e6f5d67f75ed7897381827659c01/assets/img/realisations/ap-fruit-tests-dns.webp)
- [Site privé affiché depuis le poste du LAN, avant la correction des accents](https://github.com/IB-sio/portfolio-imrane-boumaza/blob/3e0b2824f465e6f5d67f75ed7897381827659c01/assets/img/realisations/ap-fruit-site-prive.webp)
