# Rapport de troubleshooting DNS/DHCP -- Situation 1

**Étudiant :** KEMTIO TSOPMEJIO Ange Donald\
**Date :** 27 novembre 2026\
**Exercice :** Situation 1

------------------------------------------------------------------------

## 1. Introduction

Ce rapport présente les opérations de dépannage effectuées sur
l'infrastructure réseau de la situation 1. Les vérifications portent sur
le service DHCP, le serveur DNS resolver, le serveur DNS SOA ainsi que
la résolution des noms de domaine depuis la machine cliente `direction`.

## 2. Identification de l'infrastructure

Les adresses IP utilisées dans le laboratoire sont les suivantes :

  Machine                               Adresse IP
  ------------------------------------- -------------------------------------------
  DHCP                                  `192.168.0.1`
  Resolver                              `192.168.0.2`
  SOA                                   `192.168.0.3`
  Serveur Web (`www.woodytoys.lab`)     `192.168.0.4`
  Serveur Mail (`mail.woodytoys.lab`)   `192.168.0.5`
  Client direction                      `192.168.0.10` (adresse obtenue par DHCP)

Le réseau du laboratoire est `192.168.0.0/24`.

## 3. Dépannage du serveur DHCP

### 3.1 Vérification de la configuration

Le fichier `/etc/dhcp/dhcpd.conf` contient la configuration suivante :

``` conf
authoritative;
default-lease-time 7200;
max-lease-time 7200;

subnet 192.168.0.0 netmask 255.255.255.0 {
    option routers 192.168.0.254;
    option subnet-mask 255.255.255.0;
    range 192.168.0.10 192.168.0.100;
    option domain-name "woodytoys.lab";
    option domain-name-servers 192.168.0.2;
}
```

Le fichier `/etc/default/isc-dhcp-server` indique l'interface réseau à
utiliser :

``` conf
INTERFACESv4="eth0"
```

### 3.2 Démarrage manuel du service

La commande utilisée pour lancer le serveur DHCP en mode premier plan et
afficher les événements est :

``` bash
dhcpd -d -f -cf /etc/dhcp/dhcpd.conf eth0
```

Au démarrage, la machine cliente a effectué une demande DHCP. Les
événements observés dans la console comprennent :

``` text
DHCPDISCOVER
DHCPOFFER
DHCPREQUEST
DHCPACK
```

Le serveur a proposé des adresses IP, notamment `192.168.0.10` et
`192.168.0.11`. La machine `direction` a obtenu l'adresse
`192.168.0.10/24`.

### 3.3 Vérification de l'adresse du client

La commande suivante a été utilisée :

``` bash
ip addr
```

Résultat observé sur `direction` : l'interface réseau possède l'adresse
`192.168.0.10/24`.

Les paramètres réseau obtenus comprennent également : - Passerelle :
`192.168.0.254` - Serveur DNS : `192.168.0.2`

### 3.4 Dernière vérification du service DHCP

Les commandes suivantes ont ensuite été exécutées :

``` bash
netstat -ulnp | grep ':67'
ps aux | grep '[d]hcpd'
```

Résultat observé :

``` text
Aucune sortie affichée.
```

Une vérification complémentaire avec :

``` bash
netstat -tulnp | grep ':67'
```

n'a également affiché aucun résultat.

Cela indique qu'au moment de cette dernière vérification, aucun
processus DHCP n'était visible et aucune écoute sur le port UDP 67 n'a
été affichée. Ce dernier contrôle n'a donc pas été validé, même si
l'attribution d'une adresse IP avait fonctionné précédemment.

## 4. Dépannage du serveur DNS Resolver

### 4.1 Vérification et correction de la configuration

Le fichier `/etc/bind/named.conf` contenait notamment une autorisation
de récursion pour le réseau `192.168.1.0/24`, alors que le réseau du
laboratoire est `192.168.0.0/24`.

La configuration a été corrigée pour autoriser le bon réseau :

``` conf
allow-recursion {
    192.168.0.0/24;
    127.0.0.1/32;
};
```

La commande utilisée pour effectuer cette correction automatiquement est
:

``` bash
sed -i 's/192\.168\.1\.0\/24/192.168.0.0\/24/' /etc/bind/named.conf
```

La configuration DNS comprend également le transfert des requêtes de la
zone `woodytoys.lab` vers le serveur SOA `192.168.0.3`.

### 4.2 Vérification de la syntaxe et rechargement

Les commandes exécutées sont :

``` bash
named-checkconf
rndc reload
```

Résultat de `named-checkconf` :

``` text
Aucune sortie affichée.
```

Cela signifie qu'aucune erreur de syntaxe n'a été signalée.

