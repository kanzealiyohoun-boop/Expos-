<div align = "center">
<img src="image/escae.png align="lefter"
width="120"/>
<img src="image/drapeau.png align="right"
width="120"/>
    <br> <br> <br>
 #** REPUBLIQUE DU BENIN **
 #** Ministère de l'enseignement secondaire et de la recherche scientifique **
    <br> <br> <br>
  ###** Niveau d'étude: Licence 1 **
  ###** Discipline: Fondamentaux des réseaux et sysrèmes **
    <br> <br>
<div style="border:2px solid black; padding:10px;display"
##**THEME:**
###**l'ADRESSAGE IP ET LES DIFFERENTS PROTOCOLES RESEAUX**
 </div>
    <br> <br> <br>
###**Superviseur: Mr Turibio KEKE**
    <br> <br>
###**Produit par:**
###**[VIGNON D. Germain]
<br> <br> <br> <br>
###** Année Académique: 2025-2026
 </div>

# PLAN

## INTRODUCTION

## I. L’ADRESSAGE IP : L’IDENTITÉ SUR LE RÉSEAU

1. Définition d’adresse IP
2. IPv4 vs IPv6 : L'évolution nécessaire
3. IP Publique et IP Privée

## II. LES PROTOCOLES : LES RÈGLES DE COMMUNICATION

1. Les protocoles de transport (TCP et UDP)
2. Les protocoles d'application (Les services)

## III. L'ORGANISATION EN COUCHES (MODÈLE TCP/IP)

## CONCLUSION

## BIBLIOGRAPHIE

---

# INTRODUCTION

Aujourd'hui, nous vivons dans un monde hyper-connecté. Que ce soit pour envoyer un message WhatsApp, regarder une vidéo sur YouTube ou consulter un site web, des milliards de données circulent chaque seconde. Mais comment ces données savent-elles où aller sans se perdre ?

Le fonctionnement d'Internet repose sur deux piliers invisibles mais essentiels : l’adressage IP, qui permet d’identifier les machines, et les protocoles, qui définissent les règles de communication. Nous allons voir ensemble comment ces deux éléments collaborent pour faire fonctionner le réseau mondial.

---

# I. L’ADRESSAGE IP : L’IDENTITÉ SUR LE RÉSEAU

Pour qu’une lettre arrive à destination, elle doit porter une adresse précise. En informatique, c'est la même chose : chaque appareil connecté possède une adresse IP (Internet Protocol).

## 1. Définition d’adresse IP

C’est un numéro d’identification unique attribué à chaque interface réseau (ordinateur, smartphone, serveur, imprimante). Elle sert à deux choses :

- Identifier l’appareil
- Localiser l’appareil sur le réseau

## 2. IPv4 vs IPv6 : L'évolution nécessaire

Il existe deux versions principales de l'adressage IP :

- **IPv4 (Version 4)** :  
  C’est le format historique. Il se présente sous la forme de 4 nombres séparés par des points  
  _(ex: 192.168.1.25)_.  
  Ce système permet environ **4 milliards d'adresses**, ce qui est devenu insuffisant avec l'explosion des objets connectés.

- **IPv6 (Version 6)** :  
  C’est la solution moderne. Les adresses sont beaucoup plus longues et écrites en hexadécimal  
  _(ex: 2001:0db8:85a3:0000:0000:8a2e:0370:7334)_.  
  Ce format offre un nombre d'adresses **quasi infini**.

## 3. IP Publique et IP Privée

- **IP Publique** :  
  C’est l’adresse de votre box internet sur le réseau mondial. Elle est unique au monde.

- **IP Privée** :  
  C’est l’adresse utilisée à l’intérieur de votre maison pour distinguer votre téléphone de votre ordinateur.

---

# II. LES PROTOCOLES : LES RÈGLES DE COMMUNICATION

Avoir une adresse ne suffit pas, il faut aussi parler la même langue. Un protocole est un ensemble de règles qui permettent à deux appareils de se comprendre.

## 1. Les protocoles de transport (TCP et UDP)

Pour transporter les données, on utilise principalement deux méthodes :

- **TCP (Transmission Control Protocol)** :  
  C'est le protocole de la _fiabilité_.  
  Il vérifie que chaque morceau de donnée est bien arrivé.  
  Si un paquet manque, il le renvoie.  
   Utilisé pour le web et les emails.

- **UDP (User Datagram Protocol)** :  
  C'est le protocole de la _vitesse_.  
  Il envoie les données sans vérifier si elles arrivent.  
   Utilisé pour le streaming vidéo ou les jeux en ligne.

## 2. Les protocoles d'application (Les services)

Ce sont les protocoles que nous utilisons quotidiennement :

- **HTTP / HTTPS** :  
  Utilisés pour charger les pages web (_le "S" signifie sécurisé_).

- **DNS (Domain Name System)** :  
  C’est l'annuaire d'Internet.  
  Il traduit un nom de domaine (ex: google.com) en adresse IP.

- **DHCP** :  
  Il distribue automatiquement des adresses IP aux appareils connectés à un réseau Wi-Fi.

---

# III. L'ORGANISATION EN COUCHES (MODÈLE TCP/IP)

Pour que tout cela fonctionne, les ingénieurs ont créé le modèle TCP/IP.  
Imaginez une poupée russe : chaque protocole s'emboîte dans un autre.

- **Couche Application** :  
  L'utilisateur interagit avec le logiciel (navigateur, mail).

- **Couche Transport** :  
  Le protocole TCP prépare les paquets et vérifie leur intégrité.

- **Couche Internet** :  
  Le protocole IP ajoute l'adresse de destination sur le paquet.

- **Couche Accès Réseau** :  
  Les données sont transformées en signaux électriques ou ondes Wi-Fi.

Ce processus s'appelle **l'encapsulation**.

---

# CONCLUSION

En résumé, l'adressage IP et les protocoles sont les deux faces d'une même pièce.  
L'IP donne une destination, et les protocoles dictent la manière de voyager.

Sans ces règles strictes et ces identifiants uniques, le réseau mondial s'effondrerait dans un chaos total.

Aujourd'hui, avec l'arrivée de la 5G et de l'Internet des Objets, la maîtrise de ces concepts est plus que jamais cruciale pour comprendre le monde numérique de demain.

---

# BIBLIOGRAPHIE

1. TANENBAUM, Andrew S. – _Réseaux informatiques_, Pearson Education
2. KUROSE, James F. et ROSS, Keith W. – _Computer Networking: A Top-Down Approach_, Pearson
3. STALLINGS, William – _Data and Computer Communications_, Pearson
