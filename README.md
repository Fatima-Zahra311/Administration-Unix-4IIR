# TP4 : Gestion des paquetages sous Linux

| | |
|---|---|
| **Module** | Administration Unix, 4IIR, EMSI |
| **Professeure** | M Noreddine Abghour |
| **Étudiante** | Fatima-Zahra Mahraja |
| **Année** | 2026/2027 |
| **Environnement** | Red Hat Enterprise Linux 9.8 (VMware Workstation), noyau `5.14.0-687.5.3.el9_8.x86_64` |

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Structure du repository](#2-structure-du-repository)
3. [Atelier 1 : Gestion des paquetages avec rpm](#3-atelier-1--gestion-des-paquetages-avec-rpm)
4. [Atelier 2 : Installation et gestion avec dnf](#4-atelier-2--installation-et-gestion-avec-dnf)
5. [Atelier 3 : Création d'un dépôt local](#5-atelier-3--création-dun-dépôt-local)
6. [Difficultés rencontrées](#6-difficultés-rencontrées)
7. [Conclusion](#7-conclusion)

---

## 1. Objectif du TP

Maîtriser la gestion des paquetages sous Linux :

- Interroger, installer, vérifier et supprimer des paquetages avec `rpm`.
- Gérer les paquetages, les groupes et les dépôts avec `dnf`.
- Créer un dépôt de logiciels local avec Apache et `createrepo`.

---

## 2. Structure du repository

```text
TP4-Administration-Unix-Paquetages/
├── captures/   (preuves visuelles de chaque question)
├── configs/    (fichiers de dépôts : mon_depot.repo, depot-externe.repo)
└── README.md
```

Préparation de l'espace de travail :

```bash
sudo -i
mkdir -p ~/TP4-paquetages/captures ~/TP4-paquetages/configs
cd ~/TP4-paquetages
```

---

## 3. Atelier 1 : Gestion des paquetages avec rpm

### Question 1 : Liste des paquetages installés

```bash
rpm -qa | head -15
rpm -qa | wc -l
```

`rpm -qa` liste tous les paquetages installés, et `wc -l` en donne le nombre.

![Q1 - Liste des paquetages](captures/A1-Q1_Liste_Paquetages.png)

### Question 2 : Le paquetage binutils

```bash
rpm -q binutils
rpm -qi binutils
```

![Q2 - Informations sur binutils](captures/A1-Q2_Info_Binutils.png)

### Question 3 : Fichiers de binutils

```bash
rpm -ql binutils | head -20
```

![Q3 - Fichiers de binutils](captures/A1-Q3_Fichiers_Binutils.png)

### Question 4 : Paquetage du fichier /etc/services

```bash
rpm -qf /etc/services
```

Le fichier `/etc/services` provient du paquetage `setup`.

![Q4 - Paquetage de /etc/services](captures/A1-Q4_Paquetage_Services.png)

### Question 5 : Fichiers modifiés de nfs-utils et pam

```bash
rpm -V nfs-utils
rpm -V pam
```

Cette commande compare les fichiers installés avec la base RPM. Si rien n'est affiché, aucun fichier n'a été modifié. Sinon, chaque ligne commence par des lettres indiquant la différence : `S` (taille), `5` (somme de contrôle), `T` (date de modification), `c` (fichier de configuration).

![Q5 - Vérification de nfs-utils et pam](captures/A1-Q5_Verification_Nfs_Pam.png)

### Question 6 : Téléchargement de zsh et fichiers de configuration

```bash
curl -O https://rpmfind.net/linux/centos-stream/10-stream/BaseOS/x86_64/os/Packages/zsh-5.9-14.el10.x86_64.rpm
ls -l zsh*.rpm
rpm -qpc zsh-5.9-14.el10.x86_64.rpm
```

Le paquetage est téléchargé (3517563 octets). Les fichiers de configuration qui l'accompagnent sont :

- `/etc/skel/.zprofile`
- `/etc/skel/.zshrc`
- `/etc/zlogin`
- `/etc/zlogout`
- `/etc/zprofile`
- `/etc/zshenv`
- `/etc/zshrc`

L'avertissement `NOKEY` est expliqué à la question suivante.

![Q6 - Téléchargement de zsh](captures/A1-Q6_Telechargement_Zsh.png)

### Question 7 : Signature du paquetage

```bash
rpm -K zsh-5.9-14.el10.x86_64.rpm
rpm -Kv zsh-5.9-14.el10.x86_64.rpm
```

La signature du paquetage (`RSA/SHA256`) est présente, mais elle n'a pas pu être validée car la clé publique du fournisseur (ID `8483c65d`) n'est pas importée sur le système. D'où le résultat `NOKEY`. Les sommes de contrôle, elles, confirment que le fichier est intact.

![Q7 - Signature de zsh](captures/A1-Q7_Signature_Zsh.png)

### Question 8 : Installation de zsh sans les dépendances

```bash
rpm -q zsh
rpm -ivh --nodeps zsh-5.9-14.el10.x86_64.rpm
```

L'option `--nodeps` ignore la vérification des dépendances.

![Q8 - Installation de zsh](captures/A1-Q8_Installation_Zsh.png)

### Question 9 : Vérification de l'installation

```bash
rpm -q zsh
```

![Q9 - zsh installé](captures/A1-Q9_Zsh_Installe.png)

### Question 10 : Fichiers fournis par zsh

```bash
rpm -ql zsh | head -20
```

![Q10 - Fichiers de zsh](captures/A1-Q10_Fichiers_Zsh.png)

### Question 11 : Désinstallation de zsh

```bash
rpm -e zsh
rpm -q zsh
```

La seconde commande confirme que `zsh` n'est plus installé.

![Q11 - Désinstallation de zsh](captures/A1-Q11_Desinstallation_Zsh.png)

### Question 12 : Paquetage qui fournit /bin/ls

```bash
rpm -qf /bin/ls
```

La commande `/bin/ls` est fournie par le paquetage `coreutils`.

![Q12 - Paquetage de /bin/ls](captures/A1-Q12_Paquetage_Ls.png)

### Question 13 : Installation de wireshark avec rpm

```bash
dnf download wireshark
rpm -ivh wireshark*.rpm
```

L'installation échoue avec `Failed dependencies`. `rpm` n'installe pas automatiquement les paquetages dont `wireshark` dépend (par exemple `wireshark-cli` et des bibliothèques Qt). Il faut un gestionnaire de paquetages comme `dnf`, qui résout et télécharge les dépendances.

![Q13 - Échec de l'installation de wireshark](captures/A1-Q13_Echec_Wireshark.png)

---

## 4. Atelier 2 : Installation et gestion avec dnf

### Configuration préalable des dépôts

La VM n'est pas enregistrée auprès de Red Hat (`This system is not registered with an entitlement server`), donc aucun dépôt n'était actif. Pour pouvoir utiliser `dnf`, deux dépôts publics de Rocky Linux 9, compatible avec RHEL 9, ont été ajoutés dans `/etc/yum.repos.d/depot-externe.repo` :

```bash
cat > /etc/yum.repos.d/depot-externe.repo << 'EOF'
[BaseOS]
name=Rocky 9 BaseOS
baseurl=https://dl.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/
gpgcheck=0
enabled=1

[AppStream]
name=Rocky 9 AppStream
baseurl=https://dl.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/
gpgcheck=0
enabled=1
EOF
dnf clean all
dnf repolist
```

Les dépôts `BaseOS` et `AppStream` apparaissent dans la liste. Les noms des dépôts dans la suite du TP sont donc `BaseOS` et `AppStream` à la place de `rhel-9-for-x86_64-...`.

![Configuration des dépôts](captures/A2-Q0_Configuration_Depots.png)

### Question 1 : dnf est-il installé ?

```bash
rpm -q dnf
dnf --version
```

![Q1 - dnf installé](captures/A2-Q1_Dnf_Installe.png)

### Question 2 : Installation de wireshark avec dnf

```bash
dnf install -y wireshark
```

Cette fois, `dnf` résout automatiquement les dépendances : 14 paquetages installés (dont `wireshark-cli` et les bibliothèques Qt) et 3 mis à jour (`pcre2`, `pcre2-syntax`, `pcre2-utf32`), depuis le dépôt `AppStream`.

![Q2 - Installation de wireshark](captures/A2-Q2_Installation_Wireshark.png)

### Question 3 : Vérification de l'installation

```bash
rpm -q wireshark
```

![Q3 - wireshark installé](captures/A2-Q3_Wireshark_Installe.png)

### Question 4 : Mises à jour disponibles

```bash
dnf check-update | head -20
```

![Q4 - Mises à jour disponibles](captures/A2-Q4_Mises_A_Jour.png)

### Question 5 : Mise à jour du système

Cette étape n'a pas été exécutée : les dépôts utilisés sont ceux de Rocky Linux, et une mise à jour complète aurait remplacé des paquetages de RHEL par ceux d'une autre distribution. La question 4 suffit à montrer les mises à jour disponibles. La commande à utiliser est `dnf update -y`.

### Question 6 : Historique des transactions

```bash
dnf history
dnf history info 7
dnf history undo 7 -y
```

Le numéro `7` est à remplacer par celui de la transaction qui a installé wireshark. La première commande liste les transactions, la seconde donne le détail de celle de wireshark, et la troisième l'annule.

![Q6 - Historique](captures/A2-Q6_Historique.png)

![Q6 - Informations sur la transaction](captures/A2-Q6_Info_Transaction.png)

![Q6 - Annulation de la transaction](captures/A2-Q6_Annulation.png)

### Question 7 : Informations sur zsh

```bash
dnf info zsh
```

![Q7 - Informations sur zsh](captures/A2-Q7_Info_Zsh.png)

### Question 8 : Paquetages fournissant /usr/share/magic

```bash
dnf provides /usr/share/magic
```

![Q8 - Paquetages fournissant /usr/share/magic](captures/A2-Q8_Provides_Magic.png)

### Question 9 : Liste des groupes de paquets

```bash
dnf group list
```

![Q9 - Groupes de paquets](captures/A2-Q9_Liste_Groupes.png)

### Question 10 : Informations sur le groupe System Tools

```bash
dnf group info "System Tools"
```

![Q10 - Informations sur System Tools](captures/A2-Q10_Info_System_Tools.png)

### Question 11 : Installation du groupe System Tools

```bash
dnf group install -y "System Tools"
```

![Q11 - Installation du groupe](captures/A2-Q11_Installation_Groupe.png)

### Question 12 : Désinstallation du groupe System Tools

```bash
dnf group remove -y "System Tools"
```

![Q12 - Désinstallation du groupe](captures/A2-Q12_Desinstallation_Groupe.png)

### Question 13 : Dépôts actifs

```bash
dnf repolist
```

![Q13 - Dépôts actifs](captures/A2-Q13_Depots_Actifs.png)

### Question 14 : Édition du fichier de configuration des dépôts

```bash
ls /etc/yum.repos.d/
vi /etc/yum.repos.d/depot-externe.repo
```

![Q14 - Fichier des dépôts](captures/A2-Q14_Fichier_Depots.png)

### Question 15 : Désactivation du dépôt AppStream

Dans le fichier, la ligne `enabled=1` du dépôt `AppStream` est remplacée par `enabled=0`.

![Q15 - Dépôt AppStream désactivé](captures/A2-Q15_Depot_Desactive.png)

### Question 16 : Vérification des dépôts actifs

```bash
dnf repolist
```

Le dépôt `AppStream` n'apparaît plus dans la liste.

![Q16 - Dépôts après désactivation](captures/A2-Q16_Depots_Apres.png)

### Question 17 : Réactivation avec config-manager

```bash
dnf config-manager --set-enabled AppStream
dnf repolist
```

![Q17 - Dépôt AppStream réactivé](captures/A2-Q17_Depot_Reactive.png)

---

## 5. Atelier 3 : Création d'un dépôt local

### Question 1 : Installation d'Apache

```bash
dnf install -y httpd
```

![Q1 - Installation de httpd](captures/A3-Q1_Installation_Httpd.png)

### Question 2 : Création du répertoire du dépôt

```bash
mkdir /var/www/html/mon_depot
ls -ld /var/www/html/mon_depot
```

![Q2 - Répertoire du dépôt](captures/A3-Q2_Repertoire_Depot.png)

### Question 3 : Téléchargement de wireshark sans l'installer

```bash
dnf install --downloadonly --downloaddir=/var/www/html/mon_depot wireshark
ls /var/www/html/mon_depot
```

L'option `--downloadonly` télécharge le paquetage et ses dépendances sans les installer.

![Q3 - Téléchargement de wireshark](captures/A3-Q3_Telechargement_Wireshark.png)

### Question 4 : Création du dépôt

```bash
dnf install -y createrepo_c
createrepo /var/www/html/mon_depot
ls /var/www/html/mon_depot/repodata
```

Sur RHEL 9, la commande `createrepo` est fournie par le paquetage `createrepo_c`. Elle génère le dossier `repodata` qui contient les métadonnées du dépôt.

![Q4 - Création du dépôt](captures/A3-Q4_Createrepo.png)

### Question 5 : Configuration du dépôt

```bash
cat > /etc/yum.repos.d/mon_depot.repo << 'EOF'
[mon_depot]
name=Mon Depot Local
baseurl=file:///var/www/html/mon_depot
gpgcheck=0
enabled=1
EOF
cat /etc/yum.repos.d/mon_depot.repo
```

![Q5 - Fichier mon_depot.repo](captures/A3-Q5_Fichier_Mon_Depot.png)

### Question 6 : Désactivation des dépôts officiels

```bash
dnf config-manager --disable BaseOS AppStream
dnf repolist
```

Seul le dépôt `mon_depot` reste actif.

![Q6 - Dépôts désactivés](captures/A3-Q6_Depots_Desactives.png)

### Question 7 : Installation de wireshark depuis le dépôt local

```bash
dnf install -y wireshark
dnf list installed wireshark
```

L'installation se fait depuis `mon_depot`, comme le montrent la colonne `Repository` de la transaction et la mention `@mon_depot` dans la liste des paquetages installés.

![Q7 - Installation depuis le dépôt local](captures/A3-Q7_Installation_Depot_Local.png)

Les dépôts officiels ont ensuite été réactivés :

```bash
dnf config-manager --enable BaseOS AppStream
```

### Sauvegarde des fichiers de configuration

```bash
cp /etc/yum.repos.d/mon_depot.repo ~/TP4-paquetages/configs/
cp /etc/yum.repos.d/depot-externe.repo ~/TP4-paquetages/configs/
ls -l ~/TP4-paquetages/configs/
```

![Fichiers de configuration copiés](captures/Fin_Configs_Copies.png)

---

## 6. Difficultés rencontrées

- **Système non enregistré :** la VM RHEL n'est pas enregistrée auprès de Red Hat, donc aucun dépôt n'était actif et `dnf` ne pouvait rien installer. Des dépôts publics de Rocky Linux 9 ont été utilisés à la place.
- **Signature `NOKEY` :** la vérification de la signature de zsh n'a pas pu aboutir faute de clé publique importée. Cela n'empêche pas l'installation.
- **Énoncé écrit pour RHEL 8 :** les noms des dépôts (`rhel-8-for-x86_64-...`) ne correspondent pas à ceux de la VM. Ils ont été remplacés par `BaseOS` et `AppStream`.
- **Lenteur du téléchargement :** un message `Timeout` est apparu pendant l'installation de wireshark, puis le téléchargement a repris automatiquement.

---

## 7. Conclusion

Ce TP m'a permis de comprendre la différence entre `rpm`, qui gère les paquetages un par un sans résoudre les dépendances, et `dnf`, qui s'appuie sur des dépôts pour télécharger et installer automatiquement tout ce qui est nécessaire. J'ai aussi appris à gérer les groupes de paquets et les dépôts, puis à créer mon propre dépôt local avec Apache et `createrepo`.
