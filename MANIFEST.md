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

Les estimations suivantes sont des ordres de grandeur **par nœud**, pour un réseau stable dont les nœuds sont répartis uniformément. Elles doivent être confirmées par simulation. N est exprimé en octets (1 Ko = 1 000 octets).

**Valeurs d'exemple.**

- Réseau : n = 10⁶ nœuds, k = 20, α = 3, β = 20, q = 4, TTL = 7 jours, aller-retour entre deux nœuds RTT = 100 ms.
- Sécurité (IV.9) : ℓ = 3 ; paquets de L = 2 Ko ; W ≈ 0,5 s par essai sur un mobile d'entrée de gamme et z = 7, soit ≈ 1 min pour créer un compte (à mesurer) ; attaquant g ≈ 100 fois plus rapide qu'un mobile d'entrée de gamme, par GPU (à mesurer) ; tous les appareils relaient.
- Comptes : a = 2 appareils par compte. Un envoi entre deux comptes produit donc c = 3 copies (IV.7).
- Tailles : fiche s_f ≈ 0,5 Ko pour deux appareils (III.1) ; contact de table s_t ≈ 120 octets (w, IP, port, P₀, H(R₁), soit les éléments nécessaires à la vérification de la preuve de travail) ; contact compact s_c ≈ 50 octets (identifiant, IP, port) ; empreinte de paquet de 32 octets ; lot de pré-clés d'un appareil chez un gardien ≈ 28 Ko (IV.7.g).

**Deux profils de charge.** DCS ne suppose pas l'usage : les coûts sont donnés pour deux applications opposées.

| Profil de charge | Appareils | Canal | Trafic utile |
| --- | --- | --- | --- |
| Messagerie (le cas de DMS) | a = 2 | `asym`, ℓ = 3 | 600 envois et 600 réceptions par jour et par compte |
| Objet connecté | a = 1 | `sym`, ℓ = 0 | 24 envois d'un paquet par jour |

**Synthèse** (profil messagerie). Les symboles h, ρ et φ sont définis aux points a) à f).

| Poste | T (temps) | S (mémoire) | N (réseau) |
| --- | --- | --- | --- |
| Table de routage | — | k·log₂ n contacts : 50 Ko | ≈ log₂ n lookups par heure : 25 Mo par jour |
| Lookup | h ≈ ln n / ln k sauts : 0,5 s | — | q·α·h·k contacts : 55 Ko |
| Envoi d'une copie | (ℓ + 1) sauts : ≈ 0,2 s | fiches des correspondants en cache | (ℓ + 1)·L : 8 Ko |
| Envoi d'une charge utile | celui d'une copie (les copies partent en parallèle) | une session par appareil correspondant | c copies : 24 Ko avec a = 2 |
| Tunnels | — | — | ≈ 14 Ko par tunnel : 2 Mo par jour et par tunnel maintenu ouvert |
| Relais | — | — | 0,13 à 0,25 Ko/s (0,3 à 0,7 Go par mois) |
| Conservation des boîtes | — | 0 à 64 Mo, borné par les quotas ; ≈ 1,1 Mo de pré-clés en sus | dépôt dans une boule : β·L = 40 Ko |
| Relève (retour en ligne) | T_lookup | — | lookup, inventaires et paquets : quelques Mo par jour d'absence |

Un compte doté d'un seul appareil coûte au réseau ≈ 32 Mo par jour : 25 Mo pour la table de routage, 4,8 Mo pour ses 600 envois, 2 Mo pour un tunnel. Avec deux appareils, chaque appareil en ligne entretient sa table (25 Mo par jour chacun) et chaque envoi produit trois copies (≈ 14 Mo par jour), soit ≈ 68 Mo par jour pour le compte.

**a) Table de routage et lookups.** Environ log₂ n buckets sont non vides, de k contacts chacun. Un contact de table porte les éléments nécessaires à la vérification de la preuve de travail de son adresse (IV.2). Un lookup ne fait circuler que des contacts compacts, vérifiés seulement lorsque le nœud répond (IV.3). À chaque saut, un lookup divise la distance à la cible par environ k : il requiert h sauts, et chaque requête renvoie jusqu'à k contacts compacts.

```math
S_{\text{table}} \approx k \log_2 n \cdot s_t, \qquad h \approx \frac{\ln n}{\ln k}, \qquad T_{\text{lookup}} \approx h \cdot \mathrm{RTT}, \qquad N_{\text{lookup}} \approx q\,\alpha\,h\,k \cdot s_c
```

| k | S_table | h | T_lookup |
| --- | --- | --- | --- |
| 8 | 19 Ko | 6,6 | 0,7 s |
| 20 | 48 Ko | 4,6 | 0,5 s |
| 100 | 240 Ko | 3,0 | 0,3 s |

Ce tableau illustre l'échange entre mémoire et temps de I.2 : multiplier k par 5 multiplie la taille de la table par 5 et retire environ un tiers des sauts. Le rafraîchissement des log₂ n ≈ 20 buckets une fois par heure représente 20 lookups de 55 Ko, soit ≈ 25 Mo par jour : **c'est le premier poste de trafic, et il ne dépend pas de l'usage que l'application fait de DCS.** Un expéditeur conserve en cache la fiche de ses correspondants : il n'effectue un nouveau lookup qu'au premier envoi ou après un échec.

**b) Estimation de n** (II.1). L'erreur relative vaut environ 1/√(nombre de nœuds découverts), comme pour tout comptage : 100 nœuds pour ±10 %, 400 nœuds pour ±5 %. Comme 2ε_β + 1 ≈ β·2^m/n (I.1), ε_β hérite de la même erreur.

**c) Conservation des boîtes.** Une boule compte β nœuds et il existe une boîte par compte : un nœud appartient donc en moyenne à β boules et conserve β boîtes. Si une boîte reçoit ρ_boîte paquets par seconde et qu'un paquet y séjourne T_garde :

```math
S_{\text{boîte}} \approx \rho_{\text{boîte}} \cdot T_{\text{garde}} \cdot L \quad \text{(chez chaque gardien)}, \qquad S_{\text{nœud}} \approx \beta \cdot S_{\text{boîte}}
```

