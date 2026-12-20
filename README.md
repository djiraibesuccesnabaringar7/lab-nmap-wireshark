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

