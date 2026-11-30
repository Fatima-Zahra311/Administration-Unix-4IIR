# TP2-Administration-Unix-GRUB2
# TP 2 : Configuration du Boot Loader GRUB2

**Module :** Administration Unix, 4IIR, EMSI  
**Professeur :** M.Noreddine Abghour  
**Étudiante :** Fatima-Zahra Mahraja  
**Année :** 2026/2027  
**Environnement :** Red Hat Enterprise Linux 9 (VMware Workstation), noyau 5.14.0-687.5.3.el9_8.x86_64

---

## 1. Objectif du TP

L'objectif de ce TP est de comprendre le fonctionnement du gestionnaire de démarrage GRUB2 sous Red Hat Enterprise Linux 9 et d'apprendre à configurer ses principaux paramètres.

Ce travail pratique permet de :

- Identifier le mode de démarrage du système (BIOS ou UEFI).
- Explorer les fichiers et les répertoires liés à GRUB2.
- Examiner les paramètres de configuration du démarrage.
- Sauvegarder et modifier les fichiers de configuration.
- Ajouter des entrées personnalisées au menu GRUB2.
- Régénérer la configuration de GRUB2.
- Réinitialiser le mot de passe root à partir du mode de récupération.
- Protéger l'accès à l'édition du menu GRUB2 par un mot de passe.

## 2. Structure du repository

Le repository est organisé de la manière suivante :

```text
TP2-Administration-Unix-GRUB2/
│
├── captures/
│   ├── Q2_Mode_Demarrage.png
│   ├── Q3_Contenu_Boot.png
│   ├── Q4_Versions_Kernel.png
│   ├── Q1_Configuration_Default_Grub.png
│   ├── Q2_Scripts_Grub_D.png
│   ├── Q1_Sauvegarde_Configuration.png
│   ├── Q2_Modification_Timeout.png
│   ├── Q3_Modification_Grub_Default.png
│   ├── Q4_Entrees_Personnalisees.png
│   ├── Q5_Regeneration_Configuration_GRUB.png
│   ├── Q6_Menu_GRUB_Au_Demarrage.png
│   ├── Q2_Acces_Chroot.png
│   ├── Q3_Reinitialisation_Mot_De_Passe.png
│   ├── Q4_Autorelabel.png
│   ├── Q1_Configuration_Mot_De_Passe_GRUB.png
│   ├── Q2_Regeneration_GRUB_Securise.png
│   ├── Q3_Test_Protection_GRUB.png
│   └── Q4_Suppression_Protection_GRUB.png
│
├── configs/
│   ├── grub.avant
│   ├── grub.apres
│   ├── 40_custom.avant
│   ├── 40_custom.apres
│   ├── grub.cfg.avant
│   └── grub.cfg.apres
│
├── sorties/
│   ├── 01-uname.txt
│   ├── 02-kernels.txt
│   ├── 03-ls-boot.txt
│   ├── 04-grub-d.txt
│   ├── 05-menuentries.txt
│   ├── diff-grub.txt
│   └── diff-40-custom.txt
│
└── README.md
```

Le dossier `captures/` contient les preuves visuelles des différentes manipulations.

Le dossier `configs/` contient les fichiers de configuration sauvegardés avant et après les modifications.

Le dossier `sorties/` contient les résultats des commandes exécutées pendant le TP.

---

## 3. Partie 1 : Découverte de GRUB2

### 3.1. Rôle de GRUB2

GRUB2 (GRand Unified Bootloader version 2) est un gestionnaire de démarrage qui permet de charger le noyau Linux et de lancer le système d'exploitation.

Il intervient après le firmware BIOS ou UEFI et permet notamment de choisir le système ou le noyau à démarrer.

### 3.2. Identification du mode de démarrage

Commande utilisée :

```bash
[ -d /sys/firmware/efi ] && echo "Mode UEFI" || echo "Mode BIOS (Legacy)"
```

**Résultat obtenu :**

```text
Mode UEFI
```

Le système utilise donc le mode de démarrage UEFI.

