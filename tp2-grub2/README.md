# TP 2 : Configuration du Boot Loader GRUB2

| | |
|---|---|
| **Module** | Administration Unix, 4IIR, EMSI |
| **Professeur** | M. Noreddine Abghour |
| **Étudiante** | Fatima-Zahra Mahraja |
| **Année** | 2026/2027 |
| **Environnement** | Red Hat Enterprise Linux 9 (VMware Workstation), noyau `5.14.0-687.5.3.el9_8.x86_64` |

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Structure du repository](#2-structure-du-repository)
3. [Partie 1 : Découverte de GRUB2](#3-partie-1--découverte-de-grub2)
4. [Partie 2 : Analyse de la configuration](#4-partie-2--analyse-de-la-configuration-de-grub2)
5. [Partie 3 : Sauvegarde et modification](#5-partie-3--sauvegarde-et-modification-de-la-configuration)
6. [Partie 4 : Réinitialisation du mot de passe root](#6-partie-4--réinitialisation-du-mot-de-passe-root)
7. [Partie 5 : Protection de GRUB2 par mot de passe](#7-partie-5--protection-de-grub2-par-mot-de-passe)
8. [Difficultés rencontrées](#8-difficultés-rencontrées)
9. [Conclusion](#9-conclusion)

---

## 1. Objectif du TP

L'objectif de ce TP est de comprendre le fonctionnement du gestionnaire de démarrage GRUB2 sous Red Hat Enterprise Linux 9 et d'apprendre à configurer ses principaux paramètres.

- Identifier le mode de démarrage du système (BIOS ou UEFI).
- Explorer les fichiers et les répertoires liés à GRUB2.
- Examiner les paramètres de configuration du démarrage.
- Sauvegarder et modifier les fichiers de configuration.
- Ajouter des entrées personnalisées au menu GRUB2.
- Régénérer la configuration de GRUB2.
- Réinitialiser le mot de passe root à partir du mode de récupération.
- Protéger l'accès à l'édition du menu GRUB2 par un mot de passe.

---

## 2. Structure du repository

```text
TP2-Administration-Unix-GRUB2/
├── captures/
│   ├── Partie1-Decouverte/
│   ├── Partie2-Analyse/
│   ├── Partie3-Modification/
│   ├── Partie4-Reset-Root/
│   └── Partie5-Securite-GRUB/
├── configs/    (fichiers avant / après modification)
├── sorties/    (résultats des commandes)
└── README.md
```

---

## 3. Partie 1 : Découverte de GRUB2

### Question 1 : Rôle de GRUB2

GRUB2 (GRand Unified Bootloader version 2) est un gestionnaire de démarrage qui charge le noyau Linux et lance le système d'exploitation. Il intervient après le firmware BIOS ou UEFI et permet de choisir le système ou le noyau à démarrer.

### Question 2 : Identification du mode de démarrage

```bash
[ -d /sys/firmware/efi ] && echo "Mode UEFI" || echo "Mode BIOS (Legacy)"
```

Résultat : `Mode UEFI`. Le système utilise donc le mode de démarrage UEFI.

![Q2 - Mode de démarrage](captures/Partie1-Decouverte/Q2_Mode_Demarrage.png)

### Question 3 : Exploration des répertoires de démarrage

```bash
ls -l /boot
ls -l /boot/grub2
```

`/boot` contient les noyaux (`vmlinuz`), les images initramfs et le répertoire `loader/entries` (entrées BLS). `/boot/grub2` contient `grub.cfg` et `grubenv`. Sous RHEL 9, la configuration principale est `/boot/grub2/grub.cfg`, et `/boot/efi/EFI/redhat/grub.cfg` sert de relais vers celle-ci.

![Q3 - Contenu de /boot](captures/Partie1-Decouverte/Q3_Contenu_Boot.png)

### Question 4 : Version du noyau

```bash
uname -r
rpm -q kernel-core
```

```text
5.14.0-687.5.3.el9_8.x86_64
kernel-core-5.14.0-687.5.3.el9_8.x86_64
```

![Q4 - Version du noyau](captures/Partie1-Decouverte/Q4_Versions_Kernel.png)

---

## 4. Partie 2 : Analyse de la configuration de GRUB2

### Question 1 : Fichier `/etc/default/grub`

```bash
cat /etc/default/grub
```

| Paramètre | Rôle |
|---|---|
| `GRUB_TIMEOUT` | Durée d'attente avant le démarrage automatique. |
| `GRUB_DEFAULT` | Entrée sélectionnée par défaut dans le menu. |
| `GRUB_DISABLE_SUBMENU` | Contrôle l'affichage des sous-menus. |
| `GRUB_TERMINAL_OUTPUT` | Terminal utilisé par GRUB. |
| `GRUB_CMDLINE_LINUX` | Paramètres transmis au noyau Linux. |
| `GRUB_DISABLE_RECOVERY` | Contrôle les entrées de récupération. |
| `GRUB_ENABLE_BLSCFG` | Active la Boot Loader Specification (BLS). |

![Q1 - Configuration initiale de GRUB](captures/Partie2-Analyse/Q1_Configuration_Default_Grub.png)

### Question 2 : Répertoire `/etc/grub.d`

```bash
ls -l /etc/grub.d/
```

| Script | Description |
|---|---|
| `00_header` | Informations générales de GRUB. |
| `01_users` | Utilisateurs et paramètres d'accès. |
| `10_linux` | Entrées liées au noyau Linux. |
| `30_uefi-firmware` | Entrée d'accès aux paramètres UEFI. |
| `40_custom` | Entrées personnalisées. |
| `41_custom` | Entrées personnalisées supplémentaires. |

![Q2 - Scripts de grub.d](captures/Partie2-Analyse/Q2_Scripts_Grub_D.png)

---

## 5. Partie 3 : Sauvegarde et modification de la configuration

### Question 1 : Sauvegarde des fichiers

```bash
sudo cp -p /etc/default/grub /root/grub.default.bak
sudo cp -p /etc/grub.d/40_custom /root/40_custom.bak
sudo cp -p /boot/grub2/grub.cfg /root/grub.cfg.bak
```

![Q1 - Sauvegarde des fichiers](captures/Partie3-Modification/Q1_Sauvegarde_Configuration.png)

### Question 2 : Modification du délai (timeout)

Dans `/etc/default/grub` :

```bash
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
```

- `GRUB_TIMEOUT=10` : 10 secondes avant le démarrage automatique.
- `GRUB_TIMEOUT_STYLE=menu` : affiche le menu GRUB au démarrage.

![Q2 - Modification du timeout](captures/Partie3-Modification/Q2_Modification_Timeout.png)

### Question 3 : Modification de `GRUB_DEFAULT`

```bash
GRUB_DEFAULT=0
```

> Le TP demandait la valeur `1` (deuxième entrée). Dans cet environnement, elle sélectionnait l'entrée de récupération (rescue). La valeur finale a donc été réglée sur `0` pour conserver le démarrage normal de Red Hat.

![Q3 - Modification de GRUB_DEFAULT](captures/Partie3-Modification/Q3_Modification_Grub_Default.png)

### Question 4 : Entrées personnalisées

Ajout dans `/etc/grub.d/40_custom` :

```bash
menuentry "Redemarrer" {
    echo "Redemarrage du systeme..."
    reboot
}

menuentry "Arreter le systeme" {
    echo "Arret du systeme..."
    halt
}
```

![Q4 - Entrées personnalisées](captures/Partie3-Modification/Q4_Entrees_Personnalisees.png)

### Question 5 : Régénération de la configuration

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Génère un nouveau `grub.cfg` à partir de `/etc/default/grub` et des scripts de `/etc/grub.d/`.

![Q5 - Régénération de GRUB](captures/Partie3-Modification/Q5_Regeneration_Configuration_GRUB.png)

### Question 6 : Vérification du menu au démarrage

Après redémarrage, les entrées `Redemarrer` et `Arreter le systeme` sont présentes dans le menu GRUB2.

![Q6 - Menu GRUB au démarrage](captures/Partie3-Modification/Q6_Menu_GRUB_Au_Demarrage.png)

### Comparaison avant / après

```bash
diff -u configs/grub.avant configs/grub.apres
diff -u configs/40_custom.avant configs/40_custom.apres
```

- `GRUB_TIMEOUT=5` devient `GRUB_TIMEOUT=10`.
- `GRUB_DEFAULT=saved` devient `GRUB_DEFAULT=0`.
- Ajout de `GRUB_TIMEOUT_STYLE=menu`.
- Ajout des deux entrées personnalisées dans `40_custom`.

Résultats détaillés : `sorties/diff-grub.txt` et `sorties/diff-40-custom.txt`.

---

## 6. Partie 4 : Réinitialisation du mot de passe root

### Question 1 : Modification des paramètres de démarrage

Dans le menu GRUB2, la touche `e` permet de modifier temporairement l'entrée. Le paramètre suivant est ajouté à la fin de la ligne du noyau, puis le démarrage est lancé avec `Ctrl + X` :

```text
rd.break
```

### Question 2 : Accès à l'environnement chroot

```bash
mount -o remount,rw /sysroot
chroot /sysroot
```

- `mount -o remount,rw /sysroot` : remonte le système de fichiers en lecture/écriture.
- `chroot /sysroot` : donne accès au système installé.

![Q2 - Accès au chroot](captures/Partie4-Reset-Root/Q2_Acces_Chroot.png)

### Question 3 : Réinitialisation du mot de passe

```bash
passwd
```

```text
passwd: all authentication tokens updated successfully.
```

![Q3 - Réinitialisation du mot de passe](captures/Partie4-Reset-Root/Q3_Reinitialisation_Mot_De_Passe.png)

### Question 4 : Réétiquetage SELinux

```bash
touch /.autorelabel
ls -l /.autorelabel
```

SELinux réappliquera les étiquettes de sécurité au prochain démarrage. Deux `exit` successifs permettent ensuite de quitter le chroot et de poursuivre le démarrage.

![Q4 - Fichier autorelabel](captures/Partie4-Reset-Root/Q4_Autorelabel.png)

---

## 7. Partie 5 : Protection de GRUB2 par mot de passe

### Question 1 : Configuration du mot de passe GRUB2

```bash
sudo -i
grub2-setpassword
```

Crée le fichier `/boot/grub2/user.cfg`, qui ne contient qu'une empreinte du mot de passe (ni le mot de passe ni l'empreinte ne sont affichés dans ce rapport).

![Q1 - Mot de passe GRUB](captures/Partie5-Securite-GRUB/Q1_Configuration_Mot_De_Passe_GRUB.png)

### Question 2 : Régénération de la configuration sécurisée

```bash
grub2-mkconfig -o /boot/grub2/grub.cfg
```

![Q2 - Régénération sécurisée](captures/Partie5-Securite-GRUB/Q2_Regeneration_GRUB_Securise.png)

### Question 3 : Test de la protection

Après redémarrage, la touche `e` sur une entrée demande une authentification, qui permet ensuite d'accéder à l'éditeur.

![Q3 - Test de la protection](captures/Partie5-Securite-GRUB/Q3_Test_Protection_GRUB.png)

### Question 4 : Suppression de la protection

```bash
rm /boot/grub2/user.cfg
ls -l /boot/grub2/user.cfg
```

Le système indique que le fichier n'existe plus : la protection est supprimée.

![Q4 - Suppression de la protection](captures/Partie5-Securite-GRUB/Q4_Suppression_Protection_GRUB.png)

---

## 8. Difficultés rencontrées

- **Affichage du menu GRUB :** le menu était parfois masqué au démarrage ; il a fallu intervenir pour l'afficher.
- **Paramètre `GRUB_DEFAULT` :** la valeur `1` sélectionnait l'entrée de récupération ; la valeur finale est `0`.
- **Permissions :** certaines commandes nécessitaient `sudo`.
- **Authentification GRUB :** une première tentative a échoué ; après reconfiguration du mot de passe, l'accès à l'éditeur a été vérifié.

---

## 9. Conclusion

Ce TP m'a permis de manipuler GRUB2 sous Red Hat Enterprise Linux 9 : exploration des fichiers de démarrage, modification des paramètres, ajout d'entrées personnalisées et régénération de la configuration. J'ai aussi réinitialisé le mot de passe root depuis le mode de récupération et protégé GRUB2 par mot de passe, ce qui m'a permis de mieux comprendre son rôle dans le démarrage de Linux ainsi que ses mécanismes de sécurité.