- En l'absence de plafond, un compte de deux appareils, tous deux absents 7 jours, recevrait 1 200 copies par jour, soit 17 Mo chez chacun de ses gardiens.
- Les quotas de IV.4 bornent ce stock : une boîte conserve au plus 1 000 paquets par appareil du compte, compté au plus 4 (IV.9), soit 4 Mo pour deux appareils et 8 Mo au plus ; un nœud conserve au plus 64 Mo toutes boîtes confondues et, au-delà, évince d'abord dans la boîte la plus volumineuse. Une boîte est donc pleine en moins de 2 jours au rythme de 600 copies par jour et par appareil. Au-delà, les dépôts sont refusés et l'envoi échoue chez l'expéditeur.
- Un dépôt dans une boule coûte β copies du paquet, soit 40 Ko, auxquels s'ajoute un lookup de la boule (55 Ko) au premier dépôt ou après un échec. L'envoi à un appareil hors ligne d'un compte sans serveur coûte donc à l'expéditeur ≈ 24 Mo par jour au lieu de 4,8 Mo.

**d) Tunnels et relais.** Chaque paquet d'un canal tunnelé traverse ℓ relais (IV.5). Un tunnel s'ouvre par un échange de clés hybride X25519 + ML-KEM-768 d'environ 2,3 Ko par saut, construit de proche en proche, chaque extension traversant les sauts déjà construits : ≈ 14 Ko par tunnel avec ℓ = 3, soit ≈ 2 Mo par jour pour un tunnel renouvelé toutes les 10 minutes. Un appareil maintient un tunnel pour son compte et un tunnel par correspondant actif (IV.5). Avec n_e comptes émetteurs, n_r nœuds relais et σ paquets émis par compte et par seconde :

```math
\rho_{\text{relais}} \approx \ell \cdot \sigma \cdot \frac{n_e}{n_r}
```

**e) Relève.** À son retour en ligne, un appareil effectue un lookup de sa boule et interroge ses G gardiens : les β nœuds de la boule et, le cas échéant, les serveurs de son compte. Chaque gardien transmet la liste des empreintes des φ paquets qu'il conserve pour le compte, puis chaque paquet est téléchargé une seule fois (IV.4) :

```math
N_{\text{relève}} \approx N_{\text{lookup}} + G \cdot \varphi \cdot 32 + \varphi \cdot L
```

**f) Latence d'un envoi.** Au premier envoi vers un correspondant, T ≈ T_lookup + (ℓ + 1)·RTT ≈ 0,9 s. Ensuite, la fiche étant en cache et le tunnel ouvert, T ≈ (ℓ + 1)·RTT ≈ 0,2 s, ou RTT ≈ 0,1 s pour un canal direct (ℓ = 0). Si l'appareil visé ne répond pas, s'ajoute le délai d'attente de l'accusé avant le basculement vers le dépôt.

**g) Résistance aux attaques Sybil.** Tous les coûts se ramènent à celui d'un compte honnête, acquitté une fois à la création (IV.2) : ≈ 1 min de mobile, ≈ 0,6 s de GPU avec g = 100. La position d'un compte n'étant connue qu'après le calcul de W, placer un nœud dans une boule donnée exige en moyenne n/β créations : 35 jours de mobile ou 8 h de GPU à n = 10⁶, 5 min de GPU à n = 10⁴. Capturer une boule entière, soit y placer β nœuds, coûte β fois plus.

**h) Enseignements.**

1. **L'entretien du réseau domine.** 25 Mo par jour de rafraîchissement de buckets, contre 4,8 Mo de trafic utile pour une messagerie active. Ce coût est le même pour toute application.
2. **Une application légère paie le prix d'un nœud complet.** L'objet connecté du second profil émet 48 Ko par jour et entretient 25 Mo par jour de table de routage, soit 500 fois son trafic utile. C'est disproportionné, et cela pose la question d'un **nœud léger** — qui ne tiendrait pas de table complète et s'en remettrait au serveur de compte ou à un bootstrap pour résoudre les adresses. Ce point n'est pas tranché (points ouverts).
3. **Le dépôt coûte cinq fois la remise** : β·L = 40 Ko contre (ℓ + 1)·L = 8 Ko. Une application dont les deux extrémités sont rarement en ligne en même temps doit être dimensionnée sur le dépôt.
4. **ℓ est le levier le plus direct dont dispose l'application** : il multiplie par ℓ + 1 le trafic et la latence d'un envoi, sans rien apporter au réseau.

Deux grandeurs changent enfin de statut par rapport à DMS, parce qu'elles dépendent de choix de l'application.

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

**Hiérarchie de clés.** Le vol d'un appareil ne doit jamais entraîner la perte du compte.

- *Appareil maître.* Le premier appareil du compte est le seul à conserver le secret s du compte. Le secret s détermine la clé d'identité P (Ed25519), dont l'unique usage est de signer la liste des appareils. Le retrait d'un appareil consiste à signer une liste qui ne le contient plus.
- *Appareils.* Chaque appareil tire lui-même ses deux clés, qui ne le quittent jamais : sa **clé d'appareil** (Ed25519), pour le réseau, et sa **clé d'identité** (IK), pour les profils asymétriques (IV.7). Le maître inscrit les deux clés publiques dans la liste des appareils, signée par P et de validité limitée : cette inscription tient lieu de certificat de l'appareil. La clé d'appareil signe exclusivement l'adresse réseau de l'appareil, ses relèves et ses accusés (IV.4), ses dépôts de pré-clés, ses réponses de nœud (IV.5, IV.8) et, en profil `sym-groupe`, ses paquets (IV.7.e). L'appairage (V.1) ne transfère jamais s.
- *Clé de rotation.* À la création, le compte tire une clé de rotation R₁, indépendante de s, et n'en publie que l'empreinte H(R₁). R₁ est conservée hors ligne, sous la forme de 24 mots, et sur aucun appareil en service.

```mermaid
flowchart TD
  R["R₁ : 24 mots hors ligne<br/>(aucun appareil)"]
  s["s : secret du compte<br/>(appareil maître seul)"]
  P["P : clé d'identité"]
  L["Liste des appareils<br/>signée par P, durée limitée"]
  D1["Appareil 1 :<br/>clé d'appareil, IK"]
  D2["Appareil 2 :<br/>clé d'appareil, IK"]
  U1["Adresse (IP, port), relèves,<br/>accusés, dépôt de pré-clés"]
  U2["Pré-clés, sessions,<br/>enveloppes scellées"]
  s --> P
  R -.->|"rotation : désigne le P suivant"| P
  P -->|"signe"| L
  L -->|"certifie"| D1
  L -->|"certifie"| D2
  D1 -->|"clé d'appareil"| U1
  D1 -->|"IK"| U2
```

Un appareil volé ne livre que ses propres clés, que le maître révoque. Un maître volé livre s, mais non R₁ : la rotation permet de reprendre le compte.

