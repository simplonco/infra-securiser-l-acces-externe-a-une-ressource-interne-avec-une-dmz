---
title: "Sécuriser l'Accès Externe à une Ressource Interne avec une DMZ"
description: "Comprends le rôle d'une DMZ dans la sécurité réseau et définis les règles de pare-feu pour rendre un service interne accessible depuis l'extérieur de façon sécurisée."
show_toc: true
---

## Introduction

Lorsque tu veux rendre une ressource interne de ton système d'information (SI) accessible à des personnes externes, comme un serveur web, une application ou un autre service, il est essentiel de le faire en toute sécurité.  
Que la ressource ou le service soit déployé dans les locaux de ton entreprise ou hébergé dans le Cloud, la problématique reste la même : **comment le faire de façon sécurisée ?**

> Partons de ce principe pour aborder le sujet de la Zone Démilitarisée (DMZ) en informatique.

![](images/dmz-illustration.png)

## 🤓 Objectifs

- ✅ Comprendre le concept de la DMZ et son rôle dans la sécurité réseau
- ✅ Déployer un service dans la DMZ et le sécuriser

## 🏢 Architecture

### Comprendre la Problématique

La problématique est la suivante : permettre l'accès à des ressources internes sans compromettre la sécurité globale de ton réseau.  
Si une ressource interne est accessible depuis l'extérieur, elle devient une cible potentielle pour les cyberattaques. De plus, la compromission du système exposé peut permettre à un acteur malveillant un mouvement latéral pour compromettre d'autres systèmes.

Il est donc impératif de sécuriser ces accès pour protéger le reste de ton infrastructure.

