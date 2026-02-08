*This project has been created as part of the 42 curriculum by paboute.*

# NetPractice

## Francais

### Description
 Netpractice est un projet qui permet de découvrir les réseaux.
 L'objectif est de résoudre 10 exercices de configuration réseau en comprenant les principes de l'adressage IP, du routage et de la communication entre machines.
 Il nous permet d'acquérir les bases des concepts de réseau TCP/IP en manipulant des configurations réseaux. 

### Instructions

**Lancement de l'interface :**
1. Ouvrez le fichier `index.html` sur un navigateur
2. Entrer son login 42
3. Complétez les champs de configuration réseau non grisés
4. Cliquez sur "Check again" pour valider votre configuration

**Exportation des configurations :**
1. Une fois un niveau résolu, cliquez sur "Get my config" pour télécharger le fichier .json
2. Faire cela 10 fois
3. Placer les 10 fichiers à la racine du répertoire git
4. Push pour l'évaluation

**Evaluation :**
- 3 niveaux aléatoires seront générés
- Il faut les résoudre dans le temps imparti

**Structure de soumission**
level1.json
level2.json
level3.json
level4.json
level5.json
level6.json
level7.json
level8.json
level9.json
level10.json
README.md

### Ressources

**Adressage TCP/IP**
- Le protocole TCP/IP utilise des adresses IPv4 de 32 bits, représentées en notation décimale pointée (ex: 192.168.1.1).
Par exemple, l’adresse IP pointillée décimale 192.168.123.132 est (en notation binaire) le nombre 32 bits 11000000.10101000.01111011.10000100.
- Chaque adresse est composée de deux parties : l'identifiant réseau et l'identifiant hôte.
- Certaines plages d'adresses sont réservées : 127.0.0.0/8 (loopback), 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (réseaux privés)
![Adresse IP](https://neptunet.fr/wp-content/uploads/2019/11/calcul-ip9.png)

**Masque de sous-réseau**
- Le masque de sous-réseau détermine quelle partie de l'adresse IP identifie le réseau et quelle partie identifie l'hôte
- Notation décimale : 255.255.255.0 ou notation CIDR : /24
- Permet de diviser un réseau en sous-réseaux plus petits pour optimiser l'utilisation des adresses IP
- Le nombre d'hôtes disponibles = 2^(bits d'hôte) - 2 (on retire l'adresse réseau et l'adresse broadcast)

