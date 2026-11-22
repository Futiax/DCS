# DCS — Decentralized Communication System

| | |
| --- | --- |
| Document | Manifeste : spécification du protocole |
| Statut | Première version de travail, établie à partir des notes manuscrites et du manifeste de DMS |
| Date | 22 novembre 2026 |
| Objet | Interface offerte au développeur, structure du réseau, algorithmes, structures de données et sécurité de DCS |
| Documents liés | [docs/correspondance-dms.md](docs/correspondance-dms.md), [docs/remarques.md](docs/remarques.md) |

## Préambule

### Objet

DCS fournit au développeur une interface d'échange de paquets entre comptes : **sécurisé**, **décentralisé**, et **sans que l'expéditeur ait à connaître l'adresse IP du destinataire**. Une adresse de compte suffit : DCS la résout, trouve les appareils du destinataire, chiffre, achemine, et conserve ce qui ne peut pas être remis tout de suite.

DCS n'est pas une application. Il ne définit ni conversation, ni message, ni historique, ni carnet d'adresses : il achemine des charges utiles opaques entre comptes et offre, au choix de l'application, le profil de sécurité qui les protège (IV.7). Une messagerie en est le premier usage, mais non le seul : synchronisation entre appareils d'un même utilisateur, flotte d'objets connectés, échange entre services sans adresse publique stable.

### Position par rapport à DMS

