# Remarques sur la rédaction du manifeste

| | |
| --- | --- |
| Statut | Version de travail |
| Date | 23 novembre 2026 |
| Objet | Transcription des notes de conception, décisions prises pour passer des notes au manifeste, et questions à trancher. |
| Documents liés | [../MANIFEST.md](../MANIFEST.md) |

## 1. Transcription des notes

Transcription des deux pages manuscrites, à vérifier. Les passages douteux
sont signalés ; les ratures sont omises.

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

Mots incertains à la lecture : « du raw » (II, premier tiret) ; « expose des
pré-clés » (III). Le reste est lisible.

**Écart assumé avec les notes.** Les deux profils symétriques de la liste
ci-dessus ont été écartés après rédaction (section 3, décision 7). Le
manifeste ne retient donc que trois profils : `raw`, `asym`, `asym-groupe`.
Le raisonnement est conservé dans les *pistes écartées* du manifeste.

## 2. Où chaque point des notes a été porté

| Notes | Manifeste |
| --- | --- |
| I] objet, interface développeur, sans IP | Préambule, *Objet* et *Vue d'ensemble* ; V.2 et V.3 pour ce que l'interface offre et refuse |
| II] m = 256 | III.4, IV.9 |
| II] Kademlia privé de son aspect table de hachage | I.1, et *Pistes écartées* |
| II] boule pour les appareils hors ligne | I.1, IV.4 |
| II] niveaux de sécurité | IV.7, réduit à trois profils |
| II] tunneling en option | IV.5 |
| III] distance circulaire, boule, ε_β | I.1 |
| III] la boule expose les pré-clés | IV.4, IV.7.e |
| IV] compte = adresse publique + adresses d'appareils | III.1 |
| IV] deux types d'appareils | V.1 |

## 3. Décisions prises pour passer des notes au manifeste

Les notes sont une esquisse de quatre points ; le manifeste en fait une
spécification. Les décisions suivantes ont été prises en cours de rédaction et
doivent être validées ou corrigées.

1. **Structure en cinq sections** : structure du réseau (I), algorithmique
   (II), structures informatiques (III), sécurité (IV), interface du
   développeur (V). La numérotation des notes (I à IV) n'est pas conservée
   telle quelle ; la table de la section 2 ci-dessus donne la correspondance.
2. **Huit contraintes de conception**, dont deux portent toute la
   spécification : *DCS ne décide pas à la place de l'application* (7) et
   *DCS ne transporte que des octets* (8). Elles ne figurent pas dans les
   notes, mais tout le reste en découle : c'est la contrainte 8 qui laisse
   les contacts, les groupes et les parades contre un observateur global à
   l'application.
3. **Le mot *canal*** a été introduit pour désigner la relation d'échange qui
   porte un profil et une option de tunnel. Les notes n'en ont pas ; il faut
   bien un nom, et *session* était pris par le chiffrement de bout en bout.
4. **Défaut sûr.** Un canal ouvert sans choix explicite est `asym` avec un
   tunnel à trois relais. Les notes disent « en option » pour le tunnel, ce
   qui laisse entendre un défaut inverse : **c'est le point ouvert n° 1 du
   manifeste**, et c'est une décision importante, pas un détail de réglage.
5. **Profil fixé par canal, et non négocié.** Un attaquant qui pourrait
   forcer une négociation choisirait le profil le plus faible. Conséquence :
   changer de profil, c'est ouvrir un autre canal. La granularité — par canal
   ou par envoi — est le point ouvert n° 2.
6. **`raw` n'est pas « sans sécurité ».** Il conserve le lien chiffré (IV.8)
   et la signature d'appareil ; ce qu'il perd est la protection face à la
   sortie du tunnel et aux gardiens. Il est l'échappatoire assumée des notes,
   dont le premier usage légitime est l'application qui apporte son propre
   chiffrement de bout en bout.
7. **Les profils symétriques sont écartés.** Une première version les
   spécifiait, d'après les notes. Le dépliage a fait ressortir quatre
   objections : pas de confidentialité persistante ni d'auto-réparation ; une
   révocation qui impose un renouvellement de clé hors bande que DCS ne peut
   ni déclencher ni vérifier ; pour un groupe, la nécessité d'une signature
   d'auteur par paquet, puisque tous les membres chiffrent sous la même clé ;
   et surtout, des copies d'un même envoi qui **partagent leur chiffré**, de
   sorte qu'un gardien qui en voit deux apprend que leurs destinataires
   appartiennent au même groupe — ce que l'enveloppe scellée de `asym` ne
   révèle jamais. Le schéma était en outre proche des *Sender Keys*, elles
   aussi écartées. Une application qui dispose réellement d'une clé
   pré-partagée emploie `raw` et chiffre elle-même : c'est le cas d'usage de
   `raw`. Le raisonnement complet figure dans les *pistes écartées* du
   manifeste.

## 4. Ce qui manque encore

1. **Les estimations de I.3 n'ont jamais été simulées.** Elles sont données
   comme ordres de grandeur et doivent être confirmées ; le réglage de W et la
   mesure de g sur GPU en particulier. Le second profil de charge (objet
   connecté) est une extrapolation, pas une mesure.
2. **Le contrat de l'interface** (noms, types, signatures, événements,
   erreurs). La section V dit ce que DCS offre, pas sous quelle forme. Ce
   document ne pourra être écrit qu'une fois tranché le point ouvert n° 3 :
   bibliothèque liée, ou démon local.
3. **Un document de sécurité détaillé** : constructions exactes, formats,
   bornes, limites connues, questions ouvertes. Le manifeste dit quoi et
   pourquoi, jamais comment.
4. **La gestion de la liste des membres d'un canal de groupe** (point ouvert
   n° 5), seul endroit où la frontière entre DCS et l'application reste floue :
   DCS doit tenir la liste, parce que le chiffrement en dépend, sans
   interpréter pour autant l'état applicatif du groupe.