![Identification du mode de démarrage](captures/Q2_Mode_Demarrage.png)

### 3.3. Exploration des répertoires de démarrage

Commandes utilisées :

```bash
ls -l /boot
ls -l /boot/grub2
```

Le répertoire `/boot` contient notamment :

- Les fichiers du noyau Linux (`vmlinuz`).
- Les images initramfs.
- Les fichiers nécessaires au démarrage du système.
- Le répertoire `loader/entries` contenant les entrées BLS.

Le répertoire `/boot/grub2` contient les fichiers de configuration de GRUB2, notamment `grub.cfg` et `grubenv`.

Sous RHEL 9, la configuration principale générée est `/boot/grub2/grub.cfg`. Le fichier situé dans `/boot/efi/EFI/redhat/grub.cfg` sert de relais vers cette configuration.

![Contenu de boot](captures/Q3_Contenu_Boot.png)

### 3.4. Vérification de la version du noyau

Commandes utilisées :

```bash
uname -r
rpm -q kernel-core
```

**Résultats obtenus :**

```text
5.14.0-687.5.3.el9_8.x86_64
kernel-core-5.14.0-687.5.3.el9_8.x86_64
```

Les deux commandes confirment la version du noyau utilisée et le paquet kernel-core installé.

![Version du noyau](captures/Q4_Versions_Kernel.png)

---

## 4. Partie 2 : Analyse de la configuration de GRUB2

### 4.1. Consultation du fichier /etc/default/grub

Commande utilisée :

```bash
cat /etc/default/grub
```

Ce fichier contient les principaux paramètres de configuration du démarrage.

Quelques paramètres importants :

| Paramètre | Rôle |
|---|---|
| GRUB_TIMEOUT | Durée d'attente avant le démarrage automatique. |
| GRUB_DEFAULT | Entrée sélectionnée par défaut dans le menu. |
| GRUB_DISABLE_SUBMENU | Contrôle l'affichage des sous-menus. |
| GRUB_TERMINAL_OUTPUT | Définit le terminal utilisé par GRUB. |
| GRUB_CMDLINE_LINUX | Paramètres transmis au noyau Linux. |
| GRUB_DISABLE_RECOVERY | Contrôle les entrées de récupération. |
| GRUB_ENABLE_BLSCFG | Active l'utilisation de Boot Loader Specification (BLS). |

![Configuration initiale de GRUB](captures/Q1_Configuration_Default_Grub.png)

### 4.2. Exploration du répertoire /etc/grub.d

Commande utilisée :

```bash
ls -l /etc/grub.d/
```

Ce répertoire contient des scripts exécutés lors de la génération de la configuration GRUB2.

| Script | Description |
|---|---|
| 00_header | Génère les informations générales de GRUB. |
| 01_users | Gère les utilisateurs et les paramètres d'accès. |
| 10_linux | Génère les entrées liées au noyau Linux. |
| 30_uefi-firmware | Ajoute l'entrée permettant d'accéder aux paramètres UEFI. |
| 40_custom | Permet d'ajouter des entrées personnalisées. |
| 41_custom | Permet de gérer des entrées personnalisées supplémentaires. |

![Scripts du répertoire grub.d](captures/Q2_Scripts_Grub_D.png)

---

## 5. Partie 3 : Sauvegarde et modification de la configuration GRUB2

### 5.1. Sauvegarde des fichiers de configuration

Avant toute modification, les fichiers suivants ont été sauvegardés :

```bash
sudo cp -p /etc/default/grub /root/grub.default.bak
sudo cp -p /etc/grub.d/40_custom /root/40_custom.bak
sudo cp -p /boot/grub2/grub.cfg /root/grub.cfg.bak
```

Ces sauvegardes permettent de conserver les configurations initiales et de comparer les changements effectués.

![Sauvegarde des fichiers](captures/Q1_Sauvegarde_Configuration.png)

### 5.2. Modification du fichier /etc/default/grub

Les paramètres suivants ont été modifiés :

```bash
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
GRUB_DEFAULT=0
```

Explication :

