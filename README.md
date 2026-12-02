# TP5 : Intégration dans les réseaux sous Linux

| | |
|---|---|
| **Module** | Administration Unix, 4IIR, EMSI |
| **Professeure** | M Noreddine Abghour |
| **Étudiante** | Fatima-Zahra Mahraja |
| **Année** | 2026/2027 |
| **Environnement** | Red Hat Enterprise Linux 9.8 (VMware Workstation), interface `ens160`, réseau `192.168.159.0/24` |

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Structure du repository](#2-structure-du-repository)
3. [Atelier 1 : La commande ip a](#3-atelier-1--la-commande-ip-a)
4. [Atelier 2 : L'outil nmcli](#4-atelier-2--loutil-nmcli)
5. [Atelier 3 : Fichiers de configuration réseau](#5-atelier-3--fichiers-de-configuration-réseau)
6. [Difficultés rencontrées](#6-difficultés-rencontrées)
7. [Conclusion](#7-conclusion)

---

## 1. Objectif du TP

- Explorer les commandes pour configurer et gérer les interfaces réseau.
- Manipuler la commande classique `ip a`.
- Mettre en pratique les outils modernes `nmcli` et `nmtui`.
- Découvrir les fichiers de configuration réseau.

---

## 2. Structure du repository

```text
TP5-Administration-Unix-Reseaux/
├── captures/   (preuves visuelles de chaque question)
├── configs/    (fichiers de configuration réseau)
└── README.md
```

Les fichiers du dossier `configs/` sont : `hosts`, `hostname`, `resolv.conf`, `ens160.nmconnection`, `ens160-dhcp.nmconnection` et `ens160-static.nmconnection`.

Préparation de l'espace de travail :

```bash
sudo -i
mkdir -p ~/TP5-reseaux/captures ~/TP5-reseaux/configs
cd ~/TP5-reseaux
```

---

## 3. Atelier 1 : La commande ip a

### Question 1 : Lister les interfaces réseau

```bash
ip a
```

Deux interfaces sont présentes : `lo` (boucle locale, `127.0.0.1/8`) et `ens160`, l'interface Ethernet, avec l'adresse `192.168.159.130/24` obtenue par DHCP.

![Q1 - Liste des interfaces](captures/A1-Q1_Liste_Interfaces.png)

### Question 2 : Désactiver l'interface

```bash
ip link set ens160 down
ip a
```

L'interface passe à l'état `DOWN` et perd son adresse IP.

![Q2 - Interface désactivée](captures/A1-Q2_Interface_Down.png)

### Question 3 : Activer l'interface

```bash
ip link set ens160 up
ip a
```

L'interface repasse à l'état `UP` et retrouve son adresse.

![Q3 - Interface activée](captures/A1-Q3_Interface_Up.png)

### Question 4 : Ajouter une adresse IP temporaire

```bash
ip addr add 192.168.1.200/24 dev ens160
ip a
```

L'interface possède maintenant deux adresses : l'ancienne (DHCP) n'est pas supprimée, et la nouvelle s'y ajoute. Cette adresse est temporaire : elle disparaît au redémarrage.

![Q4 - Adresse temporaire](captures/A1-Q4_Adresse_Temporaire.png)

### Question 5 : Supprimer l'adresse ajoutée

```bash
ip addr del 192.168.1.200/24 dev ens160
```

![Q5 - Suppression de l'adresse](captures/A1-Q5_Suppression_Adresse.png)

### Question 6 : Vérifier les modifications

```bash
ip a
```

L'adresse `192.168.1.200/24` n'apparaît plus.

![Q6 - Vérification](captures/A1-Q6_Verification.png)

### Question 7 : Configurer la passerelle par défaut

```bash
ip route add default via 192.168.159.130
```

Un premier essai avec l'adresse `192.168.159.255` a donné `Error: Nexthop has invalid gateway`, car il s'agit de l'adresse de broadcast du réseau, qui ne peut pas servir de passerelle. Avec l'adresse de l'interface (`192.168.159.130`), la commande est acceptée. Cette route n'est cependant pas fonctionnelle, puisqu'elle pointe vers la machine elle-même. Elle a ensuite été supprimée avec `ip route del default via 192.168.159.130`.

![Q7 - Passerelle par défaut](captures/A1-Q7_Passerelle.png)

### Question 8 : Table de routage

```bash
ip route show
```

![Q8 - Table de routage](captures/A1-Q8_Table_Routage.png)

---

## 4. Atelier 2 : L'outil nmcli

### Question 1 : Périphériques réseau

```bash
nmcli device status
```

![Q1 - Périphériques](captures/A2-Q1_Device_Status.png)

### Question 2 : Déconnecter l'interface

```bash
nmcli device disconnect ens160
ping -c 2 8.8.8.8
```

Le ping échoue : l'interface est déconnectée, donc la machine n'a plus accès au réseau.

![Q2 - Déconnexion de l'interface](captures/A2-Q2_Device_Disconnect.png)

### Question 3 : Reconnecter l'interface

```bash
nmcli device connect ens160
ping -c 2 8.8.8.8
```

Le ping fonctionne de nouveau : l'accès au réseau est restauré.

![Q3 - Reconnexion de l'interface](captures/A2-Q3_Device_Connect.png)

### Question 4 : Lister les connexions

```bash
nmcli connection show
```

La connexion (profil) associée à l'interface s'appelle `ens160`.

![Q4 - Liste des connexions](captures/A2-Q4_Liste_Connexions.png)

### Question 5 : Passer en configuration IP statique

```bash
nmcli connection modify ens160 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual
```

![Q5 - Modification en statique](captures/A2-Q5_Modification_Statique.png)

### Question 6 : Vérifier la configuration

```bash
nmcli connection show ens160 | grep ipv4
```

On y voit `ipv4.method: manual`, l'adresse `192.168.1.100/24`, la passerelle et le DNS.

![Q6 - Vérification de la configuration statique](captures/A2-Q6_Verification_Statique.png)

### Question 7 : Désactiver la connexion

```bash
nmcli connection down ens160
```

L'interface associée est déconnectée, ce qui coupe l'accès au réseau.

![Q7 - Connexion désactivée](captures/A2-Q7_Connexion_Down.png)

### Question 8 : Réactiver la connexion

```bash
nmcli connection up ens160
ip a
```

L'interface prend l'adresse statique `192.168.1.100`.

![Q8 - Connexion réactivée](captures/A2-Q8_Connexion_Up.png)

### Question 9 : Revenir à une adresse IP automatique (DHCP)

```bash
nmcli connection modify ens160 ipv4.method auto
```

![Q9 - Méthode automatique](captures/A2-Q9_Methode_Auto.png)

### Question 10 : Vérifier la configuration

```bash
nmcli connection show ens160 | grep ipv4
```

![Q10 - Vérification de la méthode auto](captures/A2-Q10_Verification_Auto.png)

### Question 11 : Redémarrer la gestion réseau

```bash
nmcli networking off
nmcli networking on
ip a
```

![Q11 - networking off puis on](captures/A2-Q11_Networking_Off_On.png)

### Note : supprimer l'adresse IP en trop

Après le retour au DHCP, l'interface peut conserver l'ancienne adresse statique en plus de celle du DHCP. On nettoie alors la connexion :

```bash
nmcli connection modify ens160 ipv4.gateway ""
nmcli connection modify ens160 -ipv4.addresses 192.168.1.100/24
nmcli connection modify ens160 ipv4.dns ""
nmcli networking off
nmcli networking on
ip a
ping -c 2 8.8.8.8
```

![Note - Suppression de l'adresse en trop](captures/A2-Note_Suppression_Adresse.png)

### Application : deux profils pour la même carte réseau

#### A. Profil avec configuration statique

```bash
nmcli connection add type ethernet con-name "ens160-static" ifname ens160 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual
```

![Application A - Profil statique](captures/A2-App-A_Profil_Statique.png)

#### B. Profil avec DHCP

```bash
nmcli connection add type ethernet con-name "ens160-dhcp" ifname ens160 ipv4.method auto
```

![Application B - Profil DHCP](captures/A2-App-B_Profil_Dhcp.png)

#### C. Vérification des profils

```bash
nmcli connection show
```

![Application C - Vérification des profils](captures/A2-App-C_Verification_Profils.png)

#### D. Activation et désactivation d'un profil

```bash
nmcli connection up ens160-static
ip a
```

![Application D - Activation du profil statique](captures/A2-App-D_Activation_Statique.png)

```bash
nmcli connection up ens160-dhcp
ip a
```

![Application D - Activation du profil DHCP](captures/A2-App-D_Activation_Dhcp.png)

```bash
nmcli connection down ens160-static
nmcli connection down ens160-dhcp
```

La première commande renvoie une erreur (`'ens160-static' is not an active connection`) : une interface n'a qu'un seul profil actif à la fois, et l'activation du profil DHCP avait déjà remplacé le profil statique. Seul le profil DHCP a pu être désactivé.

![Application D - Désactivation des profils](captures/A2-App-D_Desactivation_Profils.png)

La connexion d'origine a ensuite été réactivée avec `nmcli connection up ens160`.

### Alternative : l'outil interactif nmtui

```bash
nmtui
```

L'outil propose de modifier une connexion, d'activer une connexion et de définir le nom d'hôte. Les actions faites dans `nmtui` sont équivalentes aux commandes `nmcli`.

![nmtui - Menu principal](captures/A2-Nmtui_Menu.png)

![nmtui - Liste des connexions](captures/A2-Nmtui_Connexions.png)

---

## 5. Atelier 3 : Fichiers de configuration réseau

### Question 1 : Le fichier /etc/resolv.conf

```bash
cat /etc/resolv.conf
```

Ce fichier contient les serveurs DNS utilisés pour résoudre les noms de domaine, sur des lignes `nameserver`. Avec DHCP, il est mis à jour automatiquement par NetworkManager.

![Q1 - resolv.conf](captures/A3-Q1_Resolv_Conf.png)

### Question 2 : Le répertoire /etc/NetworkManager/system-connections/

```bash
ls /etc/NetworkManager/system-connections/
cat /etc/NetworkManager/system-connections/ens160.nmconnection
```

Le répertoire contient un fichier par profil : `ens160.nmconnection`, `ens160-dhcp.nmconnection` et `ens160-static.nmconnection`. Le fichier `ens160.nmconnection` comporte :

- `[connection]` : le nom (`id=ens160`), l'UUID, le type `ethernet` et l'interface.
- `[ipv4]` : `method=auto`, donc DHCP.
- `[ipv6]` : la configuration IPv6.

![Q2 - Fichiers de connexion](captures/A3-Q2_System_Connections.png)

Après une modification directe d'un de ces fichiers, il faut redémarrer NetworkManager :

```bash
systemctl restart NetworkManager
```

![Q2 - Redémarrage de NetworkManager](captures/A3-Q2_Restart_NetworkManager.png)

### Question 3 : Le nom d'hôte

```bash
hostname
hostname serveur-rhel
hostname
systemctl restart systemd-hostnamed
hostnamectl set-hostname serveur-rhel
cat /etc/hostname
```

La commande `hostname` change le nom temporairement (jusqu'au redémarrage), alors que `hostnamectl set-hostname` le change de façon permanente en mettant à jour `/etc/hostname`. Le nom `serveur-rhel` est utilisé à la place de `nouveau_nom`, car le caractère `_` n'est pas autorisé dans un nom d'hôte.

![Q3 - Nom d'hôte](captures/A3-Q3_Hostname.png)

### Question 4 : Le fichier /etc/hosts

```bash
cat /etc/hosts
echo "192.168.1.200   serveur-test.local" >> /etc/hosts
cat /etc/hosts
ping -c 3 serveur-test.local
```

La ligne ajoutée associe `serveur-test.local` à `192.168.1.200`. Le ping affiche `PING serveur-test.local (192.168.1.200)` : le nom est bien converti en adresse IP. Les paquets peuvent rester sans réponse, car cette adresse n'existe pas sur le réseau.

![Q4 - /etc/hosts](captures/A3-Q4_Etc_Hosts.png)

### Sauvegarde des fichiers de configuration

```bash
cp /etc/hosts ~/TP5-reseaux/configs/
cp /etc/resolv.conf ~/TP5-reseaux/configs/
cp /etc/hostname ~/TP5-reseaux/configs/
cp /etc/NetworkManager/system-connections/*.nmconnection ~/TP5-reseaux/configs/
ls -l ~/TP5-reseaux/configs/
```

![Fichiers de configuration copiés](captures/Fin_Configs_Copies.png)

---

## 6. Difficultés rencontrées

- **Passerelle invalide :** l'adresse de broadcast (`192.168.159.255`) est refusée comme passerelle par le noyau (`Nexthop has invalid gateway`).
- **Perte de connexion :** l'activation de la configuration statique (`192.168.1.100/24`), qui n'appartient pas au réseau de la VM, coupe l'accès au réseau. Il faut revenir en DHCP ou réactiver la connexion d'origine.
- **Un seul profil actif :** une interface ne peut avoir qu'un profil actif à la fois, d'où l'erreur lors de la désactivation du profil statique déjà remplacé.
- **Nom d'hôte :** le caractère `_` de `nouveau_nom` n'est pas valide dans un nom d'hôte.

---

## 7. Conclusion

Ce TP m'a permis de comparer les outils classiques et modernes de gestion réseau. La commande `ip` modifie la configuration immédiatement mais de façon temporaire, alors que `nmcli` gère des profils persistants, enregistrés dans `/etc/NetworkManager/system-connections/`. J'ai aussi appris à manipuler les fichiers de configuration (`resolv.conf`, `hosts`, `hostname`) et à créer plusieurs profils pour une même carte réseau.