![Masque sous-réseaux](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSoTlw5ckk-2nb-g6vH_Ksfq0-w-SPjNbngww&s)
![Masque sous-réseaux](https://www.fingerinthenet.com/wp-content/uploads/2018/10/FITN-ADRESSE-IP-Masque-CIDR.png)

**Passerelle par défaut**
- C'est le routeur qui permet à un hôte de communiquer avec des machines situées en dehors de son réseau local
- Elle doit être sur le même sous-réseau que l'hôte
- Si aucune route spécifique n'est trouvée dans la table de routage, le paquet est envoyé à la passerelle par défaut
- Sans passerelle correctement configurée, la communication inter-réseaux est impossible

**Routeurs**
- Équipements réseau de couche 3 (réseau) du modèle OSI
- Interconnectent plusieurs réseaux et acheminent les paquets entre eux
- Possèdent une table de routage qui détermine le meilleur chemin pour transmettre les données
- Chaque interface d'un routeur appartient à un réseau différent
- Utilisent les adresses IP pour prendre leurs décisions de routage

**Switch**
- Équipements réseau de couche 2 (liaison de données) du modèle OSI
- Connectent plusieurs appareils au sein d'un même réseau local (LAN)
- Utilisent les adresses MAC pour transmettre les trames au bon destinataire
- Ne changent pas l'adresse IP des paquets (contrairement aux routeurs)
- Tous les appareils connectés à un switch partagent le même réseau

**Couches OSI**
Le modèle OSI (Open Systems Interconnection) comprend 7 couches :
1. **Physique** : transmission des bits bruts (câbles, signaux électriques)
2. **Liaison de données** : transmission de trames, adresses MAC (switches)
3. **Réseau** : routage des paquets, adresses IP (routeurs)
4. **Transport** : transmission fiable des données (TCP/UDP, ports)
5. **Session** : gestion des sessions de communication
6. **Présentation** : formatage et chiffrement des données
7. **Application** : interface avec les applications utilisateur (HTTP, FTP, DNS)

NetPractice se concentre principalement sur les couches 3 (Réseau) et 4 (Transport).

![Couche ISO](https://user.oc-static.com/upload/2021/06/01/16225670098336_P2C5-1.png)

### Sources

- [Cisco Networking Basics - Notions de base sur les réseaux](https://www.netacad.com/)
- [Site24x7](https://www.site24x7.com/fr/tools/ipv4-sous-reseau-calculatrice.html) - Calculateur de sous-réseaux
- [Comprendre TCP/IP](https://openclassrooms.com/fr/courses/6944606-concevez-votre-reseau-tcp-ip/7236472-prenez-du-recul-sur-votre-pratique-grace-au-modele-osi)
- [Comprendre IPv4](https://www.youtube.com/watch?v=Of7ATbmZvU8) - Tutoriel vidéo

**Utilisation de l'IA :**
- Claude AI : clarification des concepts de routage et de sous-réseaux + traduction du README en anglais

## English

### Description
Netpractice is a project that introduces networking concepts.
The objective is to solve 10 network configuration exercises by understanding the principles of IP addressing, routing, and communication between machines.
It allows us to acquire the basics of TCP/IP network concepts by manipulating network configurations.

### Instructions

**Launching the interface:**
1. Open the `index.html` file in a browser
2. Enter your 42 login
3. Fill in the non-grayed network configuration fields
4. Click "Check again" to validate your configuration

**Exporting configurations:**
1. Once a level is solved, click "Get my config" to download the .json file
2. Do this 10 times
3. Place the 10 files at the root of the git repository
4. Push for evaluation

**Evaluation:**
- 3 random levels will be generated
- They must be solved within the allotted time

**Submission structure:**
level1.json
level2.json
level3.json
level4.json
level5.json
level6.json
level7.json
level8.json
level9.json
level10.json
README.md

### Resources

**TCP/IP Addressing**
- The TCP/IP protocol uses 32-bit IPv4 addresses, represented in dotted decimal notation (e.g., 192.168.1.1).
For example, the dotted decimal IP address 192.168.123.132 is (in binary notation) the 32-bit number 11000000.10101000.01111011.10000100.
- Each address is composed of two parts: the network identifier and the host identifier.
- Some address ranges are reserved: 127.0.0.0/8 (loopback), 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 (private networks)
![IP Address](https://neptunet.fr/wp-content/uploads/2019/11/calcul-ip9.png)

**Subnet Mask**
- The subnet mask determines which part of the IP address identifies the network and which part identifies the host
- Decimal notation: 255.255.255.0 or CIDR notation: /24
- Allows dividing a network into smaller subnets to optimize IP address usage
- Number of available hosts = 2^(host bits) - 2 (network address and broadcast address are excluded)

![Subnet Mask](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSoTlw5ckk-2nb-g6vH_Ksfq0-w-SPjNbngww&s)
![Subnet Mask](https://www.fingerinthenet.com/wp-content/uploads/2018/10/FITN-ADRESSE-IP-Masque-CIDR.png)

**Default Gateway**
- It's the router that allows a host to communicate with machines located outside its local network
- It must be on the same subnet as the host
- If no specific route is found in the routing table, the packet is sent to the default gateway
- Without a properly configured gateway, inter-network communication is impossible

**Routers**
- Network equipment at layer 3 (network) of the OSI model
- Interconnect multiple networks and route packets between them
- Have a routing table that determines the best path to transmit data
- Each router interface belongs to a different network
- Use IP addresses to make routing decisions

**Switch**
- Network equipment at layer 2 (data link) of the OSI model
- Connect multiple devices within a local area network (LAN)
- Use MAC addresses to transmit frames to the correct recipient
- Do not change packet IP addresses (unlike routers)
- All devices connected to a switch share the same network

**OSI Layers**
The OSI (Open Systems Interconnection) model comprises 7 layers:
1. **Physical**: transmission of raw bits (cables, electrical signals)
2. **Data Link**: transmission of frames, MAC addresses (switches)
3. **Network**: packet routing, IP addresses (routers)
4. **Transport**: reliable data transmission (TCP/UDP, ports)
5. **Session**: communication session management
6. **Presentation**: data formatting and encryption
7. **Application**: interface with user applications (HTTP, FTP, DNS)

NetPractice focuses primarily on layers 3 (Network) and 4 (Transport).

![OSI Layer](https://user.oc-static.com/upload/2021/06/01/16225670098336_P2C5-1.png)

### Sources

- [Cisco Networking Basics](https://www.netacad.com/)
- [Site24x7](https://www.site24x7.com/fr/tools/ipv4-sous-reseau-calculatrice.html) - Subnet Calculator
- [Understanding TCP/IP](https://openclassrooms.com/fr/courses/6944606-concevez-votre-reseau-tcp-ip/7236472-prenez-du-recul-sur-votre-pratique-grace-au-modele-osi)
- [Understanding IPv4](https://www.youtube.com/watch?v=Of7ATbmZvU8) - Video Tutorial

**Use of AI:**
- Claude AI: clarification of routing and subnet concepts + translation of README into English