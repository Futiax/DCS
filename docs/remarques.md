# Remarques sur la rédaction du manifeste

| | |
| --- | --- |
| Statut | Version de travail |
| Date | 22 novembre 2026 |
| Objet | Transcription des notes de conception, décisions prises pour passer des notes au manifeste, et questions à trancher. |
| Documents liés | [../MANIFEST.md](../MANIFEST.md), [correspondance-dms.md](correspondance-dms.md) |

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

## 2. Où chaque point des notes a été porté

| Notes | Manifeste |
| --- | --- |
| I] objet, interface développeur, sans IP | Préambule, *Objet* et *Vue d'ensemble* ; V.2 et V.3 pour ce que l'interface offre et refuse |
| II] m = 256 | III.4, IV.9 |
| II] Kademlia privé de son aspect table de hachage | I.1, et *Pistes écartées* |
| II] boule pour les appareils hors ligne | I.1, IV.4 |
| II] cinq niveaux de sécurité | **IV.7**, la section propre à DCS |
| II] tunneling en option | IV.5 |
| III] distance circulaire, boule, ε_β | I.1 |
| III] la boule expose les pré-clés | IV.4, IV.7.g |
| IV] compte = adresse publique + adresses d'appareils | III.1 |
| IV] deux types d'appareils | V.1 |

## 3. Décisions prises pour passer des notes au manifeste

Les notes sont une esquisse de quatre points ; le manifeste en fait une
spécification. Les décisions suivantes ont été prises en cours de rédaction et
doivent être validées ou corrigées.

1. **Numérotation alignée sur DMS.** Les sections I à IV de DCS portent les
   mêmes numéros que celles de DMS (structure du réseau, algorithmique,
   structures, sécurité), de sorte qu'une citation « IV.4 » désigne la même
   chose dans les deux documents. Seule la section V diffère : *Interface du
   développeur* au lieu de *Fonctionnalités*. La numérotation des notes
   (I à IV) n'a donc pas été conservée telle quelle ; la table de la section 2
   ci-dessus donne la correspondance.
2. **Deux contraintes de conception ajoutées** aux six de DMS : *DCS ne décide
   pas à la place de l'application* (7) et *DCS ne transporte que des octets*
   (8). Elles ne figurent pas dans les notes, mais tout le reste en découle :
   c'est la contrainte 8 qui sort les leurres de DCS et qui laisse les
   contacts et les groupes à l'application.
3. **La théorie de DMS est écrite en entier dans DCS.** Une première version
   renvoyait au manifeste de DMS pour I.3, IV.2, IV.3, IV.4, IV.5, IV.8 et
   IV.10. Ces sections sont désormais explicites : le manifeste se lit seul.
   Conséquence à tenir : **la théorie est maintenant écrite à deux endroits**.
   Tant que le point ouvert n° 7 n'est pas tranché (portage de DMS, ou
   coexistence), toute correction d'un de ces mécanismes doit être reportée
   dans les deux documents. L'expansion a fait apparaître quatre points que
   le renvoi masquait : l'exposition d'un canal `raw` à la capture d'une
   boule (IV.4), l'absence de protection des canaux symétriques par la
   rotation (IV.2), la faiblesse d'un réseau jeune (IV.3) et le coût
   disproportionné d'une application légère (I.3.h).
4. **Le mot *canal*** a été introduit pour désigner la relation d'échange qui
   porte un profil et une option de tunnel. Les notes n'en ont pas ; il faut
   bien un nom, et *session* était pris par le chiffrement de bout en bout.
5. **Défaut sûr.** Un canal ouvert sans choix explicite est `asym` avec un
   tunnel à trois relais. Les notes disent « en option » pour le tunnel, ce qui
   laisse entendre un défaut inverse : **c'est le point ouvert n° 3 du
   manifeste**, et c'est une décision importante, pas un détail de réglage.
6. **Profil fixé par canal, et non négocié.** Un attaquant qui pourrait forcer
   une négociation choisirait le profil le plus faible. Conséquence : changer
   de profil, c'est ouvrir un autre canal. La granularité — par canal ou par
   envoi — est le point ouvert n° 4.
7. **`sym-groupe` est le profil le moins assuré.** Les notes le posent « sur le
   modèle de Sesame », ce qui a été lu ainsi : clé de groupe partagée, mais
   diffusion une copie par appareil, faute de multidiffusion. Deux remarques en
   découlent, écrites dans IV.7.e : il faut une **signature d'auteur** par
   paquet, sans quoi tout membre peut écrire au nom d'un autre ; et les copies
   d'un même envoi **partagent leur chiffré**, ce qui révèle aux gardiens et
   aux relais que leurs destinataires appartiennent au même groupe — propriété
   que `asym-groupe` ne perd pas. Ce profil est proche des *Sender Keys*, que
   DMS a explicitement écartées. Son utilité doit être établie avant son
   écriture (points ouverts 1 et 2).
8. **`raw` n'est pas « sans sécurité ».** Il conserve le lien chiffré (IV.8) et
   la signature d'appareil ; ce qu'il perd est la protection face à la sortie
   du tunnel et aux gardiens. Il a été présenté comme l'échappatoire assumée
   des notes, dont le premier usage légitime est l'application qui apporte son
   propre chiffrement de bout en bout.
9. **Le vocabulaire de DMS a été conservé** partout où il s'applique, pour que
   les deux documents se lisent ensemble. Deux changements : *circuit* devient
   *tunnel*, parce que les notes disent « tunneling » ; *demande de contact*
   devient *dépôt d'inconnu*, parce que « contact » est une notion applicative
   que DCS n'a pas.

## 4. Ce qui manque encore

1. **Les estimations de I.3 n'ont jamais été simulées**, ni dans DMS ni ici.
   Elles sont données comme ordres de grandeur et doivent être confirmées ;
   le réglage de W et la mesure de g sur GPU en particulier. Le second profil
   de charge (objet connecté) est une extrapolation, pas une mesure.
2. **Le contrat de l'interface** (noms, types, signatures, événements,
   erreurs). La section V dit ce que DCS offre, pas sous quelle forme. Ce
   document ne pourra être écrit qu'une fois tranché le point ouvert n° 5 :
   bibliothèque liée, ou démon local.
3. **Le schéma exact des profils symétriques** : dérivation par paquet, format
   et resynchronisation du compteur, taille du nonce, renouvellement et
   révocation.
4. **Un document de sécurité détaillé**, équivalent de `docs/securite.md` dans
   DMS : constructions exactes, formats, bornes, limites connues.
5. **Un chiffrage du profil `sym`** : il n'apparaît dans I.3 que par le
   second profil de charge. Les économies qu'il promet — pas de pré-clés, pas
   d'état de session, pas d'aller-retour à l'ouverture — ne sont pas chiffrées.
6. **Une réponse au point ouvert n° 7** : DMS migre-t-il sur DCS, ou les deux
   bases coexistent-elles ? Tant que ce n'est pas tranché, la frontière décrite
   dans [correspondance-dms.md](correspondance-dms.md) reste théorique.
