# Correspondance entre DCS et DMS

| | |
| --- | --- |
| Statut | Version de travail |
| Date | 22 novembre 2026 |
| Objet | Ce que DCS reprend de DMS, ce qu'il modifie, ce qui reste à DMS, et ce que deviendrait DMS porté sur DCS. |
| Documents liés | [../MANIFEST.md](../MANIFEST.md), [remarques.md](remarques.md) |

DMS est une messagerie décentralisée dont la spécification est achevée. DCS en
extrait la part qui ne dépend pas de la messagerie.

Le manifeste de DCS se lit seul : la théorie commune y est **écrite en entier**,
non citée par renvoi. Ce document sert donc à deux autres choses : situer
chaque mécanisme de DCS par rapport à son équivalent dans DMS, et préparer le
portage. Son corollaire est une dette : tant que le portage n'a pas eu lieu,
les deux manifestes décrivent les mêmes mécanismes, et une correction doit être
reportée dans les deux.

## 1. Mécanisme par mécanisme

| Mécanisme | DMS | DCS | Écart |
| --- | --- | --- | --- |
| Kademlia allégé, deux distances, boules | I.1 | I.1 | aucun |
| Estimation de n | II.1 | II.1 | aucun |
| Identités, preuve de travail, journal de rotation, 24 mots, épingles | IV.2 | IV.2 | aucun |
| Tables de routage durcies (adresse vérifiée, ancienneté plafonnée, q chemins) | IV.3 | IV.3 | aucun |
| Boîtes aux lettres, gardiens, quotas, relève | IV.4 | IV.4 | terminologie : *demande de contact* devient *dépôt d'inconnu*, sans sens applicatif |
| Clé de boîte | IV.4 | IV.4 | réduite à deux opérations, *autoriser* et *révoquer* ; la notion de contact reste à l'application |
| Circuits à trois relais | IV.5 | IV.5, *tunnels* | **deviennent optionnels et paramétrables par canal** ; ℓ passe de constante de fait à choix de l'application |
| Réseau parallèle, leurres | IV.6 | IV.6 | **sorti du périmètre** : suppose de connaître le sens du trafic (contrainte 8) |
| Bout en bout par libsignal | IV.7 | IV.7, profil `asym` | devient un profil parmi cinq |
| Multi-appareil par Sesame | IV.7, V.1 | IV.7, V.1 | aucun |
| Groupes | IV.7 | IV.7, profil `asym-groupe` | DCS ne tient que la liste des membres ; révision, titre et autorité du créateur restent à l'application |
| — | — | IV.7, profils `raw`, `sym`, `sym-groupe` | **nouveaux** : absents de DMS, qui impose son profil |
| Liens chiffrés, cookie, transport interchangeable, ponts | IV.8 | IV.8 | aucun |
| Résistance au quantique | IV.10 | IV.10 | une réserve ajoutée sur les profils symétriques, dont la clé vient de l'application |
| Chaîne de production | IV.12 | IV.12 | exigence renforcée : une bibliothèque compromise compromet toutes ses applications |
| Types d'appareils, appairage, serveur de compte | V.1 | V.1 | aucun |
| Serveurs bootstrap | V.4 | V.4 | cas nouveau : le bootstrap fourni par l'éditeur d'une application (point ouvert 8) |
| Serveurs communautaires | V.2 | — | reste à DMS : application à part entière |
| Forum, communauté | V.3 | — | reste à DMS |
| Messages, pièces jointes, appels, vidéo, accusés de lecture | V.5, IV.5 | — | restent à DMS : ce sont des charges utiles |
| Notifications push | V.1 | — | restent à l'application ; DCS expose l'événement « une copie vient d'être déposée » |

## 2. Ce que DMS deviendrait

Porté sur DCS, DMS conserverait ce qui fait une messagerie et abandonnerait
ce qui fait un réseau.

**Ce que DMS garde.** Les contacts et leur cycle de vie — demande, acceptation,
blocage —, bâtis sur le *dépôt d'inconnu* et sur les deux opérations de la clé
de boîte ; les conversations, l'historique, les statuts de message, l'édition,
les accusés de lecture ; l'état des groupes (titre, révision, autorité du
créateur) au-dessus du profil `asym-groupe` ; les serveurs communautaires et
le forum ; les pièces jointes et les appels ; la passerelle de notifications ;
l'interface graphique et le contrat de commandes de l'application.

**Ce que DMS délègue.** Tout le reste : le nœud, les identités, les boîtes,
les tunnels, le chiffrement de bout en bout, le multi-appareil, l'appairage,
le bootstrap.

**Dans le dépôt DMS**, cela correspond à peu près au partage suivant.

| Emplacement | Devient |
| --- | --- |
| `core/src/id.rs`, `core/src/kad/`, `core/src/net.rs` | DCS |
| `core/src/security/` hors `e2e/` (identités, liens, circuits, preuve de travail) | DCS |
| `core/src/security/e2e/` (Messenger, sessions, pré-clés, Sesame, Sealed Sender) | DCS, profils `asym` et `asym-groupe` |
| `core/src/security/e2e/community/` | reste à DMS |
| `core/src/client/` | se scinde : la part réseau et clés vers DCS, la part contacts, conversations et état applicatif reste à DMS |
| `core/src/model.rs`, `app/`, `serveur/` | restent à DMS, moins les types que DCS expose |

**Le partage de `core/src/client/` est le point difficile.** C'est la seule
couche de DMS qui connaît à la fois le réseau et l'application : elle tient
l'état, les contacts, les statuts d'acheminement, l'entretien (relève,
renvois, pré-clés). La frontière de DCS passe au milieu, et la section V du
manifeste est l'énoncé de l'endroit où elle passe.

## 3. Ce que DCS ajoute et qui n'existe pas dans DMS

1. **Le choix du profil de sécurité** (IV.7), et avec lui un adversaire
   nouveau : l'application qui choisit mal (IV.1).
2. **Le tunnel optionnel** (IV.5) : dans DMS, tout message passe par trois
   relais ; dans DCS, c'est un défaut, non une loi.
3. **Les profils symétriques** (IV.7.c, IV.7.e), pour les déploiements où les
   deux extrémités sont provisionnées par une même partie et où l'infrastructure
   de pré-clés ne se justifie pas.
4. **La séparation stricte entre acheminement et sens** (contrainte 8), qui
   seule rend l'extraction possible et qui exclut de DCS plusieurs mécanismes
   de DMS, à commencer par les leurres (IV.6).
