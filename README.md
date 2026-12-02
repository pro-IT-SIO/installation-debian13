# 🐧 Installer et configurer Debian 13 dans une VM

> Pas-à-pas complet, capture par capture : 26 étapes, chaque choix expliqué.

![BTS SIO](https://img.shields.io/badge/BTS%20SIO-SISR-15131f) ![Debian](https://img.shields.io/badge/Debian-13.7%20Trixie-d9261f) ![LVM](https://img.shields.io/badge/Disque-LVM-ffc933)

📄 **Fiche complète (PDF)** : [`docs/atelier-installation-debian13.pdf`](docs/atelier-installation-debian13.pdf)
⬅️ **Atelier précédent** : [vm-debian13](https://github.com/pro-IT-SIO/vm-debian13) (création de la VM)

## 🎯 Objectif
Installer Debian 13 avec l'installateur graphique dans la VM créée à l'atelier précédent, en configurant langue, nom de machine, comptes, partitionnement **LVM**, miroir de paquets, bureau **GNOME** et démarrage **GRUB**.

## 🛠️ Environnement
| | |
|---|---|
| Système | Debian 13.7 « Trixie », 64 bits, ISO DVD officielle |
| Machine | VM VMware Workstation · 4 cœurs, 4 Go RAM, disque 100 Go, NAT |
| Contexte | TP BTS SIO SISR, H3 Hitema, décembre 2026 |
| Compétences | 5.2 Déployer un service · 6.1 Mettre en place son environnement d'apprentissage |

## 🧭 Les 26 étapes en 6 temps
| Temps | Étapes | Choix principaux |
|---|---|---|
| 1. Lancer l'installation | 1 – 4 | Graphical install · Français · France · AZERTY |
| 2. Nommer la machine | 5 – 6 | Hostname `debian`, pas de domaine |
| 3. Créer les comptes | 7 – 10 | `root` + compte `user`, mots de passe robustes |
| 4. Partitionner le disque | 11 – 16 | Assisté LVM, tout dans une partition, groupe `debian-vg` |
| 5. Paquets et logiciels | 17 – 22 | Miroir `deb.debian.org`, pas de popularity-contest, GNOME + utilitaires |
| 6. Démarrer et terminer | 23 – 26 | GRUB sur `/dev/sda`, redémarrage, connexion `user` |

## 📋 Fiche technique
| | |
|---|---|
| Langue | Français · France · clavier AZERTY |
| Machine | `debian`, sans domaine |
| Comptes | `root` et `user` |
| Disque | `sda` 100 Go, LVM `debian-vg` : root (ext4) + swap_1 |
| Paquets | miroir `deb.debian.org` |
| Logiciels | bureau GNOME, utilitaires usuels |
| Démarrage | GRUB sur `/dev/sda` (BIOS) |

## 💡 À retenir
- `root` a tous les droits : il sert seulement à administrer, on travaille avec un compte normal.
- LVM permet d'agrandir les volumes ou d'ajouter un disque plus tard.
- Le miroir réseau donne accès aux paquets les plus récents.
- GRUB lance le système au démarrage.

## ➡️ Suite
Mettre le système à jour, installer le serveur SSH, puis prendre un instantané (snapshot) de la VM.

## 👥 Équipe
| Membre | GitHub |
|---|---|
| Anis Marzouk | [@Anismk077](https://github.com/Anismk077) |
| Lugane Luciathe | [@Lugane14](https://github.com/Lugane14) |

---
Projet de l'organisation [pro-IT-SIO](https://github.com/pro-IT-SIO) · BTS SIO 2026-2027