**Adresse et preuve de travail.** L'identifiant de nœud, qui est également l'adresse du compte, dépend du résultat d'une fonction W coûteuse en mémoire (Argon2id), sur m = 256 bits :

```math
w = W(P_0 \,\|\, H(R_1)), \qquad \mathrm{id} = H(w), \qquad \text{valide si } H'(w) < 2^{m-z}
```

```mermaid
flowchart LR
  P0["P₀"] --> C["P₀ ‖ H(R₁)"]
  HR["H(R₁)"] --> C
  C -->|"W (Argon2id), coûteux"| w["w"]
  w -->|"H"| id["identifiant = adresse"]
  w -->|"H'"| t{"H'(w) < 2^(m−z) ?"}
  t -->|"non : nouvelles clés, nouvel essai"| P0
  t -->|"oui"| ok["adresse valide"]
```

- P₀ est la première clé d'identité du compte. La condition H'(w) < 2^(m−z) signifie que H'(w) commence par z bits nuls.
- **La position n'est connue qu'après le calcul de W** : chaque essai, pour obtenir une adresse valide comme pour viser une position, coûte un W complet. Un compte ne choisit donc pas sa place dans l'espace des clés, et c'est ce qui protège les boules (I.3.g).
- Les paramètres d'Argon2id (mémoire, passes, parallélisme) sont fixés et versionnés : **leur modification définit un autre réseau**. La mémoire est la plus élevée que supporte un mobile d'entrée de gamme (64 Mo par exemple), afin de limiter l'avantage d'un GPU ; z est réglé pour que la création d'un compte dure environ une minute sur ce mobile.
- L'adresse est auto-certifiante : quiconque la reçoit par un canal sûr peut vérifier toutes les clés qui lui sont présentées ensuite.

**Journal de rotation.** Le journal lie l'adresse aux clés d'identité successives du compte. L'entrée 0 est (P₀, H(R₁)), liée à l'adresse par la preuve de travail. L'entrée i ≥ 1 est (Rᵢ, Pᵢ, H(Rᵢ₊₁)), signée par Rᵢ ; elle n'est valide que si H(Rᵢ) est l'engagement de l'entrée i − 1. La clé en vigueur est le P de la dernière entrée ; la fiche est toujours transmise avec le journal. L'entrée i porte la clé publique Rᵢ, jamais son secret.

```mermaid
flowchart LR
  id["adresse"] -.-|"preuve de travail"| E0
  E0["Entrée 0<br/>P₀, H(R₁)"] -->|"H(R₁) = engagement"| E1["Entrée 1<br/>R₁, P₁, H(R₂)<br/>signée par R₁"]
  E1 -->|"H(R₂) = engagement"| E2["Entrée 2<br/>R₂, P₂, H(R₃)<br/>signée par R₂"]
```

**Rotation.** La rotation s'applique lorsque le maître est volé, perdu ou suspecté de compromission.

- *Nouveau maître.* L'appareil sur lequel les 24 mots sont saisis devient le nouveau maître : un autre appareil du compte, ou un appareil neuf. Il tire lui-même son secret, d'où le nouveau P, ainsi que la clé de rotation suivante.
- *Données requises.* La rotation ne requiert que la preuve d'identité et le journal, qui sont publics : l'ancien s, resté sur le maître perdu ou volé, n'est pas nécessaire. Un appareil neuf les demande à la boule du compte, qui conserve l'identité de chaque compte sans limite de durée (IV.4).
- *Effet.* L'adresse ne change pas et la preuve de travail n'est pas recalculée. Tout ce que signait l'ancienne clé P est invalidé : le nouveau maître signe une nouvelle liste, limitée aux appareils légitimes.
- *Usage unique.* Chaque Rᵢ ne sert qu'une fois ; la rotation révèle les 24 mots de la clé suivante et impose la destruction du support de Rᵢ.
- *Absence de retour en arrière.* Un nœud refuse toute clé antérieure à la dernière rotation qu'il connaît : une entrée de rang connu n'est jamais remplacée, et un ancien Rᵢ retrouvé est sans effet.
- *Limite.* Un attaquant qui détient le maître peut usurper le compte jusqu'à la rotation, mais ne peut pas l'empêcher : il ne détient pas R₁, et l'empreinte ne la révèle pas.

**Annonce de la rotation.** En l'absence d'annonce, l'ancienne clé P suffirait à usurper le compte auprès de tout correspondant qui n'a pas eu connaissance de la rotation.

- Le nouveau maître annonce la rotation sur chacun de ses canaux ouverts (IV.7), donc à chaque appareil de chaque correspondant ; l'annonce est conservée par un gardien pour les appareils hors ligne. Elle porte le journal complet, la nouvelle liste des appareils et, pour ceux qui la détenaient, une nouvelle clé de boîte (IV.4), l'ancienne étant connue du détenteur de l'ancien maître.
- L'annonce se vérifie de manière autonome, par les signatures des Rᵢ révélés, quel que soit le canal qui la transporte. Elle est renvoyée jusqu'à l'accusé de réception de chaque destinataire.
- Chaque appareil **épingle** le journal de ses correspondants (III.3). Il refuse ensuite toute fiche, toute pré-clé et toute charge utile de ce compte dont le journal est plus court ou divergent. Un journal plus long, reçu par l'annonce ou par une autre voie, met l'épingle à jour.
- Lorsque l'épingle change, les appareils absents de la nouvelle liste deviennent *périmés* : aucune copie ne leur est plus envoyée, et leurs envois sont refusés (IV.7).
- Un compte avec lequel aucun canal n'est ouvert ne reçoit pas d'annonce : il constate la rotation par la fiche que lui fournit la boule.
- **Un canal `sym` ou `sym-groupe` n'est pas protégé par la rotation** : sa clé ne dépend pas de P. La rotation lui est annoncée comme aux autres, mais seul un renouvellement de clé hors bande écarte effectivement un détenteur (IV.7.c).

**Alerte.** Chaque appareil du compte signale à l'application toute modification de la liste des appareils dont il a connaissance (ajout, retrait, changement de clé), et un appareil retiré apprend son retrait. Un attaquant qui détient le maître et ajoute ou retire un appareil est donc détecté. Un attaquant qui ne modifie rien lit sans être détecté les copies destinées au maître : la rotation doit être effectuée dès que le maître fait défaut, sans attendre d'indice.