- `GRUB_TIMEOUT=10` : définit un délai de 10 secondes avant le démarrage automatique.
- `GRUB_TIMEOUT_STYLE=menu` : permet d'afficher le menu GRUB pendant le démarrage.
- `GRUB_DEFAULT=0` : sélectionne la première entrée comme entrée par défaut.

**Remarque concernant GRUB_DEFAULT :**

Le TP demandait initialement la valeur `1` pour sélectionner la deuxième entrée. Cependant, dans l'environnement utilisé, cette valeur sélectionnait l'entrée de récupération (rescue). Pour conserver le démarrage normal de Red Hat, la valeur finale a donc été réglée sur `0`.

![Modification du timeout](captures/Q2_Modification_Timeout.png)

![Modification de GRUB_DEFAULT](captures/Q3_Modification_Grub_Default.png)

### 5.3. Ajout des entrées personnalisées

Le fichier `/etc/grub.d/40_custom` a été modifié pour ajouter deux entrées personnalisées au menu GRUB2.

Code ajouté :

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

Description :

- **Redemarrer** : permet de redémarrer le système.
- **Arreter le systeme** : permet d'arrêter le système.

![Ajout des entrées personnalisées](captures/Q4_Entrees_Personnalisees.png)

### 5.4. Régénération de la configuration GRUB2

Après les modifications, la configuration a été régénérée avec la commande :

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Cette commande génère un nouveau fichier `grub.cfg` à partir des paramètres de `/etc/default/grub` et des scripts présents dans `/etc/grub.d/`.

![Régénération de GRUB](captures/Q5_Regeneration_Configuration_GRUB.png)

### 5.5. Vérification du menu GRUB2

Après le redémarrage, le menu GRUB2 a été vérifié.

Les entrées personnalisées `Redemarrer` et `Arreter le systeme` sont présentes dans le menu.

![Menu GRUB au démarrage](captures/Q6_Menu_GRUB_Au_Demarrage.png)

### 5.6. Comparaison des fichiers avant et après modification

Les fichiers suivants ont été comparés :

- `grub.avant` et `grub.apres`.
- `40_custom.avant` et `40_custom.apres`.

Commandes utilisées :

```bash
diff -u configs/grub.avant configs/grub.apres
diff -u configs/40_custom.avant configs/40_custom.apres
```

Les différences observées montrent notamment :

- Le passage de `GRUB_TIMEOUT=5` à `GRUB_TIMEOUT=10`.
- Le passage de `GRUB_DEFAULT=saved` à `GRUB_DEFAULT=0`.
- L'ajout de `GRUB_TIMEOUT_STYLE=menu`.
- L'ajout des deux entrées personnalisées dans `40_custom`.

Les résultats détaillés sont enregistrés dans le dossier `sorties/`.

---

## 6. Partie 4 : Réinitialisation du mot de passe root

Cette partie consiste à réinitialiser le mot de passe du compte root à partir du mode de récupération GRUB2.

### 6.1. Accès au mode de modification de GRUB

Au démarrage, le menu GRUB2 a été affiché.

La touche `e` a été utilisée pour modifier temporairement les paramètres de démarrage.

Le paramètre suivant a été ajouté à la ligne du noyau :

```text
rd.break
```

Ensuite, le démarrage a été lancé avec `Ctrl + X`.

### 6.2. Accès à l'environnement chroot

Les commandes suivantes ont été exécutées :

```bash
mount -o remount,rw /sysroot
chroot /sysroot
```

Explication :

- `mount -o remount,rw /sysroot` : remonte le système de fichiers en mode lecture et écriture.
- `chroot /sysroot` : permet d'accéder à l'environnement du système installé.

