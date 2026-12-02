# Installer et configurer Proxmox VE dans une machine virtuelle

**Réalisation R4 · BTS SIO option SISR · H3 Hitema**

Dans ce projet, je montre pas à pas comment j’ai installé **Proxmox VE 9.3**, un hyperviseur de type 1, dans une machine virtuelle **VMware Workstation**. Je crée d’abord la VM, puis j’installe Proxmox et je configure son réseau avec une adresse IP fixe. Pour finir, je me connecte à son **interface web** depuis mon navigateur. Pour chaque étape, il y a la capture d’écran, le réglage choisi et la raison de ce choix.

📄 **[Lire le guide complet en PDF](Installation_Proxmox_Lugane_LUCIATHE.pdf)** (9 pages, 22 captures commentées)

---

## Proxmox en bref

| Réglage | Valeur |
|---|---|
| Logiciel | Proxmox VE 9.3.1 (ISO officielle 9.3-1) |
| VM VMware | 4 cœurs, 4 Go de RAM, type « Autre 64 bits » |
| Disque | 100 Go, SATA, ext4 sur `/dev/sda` |
| Nom du serveur | `pve.localdomain` |
| Réseau | NAT · `192.168.108.139/24` · passerelle et DNS `192.168.108.2` |
| Région | France · Europe/Paris · clavier `fr` |
| Accès | `https://192.168.108.139:8006` · compte `root`, royaume Linux PAM |

## Avant de commencer