**Version et expiration.** La liste des appareils porte une date d'expiration signée, de l'ordre de 7 jours : une ancienne liste où figure un appareil révoqué ne peut pas être rejouée durablement. Sa version est le couple (numéro de la dernière rotation, date d'émission) ; une date trop éloignée dans le futur est refusée. Il en résulte que :

- le maître doit renouveler la liste avant son expiration, donc revenir en ligne au moins une fois par durée de validité ;
- une liste expirée ne certifie plus aucun appareil : les appareils du compte ne peuvent plus être joints ni relever. Si le maître ne revient pas, la rotation doit être effectuée ;
- l'identité (adresse, journal) n'expire pas : les gardiens acceptent toujours les dépôts pour ce compte (IV.4), et le compte demeure récupérable par ses 24 mots sans limite de durée ;
- tout appareil du compte republie sa propre adresse réseau lorsque son adresse IP change : cette adresse est signée par sa clé d'appareil, non par P.

**Vérification d'une fiche.** Les contrôles peu coûteux sont effectués en premier : le format, l'égalité H(w) = identifiant, les z bits nuls en tête de H'(w), puis les signatures du journal, de la liste et des adresses. Une fausse fiche qui satisfait le test de H' ne coûte que ≈ 2^z hachages à son auteur : l'égalité W(P₀ ‖ H(R₁)) = w est donc vérifiée **en dernier**, une seule fois par adresse, puis mise en cache. Un nœud ne vérifie W que s'il en a l'usage : une place libre dans sa table de routage, après le test d'adresse (IV.3), ou un compte dont il conserve la boîte et qui relève ou reçoit un dépôt. Il applique un budget global de vérifications, sans décompte par adresse IP, qu'un attaquant contournerait par les sorties de tunnels ou une plage IPv6.

**Table des clés.**

| Clé | Emplacement | Rôle | Durée de vie |
| --- | --- | --- | --- |
| Secret du compte s et identité P (Ed25519) | Appareil maître | Signe la liste des appareils | Jusqu'à la rotation suivante |
| Rotation Rᵢ | Hors ligne (24 mots) | Signe une rotation (journal) | Usage unique, puis destruction |
| Clé d'appareil (Ed25519) | Chaque appareil ; partie publique dans la liste signée par P | Signe l'adresse de l'appareil, ses relèves, ses accusés, ses dépôts de pré-clés, ses réponses de nœud, ses paquets en `sym-groupe` | Tant que l'appareil figure dans la liste |
| Clé d'identité IK (Curve25519) | Chaque appareil ; partie publique dans la liste signée par P | Profils asymétriques : premier échange, signature des pré-clés, enveloppe scellée (IV.7) | Tant que l'appareil figure dans la liste |
| Pré-clés (X25519 et ML-KEM-1024) | Tirées par chaque appareil ; parties publiques chez les gardiens | Ouverture d'une session avec un appareil hors ligne (IV.7.g) | Usage unique, ou renouvellement hebdomadaire |
| Session | Chaque paire d'appareils d'un canal asymétrique | Chiffrement de bout en bout (IV.7) | Renouvelée en continu |
| Clé de canal symétrique | Fournie par l'application, sur chaque appareil participant | Profils `sym` et `sym-groupe` (IV.7) | Jusqu'au renouvellement hors bande : **DCS ne la fait pas tourner** |
| Clé de boîte (Ed25519) | Partie publique dans la liste ; partie secrète chez les comptes autorisés et les appareils du compte | Autorise un dépôt ou une remise sans preuve de travail (IV.4) | Jusqu'à la révocation suivante ou à la rotation |
| Tunnel (X25519 + ML-KEM-768) | Une clé par saut d'un tunnel (IV.5) | Chiffrement en couches | Quelques minutes |

**Vol ou perte d'un appareil.**

| Situation | Remède |
| --- | --- |
| Appareil secondaire volé, serveur de compte compris | Le maître signe une liste des appareils qui ne le contient plus ; l'expiration élimine les anciennes listes ; les correspondants cessent de lui écrire dès qu'ils ont connaissance de la nouvelle liste (IV.7). |
| Maître volé ou perdu | Rotation au moyen des 24 mots depuis un autre appareil du compte, qui devient le maître. |
| Maître volé ou perdu, seul appareil du compte | Rotation au moyen des 24 mots depuis un appareil neuf. L'adresse est conservée ; tout ce que l'application conservait sur l'appareil est perdu. Les anciens correspondants constatent la rotation par la fiche de la boule. |
| Maître et 24 mots perdus | Le compte est perdu : un nouveau compte doit être créé. |

Trois conséquences pour une application :

- **L'adresse est auto-certifiante.** Une adresse reçue par un canal sûr (QR code, carte de contact, configuration d'usine d'un appareil) suffit à vérifier toutes les clés présentées ensuite. Une application n'a besoin d'aucune autorité de certification.
- **La création d'un compte coûte du temps** : environ une minute sur un mobile d'entrée de gamme. Une application qui crée des comptes en série (banc de test, flotte provisionnée) doit en tenir compte ; DCS expose les paramètres (W, z) pour un réseau de test.
- **La récupération tient à 24 mots.** C'est l'application qui décide comment ils sont présentés et conservés ; DCS ne les stocke jamais.

### 3. Tables de routage

La principale menace d'un réseau Kademlia est l'attaque Sybil : un attaquant crée de nombreux nœuds pour entourer une cible (attaque par éclipse) ou capturer une boule. Les mesures suivantes complètent les identifiants coûteux (IV.2).

- **Adresse vérifiée.** Un nœud n'est admis dans une table qu'à l'adresse réseau depuis laquelle il émet. S'il en annonce une autre, celle-ci est d'abord testée : un nonce envoyé à cette adresse doit revenir signé par la clé de l'appareil. Une adresse inventée, ou celle d'une victime, n'entre donc pas dans les tables, et **DCS ne peut pas servir à saturer une adresse IP tierce**. Un test en échec ne pénalise pas l'entrée déjà présente pour ce nœud.
- **Ancienneté plafonnée.** Comme dans Kademlia, un nœud ancien et toujours actif n'est pas évincé au profit d'un nouveau, mais seulement jusqu'à un plafond de l'ordre de 7 jours (IV.9). Les tables se renouvellent ainsi, ce qui réduit les traces qu'elles conservent. À l'échéance, l'entrée est remplacée par un candidat du cache de remplacement **tiré au hasard**, et non par le plus récent, qu'un attaquant peut fournir en nombre. Le plafond demeure long : l'ancienneté freine également l'entourage d'une cible.
- **Lookups sur q chemins disjoints** (S/Kademlia). Un nœud n'est interrogé que par un seul chemin ; le résultat est exact dès lors qu'un des q chemins ne contient aucun nœud malveillant. Tous les chemins aboutissant aux voisins de la cible, la protection d'une cible repose sur le coût de son entourage (I.3.g).
- **Bootstrap.** Le bootstrap est personnel et de confiance (V.4) : un bootstrap compromis éclipse ses utilisateurs, risque accepté. Le nouveau nœud reconstruit néanmoins ses buckets par ses propres lookups, ce qui dilue les nœuds Sybil que la table d'un bootstrap honnête peut contenir.
- **Estimation de n** (II.1). L'estimation porte sur plusieurs cibles tirées au hasard, et non sur le seul voisinage du nœud. Pour la fausser, un attaquant devrait placer des nœuds autour du nœud visé **et** autour de ces cibles, chacun au prix d'une preuve de travail.

Ces mesures rendent les attaques Sybil coûteuses ; elles ne les rendent pas impossibles. Le coût est chiffré en I.3.g : à n = 10⁶, placer un nœud dans une boule donnée demande ≈ 8 h de GPU ; à n = 10⁴, quelques minutes. **Un réseau DCS jeune, ou le réseau privé d'une application, est donc faiblement protégé** : c'est l'argument le plus fort en faveur d'un réseau unique partagé par les applications plutôt que d'un réseau par application.

### 4. Boîtes aux lettres

Une copie est remise directement à l'appareil visé s'il est en ligne (II.2.c). Dans le cas contraire, elle est conservée dans la boîte du compte par un **gardien** : le serveur de compte, si le compte en possède un, à défaut les β nœuds de la boule B(adresse, ε_β) (I.1). Les gardiens conservent les paquets pendant une durée au plus égale au TTL. En l'absence de serveur, la boule est le seul moyen de joindre un compte hors ligne : elle ne peut donc pas être optionnelle, contrairement au serveur.

- **Boule de rayon ε_β.** L'expéditeur et le destinataire estiment n indépendamment, de sorte que leurs ε_β diffèrent légèrement. Leurs boules ont le même centre et sont donc emboîtées : la plus petite est contenue dans la plus grande (≈ 18 nœuds communs sur 20 pour ±10 % d'erreur sur n), et un seul nœud commun suffit. La règle « les β nœuds les plus proches » n'est pas retenue : un nœud Sybil plus proche y évincerait un nœud honnête, alors que dans une boule de rayon fixé il s'ajoute sans évincer personne. Un nœud accepte de conserver une boîte jusqu'à deux fois son propre rayon, afin de couvrir l'écart entre les estimations.
- **Serveur de compte.** Un appareil de type serveur (V.1) est gardien de la boîte de son compte, selon les mêmes règles qu'un nœud de la boule. L'expéditeur lui confie les copies des appareils hors ligne ; il ne les dépose dans la boule que si le compte ne possède pas de serveur ou si aucun ne répond. Un appareil relève toujours ses serveurs **et** sa boule. Pour un compte dont le serveur est joignable, la boule ne conserve donc aucun paquet, et sa capture ne permet pas de supprimer ses copies. Le serveur demeure optionnel (contrainte 2) : il n'assure aucune garantie que la boule n'assure également.
- **Dépôt réservé aux détenteurs de la clé de boîte.** Le compte possède une clé de boîte (Ed25519), distincte de ses autres clés. La clé publique figure dans sa liste des appareils signée (IV.2). La clé secrète est transmise, par les canaux chiffrés (IV.7), aux comptes que l'application autorise et aux appareils du compte lui-même. Chaque paquet déposé ou remis est signé par cette clé, avec l'empreinte du paquet et le compte visé : la signature est valable chez tous les gardiens et n'est pas réutilisable pour un autre paquet. Tous les détenteurs signent avec la même clé : le gardien constate qu'un dépôt est autorisé, **sans pouvoir en identifier l'auteur**.
- **Changement de la clé de boîte.** La révocation d'un détenteur entraîne le changement de la clé, transmise de nouveau à tous les autres. La liste des appareils porte alors la nouvelle clé publique et, pendant 24 h, l'ancienne : un paquet en cours d'acheminement signé par l'ancienne clé reste accepté. Passé ce délai, un expéditeur refusé conserve son paquet jusqu'à la réception de la nouvelle clé, qui l'attend dans sa propre boîte. Une rotation (IV.2) change la clé sans délai de grâce, l'ancienne étant connue du détenteur de l'ancien maître. Cesser d'écrire à un compte ne change pas la clé : il peut encore déposer sans preuve de travail, mais ne peut pas relever ; seule la révocation y met fin.
- **Dépôt d'inconnu.** Un dépôt dépourvu de signature de boîte est un dépôt d'inconnu. Il ne peut porter qu'une seule charge utile, accompagnée d'une preuve de travail nettement plus coûteuse, liée au paquet, au compte visé et à la date. Le gardien place ces dépôts dans une file distincte, de faible capacité : un inconnu qui la remplit bloque les nouveaux dépôts d'inconnu, **jamais les copies des comptes autorisés**. Le déposant joint sa propre clé de boîte afin de permettre la réponse. DCS remonte la charge utile à l'application avec le drapeau « expéditeur non autorisé » et n'en préjuge rien : c'est l'application qui décide d'y répondre, de l'ignorer, ou d'autoriser l'expéditeur. C'est le mécanisme que DMS appelle *demande de contact*, dépouillé de son sens applicatif.
- **Conservation.** Un gardien n'accepte un dépôt que pour un compte dont l'identité est valide et dont il a vérifié W ; l'expiration de la liste des appareils n'y fait pas obstacle (IV.2). Il vérifie l'empreinte de chaque paquet, limite le nombre de paquets et de dépôts par boîte en proportion du nombre d'appareils du compte, **compté au plus 4** : la liste étant signée par le compte lui-même, y inscrire des appareils est gratuit. Une boîte ne peut donc occuper qu'une part bornée du stockage du nœud. Au plafond global, le gardien n'écarte pas le nouveau dépôt : il évince le plus ancien paquet de la boîte la plus volumineuse, et ne refuse le dépôt que si cette boîte est celle du dépôt. Un compte qui remplit sa propre boîte n'évince ainsi que ses propres paquets. Le gardien supprime tout paquet plus ancien que le TTL. Lorsqu'un nouveau nœud entre dans la boule d'une boîte qu'il conserve, il lui en transmet une copie : les boîtes suivent l'arrivée des nœuds.
- **Une copie par appareil.** La boîte d'un compte reçoit une copie par appareil hors ligne (IV.7). Un dépôt n'indique pas l'appareil auquel il est destiné : chaque appareil relève l'ensemble, ouvre les copies scellées pour lui et n'accuse réception que de celles-ci. Une copie destinée à un autre appareil est conservée jusqu'à l'accusé de cet appareil ou jusqu'au TTL.
- **Relève.** Seuls les appareils du compte relèvent sa boîte (II.2.d). La requête est signée par la clé d'appareil et porte la liste des appareils signée, un nonce, la date et le gardien visé : rejouée auprès d'un autre gardien ou ultérieurement, elle est refusée. L'appareil interroge tous ses gardiens, qui transmettent d'abord la liste des empreintes de leurs paquets : quelques nœuds malveillants ne suffisent pas à faire passer la boîte pour vide. Un gardien ne supprime un paquet qu'après un accusé de réception signé, et refuse ensuite de le reprendre jusqu'au TTL.
- **Pré-clés et identité.** Les gardiens conservent également les pré-clés des appareils du compte (IV.7.g). Les nœuds de la boule conservent en outre l'identité du compte — preuve d'identité et journal de rotation le plus long dont ils aient eu connaissance — **sans limite de durée** : cette conservation permet la récupération d'un compte par ses 24 mots lorsque tous ses appareils sont perdus (IV.2).
- **Capture.** Une boule est fixe : un attaquant peut donc viser celle d'un compte. Il doit y placer des nœuds, au prix de n/β créations de compte chacun, soit 8 h de GPU à n = 10⁶ et 5 min à n = 10⁴ (I.3.g). Il peut alors supprimer des paquets, mais ne peut ni les lire, ni en identifier l'expéditeur — **sauf en profil `raw`**, où le gardien lit la charge utile en clair (IV.7.a). La réplication sur β nœuds limite le risque de suppression ; un serveur de compte joignable le supprime pour son propriétaire.