[DMS](https://github.com/Olim0000/DMS) (*Decentralized Message System*) est une messagerie décentralisée dont la spécification est achevée et le code partiellement écrit. DCS en extrait la part qui ne dépend pas de la messagerie : le réseau, les identités, les boîtes aux lettres, les tunnels et le chiffrement de bout en bout. La cible est que **DMS devienne une application de DCS**, et que son manifeste ne conserve que ce qui relève de la messagerie.

Ce manifeste reprend donc la théorie de DMS là où elle s'applique sans changement, et ne la réécrit pas : il la cite. Ce qui change, parce que DCS s'adresse à un développeur et non à un utilisateur, est signalé comme tel. La correspondance mécanisme par mécanisme figure dans [docs/correspondance-dms.md](docs/correspondance-dms.md).

### Numérotation

Les sections sont citées par leur numéro dans toute la documentation, dans les commentaires du code et dans les audits : « IV.4 », « II.2.b ». Ces numéros sont stables : une section peut être réécrite, elle n'est jamais renumérotée.

**La numérotation de DCS reprend celle du manifeste de DMS, section par section** : I. Structure du réseau, II. Algorithmique, III. Structures informatiques, IV. Sécurité. Une citation « IV.4 » désigne donc les boîtes aux lettres dans les deux documents. Seule la section V diffère : *Fonctionnalités* dans DMS, *Interface du développeur* dans DCS. Quand l'ambiguïté est possible, la citation est préfixée : « DMS IV.7 ».

### Contraintes de conception

Les six premières contraintes sont celles de DMS, inchangées. Les deux dernières sont propres à DCS.

1. **Un nœud est un compte.** L'identifiant de nœud est l'adresse du compte. Il n'existe ni clé de nœud distincte du compte, ni boîte pseudonyme tournante.
2. **Le serveur est optionnel.** Toutes les fonctions doivent être assurées pour un compte qui ne dispose que d'appareils fréquemment hors ligne : être joint par un inconnu, recevoir ses paquets, révoquer un appareil volé, récupérer son compte. Un serveur améliore la disponibilité ; aucune garantie ne repose sur lui seul.
3. **Aucune construction cryptographique nouvelle.** Les profils asymétriques sont ceux de Signal, repris sans modification dans sa bibliothèque (IV.7). Les profils symétriques n'emploient que des primitives normalisées. Les fonctions que Signal confie à son serveur central sont confiées au réseau, au moyen de schémas publics (Noise, hashcash, circuits de Tor).
4. **Ni mixnet ni trafic de couverture.** Les paquets empruntent des tunnels rapides (IV.5), lorsque l'application les demande. Ces tunnels ne protègent pas les relations contre un observateur global.
5. **Le bootstrap est personnel.** Chaque déploiement entre dans le réseau par un serveur qu'il administre ou qu'administre un tiers de confiance. Il n'existe pas de liste publique.
6. **Le noyau d'abord.** Le noyau Kademlia (I, II, III) est construit et testé sans les mécanismes de la section IV, qui s'ajoutent ensuite (IV.11).
7. **DCS ne décide pas à la place de l'application.** Le profil de sécurité, la présence d'un tunnel, le nombre de relais, la politique de reprise sur échec sont des choix de l'application. DCS fournit un défaut sûr pour chacun, et refuse les combinaisons dont il ne peut pas énoncer la garantie.
8. **DCS ne transporte que des octets.** Il n'interprète jamais la charge utile. Il ne définit ni format d'application, ni notion de conversation, de groupe ou de contact au-delà de ce que le chiffrement et le contrôle d'accès à une boîte exigent (IV.4, IV.7).

La contrainte 8 trace la frontière de ce document : tout mécanisme qui demande à connaître le *sens* d'une charge utile relève de l'application, non de DCS.

### Vue d'ensemble

Le parcours d'une charge utile d'un compte expéditeur vers un compte destinataire comporte six étapes. Chaque compte possède une adresse, dont l'obtention a coûté une preuve de travail (IV.2), et un ou plusieurs appareils (V.1).

1. **Canal.** L'application ouvre un *canal* vers une adresse de compte, en choisissant un profil de sécurité (IV.7) et, le cas échéant, un tunnel (IV.5). L'adresse suffit : DCS résout la *fiche* du destinataire par un lookup (II.2.a), et y trouve la liste de ses appareils et leurs adresses réseau.
2. **Chiffrement.** DCS chiffre la charge utile une fois **pour chaque appareil** du destinataire et pour chacun des autres appareils du compte local, selon le profil du canal. Chaque *copie* est scellée : hors de l'appareil destinataire, elle ne révèle ni son expéditeur, ni sa nature.
3. **Découpage et émission.** Chaque copie est découpée en paquets de taille fixe L et émise, directement ou par un *tunnel* de ℓ relais tirés au hasard (IV.5) : aucun relais ne connaît alors à la fois l'expéditeur et le destinataire.
4. **Remise.** Si l'appareil visé est en ligne, la copie lui est remise directement et il en accuse réception par une signature.
5. **Dépôt.** Dans le cas contraire, la copie est confiée à un *gardien* : le serveur de compte du destinataire s'il en possède un, à défaut les nœuds de sa *boule*, c'est-à-dire les nœuds dont l'identifiant est proche de l'adresse du destinataire (I.1, IV.4).
6. **Relève et remontée.** À son retour en ligne, l'appareil destinataire *relève* sa boîte auprès des gardiens, ouvre les copies qui lui sont destinées, en accuse réception — les gardiens les suppriment alors — et DCS remet à l'application la charge utile, l'adresse de l'expéditeur et le canal dont elle relève.

L'étape 1 est la raison d'être de DCS : l'application ne manipule jamais d'adresse IP, ni à l'émission, ni à la réception.

### Vocabulaire

Le tableau suivant définit les termes propres à DCS. Ils sont employés dans ce sens exclusif dans toute la documentation. Les termes communs à DMS y ont le même sens.

| Terme | Définition |
| --- | --- |
| Compte | Identité DCS. Son **adresse** est son identifiant de nœud : 256 bits, écrits en 64 caractères hexadécimaux (IV.2). |
| Appareil | Installation de DCS rattachée à un compte. Chaque appareil exécute un nœud ; tous les appareils d'un compte portent le même identifiant, celui du compte. |
| Appareil maître | Appareil qui détient le secret du compte. Il est seul habilité à signer la liste des appareils (IV.2). |
| Fiche | Données publiques d'un compte : preuve d'identité, journal de rotation, liste des appareils signée, adresse réseau signée de chaque appareil (III.1). |
| Journal de rotation | Chaîne des clés d'identité successives d'un compte, qui lie son adresse à sa clé en vigueur (IV.2). |
| Boule | B(id, ε_β) : ensemble des nœuds situés à une distance cyclique au plus égale à ε_β de l'adresse d'un compte, soit environ β nœuds (I.1). |
| Boîte aux lettres | Paquets conservés pour un compte dans l'attente de ses appareils (IV.4). Abrégé en « boîte ». |
| Gardien | Nœud qui conserve la boîte d'un compte : un nœud de sa boule, ou son serveur de compte. |
| Remise | Envoi d'une copie à l'appareil destinataire lui-même, en ligne. L'appareil en accuse réception par une signature. |
| Dépôt | Envoi d'une copie à un gardien, lorsque l'appareil destinataire ne répond pas. |
| Relève | Opération par laquelle un appareil récupère auprès des gardiens les copies en attente, puis en accuse réception. |
| Charge utile | Suite d'octets confiée par l'application. DCS ne l'interprète jamais (contrainte 8). |
| Copie | Charge utile chiffrée pour **un** appareil, scellée, découpée en paquets (IV.7). |
| Paquet | Unité de transport, de taille fixe L (IV.5). |
| Canal | Relation d'échange entre le compte local et un correspondant — un compte, ou un ensemble de comptes pour un canal de groupe. Un canal porte un profil de sécurité, une option de tunnel, et l'état cryptographique nécessaire (III.3). |
| Profil de sécurité | Niveau de protection d'un canal, choisi par l'application parmi les cinq de IV.7 : `raw`, `asym`, `sym`, `asym-groupe`, `sym-groupe`. |
| Lien | Canal chiffré et authentifié entre deux nœuds voisins (IV.8). À ne pas confondre avec un canal, qui lie deux comptes. |
| Tunnel, relais, sortie | Chemin de ℓ relais entre un appareil et sa cible ; la sortie est le dernier relais (IV.5). Le terme « relais » ne désigne que ces nœuds. Synonyme de « circuit » dans DMS. |
| Clé de boîte | Clé qui autorise un dépôt dans la boîte d'un compte sans preuve de travail (IV.4). |
| Dépôt d'inconnu | Dépôt dépourvu de signature de boîte, accompagné d'une preuve de travail coûteuse et placé dans une file distincte (IV.4). C'est la *demande de contact* de DMS, dépouillée de son sens applicatif. |
| Pré-clé | Clé publique déposée à l'avance, qui permet d'ouvrir une session avec un appareil hors ligne (IV.7). |
| Session | État de chiffrement entre **deux appareils** (IV.7). |
| Épingle | Journal de rotation et liste des appareils d'un autre compte, tels qu'un appareil les a retenus afin de refuser tout retour en arrière (IV.2). |
| Serveur de compte | Appareil d'un compte, de type serveur, toujours en ligne (V.1). Optionnel. |
| Bootstrap | Compte à part entière servant de point d'entrée dans le réseau (V.4). |
| Application | Le logiciel bâti sur DCS. DMS en est le premier exemple. |

### Notations

| Symbole | Définition |
| --- | --- |
| m | Nombre de bits d'un identifiant : m = 256. L'espace des clés compte 2^m identifiants (III.4). |
| n | Nombre de nœuds actifs dans le réseau. Chaque nœud n'en connaît qu'une estimation (II.1). |
| k | Taille d'un bucket de la table de routage (Kademlia). |
| α | Nombre de requêtes qu'un lookup maintient en cours simultanément. |
| q | Nombre de chemins disjoints d'un lookup (IV.3). |
| β | Nombre visé de nœuds actifs dans une boule. Constante du réseau. |
| ε_β | Rayon d'une boule dans l'espace cyclique des clés. Variable : chaque nœud le déduit de β et de son estimation de n. |
| TTL | Durée maximale de conservation d'un paquet par un gardien. |
| I | Instabilité du réseau : rythme auquel les nœuds arrivent et partent. |
| ℓ | Nombre de relais d'un tunnel (IV.5). ℓ = 0 : émission directe. |
| L | Taille fixe d'un paquet (IV.5). |
| W, z | Fonction coûteuse en mémoire et difficulté de la preuve de travail d'une adresse (IV.2). |
| H, H' | Deux fonctions de hachage de 256 bits indépendantes : un même hachage, deux préfixes de domaine. |
| a | Nombre d'appareils d'un compte. |
| c | Nombre de copies d'un envoi : a du destinataire + a de l'expéditeur − 1 pour un canal à deux (IV.7). |
| p | Nombre de membres d'un canal de groupe. |

## I. Structure du réseau

### 1. Structure de base

Le réseau reprend la structure de Kademlia (Maymounkov et Mazières, 2002) : identifiants de m bits, table de routage en k-buckets, lookups itératifs. **DCS n'est pas une table de hachage distribuée** : les mécanismes propres au stockage clé-valeur — `STORE`, `FIND_VALUE`, republication périodique des valeurs, cache le long du chemin de lookup — sont retirés. Ce qui est conservé est ce qui tient le réseau : entretien des tables de routage, rafraîchissement des buckets, remplacement des nœuds défaillants, et `FIND_NODE`, qui seul sert à résoudre une adresse en appareils.

Ce retrait est la raison d'être du choix de Kademlia : DCS n'a besoin que de sa fonction d'annuaire — « quels nœuds sont proches de cette clé » — et le reste du protocole est un coût sans contrepartie.

**Deux distances.** Le routage (buckets, lookups) utilise la distance XOR de Kademlia. Les boules sont définies par la distance cyclique : les identifiants sont considérés comme des entiers modulo 2^m, et 0 est voisin de 2^m − 1.

```math
d(x,y) = \min\big(|x-y|,\; 2^m-|x-y|\big)
```

```math
B(c, r) = \{\, x : d(x,c) \le r \,\}
```

La boule B(c, r) est l'intervalle [c − r, c + r] pris modulo 2^m. Elle contient 2r + 1 identifiants, soit 2ε_β + 1 pour r = ε_β. Le schéma suivant représente deux boules de rayon 2 ; la boule de centre 0 se prolonge à l'extrémité de l'espace des clés.

```text
 2^m−2  2^m−1    0      1      2   |   3      4      5      6      7
 [------- boule de centre 0 ------]
                                   [------- boule de centre 5 ------]
```

**Rayon d'une boule.** β est une constante du réseau ; ε_β est une variable. Chaque nœud détermine ε_β à partir de son estimation de n (II.1), de sorte qu'une boule contienne environ β nœuds actifs :

```math
\beta \approx n \cdot \frac{2\,\varepsilon_\beta + 1}{2^m}
```

ε_β détermine également la plage d'identifiants à parcourir pour trouver les nœuds d'une boule. Deux nœuds n'ont pas la même estimation de n, donc pas le même ε_β : leurs boules autour d'un même compte ont le même centre et sont emboîtées (IV.4).

**Rôle de la boule.** La boule est ce qui permet d'écrire à un compte dont tous les appareils sont éteints, sans aucun serveur : elle joue le rôle de boîte de réception du compte et conserve ses pré-clés (IV.4, IV.7). C'est le seul mécanisme de DCS que l'application ne peut pas désactiver, puisque la contrainte 2 en dépend.

### 2. Relations entre quantités

Les paramètres k, β, TTL et ℓ sont des grandeurs choisies. Les complexités S (mémoire), T (temps), N (réseau) et l'instabilité I sont des grandeurs subies. La relation fondamentale est l'échange entre mémoire et temps. Le schéma suivant indique le sens de variation de chaque grandeur subie en fonction de chaque paramètre.

```mermaid
flowchart LR
  subgraph Sources
    k["k (taille des buckets)"]
    beta["β (réplication)"]
    ttl["TTL (durée de conservation)"]
    l["ℓ (relais par tunnel)"]
  end
  subgraph Puits
    S["S (mémoire)"]
    T["T (temps)"]
    N["N (réseau)"]
    I["I (instabilité)"]
  end
  k -->|"+"| S
  beta -->|"+"| S
  ttl -->|"+"| S
  k -->|"+"| N
  beta -->|"+"| N
  l -->|"+"| N
  l -->|"+"| T
  I -->|"+"| N
  k -->|"−"| I
  beta -->|"−"| I
  ttl -->|"−"| I
  S <-->|"échange"| T
```

ℓ s'ajoute aux paramètres de DMS parce qu'il devient, dans DCS, un choix de l'application : il multiplie par ℓ + 1 le trafic d'un envoi et ajoute ℓ sauts à sa latence, sans rien apporter au réseau.

### 3. Ordres de grandeur

Les estimations détaillées — table de routage, lookups, conservation des boîtes, tunnels, relève, latence, coût d'une attaque Sybil — sont celles du manifeste de DMS, section I.3, et ne sont pas reproduites ici : elles ne dépendent pas de l'usage applicatif. Elles restent à confirmer par simulation.

Deux grandeurs changent de statut dans DCS, parce qu'elles dépendent de choix de l'application.

| Grandeur | Dans DMS | Dans DCS |
| --- | --- | --- |
| Nombre de copies par envoi | c = a + a′ − 1, imposé par le multi-appareil | identique pour les profils `asym` et `sym` ; p × a pour les profils de groupe. Une application mono-appareil (objet connecté, service) retombe à c = 1 |
| Trafic d'un envoi | (ℓ + 1)·L avec ℓ = 3 | (ℓ + 1)·L avec ℓ choisi par l'application : L pour un canal direct, 4·L pour un tunnel de trois relais |

Un repère utile : avec L = 2 Ko, β = 20 et ℓ = 3, un envoi d'une charge utile tenant dans un paquet coûte 8 Ko à l'expéditeur s'il est remis directement, et 40 Ko s'il doit être déposé dans une boule. **Le dépôt est cinq fois plus cher que la remise** : une application dont les deux extrémités sont rarement en ligne en même temps doit être dimensionnée sur le dépôt, non sur la remise.

## II. Algorithmique

### 1. Estimation de la taille du réseau

Un nœud estime seul la taille du réseau, sans coordination globale.

1. Il choisit plusieurs cibles dans l'espace des clés : son propre identifiant, et d'autres cibles tirées au hasard, afin qu'un attaquant qui l'entoure ne fausse pas l'estimation (IV.3).
2. Pour chaque cible i, il recherche les nœuds les plus proches au sens de la distance cyclique. Il en trouve c_i, dont le plus éloigné est à la distance d_i de la cible.
3. Chaque cible fournit une densité : c_i − 1 nœuds dans un intervalle de 2·d_i identifiants. Il regroupe les échantillons et extrapole à l'ensemble de l'espace des clés :

```math
\hat n = \frac{\sum_i (c_i - 1)}{\sum_i 2\,d_i / 2^m}
```

4. Il renouvelle l'estimation périodiquement. L'erreur relative vaut environ 1/√Σ(c_i − 1) : 100 nœuds découverts pour ±10 %, 400 pour ±5 %.

Le nœud déduit de n̂ le rayon ε_β des boules (I.1). Ces lookups vers des adresses aléatoires alimentent également sa réserve de relais (IV.5).

### 2. Opérations

Les opérations appliquent les mécanismes de la section IV : identités vérifiées, tunnels, profils de sécurité. Elles sont nommées d'après ce qu'elles font du point de vue du réseau, et non de l'application.

**a) RESOLVE** — résoudre une adresse de compte en appareils joignables.

