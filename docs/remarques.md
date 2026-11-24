# Remarques sur la rédaction du manifeste

| | |
| --- | --- |
| Statut | Version de travail |
| Date | 24 novembre 2026 |
| Objet | La source du manifeste, les décisions prises en l'écrivant, et ce qui lui manque encore |
| Document lié | [../MANIFEST.md](../MANIFEST.md) |

Le manifeste dit ce que fait DCS. Ce document dit d'où il vient, ce qui a été
décidé pour l'écrire, et ce qu'il faudrait encore écrire. Il n'a pas vocation
à durer : une fois les points ouverts tranchés et les décisions ci-dessous
validées ou corrigées, il n'en restera que la transcription.

## 1. La source

Le manifeste est écrit à partir de deux pages de notes manuscrites, dont voici
la transcription. Elle est à vérifier ; deux mots sont incertains à la
lecture, « du raw » au premier tiret de la liste de sécurité, et « expose des
pré-clés » au paragraphe III. Les ratures sont omises.

> **DCS : Decentralized Communication System**
>
> **I]** DCS vise à fournir une interface au développeur qui permet l'échange
> sécurisé de paquets entre utilisateurs de manière décentralisée, et sans la
> nécessité de connaître l'adresse IP du destinataire. Cela permet de
> réaliser, entre autres, une messagerie.
>
> **II]** Il faut tout d'abord réaliser un système décentralisé. Pour cela il
> faut d'abord se placer sur un ensemble de clés de m bits (on prendra
> m = 256). On appliquera ensuite Kademlia à cet espace, en évinçant les
> parties du protocole qui ne sont pas pertinentes, car liées à l'aspect
> « table de hachage » initialement visé par le protocole.
>
> On souhaite également pouvoir envoyer des paquets à un appareil hors ligne.
> Pour cela, on l'enverra à des nœuds dans une boule autour du destinataire.
>
> Au niveau de la sécurité, on propose :
> - du raw (pour les cas d'usage non couverts par les suivants)
> - de l'asymétrique (sur le modèle de Signal — adapté à la décentralisation)
> - du symétrique
> - de l'asymétrique de groupe (sur le modèle de Sesame (Signal))
> - du symétrique de groupe (sur le modèle de Sesame (Signal))
>
> On ajoutera en option du tunneling (Tor).
>
> **III]** On définit sur l'ensemble des clés une distance circulaire telle
> qu'on considère 0 et MAX adjacents. On utilise cette distance pour définir
> une boule « boîte » contenant ≈ β appareils, qui joue le rôle de boîte de
> réception lorsque le destinataire est hors ligne et expose des pré-clés. On
> note ε_β le rayon de la boule.
>
> **IV]** On définit publiquement un compte par :
> - une adresse publique
> - des adresses d'appareils
>
> Deux types d'appareils : *portable* — par défaut ; *serveur* — toujours en
> ligne, pour être toujours joignable.

Chaque point des notes se retrouve dans le manifeste, dans un ordre
différent. L'objet et l'absence d'adresse IP ouvrent le préambule et
reviennent en V.2 et V.3 ; m = 256 est en III.4 ; le Kademlia privé de sa
table de hachage est en I.1 et dans les pistes écartées ; la boule, la
distance circulaire et le rayon sont en I.2 et IV.4 ; les pré-clés chez les
gardiens en IV.7.e ; les niveaux de sécurité forment toute la section IV.7 ;
le tunneling est en IV.5 ; la définition publique d'un compte en III.1 ; et
les deux types d'appareils en V.1.

## 2. Ce qui a été décidé en écrivant

Les notes tiennent en quatre points ; le manifeste en fait une spécification.
Sept décisions ont été prises en chemin, qui ne figurent pas dans la source et
demandent donc à être validées ou corrigées.

**Deux contraintes supplémentaires portent tout le reste.** *DCS ne décide pas
à la place de l'application*, et *DCS ne transporte que des octets*. Elles ne
sont pas dans les notes, mais presque tout en découle : c'est la seconde qui
laisse les contacts, les groupes et les parades contre un observateur global à
l'application, et qui empêche DCS d'interpréter quoi que ce soit.

**Le mot *canal* a été introduit** pour désigner la relation d'échange qui
porte un profil et une option de tunnel. Les notes n'en ont pas, et il en
fallait un : *session* était déjà pris par le chiffrement de bout en bout.

**Le défaut est sûr.** Un canal ouvert sans choix explicite est `asym` avec
trois relais. Les notes disent « en option » pour le tunnel, ce qui suggère le
contraire — c'est le premier point ouvert du manifeste, et c'est une décision,
pas un réglage.

**Le profil est fixé à l'ouverture du canal et ne se négocie pas** sur le
réseau : un attaquant qui pourrait forcer une négociation choisirait le profil
le plus faible. Changer de profil revient donc à ouvrir un autre canal. Reste
à savoir si la granularité est la bonne, ce qui fait le deuxième point ouvert.

**`raw` n'est pas « sans sécurité ».** Il garde le lien chiffré et la
signature d'appareil ; ce qu'il perd est la protection contre la sortie du
tunnel et les gardiens. C'est l'échappatoire assumée des notes, dont le
premier usage légitime est l'application qui apporte son propre chiffrement.

**Les profils symétriques ont été retirés.** Une première rédaction les
spécifiait, d'après les notes. Le dépliage a fait ressortir quatre objections.
Ni confidentialité persistante ni auto-réparation : la clé compromise ouvre
tout le passé enregistré. Une révocation qui impose un renouvellement hors
bande, que DCS ne peut ni déclencher ni vérifier. En groupe, la nécessité
d'une signature d'auteur par paquet, puisque tous chiffrent sous la même clé.
Et surtout, des copies d'un même envoi qui partagent leur chiffré, de sorte
qu'un gardien qui en voit deux sait que leurs destinataires appartiennent au
même groupe — ce que l'enveloppe scellée de `asym` ne révèle jamais. Le schéma
était en outre proche des Sender Keys, écartées pour les mêmes raisons. Une
application qui dispose réellement d'une clé partagée emploie `raw` et chiffre
elle-même : c'est exactement à cela que `raw` sert. Le raisonnement complet
est conservé dans les pistes écartées du manifeste, et la transcription
ci-dessus n'a pas été retouchée pour autant.

**La structure en cinq parties** — réseau, opérations, structures, sécurité,
interface — ne vient pas non plus des notes, dont la numérotation n'a pas été
conservée.

## 3. Ce qui manque

**Les ordres de grandeur de I.3 n'ont jamais été simulés.** Ils sont donnés
comme tels et doivent être confirmés, en particulier le réglage de W et la
mesure de l'avance d'un GPU. Le cas de l'objet connecté est une extrapolation,
pas une mesure — ce qui ne l'empêche pas de poser une vraie question, celle du
nœud léger.

**Le contrat de l'interface** — noms, types, signatures, événements, erreurs —
ne peut pas s'écrire avant qu'on ait tranché entre une bibliothèque liée et un
démon local. La section V dit ce que DCS offre, pas sous quelle forme.

**Un document de sécurité détaillé** manque : constructions exactes, formats,
bornes, limites connues. Le manifeste dit quoi et pourquoi, jamais comment, et
c'est volontaire.

**La frontière reste floue en un point**, celui de la liste des membres d'un
canal de groupe. DCS doit la tenir, puisque le chiffrement en dépend, sans
interpréter pour autant l'état applicatif du groupe. C'est le cinquième point
ouvert, et le seul endroit du document où la contrainte 8 n'est pas appliquée
sans reste.