**Ce que DCS en expose à l'application.** Deux opérations seulement : *autoriser* un compte, c'est-à-dire lui transmettre la clé de boîte par un canal chiffré, et *révoquer*, c'est-à-dire changer la clé et la redistribuer aux autres détenteurs. Ce que DMS appelle accepter ou bloquer un contact se réduit à ces deux opérations ; la notion de contact reste à l'application (contrainte 8).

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

- **Construction.** L'expéditeur ouvre le tunnel de proche en proche, par un échange de clés hybride X25519 + ML-KEM-768 avec chaque relais (IV.10). Un tunnel sert quelques minutes, puis est remplacé ; il l'est immédiatement si un relais disparaît.
- **Tirage des relais.** Un relais n'est **jamais** obtenu par une requête émise pour le tunnel : le nœud interrogé directement juste avant de recevoir le tunnel en connaîtrait l'origine, et la sortie relierait l'expéditeur à ses envois. Chaque nœud tient donc une réserve de relais, alimentée par les lookups qu'il effectue de toute façon vers des adresses tirées au hasard (II.1). Un tunnel tire ses relais au hasard dans la réserve, parmi ceux d'un tour d'estimation antérieur. Le tirage demeure uniforme ; pour le fausser, un attaquant doit placer des nœuds, donc acquitter la preuve de travail (IV.2). Il ne porte jamais sur la table de routage du nœud, biaisée vers sa propre adresse, ni sur ses propres appareils ou ceux du destinataire ; il tient compte de la disponibilité des nœuds.
- **Isolation.** Un tunnel ne sert qu'à un usage. Le nœud maintient un tunnel pour le compte lui-même (lookup de sa boule, relève, accusés, dépôt de ses pré-clés, copies pour ses autres appareils) et **un tunnel par canal**. Une sortie n'observe jamais à la fois le compte qui relève et les comptes auxquels il écrit, ni deux correspondants du même appareil. Le coût est d'un tunnel par canal actif pendant la durée de vie d'un tunnel, au lieu d'un tunnel unique.
- **Réponses signées.** Toute réponse qui revient par la sortie est signée par le nœud qui a répondu, avec sa clé d'appareil, sur la requête et la réponse ; l'accusé d'une remise est signé par l'appareil destinataire, celui d'un dépôt par le gardien. La sortie peut retenir une réponse, mais ne peut pas la forger. En l'absence d'accusé signé, l'expéditeur considère la copie comme non remise et la dépose (IV.4).
- **Politique de sortie.** La sortie ne transmet qu'à une adresse publique. Elle refuse les adresses de bouclage, privées, de lien local et de multidiffusion, en IPv4 comme en IPv6 : à défaut, toute application pourrait lui faire sonder son réseau local.
- **Paquets.** Les paquets sont chiffrés en couches et de taille fixe L, afin que la taille ne distingue ni un envoi d'un autre, ni une position dans le tunnel. Toute modification est détectée.
- **Nœuds relais.** Tout appareil relaie par défaut ; l'application peut l'en dispenser (V.1). Il n'existe pas de liste de relais.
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