1. Si la fiche du compte visé n'est pas en cache, l'appareil la recherche par un lookup de son adresse, sur q chemins disjoints (IV.3), acheminé par le tunnel du canal lorsque le canal en possède un (IV.5).
2. Il vérifie la fiche (IV.2) : égalité H(w) = adresse, z bits nuls de H'(w), signatures du journal, de la liste des appareils et des adresses réseau, puis W une seule fois par adresse.
3. Il la compare à son épingle, s'il en détient une : un journal plus court ou divergent est refusé ; un journal plus long met l'épingle à jour (IV.2).
4. Il obtient la liste des appareils, leurs clés et leurs adresses réseau. **C'est la seule étape où une adresse IP apparaît**, et elle n'est jamais remontée à l'application.

**b) JOIN** — entrer dans le réseau (GET_CONTACT dans DMS).

1. Le nœud envoie une requête à son bootstrap, ou à chacun de ses bootstraps s'il en connaît plusieurs (V.4).
2. Le bootstrap calcule les positions des k-buckets du demandeur, les remplit avec les nœuds qu'il connaît, puis répond. Il ne relaie pas la requête vers d'autres nœuds : il n'amplifie pas le trafic.
3. Le nœud complète ses buckets par ses propres lookups sur q chemins disjoints : d'abord vers son propre identifiant, puis pour chaque bucket.
4. Un nœud n'est admis dans la table qu'après avoir répondu depuis l'adresse de sa fiche, et une fois sa preuve de travail vérifiée (IV.2, IV.3).

**c) SEND** — remettre une charge utile à tous les appareils d'un compte destinataire.

1. **Résolution.** RESOLVE sur l'adresse visée (II.2.a).
2. **Appareils visés.** Chaque appareil de la liste du destinataire, et chacun des autres appareils du compte local (IV.7).
3. **Sessions.** Pour chaque appareil avec lequel le canal n'a pas de session, et si le profil en requiert une, une pré-clé de cet appareil est obtenue par un tunnel : auprès de l'appareil lui-même s'il est en ligne, à défaut auprès de son serveur de compte, à défaut auprès de sa boule (IV.7).
4. **Copies.** La charge utile est chiffrée une fois par appareil visé selon le profil du canal, scellée, puis découpée en paquets de taille fixe L.
5. **Remise.** Chaque copie est envoyée à l'appareil visé. L'appareil en accuse réception par une signature.
6. **Dépôt.** En l'absence d'accusé signé, la copie est déposée chez un gardien du compte destinataire, accompagnée d'une signature de la clé de boîte de ce compte (IV.4) : chez son serveur de compte si l'un d'eux répond, à défaut chez les β nœuds de sa boule. Les gardiens la conservent au plus pendant le TTL.
7. **Inconnu.** Un expéditeur qui ne détient pas la clé de boîte du destinataire ne peut émettre qu'un *dépôt d'inconnu* : une seule charge utile, accompagnée d'une preuve de travail coûteuse, placée par le gardien dans une file distincte (IV.4). DCS la remonte à l'application marquée comme telle ; c'est à l'application de décider ce qu'elle en fait.

**d) FETCH** — récupérer les copies parvenues pendant que l'appareil était hors ligne (GET_MESSAGE dans DMS).

1. À son retour en ligne, l'appareil envoie une requête à chaque gardien de son compte : ses serveurs de compte le cas échéant, et chacun des β nœuds de sa boule. La requête est signée par sa clé d'appareil et porte un nonce, la date et le gardien visé : elle n'est valable qu'une fois (IV.4).
2. Chaque gardien vérifie la requête et renvoie la liste des empreintes des paquets qu'il conserve. L'appareil télécharge chaque paquet une seule fois ; un gardien qui dissimule un paquet détenu par les autres est ainsi détecté.
3. L'appareil tente d'ouvrir chaque copie. Celles qui sont scellées pour un autre appareil du compte ne s'ouvrent pas : il les laisse en place.
4. Il envoie un accusé de réception signé pour les copies qu'il a ouvertes ; les gardiens ne suppriment un paquet qu'à ce moment.
5. DCS remonte à l'application chaque charge utile ouverte, avec l'adresse de son expéditeur et le canal dont elle relève.

## III. Structures informatiques

1. **Fiche.** La fiche est publique et décrit un compte (IV.2). Elle contient : la preuve d'identité, constituée de w, résultat de la preuve de travail, et des deux valeurs dont il dépend, P₀ et H(R₁) ; le journal de rotation, d'où se déduit la clé P en vigueur ; la liste des appareils, signée par P ; l'adresse réseau (IP, port) de chaque appareil, signée par cet appareil. La liste des appareils indique pour chacun sa clé d'appareil, son type (mobile ou serveur, V.1), sa participation au relais, sa clé d'identité Signal et son numéro d'appareil (IV.7). Elle porte également les clés publiques de boîte (IV.4), sa version, sa date d'expiration et l'identifiant d'algorithme de chaque clé (IV.10). Elle ne comporte aucun ordre de priorité : tous les appareils reçoivent leur copie. Les pré-clés n'en font pas partie : elles constituent un paquet distinct (IV.7).

   C'est la structure que les notes désignent par « *un compte est défini publiquement par une adresse publique et des adresses d'appareils* » : l'adresse publique est l'identifiant de 256 bits, les adresses d'appareils sont les entrées signées de la liste.

