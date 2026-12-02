# TP 3 : Configuration des cibles et gestion des services par systemd

| | |
|---|---|
| **Module** | Administration Unix, 4IIR, EMSI |
| **Professeure** | M.Noreddine Abghour |
| **Étudiante** | Fatima-Zahra Mahraja |
| **Année** | 2026/2027 |
| **Environnement** | Red Hat Enterprise Linux 9.8 (VMware Workstation), systemd 252 (252-67.el9_8.2), noyau `5.14.0-687.5.3.el9_8.x86_64` |

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Structure du repository](#2-structure-du-repository)
3. [Atelier 1 : Bases de systemd et systemctl](#3-atelier-1--bases-de-systemd-et-systemctl)
4. [Atelier 2 : Configurer les cibles systemd](#4-atelier-2--configurer-les-cibles-systemd)
5. [Atelier 3 : Gestion des services par systemctl](#5-atelier-3--gestion-des-services-par-systemctl)
6. [Atelier 4 : Journalisation avec journalctl](#6-atelier-4--journalisation-avec-journalctl)
7. [Atelier supplémentaire : service personnalisé](#7-atelier-supplémentaire--service-personnalisé)
8. [Difficultés rencontrées](#8-difficultés-rencontrées)
9. [Conclusion](#9-conclusion)

---

## 1. Objectif du TP

- Comprendre comment fonctionnent les cibles (targets) systemd.
- Manipuler les commandes les plus utiles pour gérer les cibles.
- Gérer les services avec systemd.
- Maîtriser la journalisation et le dépannage avec `journalctl`.

---

## 2. Structure du repository

```text
TP3-Administration-Unix-Systemd/
├── captures/   (preuves visuelles de chaque question)
├── configs/    (script et fichier de service personnalisés)
└── README.md
```

Préparation de l'espace de travail :

```bash
sudo -i
mkdir -p ~/TP3-systemd/captures ~/TP3-systemd/configs
cd ~/TP3-systemd
```

---

## 3. Atelier 1 : Bases de systemd et systemctl

### Question 1 : Vérifier si le système utilise systemd

```bash
systemctl --version
```

La commande affiche `systemd 252 (252-67.el9_8.2)` : systemd est bien installé.

![Q1 - Version de systemd](captures/A1-Q1_Version_Systemd.png)

### Question 2 : Vérifier le gestionnaire de démarrage

```bash
ps aux | head -2
```

Le processus de PID 1 est `/usr/lib/systemd/systemd` : le système fonctionne avec systemd.

![Q2 - PID 1](captures/A1-Q2_PID1_Systemd.png)

### Question 3 : Emplacement des fichiers systemd et systemctl

```bash
whereis systemd
whereis systemctl
```

![Q3 - whereis](captures/A1-Q3_Whereis.png)

### Question 4 : Temps de démarrage du système

```bash
systemd-analyze
```

Affiche le temps total de démarrage, ainsi que le temps passé dans le noyau, l'initramfs et l'espace utilisateur.

![Q4 - Temps de démarrage](captures/A1-Q4_Temps_Demarrage.png)

### Question 5 : Temps pris par chaque service au démarrage

```bash
systemd-analyze blame | head -15
```

La commande classe les services du plus lent au plus rapide.

![Q5 - systemd-analyze blame](captures/A1-Q5_Blame.png)

### Question 6 : Chaîne critique du démarrage

```bash
systemd-analyze critical-chain --no-pager
```

La chaîne critique commence à `graphical.target @11.062s`. Le service `plymouth-quit-wait.service` est celui qui prend le plus de temps dans la chaîne (`+3.447s`).

![Q6 - Chaîne critique](captures/A1-Q6_Critical_Chain.png)

---

## 4. Atelier 2 : Configurer les cibles systemd

### Question 1 : Afficher la cible par défaut

```bash
systemctl get-default
```

Cette commande résout le lien symbolique `/etc/systemd/system/default.target`.

![Q1 - Cible par défaut](captures/A2-Q1_Cible_Par_Defaut.png)

### Question 2 : Afficher les cibles actuellement chargées

```bash
systemctl list-units --type target --no-pager
```

Pour chaque cible, la commande affiche `UNIT`, `LOAD`, `ACTIVE`, `SUB` et `DESCRIPTION`.

![Q2 - Cibles chargées](captures/A2-Q2_Cibles_Actuelles.png)

### Question 3 : Modifier la cible par défaut

```bash
systemctl set-default multi-user.target
systemctl get-default
```

Un lien symbolique est créé de `/etc/systemd/system/default.target` vers `multi-user.target`. La cible `graphical.target` a ensuite été restaurée avec `systemctl set-default graphical.target`.

![Q3 - set-default](captures/A2-Q3_Set_Default.png)

### Question 4 : Modifier la cible actuelle

```bash
systemctl isolate multi-user.target
```

Cette commande arrête l'interface graphique et lance les unités de la cible `multi-user.target` : le système affiche alors la console de connexion en mode texte.

![Q4 - isolate multi-user.target](captures/A2-Q4_Isolate_Multi_User.png)

```bash
systemctl --no-wall rescue
```

Le système passe en mode de secours (rescue). En quittant le shell de maintenance avec `Ctrl + D`, le système retourne à la cible par défaut, c'est-à-dire l'interface graphique.

![Q4 - Mode rescue](captures/A2-Q4_Mode_Rescue.png)

### Question 5 : Lister les unités défaillantes

```bash
systemctl --failed --no-pager
```

![Q5 - Unités défaillantes](captures/A2-Q5_Unites_Defaillantes.png)

### Question 6 : Vérifier si un service est activé

```bash
systemctl is-enabled sshd.service
```

![Q6 - sshd activé](captures/A2-Q6_Sshd_Enabled.png)

### Question 7 : Vérifier si un service s'exécute

```bash
systemctl status crond.service --no-pager
```

![Q7 - Statut de crond](captures/A2-Q7_Status_Crond.png)

---

## 5. Atelier 3 : Gestion des services par systemctl

### Question 1 : Lister tous les services

```bash
systemctl list-unit-files --type=service | head -30
```

![Q1 - Liste des services](captures/A3-Q1_Liste_Services.png)

### Question 2 : Démarrer, redémarrer, arrêter et recharger SSH

```bash
systemctl start sshd.service
systemctl restart sshd.service
systemctl stop sshd.service
systemctl reload sshd.service
```

Les trois premières commandes ne renvoient rien en cas de succès. Le `reload` affiche `sshd.service is not active, cannot reload.` car le service a été arrêté juste avant : un service arrêté ne peut pas être rechargé. Le service a ensuite été relancé avec `systemctl start sshd.service`.

![Q2 - start, restart, stop, reload](captures/A3-Q2_Start_Restart_Stop_Reload.png)

### Question 3 : Statut du service sshd

```bash
systemctl status sshd.service --no-pager
```

![Q3 - Statut de sshd](captures/A3-Q3_Status_Sshd.png)

### Question 4 : Vérifier l'activité du service cron

```bash
systemctl is-active crond.service
```

![Q4 - crond actif](captures/A3-Q4_Is_Active_Crond.png)

### Question 5 : Activer le démarrage automatique de cron

```bash
systemctl enable crond.service
systemctl is-enabled crond.service
```

![Q5 - enable crond](captures/A3-Q5_Enable_Crond.png)

### Question 6 : Désactiver le démarrage automatique de cron

```bash
systemctl disable crond.service
systemctl is-enabled crond.service
```

Le service a ensuite été réactivé avec `systemctl enable crond.service`.

![Q6 - disable crond](captures/A3-Q6_Disable_Crond.png)

### Question 7 : Masquer et démasquer un service

```bash
systemctl mask httpd.service
systemctl start httpd.service
systemctl unmask httpd.service
```

- Le service `httpd` n'est pas installé, mais le masquage s'applique quand même : un lien symbolique vers `/dev/null` est créé.
- Le démarrage échoue avec `Unit httpd.service is masked` : un service masqué ne peut plus être lancé.
- Le démasquage supprime le lien symbolique.

![Q7 - mask et unmask](captures/A3-Q7_Mask_Unmask_Httpd.png)

### Question 8 : Envoyer un signal d'arrêt à un service

```bash
systemctl kill sshd
systemctl status sshd --no-pager
```

Le statut montre que le service est arrêté. Il a été relancé ensuite avec `systemctl start sshd`.

![Q8 - kill sshd](captures/A3-Q8_Kill_Sshd.png)

---

## 6. Atelier 4 : Journalisation avec journalctl

### Question 1 : Journaux depuis le dernier démarrage

```bash
journalctl -b | head -20
```

![Q1 - journalctl -b](captures/A4-Q1_Journal_Boot.png)

### Question 2 : Logs en temps réel

```bash
journalctl -f
```

Arrêt avec `Ctrl + C`.

![Q2 - journalctl -f](captures/A4-Q2_Journal_Follow.png)

### Question 3 : Logs du service SSH

```bash
journalctl -u sshd.service | tail -15
```

![Q3 - Logs de sshd](captures/A4-Q3_Journal_Sshd.png)

### Question 4 : Logs en temps réel du service SSH

```bash
journalctl -u sshd.service -f
```

Un `systemctl restart sshd` lancé dans un second terminal fait apparaître de nouvelles lignes en direct.

![Q4 - Logs de sshd en direct](captures/A4-Q4_Journal_Sshd_Follow.png)

### Question 5 : Filtrer par priorité

```bash
journalctl -p err | head -15
journalctl -p warning | head -15
journalctl -p info | head -15
```

![Q5 - Priorités](captures/A4-Q5_Priorites.png)

### Question 6 : Filtrer par date et heure

```bash
journalctl --since "today" | head -10
journalctl --since "14:00" | head -10
journalctl --since "2026-11-30 09:00:00" | head -10
```

La date de l'énoncé (2024) a été remplacée par une date récente pour obtenir des résultats.

![Q6 - since](captures/A4-Q6_Since.png)

### Question 7 : Nombre limité d'entrées

```bash
journalctl -n 20
```

![Q7 - 20 dernières entrées](captures/A4-Q7_Dernieres_Entrees.png)

### Question 8 : Formats de sortie

```bash
journalctl -u sshd.service -o json | head -3
journalctl -u sshd.service -o json-pretty | head -20
journalctl -u sshd.service -o cat | head -10
journalctl -u sshd.service -o verbose | head -20
```




![Q8 - Formats de sortie](captures/A4-Q8_Formats_Sortie.png)

---

## 7. Atelier supplémentaire : service personnalisé

### Question 1 : Créer le script

```bash
cat > /root/custom_service.sh << 'EOF'
#!/bin/bash
echo "Bonjour depuis le service personnalisé de systemd" > /tmp/custom_service_output.txt
EOF
cat /root/custom_service.sh
```

![Q1 - Script](captures/AS-Q1_Script.png)

### Question 2 : Créer le fichier de service

```bash
cat > /etc/systemd/system/custom_service.service << 'EOF'
[Unit]
Description=Service personnalisé de test

[Service]
ExecStart=/bin/bash /root/custom_service.sh

[Install]
WantedBy=multi-user.target
EOF
cat /etc/systemd/system/custom_service.service
```

![Q2 - Fichier de service](captures/AS-Q2_Fichier_Service.png)

### Question 3 : Activer et démarrer le service

```bash
systemctl daemon-reload
systemctl enable custom_service.service
systemctl start custom_service.service
```

![Q3 - Gestion du service](captures/AS-Q3_Gestion_Service.png)

### Question 4 : Vérification

```bash
cat /tmp/custom_service_output.txt
systemctl status custom_service.service --no-pager
```

Le fichier `/tmp/custom_service_output.txt` contient le message du script. Le statut `inactive (dead)` est normal : le script s'exécute en une fraction de seconde puis se termine.

![Q4 - Vérification](captures/AS-Q4_Verification.png)

### Sauvegarde des fichiers de configuration

```bash
cp /root/custom_service.sh ~/TP3-systemd/configs/
cp /etc/systemd/system/custom_service.service ~/TP3-systemd/configs/
cp /tmp/custom_service_output.txt ~/TP3-systemd/configs/
ls -l ~/TP3-systemd/configs/
```

![Fichiers de configuration copiés](captures/Fin_Configs_Copies.png)

---

## 8. Difficultés rencontrées

- **Pager de `systemctl` et `journalctl` :** les sorties longues s'ouvrent dans un pager qui bloque la saisie. La touche `q` permet d'en sortir, et l'option `--no-pager` évite le problème.
- **Clavier en mode texte :** après `systemctl isolate multi-user.target`, la console utilise une disposition QWERTY, ce qui complique la saisie du mot de passe. La commande `loadkeys fr` règle le problème.
- **Mode rescue :** il demande le mot de passe root. Le retour à l'interface graphique se fait avec `Ctrl + D` ou `systemctl isolate graphical.target`.
- **Rechargement de SSH :** `systemctl reload sshd` échoue lorsque le service vient d'être arrêté, ce qui est le comportement attendu.

---

## 9. Conclusion

Ce TP m'a permis de comprendre le rôle de systemd comme gestionnaire du système sous RHEL 9 : analyse du démarrage, manipulation des cibles, gestion du cycle de vie des services (démarrage, arrêt, activation, masquage) et consultation des journaux avec `journalctl`. La création d'un service personnalisé m'a montré comment systemd exécute et gère une unité définie par l'utilisateur.
