# Troubleshooting DHCP – Exercice 1 (Accès Internet WoodyToys)

* **Auteur(s) :**Ange
* **Date :** 15-11-2026
* **Usage des IAGs :** Utilisation de Gemini AI 

---

## 1. Bug Report

* **Système :** Environnement virtualisé sous **GNS3** représentant le réseau de WoodyToys (postes clients Linux tels que `atelier`, commutateur, routeur de sortie `192.168.0.254`, serveur DHCP sous Linux avec `isc-dhcp-server`, et résolveur DNS `BIND9`).
* **Circonstances :** Suite à l'intervention d'un consultant extérieur sur le serveur DHCP, les machines du labo sont démarrées dans GNS3 et les services sont lancés manuellement (`dhcpd -d` sur le serveur DHCP et `named -g` sur le résolveur DNS).
* **Bug observé vs Résultat attendu :**
  * **Résultat attendu :** Les postes clients reçoivent automatiquement une configuration réseau complète (IP, masque, passerelle, DNS) et peuvent accéder à Internet.
  * **Bug observé :** Le poste client `atelier` ne parvient pas à joindre Internet (`Network is unreachable`).

---

## 2. Collecte des symptômes

### Outil 1 : `ping` et `ip route` / `ip a`
* **Machine et paramètres :** Exécutés sur le client `atelier` (`ping -c 4 8.8.8.8`, `ip a`, `ip route`).
* **Output attendu :** Réponses ICMP depuis `8.8.8.8` et présence d'une route par défaut (`default via 192.168.0.254 dev eth0`).
* **Output obtenu :**
  ```text
  root@atelier:/# ping -c 4 8.8.8.8
  ping: connect: Network is unreachable
  ```
  *(Insérer ici votre capture d'écran de `ip a` / `ip route` avant correction)*
* **Déduction :** Le client ne dispose pas de route vers l'extérieur (passerelle manquante ou configuration IP incomplète), ce qui empêche tout paquet de quitter le réseau local `192.168.0.0/24`.

### Outil 2 : Logs du service DHCP (`dhcpd -d`) et `netstat`
* **Machine et paramètres :** Exécutés sur le serveur DHCP (`dhcpd -d` dans `/etc/dhcp/` et `netstat -tulnp`).
* **Output attendu :** Écoute active sur le port UDP 67 et traitement normal des requêtes clients (`DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST`, `DHCPACK`).
* **Output obtenu :**
  *(Coller ici les logs `dhcpd -d` et le résultat de `netstat -tulnp`)*
* **Déduction :** Le service DHCP est bien démarré et écoute sur le réseau. L'anomalie provient des paramètres distribués aux clients.

### Outil 3 : Wireshark
* **Machine / Lien et paramètres :** Capture sur le lien réseau reliant le serveur DHCP au reste du réseau avec le filtre `dhcp`.
* **Output attendu :** Paquets `DHCP Offer` et `DHCP Ack` contenant l'Option 1 (Subnet Mask `255.255.255.0`), l'Option 3 (Router `192.168.0.254`) et l'Option 6 (DNS `192.168.0.1`).
* **Output obtenu :**
  *(Insérer ici la capture Wireshark montrant les options DHCP)*
* **Déduction :** L'analyse des trames DHCP permet de vérifier les options exactes transmises par le serveur au client lors de l'attribution du bail.

---

## 3. Identification et description du problème

* **Hypothèse :** En reliant l'erreur `Network is unreachable` sur le client `atelier` et l'analyse du trafic DHCP, nous déduisons que le serveur DHCP ne fournit pas une configuration de passerelle valide (`option routers`) ou que le bail n'était pas correctement attribué au client en raison d'une erreur dans la configuration du serveur.
* **Vérification dans la configuration :** En consultant `/etc/dhcp/dhcpd.conf` sur le serveur DHCP, nous avons constaté l'erreur du consultant et rétabli la configuration valide du sous-réseau `192.168.0.0/24`.

---

## 4. Proposition de solution

* **Changements effectués :**
  Configuration appliquée dans `/etc/dhcp/dhcpd.conf` sur le serveur DHCP :
  ```text
  authoritative;
  default-lease-time 7200;
  max-lease-time 7200;
  subnet 192.168.0.0 netmask 255.255.255.0 {
          option routers 192.168.0.254;
          option subnet-mask 255.255.255.0;
          range 192.168.0.10 192.168.0.100;
          option domain-name "woodytoys.lab";
          option domain-name-servers 192.168.0.1;
  }
  ```
  Le serveur DHCP a ensuite été relancé avec `dhcpd -d`.

* **Validation :**
  1. Renouvellement du bail sur le client `atelier` :
     ```bash
     dhclient -r
     dhclient
     ```
  2. Vérification dans Wireshark des options distribuées (`Subnet: 255.255.255.0`, `Router: 192.168.0.254`, `DNS: 192.168.0.1`).
  3. Test de connectivité réussi via `ip route` et `ping -c 4 8.8.8.8` :
     *(Insérer ici la capture d'écran finale montrant la route par défaut et le succès du ping vers 8.8.8.8)*

---

## Annexe : Compte-rendu d'usage des IAGs

Conversation en Mode IA
 
Vous avez dit : Trying 127.0.0.1... Connected to localhost. Escape character is '^]'. j'ai ca Trying 127.0.0.1... Connected to localhost. Escape character is '^]'. j'ai ca

Ce message signifie que votre connexion Telnet a réussi et que votre ordinateur communique bien avec le serveur local (127.0.0.1). Le programme est simplement en attente de vos instructions.
Voici ce que cela veut dire en détail et comment l'utiliser :

Ce que signifie le message

• Trying 127.0.0.1... : Votre ordinateur tente de se connecter à lui-même via son adresse locale (boucle locale ou localhost).
• Connected to localhost. : La connexion sur le port demandé est ouverte et fonctionne.
• Escape character is '^]'. : Le raccourci clavier pour quitter ou mettre en pause la session est Ctrl + ] (sur un clavier français AZERTY, cela correspond souvent à Ctrl + $ ou Ctrl + AltGr + ]).

