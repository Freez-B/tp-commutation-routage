# TP avancés — Commutation et routage

**Auteur du texte : Yanis Benbkhat**  
**Thèmes : STP, RSTP, VLAN, EtherChannel, sécurité, routage, DHCP, NAT et ACL**

> **Origine des captures :** les 26 captures proviennent du [support de Hamed Joudi](https://hackmd.io/@HamedJ/r1JZWUEkQe) et illustrent les explications.

[Consulter le document sur HackMD](https://hackmd.io/sSt876M_T0Sdt84pdXSRuw?both)


- [Quel environnement est illustré ?](#quel-environnement-est-illustré-)
- [Que faut-il comprendre avant de commencer ?](#que-faut-il-comprendre-avant-de-commencer-)
- [TP 1 — Comment éviter les boucles avec STP et RSTP ?](#tp-1--comment-éviter-les-boucles-avec-stp-et-rstp-)
- [TP 2 — Comment utiliser des chemins différents selon le VLAN ?](#tp-2--comment-utiliser-des-chemins-différents-selon-le-vlan-)
- [TP 3 — À quoi servent EtherChannel et LACP ?](#tp-3--à-quoi-servent-etherchannel-et-lacp-)
- [TP 4 — Comment protéger les ports des switches ?](#tp-4--comment-protéger-les-ports-des-switches-)
- [TP 5 — Comment faire communiquer plusieurs réseaux avec des routes statiques ?](#tp-5--comment-faire-communiquer-plusieurs-réseaux-avec-des-routes-statiques-)
- [TP 6 — Comment distribuer automatiquement les adresses avec DHCP ?](#tp-6--comment-distribuer-automatiquement-les-adresses-avec-dhcp-)
- [TP 7 — Quelle différence entre PAT et NAT statique ?](#tp-7--quelle-différence-entre-pat-et-nat-statique-)
- [TP 8 — Comment filtrer les communications avec une ACL ?](#tp-8--comment-filtrer-les-communications-avec-une-acl-)
- [Quels protocoles et mécanismes faut-il retenir ?](#quels-protocoles-et-mécanismes-faut-il-retenir-)
- [Que démontre ce document ?](#que-démontre-ce-document-)

## Quel environnement est illustré ?

Le support utilise PNETLab dans VMware Workstation, des commutateurs Cisco IOL L2, des routeurs Cisco IOL L3 et des postes VPCS. Les commandes montrent donc des interfaces `Ethernet0/x`.

Dans mon précédent laboratoire GNS3, les interfaces étaient notamment `FastEthernet1/x` et `GigabitEthernet0/0`. Les numéros de ports doivent être adaptés au câblage réel avant de reprendre une commande. Mon ancien IOS avait refusé `spanning-tree mode rapid-pvst` ; les captures RSTP de ce document viennent du laboratoire de référence compatible.

## Que faut-il comprendre avant de commencer ?

Un **switch** relie les équipements d'un même réseau local. Un **routeur** permet de communiquer entre plusieurs réseaux IP. Un **VLAN** sépare logiquement un réseau local en plusieurs groupes. Un **trunk** transporte plusieurs VLANs sur une même liaison entre équipements.

---

## TP 1 — Comment éviter les boucles avec STP et RSTP ?

### Quelle est la topologie ?

Trois switches forment un triangle :

| Liaison | Première extrémité | Deuxième extrémité |
|---|---|---|
| SW1–SW2 | SW1 Et0/0 | SW2 Et0/0 |
| SW1–SW3 | SW1 Et0/1 | SW3 Et0/0 |
| SW2–SW3 | SW2 Et0/1 | SW3 Et0/1 |

![TP 1 — Triangle de switches](https://hackmd.io/_uploads/Syx5bLVJXg.png)

### Pourquoi ce triangle pose-t-il un problème ?

Il offre plusieurs chemins, ce qui est utile si un câble tombe en panne. Mais il crée aussi une boucle Ethernet. Sans protection, des trames de diffusion peuvent circuler et être recopiées à répétition, jusqu'à perturber le réseau.

STP conserve les câbles de secours tout en bloquant logiquement un passage pour supprimer la boucle.

### Comment le switch racine est-il choisi ?

STP choisit le plus petit **Bridge ID**, en comparant notamment la priorité puis l'adresse MAC. Une priorité plus basse est préférée.

Dans le support, SW1 reçoit :

```cisco
spanning-tree vlan 1 priority 4096
```

SW1 devient racine. L'affichage `4097` correspond ici à la priorité configurée 4096 augmentée de l'identifiant du VLAN 1.

![TP 1 — SW1 racine STP](https://hackmd.io/_uploads/Hks5ZIN1Xx.jpg)

![TP 1 — État STP sur SW2](https://hackmd.io/_uploads/BkljW8N1Xe.jpg)

![TP 1 — Port de secours bloqué sur SW3](https://hackmd.io/_uploads/BJHjZIEJXe.jpg)

### Quels sont les rôles des ports avant la panne ?

| Switch | Et0/0 | Et0/1 |
|---|---|---|
| SW1, racine | Désigné, transmet les données | Désigné, transmet les données |
| SW2 | Port racine vers SW1, transmet | Désigné vers SW3, transmet |
| SW3 | Port racine vers SW1, transmet | Port alternatif vers SW2, bloqué |

`Forwarding` signifie que le port transmet les données. `Blocking` signifie qu'il bloque les données pour éviter une boucle, tout en participant au fonctionnement STP.

### Que se passe-t-il si le lien direct SW3–SW1 est coupé ?

Quand Et0/0 de SW3 est désactivé, SW3 utilise son autre liaison, vers SW2. Et0/1 devient son port racine. Le chemin est alors **SW3 → SW2 → SW1**.

### Quelle différence apporte RSTP ?

RSTP est conçu pour rétablir plus rapidement les chemins après un changement. La commande utilisée dans le laboratoire de référence est :

```cisco
spanning-tree mode rapid-pvst
```

![TP 1 — SW3 en RSTP après la coupure](https://hackmd.io/_uploads/BJsiW8VJQe.jpg)

Le support annonce environ 30 à 50 secondes pour STP et 1 à 2 secondes pour RSTP. Ces valeurs sont celles rapportées par son auteur ; la capture seule ne fournit pas une mesure chronométrée. Les délais réels dépendent du scénario, de la détection de panne et de la topologie. STP n'attend pas systématiquement l'addition de tous ses temporisateurs.

**À retenir :** STP évite les boucles et garde un chemin de secours ; RSTP accélère la convergence dans les conditions compatibles.

---

## TP 2 — Comment utiliser des chemins différents selon le VLAN ?

### Quels VLANs sont créés ?

Deux groupes sont configurés : **VLAN 10 COMPTA** et **VLAN 20 IT**. Les trunks entre les trois switches transportent ces deux VLANs.

### Pourquoi choisir deux racines différentes ?

SW1 est la racine principale du VLAN 10 et SW2 celle du VLAN 20. Chacun est aussi préparé comme racine de secours pour l'autre VLAN.

| VLAN | Racine principale | Racine de secours | Port racine de SW3 |
|---|---|---|---|
| 10 — COMPTA | SW1 | SW2 | Et0/0 vers SW1 |
| 20 — IT | SW2 | SW1 | Et0/1 vers SW2 |

![TP 2 — Chemins différents sur SW3 pour les VLANs 10 et 20](https://hackmd.io/_uploads/rkfnWUNyQl.jpg)

Le lien bloqué pour un VLAN peut ainsi être utilisé par l'autre. Cela répartit les chemins **entre les VLANs** ; un même VLAN n'utilise pas librement tous les chemins du triangle en même temps.

### Que se passe-t-il si SW1 devient indisponible ?

Dans le scénario présenté, ses deux liaisons sont désactivées. SW2 devient racine du VLAN 10 et SW3 utilise Et0/1 vers SW2.

![TP 2 — Nouvelle racine et nouveau chemin après la panne de SW1](https://hackmd.io/_uploads/Syu3-UVy7e.jpg)

**À retenir :** Rapid PVST+ permet d'organiser un arbre différent pour chaque VLAN.

---

## TP 3 — À quoi servent EtherChannel et LACP ?

### Pourquoi regrouper plusieurs câbles ?

EtherChannel rassemble plusieurs liaisons physiques dans une interface logique appelée **Port-channel**. LACP aide les équipements à former et maintenir ce regroupement.

Dans le support, trois interfaces de SW1–SW2 participent à Po1 : Et0/0, Et0/2 et Et0/3. La commande de regroupement utilise le mode LACP actif :

```cisco
channel-group 1 mode active
```

![TP 3 — Plusieurs liaisons entre les switches](https://hackmd.io/_uploads/rkXa-I4JQe.png)

### Comment vérifier que le regroupement fonctionne ?

```cisco
show etherchannel summary
```

Dans l'affichage présenté, `Po1(SU)` indique un Port-channel de couche 2 en service et `(P)` désigne un port intégré au regroupement.

![TP 3 — Vérification du Port-channel et de son état STP](https://hackmd.io/_uploads/B1tpZIVJQg.png)

STP voit Po1 comme un seul lien logique. Le coût affiché dans ce laboratoire passe de 100 à 47. Ce sont les valeurs de ce support, pas celles à appliquer automatiquement à tous les matériels.

### Que se passe-t-il si un câble du groupe est coupé ?

Le test désactive Et0/0. Ce membre devient indisponible, mais Po1 reste en service grâce à Et0/2 et Et0/3.

![TP 3 — Un membre coupé et Port-channel toujours actif](https://hackmd.io/_uploads/B14xML41ml.jpg)

L'état du groupe confirme qu'il reste opérationnel. Pour mesurer précisément une éventuelle perte de paquets, il faudrait aussi disposer d'un test de trafic continu. Le regroupement peut répartir plusieurs flux ; il ne garantit pas qu'un flux unique additionne le débit de tous les câbles.

**À retenir :** plusieurs câbles forment une liaison logique qui peut rester disponible après la perte d'un membre.

---

## TP 4 — Comment protéger les ports des switches ?

### Quelles protections sont présentées ?

| Protection | Rôle simple | Configuration présentée |
|---|---|---|
| Port-Security | Limiter les adresses MAC admises sur un port | SW2 Et0/1, maximum 1, sticky, violation shutdown |
| PortFast | Accélérer le passage en transmission sur un port vers un terminal | SW2 Et0/1 |
| BPDU Guard | Désactiver un port protégé recevant une BPDU | SW2 Et0/1 |
| DHCP Snooping | Filtrer notamment les réponses DHCP arrivant de ports non fiables | VLAN 10 sur SW2, Po1 déclaré fiable |
| Root Guard | Empêcher un voisin de faire accepter une meilleure racine par ce port | SW1 Et0/1 |

### Que montre le test de BPDU Guard ?

Un switch est branché sur le port d'accès protégé. La réception d'une BPDU provoque la désactivation du port en `err-disabled`.

![TP 4 — Configuration et journal de BPDU Guard](https://hackmd.io/_uploads/rkAlML4y7l.jpg)

![TP 4 — Configuration Port-Security et port désactivé](https://hackmd.io/_uploads/SJMZMLNkme.jpg)

La présence de Port-Security dans la configuration ne prouve pas à elle seule qu'une violation MAC distincte a été testée. Pour le déclenchement décrit ici, le journal désigne BPDU Guard.

### À quoi sert DHCP Snooping ?

Il évite notamment qu'un faux serveur DHCP distribue ses paramètres depuis un port non autorisé. Le lien vers le serveur légitime doit être correctement déclaré fiable, ou `trusted`.

![TP 4 — DHCP Snooping sur SW2](https://hackmd.io/_uploads/HkvZfLNJQl.jpg)

Cette capture permet de vérifier l'activation et les ports fiables. Elle ne suffit pas à démontrer, seule, un essai complet avec un faux serveur DHCP.

### Que montre le test de Root Guard ?

SW3 reçoit temporairement une priorité de 0 et annonce une meilleure racine. Le port protégé de SW1 passe en `root-inconsistent`, ce qui empêche cette liaison d'imposer le nouveau choix de racine.

![TP 4 — Root Guard et état root-inconsistent](https://hackmd.io/_uploads/Bk2WMLEkmx.png)

**À retenir :** chaque protection traite un problème différent : adresses MAC, BPDU inattendues, faux serveur DHCP ou changement de racine non souhaité.

---

## TP 5 — Comment faire communiquer plusieurs réseaux avec des routes statiques ?

### Quel est le plan d'adressage ?

| Zone | Réseau | Adresses utiles |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | R1 Et0/0 : 192.168.10.1 |
| Liaison R1–R2 | 10.0.12.0/30 | R1 : .1 ; R2 : .2 |
| LAN 2 | 192.168.20.0/24 | R2 Et0/2 : 192.168.20.1 |
| Liaison R2–R3 | 10.0.23.0/30 | R2 : .1 ; R3 : .2 |
| Extérieur simulé | 203.0.113.0/24 | R3 : .1 ; PC3 : .10 |

![TP 5 — Topologie des réseaux et routeurs](https://hackmd.io/_uploads/HJEMMIVJXe.png)

### Qu'est-ce qu'une route statique ?

C'est une indication ajoutée manuellement : « Pour atteindre ce réseau, envoie les paquets à ce voisin. »

| Routeur | Réseau destination | Prochain routeur |
|---|---|---|
| R1 | 192.168.20.0/24 | 10.0.12.2 |
| R1 | 10.0.23.0/30 | 10.0.12.2 |
| R1 | 203.0.113.0/24 | 10.0.12.2 |
| R2 | 192.168.10.0/24 | 10.0.12.1 |
| R2 | 203.0.113.0/24 | 10.0.23.2 |
| R3 | 192.168.10.0/24 | 10.0.23.1 |
| R3 | 192.168.20.0/24 | 10.0.23.1 |
| R3 | 10.0.12.0/30 | 10.0.23.1 |
| R3 | Par défaut : 0.0.0.0/0 | 203.0.113.10 |

Exemple sur R1 :

```cisco
ip route 192.168.20.0 255.255.255.0 10.0.12.2
```

### À quoi sert la route par défaut ?

Elle sert quand aucune route plus précise ne correspond à la destination. Le support configure PC3 comme prochain saut par défaut de R3. Ce choix est propre à la simulation : un poste VPCS ne devient pas pour autant une passerelle Internet capable de router vers d'autres réseaux.

### Quel résultat est montré ?

Le ping de R3 vers 192.168.10.1 reçoit 5 réponses sur 5 et les routes statiques apparaissent dans sa table.

![TP 5 — Routes statiques de R3 et ping réussi](https://hackmd.io/_uploads/SJ9fzUN1Xg.jpg)

Une route statique n'apprend pas automatiquement un nouveau trajet lorsqu'une panne distante survient. Aucun protocole de routage dynamique comme OSPF n'est configuré dans cette partie.

**À retenir :** les routes indiquent comment rejoindre les autres réseaux, et le chemin de retour doit également exister.

---

## TP 6 — Comment distribuer automatiquement les adresses avec DHCP ?

### À quoi sert DHCP ?

DHCP fournit automatiquement à un poste son adresse IP, son masque, sa passerelle et ses serveurs DNS. R1 joue ici le rôle de serveur DHCP pour les deux LANs.

| Paramètre | LAN 1 | LAN 2 |
|---|---|---|
| Réseau | 192.168.10.0/24 | 192.168.20.0/24 |
| Adresses exclues | .1 à .20 | .1 à .20 |
| Plage disponible dans la configuration | .21 à .254 | .21 à .254 |
| Passerelle | 192.168.10.1 | 192.168.20.1 |
| DNS annoncé | 8.8.8.8 | 8.8.8.8 |

![TP 6 — Pools DHCP configurés sur R1](https://hackmd.io/_uploads/B1lmGIVk7e.jpg)

### Pourquoi ajouter un relais sur R2 ?

Les premières demandes DHCP sont diffusées sur le réseau local. Elles ne traversent pas normalement un routeur. Pour le LAN 2, R2 transmet donc ces demandes au serveur R1 avec :

```cisco
interface Ethernet0/2
ip helper-address 10.0.12.1
```

![TP 6 — Relais DHCP sur R2](https://hackmd.io/_uploads/S1NXz8Vkme.jpg)

### Quelles adresses sont obtenues dans le support ?

PC1 reçoit 192.168.10.21 et PC2 reçoit 192.168.20.21. Les baux sont visibles côté serveur.

![TP 6 — Paramètres DHCP obtenus par PC2](https://hackmd.io/_uploads/ByR7GUNk7e.jpg)

![TP 6 — Baux DHCP sur R1](https://hackmd.io/_uploads/ryfNM84kme.jpg)

L'annonce du DNS 8.8.8.8 ne prouve pas que ce serveur est accessible depuis le laboratoire.

**À retenir :** DHCP évite de saisir les paramètres sur chaque poste ; le relais permet de desservir un autre réseau.

---

## TP 7 — Quelle différence entre PAT et NAT statique ?

### Pourquoi traduire les adresses ?

NAT modifie des adresses IP lors du passage sur un routeur. Dans ce scénario, R3 sépare les LANs privés de l'extérieur simulé.

| Zone | Interface de R3 | Configuration |
|---|---|---|
| Vers les LANs privés | Et0/0 | ip nat inside |
| Vers l'extérieur simulé | Et0/1 | ip nat outside |

### À quoi sert PAT ?

PAT permet à plusieurs postes de partager une même adresse traduite. Les ports, ou les identifiants ICMP pour les pings, permettent de distinguer les échanges.

Ici, les postes des deux LANs utilisent l'adresse 203.0.113.1 de R3 pour joindre PC3, en 203.0.113.10.

![TP 7 — Ping de PC1 vers PC3 avec PAT](https://hackmd.io/_uploads/HyT4f84yXg.jpg)

### À quoi sert NAT statique ?

Il crée une correspondance fixe entre une adresse interne et une adresse présentée à l'extérieur :

| Poste interne | Adresse interne | Adresse traduite |
|---|---|---|
| PC2 | 192.168.20.21 | 203.0.113.20 |

PC3 peut ainsi viser 203.0.113.20 pour joindre PC2 dans la simulation.

![TP 7 — Ping de PC3 vers l'adresse NAT statique de PC2](https://hackmd.io/_uploads/ByWBMLEkme.png)

### Comment vérifier les traductions ?

```cisco
show ip nat translations
show ip nat statistics
```

![TP 7 — Traductions et compteurs NAT sur R3](https://hackmd.io/_uploads/SkNBfIE1mg.jpg)

Les captures montrent des communications avec un extérieur **simulé**. Elles ne démontrent pas un accès à Internet réel. Le bloc 203.0.113.0/24 est utilisé pour la documentation et les exemples.

**À retenir :** PAT fait partager une adresse à plusieurs postes ; NAT statique établit une correspondance fixe.

---

## TP 8 — Comment filtrer les communications avec une ACL ?

### Quelle règle veut-on appliquer ?

Les tests visent à autoriser les pings de LAN 1 vers LAN 2, à bloquer ceux initiés de LAN 2 vers LAN 1, et à conserver la communication de LAN 2 vers PC3.

### Où placer le filtre ?

L'ACL est appliquée en entrée sur Et0/2 de R2, le port qui reçoit le trafic du LAN 2.

```cisco
ip access-list extended BLOCK_LAN2_TO_LAN1
 permit icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 deny icmp 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 echo
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
exit
interface Ethernet0/2
 ip access-group BLOCK_LAN2_TO_LAN1 in
```

### Que signifie chaque ligne ?

1. Les réponses de ping provenant de LAN 2 vers LAN 1 sont autorisées.
2. Les demandes de ping de LAN 2 vers LAN 1 sont refusées.
3. Les autres paquets IP de LAN 2 vers LAN 1 sont refusés.
4. Les autres communications sont autorisées par cette ACL.

Les règles sont examinées dans l'ordre : la première qui correspond décide du traitement.

### Quels résultats sont présentés ?

| Test | Résultat présenté |
|---|---|
| PC1 vers PC2 | 5 réponses sur 5 |
| PC2 vers PC1 | Refus administratif |
| PC2 vers PC3 | 5 réponses sur 5 |

![TP 8 — Ping de PC1 vers PC2 autorisé](https://hackmd.io/_uploads/H11LM8VJXg.jpg)

![TP 8 — Ping vers PC1 refusé, ping vers PC3 réussi](https://hackmd.io/_uploads/H1lIMUN1Xl.jpg)

![TP 8 — Compteurs des règles ACL sur R2](https://hackmd.io/_uploads/HJZ8ML4J7g.jpg)

### Quelle est la limite de cette ACL ?

Elle ne suit pas l'état des connexions. Autoriser les paquets ICMP `echo-reply` ne vérifie pas qu'une demande de ping correspondante a réellement été envoyée. Elle ne permet pas non plus les réponses TCP ou UDP de LAN 2 vers LAN 1 : la troisième règle les refuse. Les tests valident donc une politique de **ping**, pas un pare-feu complet autorisant tous les retours de connexions.

**À retenir :** une ACL filtre selon des critères précis ; sa portée doit correspondre aux tests réalisés.

---

## Quels protocoles et mécanismes faut-il retenir ?

| Élément | Fonction simple |
|---|---|
| Ethernet | Transporter les trames sur le réseau local |
| IPv4 | Identifier les équipements et acheminer les paquets |
| ARP | Retrouver l'adresse MAC associée à une adresse IPv4 locale |
| ICMP | Effectuer notamment les tests ping |
| STP / RSTP | Empêcher les boucles et réorganiser les chemins |
| PVST+ / Rapid PVST+ | Gérer un arbre par VLAN |
| 802.1Q | Identifier les VLANs sur les trunks |
| LACP | Former et maintenir un regroupement de liens |
| DHCP | Distribuer automatiquement les paramètres IP |
| UDP | Transporter notamment les messages DHCP |
| BPDU Guard / Root Guard | Protéger le fonctionnement de STP |
| Port-Security | Limiter les adresses MAC admises |
| DHCP Snooping | Filtrer les échanges DHCP sur les ports non fiables |
| Routage statique | Définir manuellement les chemins vers les autres réseaux |
| NAT / PAT | Traduire les adresses et distinguer les échanges |
| ACL | Autoriser ou refuser certains paquets |

Tous ces éléments ne sont pas des protocoles : VLAN, NAT, ACL, PortFast et les protections sont aussi des mécanismes ou des fonctions de configuration. Les BPDU sont les messages de contrôle utilisés par STP.

## Que démontre ce document ?

Ce document explique huit TP : organiser les chemins entre les switches, protéger les ports, relier plusieurs réseaux, distribuer les adresses IP, traduire les adresses et filtrer les communications. Les configurations visibles et les tests présentés permettent de comprendre le rôle de chaque mécanisme, avec les limites précisées dans les différentes parties.