2. **Table de routage.** Formée des k-buckets de Kademlia. Chaque contact porte les éléments nécessaires à la vérification de sa preuve de travail : w, IP, port, P₀ et H(R₁), soit ≈ 120 octets (IV.3). Une entrée ne conserve qu'une adresse réseau par compte : la dernière adresse vérifiée depuis laquelle l'un de ses appareils a émis. Les autres appareils du compte se retrouvent par sa fiche.

3. **État d'un canal.** Un canal porte : l'adresse du correspondant (ou la liste des membres pour un canal de groupe), le profil de sécurité, l'option de tunnel et ℓ, l'épingle du correspondant (IV.2), la clé de boîte reçue de lui, et l'état cryptographique du profil — une session par appareil correspondant pour les profils asymétriques, la clé partagée et ses compteurs pour les profils symétriques. L'état est chiffré sur l'appareil et n'est transmis qu'aux autres appareils du compte.

   **Ce que DCS ne conserve pas :** aucun historique de charges utiles, aucun nom, aucune notion de relation acceptée ou refusée. Une charge utile remise à l'application est oubliée. L'application tient ce dont elle a besoin (contrainte 8).

4. **Espace des clés.** m = 256 bits, soit la taille des hachages dont sont issus les identifiants (IV.2). C'est le choix des notes : *« il faut d'abord se placer sur un ensemble de clés de m bits, on prendra m = 256 »*.

## IV. Sécurité

Cette section définit les adversaires considérés (IV.1), les mécanismes de protection (IV.2 à IV.8), leurs paramètres (IV.9), la résistance au quantique (IV.10), l'ordre de mise en œuvre (IV.11) et la chaîne de production (IV.12). Les sous-sections IV.1 à IV.5 et IV.8 à IV.12 reprennent celles de DMS ; **IV.7 est la section propre à DCS**, car le choix du profil de sécurité y est rendu à l'application.

**Principes.**

- **Données publiques.** Un identifiant de nœud est un compte, et sa fiche donne l'adresse IP de ses appareils : la participation d'un compte au réseau, et sa localisation réseau, sont publiques. Ce risque est accepté : en l'absence de serveur central, il n'existe pas d'autre moyen de joindre un appareil.
- **Données protégées.** La charge utile est protégée par le profil du canal, dès lors qu'il n'est pas `raw`. Les relations (qui communique avec qui) ne sont protégées que si le canal emprunte un tunnel, et seulement face à un observateur partiel.
- **Défaut sûr.** Un canal ouvert sans choix explicite est un canal `asym` avec tunnel à ℓ = 3. Les profils plus faibles sont accessibles, jamais par défaut (contrainte 7).

**Couches de chiffrement d'un paquet.** La charge utile est chiffrée pour l'appareil destinataire et scellée (IV.7), puis enveloppée d'une couche par relais du tunnel (IV.5) ; chaque saut entre deux nœuds est en outre chiffré par le lien (IV.8). Chaque relais retire sa couche et elle seule.

```text
┌─ Lien entre deux nœuds (IV.8) ────────────────────────────────────┐
│ ┌─ Couche du relais 1 (IV.5) ───────────────────────────────────┐ │
│ │ ┌─ Couche du relais 2 (IV.5) ───────────────────────────────┐ │ │
│ │ │ ┌─ Couche du relais 3 (IV.5) ───────────────────────────┐ │ │ │
│ │ │ │ ┌─ Enveloppe scellée (IV.7) ────────────────────────┐ │ │ │ │
│ │ │ │ │ ┌─ Profil du canal (IV.7) ──────────────────────┐ │ │ │ │ │
│ │ │ │ │ │ charge utile de l'application                 │ │ │ │ │ │
│ │ │ │ │ └───────────────────────────────────────────────┘ │ │ │ │ │
│ │ │ │ └───────────────────────────────────────────────────┘ │ │ │ │
│ │ │ └───────────────────────────────────────────────────────┘ │ │ │
│ │ └───────────────────────────────────────────────────────────┘ │ │
│ └───────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
        taille fixe L à chaque saut ; ℓ = 0 retire les trois couches de relais
```

Avec le profil `raw`, les deux couches intérieures disparaissent : il ne reste que les relais et le lien. **La sortie du tunnel et les gardiens lisent alors la charge utile en clair.**

### 1. Modèle de menace

| Adversaire | Capacités | Objectif | Parades |
| --- | --- | --- | --- |
| Observateur local (FAI, État) | Observe et bloque le trafic d'un nœud | Lire les charges utiles, bloquer le réseau | Liens chiffrés, transport interchangeable, ponts (IV.8) |
| Observateur global | Observe une grande partie d'Internet | Établir qui communique avec qui en corrélant les flux | Aucune : hors périmètre de DCS (IV.6) |
| Nœuds malveillants | Exploitent de nombreux nœuds ; falsifient les réponses aux lookups ; suppriment des paquets | Capturer une boule, isoler un nœud | Identifiants coûteux (IV.2), tables de routage (IV.3), réplication et signatures (IV.4) |
| Émetteur de dépôts indésirables | Connaît l'adresse d'un compte | Saturer une boîte, épuiser le stockage des nœuds | Dépôts réservés aux détenteurs de la clé de boîte, preuve de travail coûteuse pour les autres, quotas (IV.4) |
| Opérateur de relais | Exploite des relais | Établir qui communique avec qui | ℓ = 3 relais tirés au hasard (IV.5) ; **aucune parade si l'application choisit ℓ = 0** |
| Vol ou saisie d'un appareil | Accès physique | Lire les charges utiles, s'emparer du compte | Stockage chiffré, pré-clés effacées après usage, révocation et rotation (IV.2) |
| Hébergeur d'un serveur de compte | Accès à un appareil du compte, toujours en ligne | Lire les charges utiles, les supprimer | Le serveur est un appareil : il lit sa copie jusqu'à sa révocation ; il ne détient ni le secret du compte ni la clé de rotation ; la boule demeure le recours (IV.4) |
| Application mal configurée | Choisit `raw` ou ℓ = 0 là où il ne faut pas | — | DCS énonce la garantie de chaque profil (IV.7) et refuse les combinaisons dont il ne peut rien dire ; le choix reste celui de l'application (contrainte 7) |
| Coercition légale | Contraint un utilisateur ou un développeur | Obtenir des clés, publier une version compromise | Builds reproductibles et signés (IV.12) |
| Client compromis | Logiciel espion sur l'appareil | Accéder à l'ensemble des données | Hors périmètre |
| Adversaire quantique futur | Enregistre le trafic actuel pour le déchiffrer plus tard | Lire le contenu a posteriori | Chiffrement hybride post-quantique (IV.10) |

La ligne « application mal configurée » est propre à DCS : rendre le profil à l'application crée un adversaire que DMS n'avait pas, puisque DMS imposait son profil. DCS ne peut que rendre le choix explicite, documenté et observable.

### 2. Identités et clés

