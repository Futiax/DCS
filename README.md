# DCS

**Decentralized Communication System** : une interface d'échange de paquets
entre comptes, sécurisée, décentralisée, et **sans que l'expéditeur ait à
connaître l'adresse IP du destinataire**. Une adresse de compte suffit.

DCS n'est pas une application : c'est la couche sur laquelle une application
se construit. Une messagerie en est le premier usage —
[DMS](https://github.com/Olim0000/DMS) — mais non le seul : synchronisation
entre les appareils d'un même utilisateur, flotte d'objets connectés, échange
entre services sans adresse publique stable.

- **Pas de serveur central.** Chaque appareil est un nœud d'un réseau pair à
  pair bâti sur une version allégée de Kademlia, réduite à sa fonction
  d'annuaire. L'entrée dans le réseau passe par un serveur *bootstrap* tenu
  localement.
- **Adressage par compte.** L'application ne manipule jamais d'adresse IP.
  DCS résout une adresse de compte en appareils joignables, et se charge du
  reste.
- **Cinq profils de sécurité, au choix de l'application** : `raw`, `asym`
  (protocole de Signal, adapté à la décentralisation), `sym` (clé
  pré-partagée), `asym-groupe` et `sym-groupe`. Chaque canal sait énoncer ce
  qu'il protège et ce qu'il ne protège pas.
- **Tunnel optionnel.** Les paquets peuvent emprunter un tunnel de ℓ relais
  tirés au hasard, sur le principe des circuits de Tor. Activé par défaut à
  trois relais ; l'application peut y renoncer, explicitement.
- **Un compte, plusieurs appareils.** Chaque appareil reçoit sa propre copie
  de chaque envoi. Le compte se récupère à l'aide de 24 mots conservés sur
  papier.
- **Envoi à un appareil hors ligne, sans serveur.** Une copie destinée à un
  appareil éteint est conservée par les nœuds du réseau proches de l'adresse
  du compte (sa *boule*), ou par son serveur de compte s'il en a un.

La spécification est dans [MANIFEST.md](MANIFEST.md) : elle indique quoi et
pourquoi, et définit le vocabulaire. Elle **se lit seule** : la théorie reprise
de DMS y est écrite en entier, non citée par renvoi.

## État du projet

**Documentation théorique seule.** Aucune ligne de code n'est écrite. Le
manifeste décrit la cible ; il est établi à partir des notes de conception et
du manifeste de [DMS](https://github.com/Olim0000/DMS), dont DCS extrait la
part qui ne dépend pas de la messagerie.

| Domaine | Cible | État |
| --- | --- | --- |
| Noyau Kademlia allégé : routage, lookups, estimation de n, boules | [MANIFEST](MANIFEST.md) I à III | spécifié ; code écrit et testé en simulation dans DMS, à extraire |
| Identités : adresse à preuve de travail, journal de rotation, 24 mots | IV.2 | spécifié ; code écrit dans DMS, à auditer puis extraire |
| Boîtes aux lettres, gardiens, relève, clé de boîte | IV.4 | spécifié ; partiellement écrit dans DMS |
| Tunnels optionnels, liens chiffrés | IV.5, IV.8 | spécifié ; code écrit dans DMS, à auditer |
| Profils `raw`, `asym`, `asym-groupe` | IV.7 | spécifiés ; `asym` repose sur libsignal, repris de DMS |
| Profils `sym`, `sym-groupe` | IV.7.c, IV.7.e | **spécifiés en partie** : le schéma de `sym-groupe` reste à arrêter (points ouverts 1 et 2) |
| Interface du développeur | V | esquissée ; le contrat exact relèvera d'un document distinct |

Douze décisions non tranchées sont réunies dans les *points ouverts* du
manifeste et commentées dans [docs/remarques.md](docs/remarques.md). Quatre
conditionnent le reste : la forme de l'interface (bibliothèque ou démon
local), le défaut de ℓ, le sort d'une application légère face au coût d'un
nœud complet, et la licence.

Rien de tout ceci n'a été audité par un tiers. DCS ne doit pas être utilisé
pour des échanges sensibles.

## Documentation

| Document | Contenu |
| --- | --- |
| [MANIFEST.md](MANIFEST.md) | La spécification : objet, contraintes, vocabulaire, structure du réseau (I), algorithmes (II), structures (III), sécurité et profils (IV), interface du développeur (V), points ouverts et pistes écartées. |
| [docs/correspondance-dms.md](docs/correspondance-dms.md) | Ce que DCS reprend de DMS, ce qu'il change, ce qui reste à DMS, et ce que deviendrait DMS porté sur DCS. |
| [docs/remarques.md](docs/remarques.md) | Transcription des notes de conception, décisions prises lors de la rédaction, et questions à trancher. |

## Conventions

Celles de DMS, reprises sans changement.

- Les commentaires, la documentation, les messages d'erreur et les noms de
  tests sont en français ; les identifiants du code sont en anglais.
- En français, le terme employé est « serveur », jamais « server ».
- La documentation décrit la cible, jamais l'état du code.
- Les numéros de section du manifeste (« IV.4 ») sont stables. **La
  numérotation de DCS reprend celle de DMS, section par section** : une
  citation « IV.4 » désigne les boîtes aux lettres dans les deux documents.
  Seule la section V diffère. En cas d'ambiguïté, la citation est préfixée :
  « DMS IV.7 ».
- Les horodatages sont en millisecondes Unix.

## Licence

Non tranchée — c'est le point ouvert n° 10 du manifeste. DMS est sous
AGPL-3.0, notamment parce que libsignal l'est ; une bibliothèque sous AGPL
impose cette licence à toute application qui s'y lie, ce qui est une décision
lourde pour un composant destiné à des développeurs tiers.
