# DCS

**Decentralized Communication System.**

Écrire à quelqu'un sur Internet suppose aujourd'hui de savoir où il se
trouve, ou de confier cette question à un serveur qui le sait pour nous. DCS
supprime les deux termes de l'alternative : une application qui s'appuie
dessus connaît l'adresse d'un compte, et rien d'autre. Pas d'adresse IP, pas
de serveur central, et aucun besoin de savoir si le destinataire est allumé.

Ce que DCS fait tient en une phrase : l'échange de paquets entre comptes,
chiffré, décentralisé, adressé par identité plutôt que par localisation.

Ce que DCS ne fait pas mérite d'être dit avec autant de netteté. Il ignore ce
qu'il transporte. Il n'a pas de notion de message, de conversation,
d'historique ni de contact. Il déplace des suites d'octets et rend la main.
Une messagerie se construit au-dessus, et c'est le premier usage visé ; mais
la synchronisation entre les appareils d'une même personne, une flotte
d'objets connectés, ou deux services qui s'échangent des états sans adresse
publique stable sont des usages aussi légitimes.

## Comment cela fonctionne

Chaque appareil est un nœud d'un réseau pair à pair bâti sur **Kademlia**,
réduit à sa seule fonction d'annuaire : savoir quels nœuds sont proches d'une
clé. Tout ce qui relève du stockage clé-valeur est retiré. On entre dans le
réseau par un serveur *bootstrap* qu'on administre ou qu'administre un
proche ; il n'existe pas de liste publique.

Une **adresse de compte** coûte une preuve de travail d'environ une minute, et
ne se choisit pas : on découvre sa position après avoir payé. Elle se certifie
elle-même, de sorte qu'une adresse reçue par un canal sûr suffit à vérifier
toutes les clés qu'on vous présentera ensuite — il n'y a aucune autorité de
certification dans le système. Un compte se récupère à l'aide de vingt-quatre
mots conservés hors ligne, même si tous ses appareils ont disparu.

Un compte peut avoir **plusieurs appareils**, qui reçoivent chacun leur propre
copie de tout : il n'y a pas d'appareil principal. Quand l'un d'eux est
éteint, ce qui lui est destiné attend chez des **gardiens** — les quelques
dizaines de nœuds dont l'identifiant est proche de l'adresse du compte, ou son
serveur s'il en possède un. Aucun serveur n'est nécessaire à quoi que ce soit.

L'application choisit enfin, canal par canal, **ce qui la protège** : `raw`
quand elle apporte son propre chiffrement ou que la donnée est publique,
`asym` et `asym-groupe` pour le protocole de Signal adapté à la
décentralisation. Et elle choisit si les paquets traversent un **tunnel** de
trois relais tirés au hasard, sur le principe des circuits de Tor — activé par
défaut, désactivable explicitement. Chaque canal sait dire à tout moment ce
qu'il protège et ce qu'il ne protège pas.

Le détail est dans [MANIFEST.md](MANIFEST.md), qui dit ce que fait le système
et pourquoi chaque décision a été prise.

## Où en est le projet

**Documentation seule.** Aucune ligne de code n'est écrite. Le manifeste
décrit la cible, pas un état des lieux.

Douze décisions ne sont pas prises ; elles sont rassemblées à la fin du
manifeste et commentées dans [docs/remarques.md](docs/remarques.md). Quatre
commandent les autres : la forme de l'interface — bibliothèque liée ou démon
local —, la valeur par défaut du nombre de relais, le sort d'une application
légère qui paierait le prix d'un nœud complet, et la licence.

Rien de tout ceci n'a été audité. DCS ne doit pas servir à des échanges
sensibles.

## Conventions

La documentation, les commentaires, les messages d'erreur et les noms de
tests sont en français ; les identifiants du code sont en anglais. On écrit
« serveur », jamais « server ». La documentation décrit la cible et jamais
l'état du code. Les numéros de section du manifeste sont stables : une section
peut être réécrite, elle ne change pas de numéro. Les horodatages sont en
millisecondes Unix.

## Licence

Non tranchée : c'est le douzième point ouvert. libsignal est sous AGPL-3.0, et
une bibliothèque sous AGPL impose cette licence à toute application qui s'y
lie — ce qui est lourd pour un composant destiné à des développeurs tiers.