Identique à DMS IV.2, sans modification : hiérarchie de clés (secret du compte sur l'appareil maître, clé d'appareil et clé d'identité par appareil, clé de rotation sur papier), adresse à preuve de travail, journal de rotation, rotation et son annonce, épinglage, expiration de la liste des appareils, vérification d'une fiche.

```math
w = W(P_0 \,\|\, H(R_1)), \qquad \mathrm{id} = H(w), \qquad \text{valide si } H'(w) < 2^{m-z}
```

Trois conséquences pour une application :

- **L'adresse est auto-certifiante.** Une adresse reçue par un canal sûr (QR code, carte de contact, configuration d'usine d'un appareil) suffit à vérifier toutes les clés présentées ensuite. Une application n'a besoin d'aucune autorité de certification.
- **La création d'un compte coûte du temps** : environ une minute sur un mobile d'entrée de gamme. Une application qui crée des comptes en série (banc de test, flotte provisionnée) doit en tenir compte ; DCS expose les paramètres (W, z) pour un réseau de test.
- **La récupération tient à 24 mots.** C'est l'application qui décide comment ils sont présentés et conservés ; DCS ne les stocke jamais.

### 3. Tables de routage

Identique à DMS IV.3 : adresse vérifiée avant admission, ancienneté plafonnée à ≈ 7 jours avec remplacement tiré au hasard dans le cache, lookups sur q chemins disjoints (S/Kademlia), bootstrap personnel, estimation de n sur plusieurs cibles aléatoires. Ces mesures rendent les attaques Sybil coûteuses ; elles ne les rendent pas impossibles.

### 4. Boîtes aux lettres

Identique à DMS IV.4, à la terminologie près : boule de rayon ε_β et emboîtement des boules, serveur de compte gardien, dépôt réservé aux détenteurs de la clé de boîte, changement de clé et délai de grâce de 24 h, quotas et éviction dans la boîte la plus volumineuse, une copie par appareil, relève signée à usage unique, conservation des pré-clés et de l'identité, coût de la capture d'une boule.

Deux points sont reformulés pour DCS.

- **Dépôt d'inconnu.** DMS appelle *demande de contact* un dépôt dépourvu de signature de boîte. Le mécanisme est inchangé — une seule charge utile, preuve de travail coûteuse liée au paquet, au compte visé et à la date, file distincte de faible capacité chez le gardien — mais DCS ne lui attribue aucun sens : il remonte la charge utile à l'application avec le drapeau « expéditeur non autorisé », et l'application décide. Le déposant joint sa propre clé de boîte afin de permettre la réponse.
- **Clé de boîte.** DCS expose deux opérations : *autoriser* un compte (lui transmettre la clé de boîte par un canal chiffré) et *révoquer* (changer la clé et la redistribuer aux autres détenteurs). Ce que DMS appelle accepter un contact ou bloquer un contact se réduit à ces deux opérations ; la notion de contact reste à l'application.

```mermaid
sequenceDiagram
  participant A as Appareil émetteur
  participant G as Gardiens du destinataire<br/>(serveur de compte, sinon boule)
  participant B as Appareil destinataire
  A->>B: copie pour cet appareil (direct ou par tunnel)
  Note over A: pas d'accusé signé : l'appareil est hors ligne
  A->>G: dépôt signé par la clé de boîte du destinataire
  Note over G: identité valide ?<br/>signature de boîte (sinon : dépôt d'inconnu)<br/>quotas, TTL
  Note over B: revient en ligne
  B->>G: relève signée (nonce, date, gardien visé), à chaque gardien
  G-->>B: empreintes des paquets conservés
  B->>G: demande des paquets non encore reçus
  G-->>B: paquets, une fois chacun
  Note over B: ouvre les copies scellées pour lui
  B->>G: accusé de réception signé
  Note over G: supprime ces paquets
```

### 5. Tunnels

Les notes posent le tunnel **en option** : *« on ajoutera en option du tunneling (Tor) »*. Un tunnel de DCS est le circuit rapide de DMS IV.5 — ℓ relais tirés au hasard, chiffrement en couches, sans délai de mélange — rendu facultatif et paramétrable par canal.

- **Construction, tirage, isolation, réponses signées, politique de sortie** : identiques à DMS IV.5. Les relais sont tirés dans une réserve alimentée par les lookups vers des adresses aléatoires (II.1), jamais par une requête émise pour le tunnel lui-même ; un tunnel ne sert qu'à un usage ; toute réponse qui revient par la sortie est signée par le nœud qui a répondu ; la sortie refuse les adresses de bouclage, privées, de lien local et de multidiffusion.
- **Justification de ℓ = 3** : avec un seul relais, l'opérateur du relais connaît les deux extrémités ; avec deux, un attaquant qui tient le premier relais et un nœud de la boule du destinataire les relie avec une probabilité f et non f² ; avec trois, comme dans Tor, il faut que le premier et le dernier soient tous deux malveillants.
- **ℓ = 0, émission directe.** L'application peut s'en passer : la latence tombe de ℓ sauts, le trafic est divisé par ℓ + 1, les relais ne sont pas sollicités. En contrepartie, les fiches étant publiques, chaque extrémité connaît l'adresse IP de l'autre et leurs FAI observent la relation. DCS impose que ce choix soit explicite et le signale à l'application dans l'état du canal, afin qu'elle puisse en informer l'utilisateur.
- **Trafic qui n'emprunte jamais de tunnel.** L'entretien de Kademlia : entrée dans le réseau, rafraîchissement des buckets, estimation de n, constitution de la réserve de relais, transmission des boîtes entre gardiens. Ce trafic ne révèle aucune relation.
- **Trafic qui emprunte le tunnel du canal, lorsqu'il en a un.** Les copies (remise et dépôt), la relève et ses accusés, le dépôt et la demande de pré-clés, et les lookups relatifs au correspondant — sa fiche, sa boule. Acheminer la copie par un tunnel mais résoudre la fiche en direct ne servirait à rien : les nœuds proches du correspondant sauraient qui le recherche.
- **Risque accepté.** Les relais sont tirés de nouveau environ toutes les 10 minutes. Si une part f des relais est malveillante, chaque tunnel a une probabilité f² d'avoir son premier et son dernier relais malveillants. Le relais de garde fixe n'est pas retenu : un relais quelconque n'offre pas une disponibilité suffisante.
- **ℓ est un paramètre.** ℓ ne doit pas être fixé dans le code : comme k ou β, il doit pouvoir être modifié pour les tests et les simulations. Les paquets conservent la taille L quel que soit ℓ.

```mermaid
sequenceDiagram
  participant A as Expéditeur
  participant R1 as Relais 1
  participant R2 as Relais 2
  participant R3 as Relais 3 (sortie)
  participant B as Appareil destinataire
  Note over A: E_X(…) : chiffré pour X
  A->>R1: E_R1( E_R2( E_R3( copie scellée ) ) )
  Note over R1: voit l'expéditeur et R2, ni R3 ni le destinataire
  R1->>R2: E_R2( E_R3( copie scellée ) )
  Note over R2: voit R1 et R3, ni l'expéditeur ni le destinataire
  R2->>R3: E_R3( copie scellée )
  Note over R3: voit R2 et le destinataire, ni l'expéditeur ni R1
  R3->>B: copie scellée
```

### 6. Réseau parallèle

**Hors périmètre de DCS.** Les tunnels n'arrêtent pas un observateur global. DMS étudie une piste de leurres (DMS IV.6, hors de sa première version) ; elle suppose de fabriquer de faux échanges plausibles, donc de connaître le sens du trafic, ce que la contrainte 8 interdit à DCS. Si elle est retenue, elle sera construite par l'application au-dessus de DCS, qui n'a qu'à ne pas l'en empêcher : à ce titre, DCS doit accepter qu'une application ouvre des canaux et émette des charges utiles sans que rien, dans le protocole, distingue une relation réelle d'une relation fabriquée.

### 7. Profils de sécurité

C'est la section propre à DCS. Les notes la posent ainsi : *« au niveau de la sécurité on propose : du raw (pour les cas d'usage non couverts par les suivants), de l'asymétrique (sur le modèle de Signal, adapté à la décentralisation), du symétrique, de l'asymétrique de groupe (sur le modèle de Sesame), du symétrique de groupe (sur le modèle de Sesame) »*.

Un canal porte exactement un profil, choisi à son ouverture et jamais modifié ensuite : changer de profil, c'est ouvrir un autre canal. Aucune négociation de profil n'a lieu sur le réseau — un attaquant ne peut donc pas forcer un repli vers un profil plus faible.

**Vue d'ensemble.**

| Profil | Ce que l'application fournit | Construction | Ouverture | Copies |
| --- | --- | --- | --- | --- |
| `raw` | rien | aucune. Lien (IV.8) et tunnel (IV.5) seuls | immédiate | 1 par appareil visé |
| `asym` | rien | libsignal : PQXDH, Double Ratchet + SPQR, Sealed Sender | pré-clé du correspondant (IV.4) | c = a + a′ − 1 |
| `sym` | une clé partagée hors bande | AEAD à clé pré-partagée, sous-clé par paquet dérivée par HKDF d'un compteur | immédiate | 1 par appareil visé |
| `asym-groupe` | la liste des membres | Sesame : une session par paire d'appareils | pré-clé de chaque appareil | p × a |
| `sym-groupe` | une clé de groupe partagée, la liste des membres | clé de groupe + signature d'auteur, diffusion par appareil sur le modèle de Sesame | immédiate | p × a |

**Garanties et limites.**