Tu peux consulter cet article pour comprendre ce qu'est la compromission d'un système informatique :  
[https://www.crowdstrike.fr/cybersecurity-101/data-breach/](https://www.crowdstrike.fr/cybersecurity-101/data-breach/)  
Et celui-ci pour comprendre le terme « Mouvement latéral » :  
[https://blogs.mediapart.fr/sp/blog/230823/la-difference-entre-pivot-et-mouvement-lateral-en-test-dintrusion](https://blogs.mediapart.fr/sp/blog/230823/la-difference-entre-pivot-et-mouvement-lateral-en-test-dintrusion)
{:.alert-info}

### Répondre à cette problématique

Rendre une ressource interne accessible à des personnes externes est une opération délicate qui nécessite une planification et une configuration minutieuses.

Pour répondre à cette problématique, tu peux t'appuyer sur les concepts suivants :

#### Zones de Confiance

Pour gérer l'accès en sortie ou entrée de ton SI, il est fréquent d'organiser son réseau en différentes zones de confiance reliées entre elles par un pare-feu.  
Il existe plusieurs méthodes pour créer ces différentes zones de confiance dans un réseau, chacune a ses avantages et ses inconvénients, et le choix de la méthode dépend souvent de la complexité du réseau, des exigences de sécurité et des ressources disponibles :

- VLANs
- Sous-réseaux
- Isolation physique

> Tu connais forcément ces techniques de segmentation du réseau, mais tu ne sais peut-être pas pourquoi on les implémente.  
> Le découpage d'un réseau LAN en sous-réseaux à l'aide de VLANs, de sous-réseaux, ou d'autres méthodes, a pour but de séparer les ressources en segments de réseau avec différents niveaux de confiance.
>
> Par exemple, imagine que tu as des données confidentielles dans ton réseau, tu veux t'assurer que seules les personnes autorisées peuvent y accéder. Pour cela, tu crées une zone de haute confiance avec des contrôles d'accès très stricts. Par contre, une zone publique, où l'accès est moins critique, n'aura pas besoin d'autant de sécurité.
>
> En gros, on segmente le réseau pour isoler les différentes parties en fonction de leur sensibilité et de leur exposition aux menaces. Cela permet de protéger les données sensibles et de limiter les risques. Ainsi, même si une zone publique est compromise, les zones plus critiques restent sécurisées.

#### Zone démilitarisée (DMZ)

Lorsque tu réalises ce découpage en zone, il y a une zone un peu spéciale, que l'on nomme **Zone Démilitarisée** ou **Demilitarized Zone** en anglais, ou encore **DMZ** pour les intimes 😜.

Ce concept est emprunté au domaine militaire, où une DMZ est une zone où les activités militaires sont interdites.

Une DMZ est un **sous-réseau qui agit comme une zone tampon qui sépare deux zones de confiance hétérogènes**, par exemple un réseau interne de confiance (LAN) et un réseau externe de basse confiance (Internet).  
Elle est conçue pour héberger des ressources accessibles au public tout en les isolant du reste du réseau (mais pas que). Donc dans ce sous-réseau, tu peux y placer tes serveurs web, tes serveurs FTP ou encore tes serveurs de messagerie.

On pense souvent qu'une DMZ ne sert qu'à héberger des ressources accessibles au public externe, comme des serveurs web ou de messagerie. Mais en réalité, elle est bien plus utile que ça.
{:.alert-info}

La DMZ joue le rôle de sas entre ton réseau local (LAN) et Internet, dans le but de limiter tout accès direct qui serait simplement routé entre le SI interne de l'entité et Internet.

Par exemple, tu peux y placer des serveurs mandataires (relais applicatifs ou proxies). Ces serveurs embarquent des fonctions de sécurité et permettent de réaliser une rupture protocolaire entre les réseaux LAN et Internet, offrant ainsi une couche supplémentaire de sécurité.

En gros, la DMZ agit comme un intermédiaire sécurisé qui filtre et contrôle le trafic, réduisant les risques d'attaques directes sur ton réseau interne.

Nous aborderons cette thématique dans une autre ressource.

En plus, la DMZ est vue comme une zone neutre qu'on peut sacrifier si nécessaire. Elle contient des données importantes, mais une attaque sur cette zone ne doit pas mettre en péril le bon fonctionnement de tout ton système d'information.

Par exemple, si un serveur de messagerie dans la DMZ est compromis, tu peux décider de le détruire et de le reconstruire sans que cela affecte les boîtes aux lettres qui sont protégées et hébergées dans le réseau interne. En gros, même si la DMZ est attaquée, ton système principal reste en sécurité.

#### Pare-feux

Les pare-feux jouent un rôle crucial dans cette configuration. D'une manière générale, ce sont les pare-feux qui jouent le rôle de gardien entre les différentes zones de confiance de ton réseau. C'est lui qui décide qui peut passer d'une zone à l'autre, sous quelles conditions et s'assure que ces échanges se font en toute sécurité.

Ces décisions ou instructions sont basées sur la **politique de sécurité de ton entreprise** et une **analyse des flux de données** pour savoir qui a besoin de communiquer avec qui.

#### Analyse de Flux

L'analyse de flux consiste à examiner et à comprendre les différents échanges de données au sein de ton réseau.  
Cela implique d'identifier quels types de données sont échangés, entre quelles parties du réseau ou entre quels systèmes, et sous quelles conditions.

En comprenant les flux de données, tu peux définir des règles de sécurité précises et adaptées.

Voici un tableau illustrant un exemple d'analyse de flux pour un réseau d'entreprise comprenant différents services internes et externes :

| **Service**                          | **Source**           | **Destination**                    | **Protocole**  | **Port(s)**            | **Niveau de Sécurité** | **Commentaires**                                              |
| ------------------------------------ | -------------------- | ---------------------------------- | -------------- | ---------------------- | ---------------------- | ------------------------------------------------------------- |
| Navigation Web                       | Poste de travail     | Internet                           | HTTP/HTTPS     | 80, 443                | Moyenne                | Contrôles via un proxy, filtrage des URL                      |
| Mises à jour logicielles             | Serveur interne      | Sites de confiance                 | HTTPS          | 443                    | Élevée                 | Autoriser uniquement les sites de mise à jour vérifiés        |
| Résolution DNS                       | Serveur DNS interne  | Serveur DNS public                 | UDP/TCP        | 53                     | Moyenne                | Limiter aux serveurs DNS de confiance                         |
| Hébergement Web                      | Internet             | Serveur web DMZ                    | HTTP/HTTPS     | 80, 443                | Élevée                 | Filtrage des requêtes, surveillance des journaux              |
| Passerelle VPN pour accès nomades    | Internet             | Passerelle VPN                     | IPsec/TLS      | 500, 4500, 443         | Très élevée            | Authentification forte, chiffrement                           |
| Service de messagerie électronique   | Internet             | Serveur de messagerie DMZ          | SMTP/IMAP/POP3 | 25, 143, 110, 993, 995 | Élevée                 | Filtrage des spams, chiffrement                               |
| Visioconférence                      | Internet             | Serveur de visioconférence DMZ     | SIP/H.323      | 5060, 1720             | Moyenne                | Contrôle des accès, surveillance continue                     |
| Portail Extranet                     | Internet             | Serveur Extranet DMZ               | HTTPS          | 443                    | Élevée                 | Authentification forte, chiffrement                           |
| Accès Internet pour les visiteurs    | Réseau invité        | Internet                           | HTTP/HTTPS     | 80, 443                | Basse                  | Segmentation stricte, aucune connexion vers le réseau interne |
| Accès à la base de données           | Serveur web DMZ      | Serveur de base de données interne | MySQL          | 3306                   | Très élevée            | Chiffrement des communications, autorisation stricte          |
| Synchronisation NTP                  | Serveurs internes    | Serveur NTP public                 | UDP            | 123                    | Moyenne                | Utiliser des serveurs NTP fiables                             |

**Pour résumer cette partie théorique, je te conseille de regarder cette vidéo de Florian, d'IT-Connect :**
{:.alert-info}

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=cLw-7v6Mld8)

---

## 🛠️ Mise en œuvre

### Contexte

Maintenant que tu as saisi ces différents concepts, tu es prêt à passer à leur mise en pratique.

Pour ce faire, basons-nous sur le contexte suivant :

> Imaginons que dans ton entreprise, un nouveau serveur web doit être déployé pour héberger des services accessibles depuis Internet. Ce serveur sera placé dans la DMZ (Zone Démilitarisée) afin d'isoler les services publics des systèmes internes critiques.  
> Tu es en charge de la configuration des règles de sécurité pour assurer la sécurisation de l'accès à ce serveur.  
> Ta mission est de rendre ce serveur web accessible depuis Internet et le réseau local (LAN) pour les requêtes HTTP, tout en restreignant son administration en SSH uniquement à une machine spécifique du LAN.

### Ordonnancement des règles

Avant de créer tes règles, il faut que tu saches une chose : **les pare-feux traitent les règles de sécurité dans l'ordre dans lequel elles apparaissent, de haut en bas**.  
Lorsqu'une règle est rencontrée, si elle correspond au trafic réseau en cours, cette règle est appliquée et aucune des règles suivantes n'est examinée pour ce trafic.

Par conséquent, il est essentiel de structurer les règles de la plus précise à la moins précise, pour s'assurer que des exceptions spécifiques soient traitées correctement avant les règles plus générales.

### Création des règles

Voici un tableau présentant les quatre règles de sécurité nécessaires pour configurer l'accès à un serveur web déployé en DMZ, avec l'ordre des règles allant de la plus précise à la moins précise, et terminant par une règle de blocage.  
Ce tableau est à titre indicatif, et n'est pas à interpréter comme une vérité absolue.

|**Rang**|**Action**|**Interface**|**Source**|**Destination**|**Port(s)**|**Description**|
|---|---|---|---|---|---|---|
|1|Allow|WAN|Any (Internet)|Serveur web DMZ|80 (HTTP) / 443 (HTTPS)|Permettre le trafic HTTP et HTTPS depuis Internet vers le serveur web en DMZ|
|2|Allow|LAN|Machine spécifique (192.168.10.10)|Serveur web DMZ|22 (SSH)|Permettre l'administration SSH depuis le LAN vers le serveur web en DMZ|
|3|Allow|LAN|LAN subnet (192.168.10.0/24)|Serveur web DMZ|80 (HTTP) / 443 (HTTPS)|Permettre le trafic HTTP et HTTPS depuis le LAN vers le serveur web en DMZ|
|4|Block|All|Any|Any|Any|Bloquer tout le reste du trafic|

**Explications des Règles**

1. **Rang 1 :** Permet le trafic HTTP et HTTPS depuis n'importe quelle source sur Internet vers le serveur web en DMZ. Ceci est nécessaire pour rendre le serveur web accessible publiquement.
2. **Rang 2 :** Permet l'administration SSH depuis une machine spécifique du LAN vers le serveur web en DMZ. Cela restreint l'accès administratif à une machine précise, augmentant ainsi la sécurité.
3. **Rang 3 :** Permet le trafic HTTP et HTTPS depuis le réseau local (LAN) vers le serveur web en DMZ. Ceci est nécessaire pour que les utilisateurs internes puissent accéder au serveur web.
4. **Rang 4 :** Bloque tout autre trafic non spécifié par les règles précédentes. Ceci est une mesure de sécurité essentielle pour garantir qu'aucun autre trafic non autorisé ne traverse le pare-feu.

### Firewall stateful

Ces règles de sécurité fonctionnent uniquement si le pare-feu déployé est un **pare-feu stateful** (en principe, tous les pare-feux actuels le sont).

Un **pare-feu stateful**, ou **à états**, est capable de suivre et d'analyser le contexte des connexions réseau. Contrairement à un **pare-feu stateless**, qui examine chaque paquet de manière indépendante, **un pare-feu stateful garde une trace des connexions établies**.

Cette façon de fonctionner signifie qu'il peut différencier les paquets légitimes appartenant à des sessions autorisées des paquets malveillants ou non sollicités.

Par exemple, lorsqu'une requête HTTP est autorisée d'Internet vers le serveur web en DMZ, le pare-feu stateful **enregistre cette session et autorise automatiquement la réponse de retour**, garantissant ainsi que seules les communications appropriées sont permises.

De ce fait, tu n'as pas à créer une règle de retour pour indiquer spécifiquement que le serveur web est autorisé à répondre aux requêtes.

Voici un lien vers la page Wikipédia qui explique ce que sont les firewalls stateful :  
[https://fr.wikipedia.org/wiki/Pare-feu_%C3%A0_%C3%A9tats](https://fr.wikipedia.org/wiki/Pare-feu_%C3%A0_%C3%A9tats)
{:.alert-info}

---

## ☝️ Conclusion

Félicitations ! Tu sais maintenant ce qu'est une DMZ et son importance dans la sécurisation des réseaux, ainsi que la manière de configurer efficacement un pare-feu pour protéger les ressources internes tout en permettant un accès externe contrôlé.

La conception d'une infrastructure sécurisée doit avant tout se faire en étudiant les besoins spécifiques de l'entreprise en termes de cinématique de flux.  
Chaque organisation a des besoins uniques, et il est crucial de comprendre quels types de trafic doivent être autorisés et sous quelles conditions. Cette analyse détaillée te permettra de définir des règles de sécurité adaptées et précises, en assurant que les communications essentielles sont permises tout en bloquant les menaces potentielles.

Souviens-toi que les règles de sécurité que tu déploies dépendent directement de cette analyse. Chaque entreprise disposera de règles en adéquation avec sa politique de sécurité et les services qu'elle propose.

En prenant le temps de bien comprendre et documenter les flux de données, tu peux créer un environnement sécurisé qui répond aux besoins de ton organisation tout en protégeant efficacement ses ressources critiques.

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quelle est la principale fonction d'une DMZ dans un réseau d'entreprise ?", "options": ["Héberger les serveurs de fichiers internes", "Agir comme une zone tampon entre le réseau interne et Internet", "Fournir des services d'impression", "Remplacer les pare-feux internes"], "correct": 1}, {"question": "Quel est l'avantage principal d'utiliser une DMZ pour héberger des services accessibles au public ?", "options": ["Réduire la bande passante utilisée par le réseau interne", "Isoler les services publics des systèmes internes critiques", "Améliorer la vitesse de chargement des pages web", "Simplifier la gestion des utilisateurs"], "correct": 1}, {"question": "Pourquoi l'analyse de flux est-elle importante dans la configuration des règles de pare-feu ?", "options": ["Pour déterminer quels types de trafic sont légitimes et nécessaires", "Pour augmenter le nombre de règles à implémenter sur le pare-feu", "Pour faciliter la mise à jour automatique des règles", "Pour améliorer la gestion du pare-feu"], "correct": 0}, {"question": "Pourquoi est-il important de structurer les règles de pare-feu de la plus précise à la moins précise ?", "options": ["Pour réduire le temps de traitement des règles", "Pour s'assurer que les règles spécifiques sont appliquées avant les règles générales", "Pour minimiser l'utilisation de la mémoire", "Pour permettre une configuration automatique des règles"], "correct": 1}, {"question": "Quelle est la règle finale dans une configuration de pare-feu bien structurée ?", "options": ["Autoriser tout le trafic", "Bloquer tout le trafic non spécifié", "Rediriger tout le trafic vers un autre pare-feu", "Journaliser tout le trafic"], "correct": 1}, {"question": "Lorsqu'une requête HTTP est autorisée d'Internet vers un serveur web en DMZ, qu'est-ce que le pare-feu stateful fait ?", "options": ["Il ignore la requête", "Il enregistre la session et autorise la réponse de retour", "Il bloque la réponse de retour", "Il redirige la requête vers un autre serveur"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

**CONTEXTE :**  
Dans ton entreprise, un nouveau serveur web doit être déployé pour héberger des services accessibles depuis Internet. Ce serveur est placé dans la DMZ afin d'isoler les services publics des systèmes internes critiques.  
Tu es en charge de la configuration des règles de sécurité pour assurer la sécurisation de l'accès à ce serveur.  
Ta mission est de rendre ce serveur web accessible depuis Internet et le réseau local (LAN) pour les requêtes HTTP, tout en restreignant son administration en SSH uniquement à une machine spécifique du LAN (considérée ici comme une machine d'administration).

**OBJECTIFS :**  
Ton objectif est de créer un tableau de règles de sécurité pour un pare-feu qui filtre les accès vers un réseau interne privé et rend un serveur web, placé dans une zone neutre de type DMZ, accessible depuis un réseau externe public (Internet).  
Bien qu'il soit préférable de déployer cet environnement pour tester ces règles, la tâche principale ici est de définir les règles de sécurité nécessaires.

**CAHIER DES CHARGES :**

- Ton infra dispose seulement de 3 réseaux : WAN, LAN et DMZ.
- Les PC du réseau LAN doivent être autorisés à pinguer le serveur web et toute machine d'Internet.
- Le serveur web doit être accessible depuis Internet sur le port 443 (HTTPS) et depuis le LAN sur les ports 80 et 443 (HTTP et HTTPS).
- Pour administrer le serveur web, seule une machine déployée dans le LAN doit être autorisée en SSH (port 22).
- Les réseaux DMZ et LAN doivent être autorisés à se connecter à Internet pour se synchroniser avec un serveur de temps (NTP).
- Les machines de la DMZ et du LAN peuvent effectuer des requêtes DNS seulement sur le firewall (le firewall fait office de redirecteur).
- L'administration du firewall doit être possible seulement depuis une machine spécifique du LAN (la même machine qui est autorisée à administrer le serveur web).

**TABLEAU DES RÈGLES DE SÉCURITÉ :**  
Rédige ton tableau au format Markdown.  
La ligne d'en-tête de ton tableau doit contenir les titres suivants :

| **Rang de la règle** | **Action** | **Interface** | **Source** | **Destination** | **Port(s)** | **Description** |
| -------------------- | ---------- | ------------- | ---------- | --------------- | ----------- | --------------- |

### 🧐 Critères d'acceptation

Vérifie que ton tableau remplit les critères suivants :

**Règles de Sécurité :**

- Les règles doivent être définies correctement en respectant les besoins spécifiés dans le cahier des charges.
- Chaque règle doit être présentée de manière précise et compréhensible.
- Chaque règle doit inclure une description expliquant son but et sa nécessité.

**Ordre des Règles :**

- Les règles doivent être ordonnées de la plus précise à la moins précise.
- La règle finale doit être une règle de blocage générale.

**Correspondance avec les Besoins :**

- Les règles doivent permettre :
  - Les pings depuis le LAN vers le serveur web en DMZ et vers Internet.
  - L'accès HTTP depuis Internet et le LAN vers le serveur web en DMZ.
  - L'administration SSH du serveur web depuis une machine spécifique du LAN.
  - La synchronisation NTP des serveurs DMZ et LAN avec un serveur NTP public.
  - Les requêtes DNS des serveurs DMZ et des machines du LAN via le firewall agissant comme redirecteur DNS.
  - L'administration du firewall uniquement depuis une machine spécifique du LAN.