**b) `asym` — asymétrique, sur le modèle de Signal.** DCS ne définit aucune construction de bout en bout : toutes proviennent du protocole de Signal, par sa bibliothèque **libsignal**, reprise sans modification (contrainte 3). Le tableau suivant associe chaque besoin au composant qui y répond.

| Besoin | Composant de Signal |
| --- | --- |
| Ouvrir une session avec un appareil hors ligne | PQXDH : échange de clés hybride X25519 + ML-KEM-1024, à partir de pré-clés |
| Chiffrer les envois d'une session | Triple Ratchet : Double Ratchet et ratchet post-quantique SPQR, en parallèle |
| Écrire à tous les appareils d'un compte, ou à un groupe | Sesame : une session par paire d'appareils, une copie par appareil |
| Masquer l'expéditeur et les en-têtes | Sealed Sender : chaque copie est scellée pour l'appareil destinataire |

*Ce qu'« adapté à la décentralisation » recouvre.* Signal confie à son serveur central l'annuaire, le stock de pré-clés, les boîtes et le certificat d'expéditeur. DCS les remplace :

| Fonction du serveur de Signal | Mécanisme de DCS |
| --- | --- |
| Annuaire : compte → appareils et clés d'identité | Liste des appareils signée par la clé P du compte (IV.2) |
| Stock de pré-clés | Gardiens du compte, un lot différent par gardien (IV.4) |
| Boîte de chaque appareil | Boîte du compte chez ses gardiens, une copie par appareil (IV.4) |
| Refus d'un envoi qui omet un appareil | Appareils destinataires, qui renvoient leur liste à jour |
| Certificat d'expéditeur signé par le serveur | Émis par le compte lui-même : preuve d'identité, journal et liste signée par P |

*Premier échange.*