| Profil | Confidentialité | Authenticité | Confidentialité persistante | Auto-réparation | Post-quantique | Ne protège pas de |
| --- | --- | --- | --- | --- | --- | --- |
| `raw` | aucune au-delà du lien | appareil émetteur signé | — | — | — | la sortie du tunnel, les gardiens, tout nœud intermédiaire |
| `asym` | oui | oui, par la session | oui | oui | contenu oui, enveloppe non | la compromission de l'appareil |
| `sym` | oui, tant que la clé tient | oui, par la clé, sans distinguer les détenteurs | non | non | oui si la clé fait 256 bits | la compromission de la clé, qui découvre tout le passé enregistré |
| `asym-groupe` | oui | oui, auteur authentifié par sa session | oui | oui | contenu oui | un auteur qui envoie des contenus différents à des membres différents |
| `sym-groupe` | oui, tant que la clé tient | par la signature d'auteur seule | non | non | oui si la clé fait 256 bits | la compromission de la clé par n'importe quel membre ou appareil |

**a) `raw`.** Aucun chiffrement de bout en bout. La charge utile traverse le lien chiffré (IV.8) et, le cas échéant, le tunnel ; elle est en clair pour la sortie du tunnel, pour les gardiens qui la conservent et pour tout nœud qui la relaie. Chaque paquet reste signé par la clé d'appareil de l'émetteur : l'authenticité de l'appareil est assurée, jamais la confidentialité.

*Usages.* Données publiques par nature (annonce, découverte de service, état d'un nœud) ; et surtout, application qui apporte son propre chiffrement de bout en bout et ne demande à DCS que l'acheminement. C'est le sens de la mention des notes, « pour les cas d'usage non couverts par les suivants » : `raw` est l'échappatoire, non un défaut.

*Règle.* DCS marque un canal `raw` dans son état et refuse d'y transmettre une clé de boîte ou une pré-clé.

**b) `asym` — asymétrique, sur le modèle de Signal.** Le profil complet de DMS, repris sans modification : PQXDH pour l'ouverture, Double Ratchet et ratchet post-quantique SPQR pour la suite, Sealed Sender pour masquer l'expéditeur, Sesame pour le multi-appareil. DCS ne définit aucune de ces constructions : il les emploie par **libsignal** (contrainte 3).

*Ce qu'« adapté à la décentralisation » recouvre.* Signal confie à son serveur central l'annuaire, le stock de pré-clés, les boîtes et le certificat d'expéditeur. DCS les remplace :

| Fonction du serveur de Signal | Mécanisme de DCS |
| --- | --- |
| Annuaire : compte → appareils et clés d'identité | Liste des appareils signée par la clé P du compte (IV.2) |
| Stock de pré-clés | Gardiens du compte, un lot différent par gardien (IV.4) |
| Boîte de chaque appareil | Boîte du compte chez ses gardiens, une copie par appareil (IV.4) |
| Refus d'un envoi qui omet un appareil | Appareils destinataires, qui renvoient leur liste à jour |
| Certificat d'expéditeur signé par le serveur | Émis par le compte lui-même : preuve d'identité, journal et liste signée par P |

*Enveloppe scellée.* Toute copie est scellée pour la clé d'identité de l'appareil destinataire : hors de cet appareil, elle se réduit à une clé publique éphémère suivie d'un chiffré, et deux copies d'une même charge utile n'ont aucun octet commun. Les relais et les gardiens ne peuvent donc pas relier entre eux les destinataires d'un même envoi.

**c) `sym` — symétrique à clé pré-partagée.** Les deux extrémités partagent une clé fournie par l'application, établie hors de DCS : provisionnement d'usine, secret d'un déploiement, dérivation d'un mot de passe, clé scellée dans une image système. DCS chiffre chaque paquet par un AEAD sous une sous-clé dérivée par HKDF de la clé partagée et d'un compteur d'envoi, jamais réutilisée.

*Ce que ce profil achète.* Aucune pré-clé, aucun gardien sollicité à l'ouverture, aucun aller-retour, aucun état de session à conserver ni à synchroniser entre appareils : un objet connecté qui se réveille une seconde par heure peut émettre immédiatement. Le premier envoi d'un canal `asym` suppose au contraire d'obtenir une pré-clé du correspondant, donc de trouver un gardien joignable.

*Ce que ce profil coûte.* Ni confidentialité persistante, ni auto-réparation : la clé compromise découvre tout le trafic passé qui aurait été enregistré, et tout le trafic à venir jusqu'au changement de clé. La révocation d'un participant impose de changer la clé et de la redistribuer hors bande. Tous les détenteurs chiffrant sous la même clé, l'authenticité ne distingue pas deux détenteurs : pour un canal à plus de deux appareils, la signature d'auteur de `sym-groupe` est requise.

**d) `asym-groupe` — groupe asymétrique, sur le modèle de Sesame.** Un canal de groupe n'a pas de clé propre : il est défini par une liste de membres, et une charge utile de groupe est envoyée à chaque appareil de chaque membre comme sur un canal à deux. Chaque copie bénéficie donc des garanties d'une session à deux, et son auteur est authentifié par la session : un membre ne peut pas écrire au nom d'un autre.

*Coût.* p × a copies, chacune d'au moins un paquet : ≈ 1,5 Mo pour 256 membres de 3 appareils. Le nombre de membres est plafonné (IV.9).

*Limite connue, héritée de Signal.* Rien n'empêche un auteur d'envoyer des contenus différents à des membres différents.

*Appartenance.* DCS tient la liste des membres d'un canal de groupe parce que le chiffrement en dépend, et refuse une copie émise par un compte qui n'y figure pas. Tout le reste — qui a le droit de modifier la liste, comment une modification est annoncée, ce qu'est un administrateur — relève de l'application (contrainte 8). DMS fait porter cette autorité au compte créateur, par un numéro de révision ; une autre application peut en décider autrement.

**e) `sym-groupe` — groupe à clé partagée, diffusion sur le modèle de Sesame.** La clé de groupe est fournie par l'application ou distribuée par un canal `asym` ; la diffusion reste une copie par appareil, comme dans Sesame, faute de multidiffusion dans le réseau. Chaque paquet est **signé par la clé d'appareil de son auteur** : sans cette signature, tout membre pourrait écrire au nom d'un autre, puisque tous chiffrent sous la même clé.

*Ce que ce profil achète.* Un seul chiffrement par envoi au lieu de p × a, et aucun état de session par paire d'appareils : pour un groupe de 256 membres, c'est l'écart entre quelques milliers d'opérations de ratchet et une. Les envois restent au nombre de p × a.

*Ce que ce profil coûte.* Ni confidentialité persistante, ni auto-réparation ; la compromission d'un seul appareil membre découvre tout le trafic du groupe ; la révocation d'un membre impose un renouvellement de clé et sa redistribution. **De plus, les copies d'un même envoi partagent leur chiffré** : un gardien ou un relais qui en voit deux apprend que leurs destinataires appartiennent au même groupe — propriété que `asym-groupe` ne donne pas. Le gain de calcul se paie en exposition de la structure du groupe.

*Avertissement.* Ce profil est proche des *Sender Keys*, que DMS a écartées pour l'absence d'auto-réparation et le risque de vues divergentes. Il n'est justifié que là où le coût de `asym-groupe` est prohibitif et où les membres sont administrés par une même partie. Son schéma exact — dérivation par paquet, format du compteur, procédure de renouvellement — reste à arrêter (points ouverts).

**f) Sessions.** Pour les profils asymétriques : une session lie deux appareils, jamais deux comptes, et son état ne quitte pas l'appareil. Deux appareils d'un même compte qui écrivent au même correspondant utilisent chacun leurs propres sessions. Une session dépourvue de ratchet post-quantique est refusée : aucun repli n'est prévu.

**g) Pré-clés.** Pour les profils asymétriques, chaque appareil publie les pré-clés de PQXDH signées par sa clé d'identité : pré-clé signée X25519, pré-clés X25519 à usage unique, pré-clés ML-KEM-1024 à usage unique, pré-clé ML-KEM-1024 de dernier recours. Elles ne figurent pas dans la fiche : chaque appareil les dépose chez les gardiens de son compte, un lot différent par gardien (IV.4). Une demande vise toujours un appareil précis, emprunte le tunnel du canal et porte une preuve de travail modérée. Le secret d'une pré-clé à usage unique est effacé dès le déchiffrement du premier envoi qui l'utilise ; un gardien qui délivre deux fois la même pré-clé à usage unique ne reçoit plus de lot.