- VMware Workstation est installé sur le PC (voir le projet [Creation-VM-Debian13](https://github.com/Lugane14/Creation-VM-Debian13)).
- Le PC a assez de mémoire, de cœurs et d’espace disque à prêter à la VM.
- Un mot de passe robuste est prévu pour le compte `root` de Proxmox.

## Les 22 étapes

Cliquez sur une étape pour voir la capture d’écran.

### 1. Télécharger Proxmox

<details>
<summary><b>01 · Télécharger l’ISO de Proxmox VE</b> → Proxmox VE 9.3 ISO Installer</summary>
<br>
<img src="captures/01.png" width="640" alt="Téléchargement de l’ISO de Proxmox VE 9.3">

Téléchargée depuis le site officiel proxmox.com. L’empreinte SHA256 permet de vérifier que le fichier est complet et n’a pas été modifié.
</details>

### 2. Créer la VM

<details>
<summary><b>02 · Indiquer l’ISO de Proxmox</b> → proxmox-ve_9.3-1.iso</summary>
<br>
<img src="captures/02.png" width="360" alt="Fichier ISO de Proxmox">

Assistant « Nouvelle machine virtuelle » de VMware, en mode personnalisé. Au premier démarrage, la VM lance l’installateur.
</details>

<details>
<summary><b>03 · Choisir le type de système</b> → Autre 64 bits</summary>
<br>
<img src="captures/03.png" width="360" alt="Type de système">

Proxmox n’est pas dans la liste de VMware : « Autre 64 bits » convient à un système 64 bits que VMware ne connaît pas.
</details>

<details>
<summary><b>04 · Nommer la VM et choisir son dossier</b> → Proxmox</summary>
<br>
<img src="captures/04.png" width="360" alt="Nom et emplacement de la VM">

Un nom clair et un dossier par machine.
</details>

<details>
<summary><b>05 · Régler le processeur</b> → 2 processeurs × 2 cœurs = 4 cœurs</summary>
<br>
<img src="captures/05.png" width="360" alt="Processeur">

Proxmox est un hyperviseur : il devra lui-même faire tourner des VM.
</details>

<details>
<summary><b>06 · Régler la mémoire vive</b> → 4096 Mo</summary>
<br>
<img src="captures/06.png" width="360" alt="Mémoire">

VMware ne propose que 256 Mo, car il ne connaît pas le système. Proxmox conseille au moins 2 Go, plus la mémoire des VM hébergées.
</details>

<details>
<summary><b>07 · Choisir le type de réseau</b> → NAT</summary>
<br>
<img src="captures/07.png" width="360" alt="Type de réseau">

La VM a Internet par le PC, et le PC peut joindre son interface web sur le réseau privé de VMware.
</details>

### 3. Créer le disque

<details>
<summary><b>08 · Choisir le contrôleur de disque</b> → LSI Logic</summary>
<br>
<img src="captures/08.png" width="360" alt="Contrôleur de disque">

La valeur conseillée par VMware.
</details>

<details>
<summary><b>09 · Choisir le type de disque</b> → SATA</summary>
<br>
<img src="captures/09.png" width="360" alt="Type de disque">

VMware propose IDE parce qu’il ne connaît pas le système, mais c’est un type ancien. SATA est plus récent et reconnu par Proxmox.
</details>

<details>
<summary><b>10 · Créer un nouveau disque virtuel</b> → Créer un disque virtuel</summary>
<br>
<img src="captures/10.png" width="360" alt="Nouveau disque virtuel">

Un simple fichier sur le PC, que la VM voit comme un vrai disque dur.
</details>

<details>
<summary><b>11 · Fixer la taille du disque</b> → 100 Go, fichier unique</summary>
<br>
<img src="captures/11.png" width="360" alt="Taille du disque">

Proxmox rangera ses VM et ses images ISO sur ce disque. L’espace n’est pas réservé d’avance.
</details>

<details>
<summary><b>12 · Nommer le fichier du disque</b> → Proxmox.vmdk</summary>
<br>
<img src="captures/12.png" width="360" alt="Fichier du disque">

Le nom reprend celui de la VM.
</details>

<details>
<summary><b>13 · Vérifier le résumé et créer la VM</b> → Terminer</summary>
<br>
<img src="captures/13.png" width="360" alt="Résumé de la VM">

Autre 64 bits, 100 Go, 4096 Mo, NAT, 4 cœurs.
</details>

### 4. Installer Proxmox VE

<details>
<summary><b>14 · Lancer l’installation graphique</b> → Install Proxmox VE (Graphical)</summary>
<br>
<img src="captures/14.png" width="480" alt="Menu de démarrage de Proxmox">

L’installation graphique se fait à la souris.
</details>

<details>
<summary><b>15 · Passer l’avertissement sur KVM</b> → OK</summary>
<br>
<img src="captures/15.png" width="480" alt="Avertissement KVM">

Dans une VM, VMware ne transmet pas la virtualisation matérielle par défaut. Pour lancer des VM dans Proxmox, il faut cocher « Virtualiser Intel VT-x/EPT ou AMD-V/RVI » dans les processeurs de la VM.
</details>

<details>
<summary><b>16 · Choisir le disque d’installation</b> → /dev/sda (100 GiB)</summary>
<br>
<img src="captures/16.png" width="480" alt="Disque cible">

Le seul disque de la VM, vide. Système de fichiers : ext4, la valeur par défaut.
</details>

<details>
<summary><b>17 · Régler le pays, l’heure et le clavier</b> → France · Europe/Paris · French</summary>
<br>
<img src="captures/17.png" width="480" alt="Pays, fuseau horaire et clavier">

La bonne heure pour les journaux et les tâches planifiées.
</details>

<details>
<summary><b>18 · Définir le mot de passe et l’e-mail</b> → mot de passe robuste (masqué) · adresse de test</summary>
<br>
<img src="captures/18.png" width="480" alt="Mot de passe root et e-mail">

`root` sert à se connecter à l’interface web et à la console. L’e-mail reçoit les alertes.
</details>

<details>
<summary><b>19 · Configurer le réseau du serveur</b> → pve.localdomain · 192.168.108.139/24</summary>
<br>
<img src="captures/19.png" width="480" alt="Configuration réseau">

Un serveur a besoin d’une adresse IP fixe. `192.168.108.2` est la passerelle du NAT de VMware, qui fait aussi DNS.
</details>

<details>
<summary><b>20 · Vérifier le résumé et installer</b> → Install</summary>
<br>
<img src="captures/20.png" width="480" alt="Résumé de l’installation">

Après « Install », le disque est effacé. Le serveur redémarre tout seul à la fin.
</details>

### 5. Ouvrir l’interface web

<details>
<summary><b>21 · Se connecter à l’interface web</b> → root · Linux PAM</summary>
<br>
<img src="captures/21.png" width="420" alt="Connexion à Proxmox VE">

Adresse : `https://192.168.108.139:8006`. Le certificat HTTPS est auto-signé : l’alerte du navigateur est normale sur un nouveau serveur.
</details>

<details>
<summary><b>22 · Découvrir le tableau de bord</b> → Centre de données › pve</summary>
<br>
<img src="captures/22.png" width="640" alt="Tableau de bord de Proxmox VE">

Le nœud `pve` est en ligne, avec ses stockages `local` et `local-lvm`. La tâche en erreur « Mettre à jour la base de données des paquets » vient en général du dépôt enterprise, réservé aux abonnés : il faut passer au dépôt no-subscription.
</details>

## À retenir

- **Proxmox VE** est un hyperviseur de type 1 : d’habitude, il s’installe directement sur le serveur. Ici, pour le TP, il tourne dans une VM.
- Il s’administre à distance, depuis un navigateur, sur le port **8006**.
- Un serveur a besoin d’une **adresse IP fixe** pour être joignable.
- Dans une VM, il faut la **virtualisation imbriquée** pour lancer des VM dans Proxmox.

## Compétences du BTS SIO mobilisées

- **5.2** Déployer un service
- **6.1** Mettre en place son environnement d’apprentissage personnel

## La suite

Passer au dépôt no-subscription et mettre à jour, activer la virtualisation imbriquée, puis créer une première VM dans Proxmox : à venir.

---

**Lugane Luciathe**, étudiant en BTS SIO option SISR à H3 Hitema
Portfolio : [lugane.fr](https://lugane.fr) · [LinkedIn](https://www.linkedin.com/in/lugane-luciathe-62610438b/)