```mermaid
sequenceDiagram
  participant A as Appareil émetteur
  participant G as Gardiens du destinataire
  participant B as Appareil destinataire
  B->>G: pré-clés signées par son IK + fiche<br/>(un lot différent par gardien)
  A->>G: demande d'une pré-clé de cet appareil (tunnel + preuve de travail)
  G-->>A: un paquet de pré-clés, retiré du lot
  Note over A: vérifie journal, liste, signatures<br/>PQXDH → clé de session
  A->>B: première copie scellée, accompagnée de la clé de boîte de l'émetteur<br/>(remise par tunnel, ou dépôt si l'appareil est hors ligne)
  Note over B: ouvre l'enveloppe, vérifie le certificat d'expéditeur<br/>dérive la même clé de session, efface les secrets à usage unique
  Note over A,B: ensuite : Double Ratchet + SPQR
```

*Enveloppe scellée.* Toute copie, la première comprise, est scellée pour la clé d'identité de l'appareil destinataire. Hors de cet appareil, elle se réduit à une clé publique éphémère suivie d'un chiffré : elle ne révèle ni son expéditeur, ni son type, ni son canal, ni l'état du ratchet. Deux copies d'une même charge utile n'ont **aucun octet commun** : les relais et les gardiens ne peuvent pas relier entre eux les destinataires d'un même envoi.

- *Certificat d'expéditeur.* L'enveloppe contient, chiffrés, les éléments d'identification de l'expéditeur : sa preuve d'identité, son journal et sa liste des appareils signée par P, où figure son IK. Le destinataire les vérifie par rapport à son épingle (IV.2). Cette chaîne de confiance est celle d'un serveur de Signal, avec pour racine la clé P de chaque compte.
- *Reconnaissance.* Un appareil tente d'ouvrir chaque copie reçue avec sa propre IK. Une copie qui ne s'ouvre pas est destinée à un autre appareil du compte, ou invalide : il n'en accuse pas réception.
- *Exception délibérée.* Un dépôt d'inconnu se reconnaît de l'extérieur à l'absence de signature par une clé de boîte (IV.4) ; son expéditeur demeure scellé.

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

**f) Sessions.** Pour les profils asymétriques : une session lie **deux appareils**, jamais deux comptes, et son état ne quitte pas l'appareil. Une clé compromise ne permet de déchiffrer ni les envois antérieurs (confidentialité persistante), ni ceux échangés après quelques allers-retours (auto-réparation) ; ces deux propriétés sont conservées face à un ordinateur quantique (IV.10). Deux appareils d'un même compte qui écrivent au même correspondant utilisent chacun leurs propres sessions : deux appareils partageant une chaîne d'envoi chiffreraient deux fois sous la même clé. Une session dépourvue de ratchet post-quantique est refusée : aucun repli n'est prévu.

**g) Pré-clés.** Pour les profils asymétriques, chaque appareil publie les pré-clés de PQXDH, signées par son IK.

| Pré-clé | Usage | Renouvellement |
| --- | --- | --- |
| Pré-clé signée (X25519) | Chaque premier échange | Hebdomadaire environ |
| Pré-clés à usage unique (X25519) | Une par premier échange, tant que le lot en contient | Lot reconstitué lorsqu'il s'épuise |
| Pré-clés post-quantiques à usage unique (ML-KEM-1024) | Une par premier échange, tant que le lot en contient | Lot reconstitué lorsqu'il s'épuise |
| Pré-clé post-quantique de dernier recours (ML-KEM-1024) | Lorsque le lot post-quantique est vide | Hebdomadaire environ |

- *Emplacement.* Les pré-clés ne figurent pas dans la fiche. Chaque appareil les dépose chez les gardiens de son compte (IV.4), ce qui ne requiert aucun serveur : chaque nœud de la boule reçoit un lot différent et retire la pré-clé à usage unique qu'il délivre.
- *Demande.* Une demande vise toujours un appareil précis, emprunte le tunnel du canal (IV.5) et porte une preuve de travail modérée. Elle est adressée d'abord à l'appareil lui-même s'il est en ligne, puis au serveur de son compte, puis aux nœuds de sa boule.
- *Vérification.* Le paquet de pré-clés se vérifie de manière autonome : il est accompagné de la preuve d'identité, du journal et de la liste des appareils (IV.2). La liste contient l'appareil et son IK ; l'IK signe les pré-clés.
- *Secrets.* Le secret d'une pré-clé à usage unique est effacé dès le déchiffrement du premier envoi qui l'utilise. Une pré-clé utilisée plusieurs fois (signée, dernier recours) conserve la liste des premiers envois reçus, afin de rejeter les rejeux jusqu'à son remplacement.
- *Gardien défaillant.* Un gardien qui délivre de nouveau une pré-clé à usage unique déjà utilisée ne reçoit plus de lot.

**h) Multi-appareil.** Le multi-appareil repose sur Sesame, dans sa variante à une clé d'identité par appareil. Il s'applique à tous les profils, y compris symétriques, car il ne tient qu'à la règle « une copie par appareil ».

- *Envoi.* L'appareil émetteur chiffre une copie pour chaque appareil du compte destinataire **et pour chacun des autres appareils de son propre compte**. La copie de ses propres envois vers ses autres appareils relève donc du cas général, non d'un mécanisme distinct.
- *Liste périmée.* Chez Signal, le serveur refuse un envoi qui omet un appareil. Dans DCS, ce rôle revient aux appareils destinataires : celui qui reçoit une copie établie d'après une liste plus ancienne que la sienne renvoie sa liste signée. L'expéditeur la vérifie, l'épingle, envoie aux nouveaux appareils les copies qui leur manquent et cesse d'écrire aux appareils retirés.
- *Révocation.* Un appareil retiré de la liste devient périmé chez tous ceux qui ont connaissance de la nouvelle liste : il ne reçoit plus de copie, ni de ses correspondants ni des autres appareils de son compte, et ses envois sont refusés.
- *Historique.* Un appareil ajouté ne reçoit que ce qui est émis après son rattachement. DCS ne rejoue rien ; si l'application veut transmettre un historique, elle l'envoie elle-même comme une charge utile ordinaire.

```mermaid
flowchart LR
  A1["Appareil émetteur"] -->|"copie, session A1-B1"| B1["Appareil 1 du destinataire"]
  A1 -->|"copie, session A1-B2"| B2["Appareil 2 du destinataire"]
  A1 -->|"copie, session A1-A2"| A2["Autre appareil de l'émetteur"]
```