### 8. Transport

Identique à DMS IV.8 : lien chiffré et authentifié entre deux nœuds par une poignée de main du type de Noise ou de TLS 1.3, avec échange hybride X25519 + ML-KEM-768 ; chaque extrémité prouve par sa clé d'appareil et sa fiche qu'elle est un appareil de son compte ; cookie d'adresse source sur le modèle de WireGuard avant tout calcul coûteux ; transport interchangeable à la manière des *pluggable transports* de Tor ; ponts pour les réseaux censurés.

Le lien protège **tout** le trafic entre deux nœuds, y compris celui d'un canal `raw` : un FAI ne lit jamais une charge utile. Il ne protège de rien au-delà du saut suivant.

### 9. Paramètres

Valeurs indicatives, à confirmer par simulation.

| Symbole | Définition | Valeur indicative |
| --- | --- | --- |
| m | Bits d'un identifiant | 256 |
| β | Nœuds actifs visés dans une boule (I.1) | 20 |
| k | Taille d'un bucket | 20 |
| α | Requêtes concurrentes d'un lookup | 3 |
| q | Chemins disjoints par lookup (IV.3) | 4 ; 8 si la part de nœuds Sybil dépasse 10 % |
| ℓ | Relais par tunnel (IV.5) | 3 par défaut ; 0 sur demande explicite de l'application |
| L | Taille fixe d'un paquet | 2 Ko |
| W | Argon2id, paramètres fixes et versionnés (IV.2) | mémoire la plus élevée possible sur un mobile d'entrée de gamme (64 Mo) ; ≈ 0,5 s par essai |
| z | Difficulté de la preuve de travail d'une adresse | 7 : ≈ 1 min de création de compte |
| TTL | Conservation d'un paquet par un gardien | 7 jours |
| — | Durée de vie d'un tunnel | ≈ 10 min |
| — | Expiration de la liste des appareils (IV.2) | ≈ 7 jours |
| — | Plafond d'ancienneté d'une entrée de table (IV.3) | ≈ 7 jours |
| — | Quota d'une boîte chez un gardien (IV.4) | ≈ 1 000 paquets et 500 dépôts par heure, par appareil du compte compté au plus 4 ; ≈ 64 Mo par nœud |
| — | Délai de grâce de l'ancienne clé de boîte (IV.4) | 24 h ; aucun après une rotation |
| — | Renouvellement des pré-clés signée et de dernier recours (IV.7) | ≈ 1 semaine |
| — | Pré-clés à usage unique par appareil et par gardien (IV.7) | ≈ 16 de chaque sorte |
| — | Membres d'un canal de groupe (IV.7) | 256 au plus, à confirmer par la mesure de p × a |

Les paramètres du réseau (m, β, k, W, z) définissent le réseau : deux valeurs différentes sont deux réseaux disjoints. Les paramètres de canal (profil, ℓ) sont choisis par l'application, envoi par envoi si elle le souhaite.

### 10. Résistance au quantique

Identique à DMS IV.10. Hachages et clés symétriques sur 256 bits ; liens et tunnels en X25519 + ML-KEM-768 ; profils asymétriques en PQXDH avec ML-KEM-1024, Double Ratchet et SPQR ; enveloppe scellée en X25519 seul, comme chez Signal ; signatures classiques (Ed25519) conçues pour migrer, chaque clé et chaque signature portant un identifiant d'algorithme.

Un point est propre à DCS : **un profil `sym` ou `sym-groupe` n'est post-quantique que si la clé fournie par l'application fait 256 bits et a été établie hors bande**. Si elle est transportée par un canal `asym`, elle hérite des garanties de ce canal ; si elle est dérivée d'un mot de passe, elle n'offre que l'entropie de ce mot de passe. DCS refuse une clé de moins de 256 bits et le documente, mais ne peut rien sur la manière dont elle a été produite.

### 11. Ordre de mise en œuvre

Le noyau Kademlia (I, II, III) est d'abord construit sans aucun mécanisme de la section IV (contrainte 6). Les mécanismes s'ajoutent ensuite dans l'ordre suivant.

1. **Noyau** : identifiants et géométrie (III.4, I.1), table de routage, lookups, estimation de n (II.1), transport sans chiffrement, simulateur.
2. **Identités** : preuve de travail, fiches signées, journal de rotation, épingles (IV.2) ; durcissement des tables (IV.3).
3. **Boîtes** : boules, gardiens, dépôt, relève, clé de boîte, quotas (IV.4) ; liens chiffrés (IV.8).
4. **Profils** : `raw`, puis `asym` par libsignal, puis `sym` ; tunnels (IV.5). Les tunnels arrivent à cette étape : les k-buckets étant remplis, les relais sont disponibles.
5. **Groupes** : `asym-groupe`, puis `sym-groupe` une fois son schéma arrêté.
6. **Interface** : stabilisation de la section V, portage de DMS sur DCS.
7. **Camouflage du transport** (IV.8), là où DCS est bloqué.

Une application peut être écrite dès l'étape 4 ; les étapes 1 à 3 n'offrent rien d'utilisable.

### 12. Chaîne de production

Une bibliothèque compromise à la source compromet toutes les applications qui en dépendent, et leurs utilisateurs : l'exigence est plus forte que pour une application isolée. Les builds sont reproductibles et signés par plusieurs personnes ; chaque version est accompagnée de la liste de ses dépendances (SBOM), où figure la version figée de libsignal (IV.7).

## V. Interface du développeur

Cette section remplace la section V de DMS (*Fonctionnalités*). Elle décrit ce que DCS offre à une application, et ce qu'il lui laisse. Le contrat exact — noms, types, signatures — n'y figure pas : il relèvera d'un document distinct lorsque le code existera.

### 1. Multi-appareil

Une adresse désigne un compte, auquel plusieurs appareils peuvent être rattachés. Chaque appareil est inscrit dans la liste des appareils du compte (III.1) et reçoit sa propre copie de chaque envoi (IV.7) : il n'existe ni appareil principal pour la réception, ni ordre de priorité.

Les notes fixent deux types d'appareils.

| Type | Disponibilité | Rôle |
| --- | --- | --- |
| Mobile | Intermittente | Type par défaut : tout appareil susceptible d'être hors ligne — téléphone, ordinateur, objet connecté |
| Serveur | Permanente | Toujours en ligne, donc toujours joignable. Reçoit sa copie de chaque envoi et conserve la boîte du compte pour les autres appareils (IV.4) |

- **Serveur de compte.** Le serveur de compte est un appareil du compte au même titre qu'un mobile : il figure dans la liste des appareils et n'occupe pas de position propre dans l'espace des nœuds. Il est optionnel (contrainte 2) : il améliore la disponibilité et retire à la boule la conservation de la boîte, mais n'assure aucune garantie que la boule n'assure également.
- **Appareil maître.** Le premier appareil du compte détient seul le secret du compte et signe la liste des appareils (IV.2). C'est en général un mobile, non le serveur.
- **Appairage.** QR code et échange de clés authentifié par mot de passe (PAKE), code à comparer sur les deux écrans, acceptation sur le maître. Le nouvel appareil tire ses propres clés ; le secret du compte n'est jamais transféré. DCS fournit le mécanisme ; l'application fournit la présentation, et décide ce qu'elle transmet au nouvel appareil au-delà des clés.
- **Retrait.** Le maître signe une liste qui ne contient plus l'appareil ; l'appareil retiré en est informé et cesse de fonctionner (IV.2, IV.7).
- **Relais.** Tout appareil relaie par défaut (IV.5) ; l'application peut l'en dispenser — DMS en dispense les iPhone, et n'autorise les mobiles qu'en Wi-Fi.

### 2. Opérations offertes à l'application