Résultat de `rndc reload` :

``` text
server reload successful
```

Le rechargement de la configuration a donc réussi.

### 4.3 Vérification de l'écoute DNS

La commande suivante a été utilisée :

``` bash
ss -lntup | grep ':53'
```

Résultat observé : BIND écoute sur le port 53 en UDP et TCP, notamment
sur `192.168.0.2:53` et `127.0.0.1:53`.

Le serveur Resolver est donc à l'écoute des requêtes DNS.

## 5. Dépannage du serveur DNS SOA

### 5.1 Vérification de la configuration

Sur le serveur SOA, la commande suivante a été exécutée :

``` bash
named-checkconf
```

Résultat :

``` text
Aucune sortie affichée.
```

Aucune erreur de syntaxe n'a été signalée.

### 5.2 Démarrage du service DNS

Le service a été lancé avec la commande :

``` bash
named
```

### 5.3 Vérification de l'écoute sur le port 53

La commande utilisée est :

``` bash
ss -lntup | grep ':53'
```

Résultat observé : BIND écoute sur le port 53 en UDP et TCP sur
l'adresse `192.168.0.3`.

Le serveur SOA est donc opérationnel au niveau de l'écoute DNS.

## 6. Tests de résolution DNS

Les tests ont été réalisés depuis la machine cliente `direction`.

### 6.1 Test direct auprès du serveur SOA

Commande :

``` bash
nslookup www.woodytoys.lab 192.168.0.3
```

Résultat :

``` text
www.woodytoys.lab
Address: 192.168.0.4
```

Le serveur SOA retourne correctement l'adresse IP du serveur Web.

### 6.2 Test auprès du serveur Resolver

Commande :

``` bash
nslookup www.woodytoys.lab 192.168.0.2
```

Résultat :

``` text
www.woodytoys.lab
Address: 192.168.0.4
```

La réponse obtenue est non autoritaire et indique l'adresse
`192.168.0.4`.

### 6.3 Test de résolution du serveur Mail

Commande :

``` bash
nslookup mail.woodytoys.lab 192.168.0.2
```

Résultat :

``` text
mail.woodytoys.lab
Address: 192.168.0.5
```

La résolution du nom du serveur Mail fonctionne également via le
Resolver.

## 7. Tests de connectivité réseau

Depuis la machine `direction`, des tests ping ont été réalisés vers les
équipements du réseau.

Commandes utilisées :

``` bash
ping 192.168.0.1
ping 192.168.0.2
ping 192.168.0.254
```

Résultats observés :

-   `192.168.0.1` : réponse du serveur DHCP.
-   `192.168.0.2` : réponse du serveur DNS Resolver.
-   `192.168.0.254` : réponse de la passerelle.

Les trois équipements étaient joignables depuis la machine cliente.

## 8. Bilan des vérifications

  -----------------------------------------------------------------------
  Élément vérifié                     Résultat
  ----------------------------------- -----------------------------------
  Attribution DHCP de `192.168.0.10`  Réussie précédemment

  Dernière vérification du processus  Non validée : aucune sortie
  DHCP                                

  Écoute DNS du Resolver sur le port  Vérifiée
  53                                  

  Écoute DNS du SOA sur le port 53    Vérifiée

  Résolution `www.woodytoys.lab` via  Réussie : `192.168.0.4`
  SOA                                 

  Résolution `www.woodytoys.lab` via  Réussie : `192.168.0.4`
  Resolver                            

  Résolution `mail.woodytoys.lab` via Réussie : `192.168.0.5`
  Resolver                            

  Ping du DHCP                        Réussi

  Ping du Resolver                    Réussi

  Ping de la passerelle               Réussi

  Capture Wireshark du trafic DNS du  Non réalisée/ non validée
  laboratoire                         
  -----------------------------------------------------------------------

## 9. Conclusion

Les opérations de dépannage ont permis de remettre en fonctionnement les
services DNS Resolver et SOA. Une erreur dans la règle `allow-recursion`
du Resolver a été corrigée afin d'autoriser le réseau `192.168.0.0/24`.
Les tests `nslookup` ont ensuite confirmé la résolution des noms
`www.woodytoys.lab` et `mail.woodytoys.lab`.

La machine `direction` a obtenu une adresse IP par DHCP et les tests de
connectivité vers le serveur DHCP, le Resolver et la passerelle ont
réussi.

Cependant, la dernière vérification du service DHCP n'a pas montré de
processus `dhcpd` ni d'écoute sur le port UDP 67. Ce point reste donc à
contrôler. La capture Wireshark du trafic DNS sur le réseau GNS3 n'a pas
non plus été validée.