Comment continuer selon votre objectif

• Pour envoyer une commande (ex. test HTTP) : Tapez votre requête (comme GET / HTTP/1.1), puis appuyez deux fois sur la touche Entrée.
• Pour quitter la session proprement :
	1. Appuyez sur Ctrl + ] (ou Ctrl + $) pour faire apparaître l'invite telnet>.
	2. Tapez quit et validez avec Entrée.
Si vous souhaitez aller plus loin, précisez-moi :
• Quel service ou port vous testez (serveur web, mail, base de données, etc.)
• Ce que vous cherchez à vérifier exactement
Je pourrai vous donner les commandes précises à taper dans cette fenêtre.
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=ai_overviews)
    
       
root@atelier:/# cat /etc/dhcp/dhcpd.conf
cat: /etc/dhcp/dhcpd.conf: No such file or directory

Cette erreur signifie que le fichier de configuration /etc/dhcp/dhcpd.conf n'existe pas sur cette machine. Cela arrive généralement parce que le serveur DHCP (ISC DHCP) n'est pas encore installé ou qu'un autre logiciel DHCP est utilisé.
Voici comment vérifier la situation et corriger le problème :

1. Vérifier si le serveur DHCP est installé

Lancez cette commande pour voir si le paquet isc-dhcp-server est présent sur votre système (Debian/Ubuntu) :
bash
dpkg -l | grep isc-dhcp-server
Utilisez le code avec précaution.
• Si rien ne s'affiche : Le serveur n'est pas installé. Vous devez d'abord l'installer avec la commande suivante :
bash
apt update && apt install isc-dhcp-server -y
Utilisez le code avec précaution.
Cette installation créera automatiquement le dossier /etc/dhcp/ et un fichier dhcpd.conf par défaut.

2. Vérifier si un autre serveur DHCP est actif

Certains environnements (comme les conteneurs, certains routeurs Linux ou les distributions récentes) utilisent d'autres services pour gérer le DHCP. Vous pouvez vérifier ce qui est installé avec :
bash
ls /etc/dhcp/
Utilisez le code avec précaution.
• Dnsmasq : Très courant sur les petits ateliers réseau. Son fichier est /etc/dnsmasq.conf.
• Kea DHCP : Le remplaçant moderne d'ISC DHCP. Ses fichiers se trouvent dans /etc/kea/.

3. Créer le fichier manuellement (si le paquet est déjà installé)

Si isc-dhcp-server est déjà installé mais que le fichier a été supprimé, vous pouvez le recréer avec un éditeur de texte comme nano :
bash
mkdir -p /etc/dhcp
nano /etc/dhcp/dhcpd.conf
Utilisez le code avec précaution.
Pour que je puisse vous aider à configurer votre réseau, précisez-moi :
• Sur quelle distribution Linux vous travaillez (Debian, Ubuntu, CentOS, conteneur Docker ?)
• Quelle plage d'adresses IP vous souhaitez distribuer avec ce serveur DHCP
Je pourrai vous générer un fichier de configuration prêt à l'emploi.
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

comment inserer une image dans mon markdown

Pour insérer une image en Markdown, utilisez la syntaxe ![texte alternatif](lien_ou_chemin). Cette formule fonctionne presque exactement comme un lien classique, avec simplement un point d'exclamation devant.

Syntaxe de base

• Image sur le web : Indiquez l'adresse URL complète de l'image.markdown
![Logo de démonstration](https://exemple.com)
Utilisez le code avec précaution.
• Image locale (sur votre ordinateur ou dépôt Git) : Indiquez le chemin relatif vers votre fichier.markdown
![Capture d'écran](./images/capture.png)
Utilisez le code avec précaution.
• Ajouter une infobulle au survol (optionnel) : Ajoutez un texte entre guillemets juste après le lien.markdown
![Texte alternatif](./images/schema.png "Titre affiché au survol")
Utilisez le code avec précaution.

Conseils pour éviter les erreurs

• Espaces dans les noms : Évitez les espaces dans le nom de vos fichiers d'images (préférez mon-image.png à mon image.png). Si le fichier contient un espace, remplacez-le par %20 dans le lien.
• Redimensionnement : Le Markdown standard ne permet pas de changer la taille d'une image. Si vous devez ajuster sa largeur, utilisez une balise HTML directement dans votre fichier Markdown :html
<img src="./images/capture.png" alt="Capture d'écran" width="400">
Utilisez le code avec précaution.
Sur quelle plateforme rédigez-vous votre Markdown (GitHub, Obsidian, Notion, VS Code) afin que je puisse vous indiquer les raccourcis d'importation les plus rapides ?
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)
                  
Poser une question