![Accès à l'environnement chroot](captures/Q2_Acces_Chroot.png)

### 6.3. Réinitialisation du mot de passe root

La commande suivante a été utilisée :

```bash
passwd
```

Un nouveau mot de passe a été défini.

Le système a confirmé la modification avec le message :

```text
passwd: all authentication tokens updated successfully.
```

![Réinitialisation du mot de passe](captures/Q3_Reinitialisation_Mot_De_Passe.png)

### 6.4. Application du réétiquetage SELinux

La commande suivante a été exécutée :

```bash
touch /.autorelabel
```

Ce fichier demande à SELinux de réappliquer les étiquettes de sécurité au prochain démarrage.

Vérification :

```bash
ls -l /.autorelabel
```

![Création du fichier autorelabel](captures/Q4_Autorelabel.png)

Enfin, les commandes `exit` ont été exécutées deux fois afin de quitter l'environnement chroot et de poursuivre le redémarrage du système.

---

## 7. Partie 5 : Protection de GRUB2 par mot de passe

Cette partie consiste à protéger l'accès à la modification des entrées GRUB2.

### 7.1. Configuration du mot de passe GRUB2

La commande suivante a été exécutée avec les privilèges root :

```bash
sudo -i
grub2-setpassword
```

Cette commande permet de définir un mot de passe pour protéger l'édition des entrées du menu GRUB2.

Le fichier suivant est créé :

```text
/boot/grub2/user.cfg
```

Ce fichier contient les informations de protection sous forme sécurisée. Le mot de passe et son empreinte ne sont pas affichés dans ce rapport.

![Configuration du mot de passe GRUB](captures/Q1_Configuration_Mot_De_Passe_GRUB.png)

### 7.2. Régénération de la configuration sécurisée

La configuration GRUB2 a été régénérée :

```bash
grub2-mkconfig -o /boot/grub2/grub.cfg
```

Cette étape permet de prendre en compte la configuration de protection.

![Régénération de GRUB sécurisé](captures/Q2_Regeneration_GRUB_Securise.png)

### 7.3. Vérification de la protection

Après le redémarrage, une tentative d'accès à l'édition d'une entrée GRUB2 a été effectuée avec la touche `e`.

L'authentification a ensuite permis d'accéder à l'éditeur de configuration.

![Test de la protection GRUB](captures/Q3_Test_Protection_GRUB.png)

### 7.4. Suppression de la protection

Pour supprimer la protection, la commande suivante a été exécutée en tant que root :

```bash
rm /boot/grub2/user.cfg
```

La suppression a été vérifiée avec :

```bash
ls -l /boot/grub2/user.cfg
```

Le système a indiqué que le fichier n'existait plus.

La protection configurée par ce fichier a donc été supprimée.

![Suppression de la protection GRUB](captures/Q4_Suppression_Protection_GRUB.png)

---

## 8. Difficultés rencontrées

Pendant la réalisation du TP, plusieurs difficultés ont été rencontrées :

- **Affichage du menu GRUB :** le menu était parfois masqué au démarrage. Il a fallu intervenir pour afficher le menu et accéder aux entrées.
- **Paramètre GRUB_DEFAULT :** la valeur `1` sélectionnait l'entrée de récupération au lieu du démarrage normal. La valeur finale a donc été réglée sur `0`.
- **Permissions :** certaines commandes nécessitaient les privilèges administrateur. L'utilisation de `sudo` a permis d'accéder aux fichiers protégés.
- **Authentification GRUB :** une première tentative d'authentification n'a pas fonctionné. Après avoir reconfiguré le mot de passe, l'accès à l'éditeur a été vérifié.

Ces difficultés ont permis de mieux comprendre la configuration et le fonctionnement de GRUB2 sous Red Hat Enterprise Linux 9.

---

## 9. Conclusion

Ce TP m'a permis de découvrir et de manipuler le gestionnaire de démarrage GRUB2 sous Red Hat Enterprise Linux 9.

J'ai appris à explorer les fichiers de démarrage, à modifier les paramètres de configuration, à ajouter des entrées personnalisées et à régénérer la configuration GRUB2.

J'ai également réalisé la réinitialisation du mot de passe root à partir du mode de récupération et la protection de GRUB2 par mot de passe.

Ce travail pratique m'a permis de mieux comprendre l'importance de GRUB2 dans le processus de démarrage Linux ainsi que les mécanismes de configuration et de sécurité du système.