**i) Vérification entre comptes.** L'adresse étant dérivée de P₀ et de H(R₁) (IV.2), une adresse reçue par un canal sûr suffit à vérifier le journal de rotation, donc la clé P en vigueur, donc la liste des appareils et leurs IK. À défaut, la confiance repose sur le premier échange, et DCS expose une empreinte de 60 chiffres dérivée des deux adresses, que l'application peut faire comparer. Cette empreinte ne change ni lors d'une rotation ni lors de l'ajout d'un appareil ; ces événements produisent des alertes (IV.2).

**j) Limites communes aux profils asymétriques.**

- L'enveloppe scellée n'est pas post-quantique : un adversaire qui enregistre le trafic et casse ultérieurement X25519 apprend qui a écrit à qui, jamais le contenu (IV.10). Cette limite est aussi celle de Signal.
- Le nombre de paquets d'une copie reste observable, et avec lui l'ordre de grandeur de la charge utile.
- libsignal n'est pas publiée à l'intention de tiers : son interface peut changer sans préavis. DCS en fige une version (IV.12).

### 8. Transport

L'objectif est double : qu'un FAI ne puisse rien lire entre deux nœuds, et qu'un État ne puisse pas bloquer DCS aisément.

- **Lien chiffré.** Tout lien entre deux nœuds est chiffré et authentifié par une poignée de main du type de Noise ou de TLS 1.3, avec un échange de clés hybride X25519 + ML-KEM-768 (IV.10). Chaque extrémité prouve, par sa clé d'appareil et sa fiche, qu'elle est un appareil de son compte.
- **Cookie.** Un nœud chargé répond au premier message d'une poignée de main par un cookie : un code d'authentification de l'adresse source, sous un secret renouvelé toutes les deux minutes, sans calcul coûteux ni état. L'initiateur renvoie son message accompagné du cookie, ce qui prouve qu'il reçoit à cette adresse. Le nœud n'effectue l'échange de clés et n'alloue la session qu'ensuite. Ce mécanisme est celui de WireGuard. Le nombre de poignées de main en cours est plafonné globalement, et non par adresse IP.
- **Transport interchangeable.** La couche de transport est remplaçable, à la manière des *pluggable transports* de Tor, afin d'ajouter un camouflage (TLS imitant un navigateur, WebRTC, flux d'apparence aléatoire) là où DCS est bloqué.
- **Ponts.** Les fiches étant publiques, un adversaire peut recenser et bloquer l'adresse IP de tous les nœuds. Dans un pays qui pratique la censure, un appareil ne se publie pas et entre par un pont : son bootstrap personnel (V.4), dont l'adresse circule entre proches et n'est jamais publiée. Le camouflage intervient en dernier (IV.11).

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

Un ordinateur quantique casserait les courbes elliptiques (X25519, Ed25519) et diviserait par deux, en bits, la sécurité des hachages et des clés symétriques. Le risque immédiat est l'enregistrement du trafic actuel en vue d'un déchiffrement futur : il menace la confidentialité. Les signatures ne doivent résister que pendant leur durée d'usage. DCS associe donc dès l'origine un algorithme classique et un algorithme post-quantique pour tout ce qui protège la confidentialité, conformément aux recommandations de l'ANSSI.

| Usage | Choix | Justification |
| --- | --- | --- |
| Hachages : identifiants (III.4) | 256 bits | 128 bits de sécurité subsistent face au quantique |
| Chiffrement symétrique | Clés de 256 bits | 128 bits de sécurité subsistent face au quantique |
| Liens (IV.8) et tunnels (IV.5) | X25519 + ML-KEM-768 | Un observateur qui enregistre le trafic n'accède jamais aux paquets |
| Profils `asym` et `asym-groupe` (IV.7) | PQXDH avec ML-KEM-1024, Double Ratchet et SPQR | Le contenu et l'auto-réparation résistent au quantique |
| Profils `sym` et `sym-groupe` (IV.7) | Clé de 256 bits fournie par l'application | Résistants **si et seulement si** la clé a été établie hors bande (voir ci-dessous) |
| Enveloppe scellée (IV.7) | X25519 seul, comme chez Signal | Seule l'identité de l'expéditeur est exposée à un déchiffrement futur, jamais le contenu |
| Signatures : fiches, relèves (Ed25519), pré-clés (IK) | Classiques, conçues pour migrer | Aucun risque rétroactif ; une signature post-quantique accroîtrait la fiche de plusieurs Ko |

La fiche ne porte aucune clé post-quantique : les clés ML-KEM figurent dans les pré-clés (IV.7.g), séparément. Afin que les signatures puissent migrer sans rupture du réseau, chaque clé et chaque signature porte un identifiant d'algorithme. La migration s'appuie sur le journal de rotation (IV.2) : l'engagement H(R) est un hachage et résiste donc au quantique, et une rotation peut introduire une clé ML-DSA sans changer l'adresse. Chaque nœud décide ensuite de refuser ou non les signatures classiques ; un compte migré dont la boule accepte encore les signatures classiques reste exposé à des relèves falsifiées.

**Vulnérabilités résiduelles.** Lorsqu'un ordinateur quantique cassera les signatures classiques, un attaquant pourra usurper un compte auprès de qui ne le connaît pas encore (fausse fiche, fausses pré-clés), et relever ou vider sa boîte. S'il a enregistré des enveloppes scellées, il en identifiera les expéditeurs. Le contenu, le trafic enregistré et les sessions déjà établies demeurent protégés. Avant 2035, échéance prévue par le NIST pour le retrait de ces algorithmes, les signatures devront migrer vers ML-DSA ou Falcon, en mode hybride avec Ed25519.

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
| 10 | I.3.h, V | **Nœud léger.** Une application légère paie 25 Mo par jour d'entretien de table de routage pour 48 Ko de trafic utile. Faut-il un mode qui ne tienne pas de table complète et s'en remette au serveur de compte ou au bootstrap pour résoudre les adresses ? Un tel nœud ne relaie plus, ne garde plus de boîte et dépend d'un tiers : c'est une entorse à la contrainte 2, à cadrer. |
| 11 | IV.3 | **Un réseau ou plusieurs ?** Un réseau par application est faiblement protégé tant qu'il est petit : à n = 10⁴, capturer une boule coûte quelques minutes de GPU (I.3.g). Un réseau unique partagé par toutes les applications est plus sûr et plus économique, mais relie leurs usages aux yeux des observateurs. Lié au point 6. |
| 12 | — | Licence. DMS est sous AGPL-3.0, notamment parce que libsignal l'est. Une bibliothèque sous AGPL impose cette licence à toute application qui s'y lie : c'est une décision lourde pour DCS, qui s'adresse à des développeurs tiers. À trancher avant la première publication. |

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