| Domaine | Opérations |
| --- | --- |
| Compte | créer (preuve de travail, 24 mots), récupérer par les 24 mots, effectuer une rotation, lire son état |
| Appareils | appairer, lister, retirer, déclarer son type et sa participation au relais |
| Réseau | entrer par un bootstrap, lire l'état du réseau (nœuds connus, n̂, ε_β, gardiens, tunnels ouverts) |
| Canal | ouvrir vers une adresse (profil, ℓ), ouvrir un canal de groupe (membres), fermer, lire son état et ses garanties |
| Autorisation | transmettre sa clé de boîte à un compte, la révoquer et la renouveler |
| Envoi | émettre une charge utile sur un canal ; suivre son acheminement (remise, dépôt, accusé, échec) |
| Réception | recevoir les charges utiles, avec l'adresse de l'expéditeur, le canal et le drapeau « expéditeur non autorisé » ; relever explicitement |
| Paramètres | m, β, k, α, q, ℓ, L, W, z, TTL, pour les tests et les réseaux de simulation |

Deux règles traversent toute l'interface.

- **Aucune adresse IP n'est exposée.** Ni en émission, ni en réception, ni dans l'état du réseau. L'application ne manipule que des adresses de comptes.
- **Chaque canal sait énoncer sa garantie.** L'état d'un canal porte son profil, son ℓ, et la liste de ce qu'il protège et de ce qu'il ne protège pas (IV.7). Une application peut donc l'afficher à l'utilisateur sans réimplémenter le tableau de IV.7.

### 3. Ce que DCS ne fait pas

| Hors périmètre | Pourquoi, et qui s'en charge |
| --- | --- |
| Conversations, historique, accusés de lecture, édition | Sens applicatif : contrainte 8. L'application. |
| Contacts, annuaire par pseudonyme, recherche d'utilisateur | DCS ne connaît que des adresses. Un annuaire est une application de DCS, non une fonction de DCS. |
| Gestion d'un groupe au-delà de sa liste de membres | Rôles, droits, titre, invitations : l'application (IV.7.d). |
| Serveurs communautaires, forum, flux | Applications à part entière (DMS V.2, V.3). |
| Pièces jointes, appels, vidéo | Au-dessus de DCS : ce sont des charges utiles, éventuellement nombreuses. DCS n'offre que le découpage en paquets de taille L. |
| Notifications push | Dépend des passerelles APNs et FCM, donc de l'éditeur de l'application. DCS expose l'événement « une copie vient d'être déposée pour cet appareil » ; l'application en fait ce qu'elle veut. |
| Traversée de NAT | Non traitée, comme dans DMS. Un appareil derrière un NAT joint le réseau mais n'est joignable directement que sur son réseau local ; ce qui lui est destiné attend chez ses gardiens. |
| Interface graphique | L'application. |

### 4. Serveurs bootstrap

Un bootstrap est un nœud toujours en ligne qui constitue un compte à part entière, doté de sa propre fiche et de sa position dans l'espace des nœuds — à la différence d'un serveur de compte, qui est un appareil d'un compte (V.1).

- Il est le point d'entrée dans le réseau (JOIN, II.2.b).
- Il est de confiance par défaut et ne relève pas de la responsabilité du réseau : un bootstrap compromis éclipse ses utilisateurs. Le nouveau nœud reconstruit néanmoins ses buckets par ses propres lookups, ce qui dilue les nœuds Sybil qu'un bootstrap honnête peut contenir.
- Il ne relaie pas les requêtes à la place du nœud.
- Il sert de pont là où DCS est bloqué (IV.8).
- **Il est personnel** (contrainte 5) : celui de l'utilisateur, d'un proche, ou — c'est le cas nouveau qu'ouvre DCS — celui de l'éditeur de l'application pour ses propres utilisateurs. Un éditeur qui fournit le bootstrap de tous ses utilisateurs recrée un point central de disponibilité et d'observation : DCS doit permettre d'en déclarer plusieurs, et l'application doit le dire.

### 5. Applications

DMS est la première application de DCS et son banc d'essai : une messagerie l'exerce sur tous les profils sauf `sym`, sur le multi-appareil, sur les groupes et sur les tunnels.

Les usages suivants orientent les choix de la section IV sans être développés ici : synchronisation entre les appareils d'un même utilisateur (canal du compte vers lui-même, profil `asym`) ; flotte d'objets connectés provisionnés par une même partie (profil `sym`, ℓ = 0, appareils de type mobile fréquemment hors ligne) ; échange entre services sans adresse publique stable (profil `asym`, appareils de type serveur).

## Points ouverts

| N° | Section | Point ouvert |
| --- | --- | --- |
| 1 | IV.7.e | `sym-groupe` : schéma exact à arrêter (dérivation par paquet, compteur, renouvellement de clé, révocation d'un membre). Proximité avec les *Sender Keys*, écartées par DMS : l'intérêt du profil doit être établi avant de l'écrire. |
| 2 | IV.7.c | `sym` : qui produit la clé partagée, et comment une application est empêchée d'en produire une faible. DCS refuse moins de 256 bits ; cela ne suffit pas. |
| 3 | IV.5 | Valeur par défaut de ℓ. Le présent document propose 3, les notes posent le tunnel « en option ». Le défaut doit être tranché : un défaut à 0 est plus économique et plus rapide, mais rend publiques les relations de toute application qui ne se pose pas la question. |
| 4 | IV.7 | Granularité du choix du profil : par canal (retenu ici) ou par envoi. Par envoi permettrait d'émettre une annonce `raw` et une charge utile `asym` sur la même relation, au prix d'une interface plus difficile à énoncer. |
| 5 | V.2 | Forme de l'interface : bibliothèque liée à l'application, ou démon local avec un protocole local ? Le démon partage un nœud, donc une table de routage et des tunnels, entre plusieurs applications ; la bibliothèque isole les applications mais multiplie les nœuds sur une même machine, et donc les comptes. |
| 6 | V.1, IV.2 | Un compte par application ou un compte par utilisateur partagé entre applications ? Un compte partagé relie les usages entre eux aux yeux du réseau ; un compte par application multiplie les preuves de travail. |
| 7 | Préambule | Portage de DMS sur DCS : migration, ou coexistence des deux bases ? Et quelles sections du manifeste de DMS disparaissent au profit de celui-ci. |
| 8 | V.4 | Bootstrap fourni par l'éditeur d'une application : à cadrer, pour ne pas recréer un serveur central de fait. |
| 9 | IV.4, I.3 | Réglage des quotas et confirmation des valeurs de IV.9 par simulation, comme dans DMS. |
| 10 | — | Licence. DMS est sous AGPL-3.0, notamment parce que libsignal l'est. Une bibliothèque sous AGPL impose cette licence à toute application qui s'y lie : c'est une décision lourde pour DCS, qui s'adresse à des développeurs tiers. À trancher avant la première publication. |

## Pistes écartées

Les pistes écartées par DMS le demeurent pour DCS : clés de nœud distinctes du compte, mixnet, trafic de couverture à débit constant, relais de garde fixe, tirage d'un relais par un lookup émis pour le tunnel, liste de relais échangée entre nœuds, relève auprès des β nœuds les plus proches, stockage des boules réservé aux serveurs, chiffrement de bout en bout réalisé hors de libsignal, groupes à clé d'époque, MLS, bootstraps publics, paquet unique remis à un appareil prioritaire.

Les pistes suivantes sont écartées au titre de DCS.

| Piste | Motif |
| --- | --- |
| Table de hachage distribuée complète (`STORE`, `FIND_VALUE`, republication) | DCS n'a besoin que de la fonction d'annuaire de Kademlia (I.1). Le reste est un coût sans contrepartie, et un stockage clé-valeur ouvert est un vecteur d'abus. |
| Négociation du profil de sécurité entre les deux extrémités | Un attaquant forcerait un repli vers le profil le plus faible. Le profil est fixé à l'ouverture du canal, du seul fait de l'application. |
| Profil par défaut `raw` ou tunnel désactivé par défaut | Contraire à la contrainte 7 : le défaut doit être sûr. Les profils faibles restent accessibles, jamais implicites. |
| Interprétation de la charge utile par DCS (types de messages, accusés applicatifs, compression sémantique) | Contraire à la contrainte 8, et chaque champ interprété devient une surface d'attaque et une contrainte de format pour toutes les applications. |
| Exposition des adresses IP à l'application, même en lecture | L'objet même de DCS (I, V.2). Une application qui les voit finit par s'en servir, et la garantie de la section V tombe. |
