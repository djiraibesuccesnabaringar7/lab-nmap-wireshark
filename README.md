# lab-nmap-wireshark

Analyse comparative d’un scan TCP et de la capture réseau associée en laboratoire local isolé, avec vérification défensive (pare-feu et re-test).

## Cadre éthique et périmètre

- **Usage strictement pédagogique** : tous les tests sont exécutés exclusivement sur un réseau privé hôte-uniquement (VirtualBox) contrôlé par l’auteur.
- **Aucune cible externe** : aucun scan ou capture n’est réalisé sur des domaines, adresses IP publiques ou systèmes tiers sans autorisation écrite.
- **Confidentialité** : aucun mot de passe, jeton, identifiant ou donnée personnelle n’est publié dans ce dépôt.

## Topologie du laboratoire

| Rôle | Système | Adresse IP (réseau privé) | Fonction |
|---|---|---|---|
| Machine d’analyse | Kali Linux (VM) | `192.168.56.101` | Diagnostic réseau, scan TCP, capture |
| Machine cible | Windows (VM / hôte de labo) | `192.168.56.1` | Cible de test, règles pare-feu |

## Commandes et filtres utilisés

### Vérification de connectivité et sockets

```bash
ping -c 4 192.168.56.1
ss -tuln
nmap -sS -sV -Pn -oN resultats_nmap.txt 192.168.56.1
```
## Lab TryHackMe — Nmap (`furthernmap`)

- **Cible :** `10.113.167.205` (depuis l'AttackBox `10.113.148.55`, MAC `06:FF:FD:93:B6:3F`)
- **Ports ouverts (scan TCP SYN) :** `21/tcp` (ftp), `53/tcp` (domain), `80/tcp` (http), `135/tcp` (msrpc), `3389/tcp` (ms-wbt-server)
- **Scan Xmas (référence) :** `999 open|filtered tcp ports (no-response)` sur `1-999`
- **Script `ftp-anon` :** connexion anonyme autorisée (`FTP code 230`, listage en `TIMEOUT`)
- **Statut :** salle complétée à 100 %
- **Preuves archivées :**
  - `nmap_t14_outputs.txt`
  - `Capture d'écran 2026-12-21 111305.png`

![Validation TryHackMe Nmap](Capture%20d'%C3%A9cran%202026-12-21%20111305.png)
