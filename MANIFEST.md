# DCS — Decentralized Communication System

| | |
| --- | --- |
| Document | Manifeste : spécification du protocole |
| Statut | Version de travail |
| Date | 24 novembre 2026 |
| Objet | Ce que DCS offre au développeur, comment son réseau est construit, et ce qui le protège |
| Document lié | [docs/remarques.md](docs/remarques.md) |

## Préambule

### Objet

Écrire à quelqu'un sur Internet suppose aujourd'hui de savoir où il se trouve, ou de confier cette question à un serveur qui le sait pour nous. DCS supprime les deux termes de l'alternative. Une application qui s'appuie sur DCS connaît l'adresse d'un compte — 256 bits, une suite de caractères qu'on peut échanger de vive voix ou par un QR code — et rien d'autre. Elle n'apprend jamais d'adresse IP, ne s'adresse à aucun serveur central, et ne se soucie pas de savoir si le destinataire est allumé.

Ce que DCS fournit tient donc en une phrase : l'échange de paquets entre comptes, chiffré, décentralisé, et adressé par identité plutôt que par localisation.

Ce que DCS ne fournit pas demande à être dit avec autant de netteté, car la tentation d'en faire davantage est permanente. DCS ne sait pas ce qu'il transporte. Il n'a pas de notion de message, de conversation, d'historique, de contact, de pseudonyme ni de carnet d'adresses. Il transporte des suites d'octets qu'il appelle des charges utiles, les remet dans l'ordre où il peut, et rend la main. Une messagerie se construit au-dessus, et c'est le premier usage visé ; mais la synchronisation entre les appareils d'une même personne, une flotte d'objets connectés qui remontent des mesures, ou deux services qui s'échangent des états sans adresse publique stable sont des usages aussi légitimes, et le protocole n'en privilégie aucun.

Le présent document dit ce que fait le système et pourquoi chaque décision a été prise. Il décrit le réseau (I), les opérations qui s'y déroulent (II), les structures de données qu'elles manipulent (III), ce qui les protège (IV), et la forme que tout cela prend pour le développeur (V). Il ne dit pas comment coder : les formats exacts, les bornes et les constantes du code relèveront de documents séparés. Les décisions non prises sont rassemblées à la fin, avec celles qui ont été prises contre une autre solution et méritent d'être justifiées.

### Numérotation

Les sections se citent par leur numéro — « IV.4 », « II.2.c » — dans la documentation, dans les commentaires du code et dans les audits. Ces numéros sont stables : une section peut être entièrement réécrite, elle ne change jamais de numéro, et un numéro abandonné n'est pas réattribué.

### Contraintes de conception

Huit règles gouvernent l'ensemble du document. Aucune décision des pages qui suivent ne les contredit, et toute proposition qui en violerait une est écartée sans autre examen.

**1. Un nœud est un compte.** L'identifiant d'un nœud dans le réseau est l'adresse du compte qu'il sert. Il n'existe pas de clé de nœud distincte de l'identité, ni de pseudonyme tournant. Cette règle a un coût — la présence d'un compte sur le réseau est publique — et un bénéfice : il n'y a rien à corréler entre deux couches d'identité, parce qu'il n'y en a qu'une.

**2. Le serveur est facultatif.** Tout doit fonctionner pour un compte qui ne possède que des appareils éteints la moitié du temps : être joint par un inconnu, recevoir ce qui lui est destiné, révoquer un appareil volé, récupérer son identité. Un serveur toujours en ligne améliore la disponibilité ; aucune garantie ne repose sur lui seul.

**3. Aucune construction cryptographique nouvelle.** Le chiffrement de bout en bout est celui de Signal, employé tel quel par sa bibliothèque. Ce que Signal confie à son serveur central, DCS le confie au réseau, au moyen de schémas publics et éprouvés — Noise pour les liens, hashcash pour les identités, les circuits de Tor pour les tunnels. Inventer ici serait inventer sans analyse.

**4. Ni mixnet ni trafic de couverture.** Les paquets traversent des tunnels rapides, sans délai de mélange ni remplissage. Ces tunnels ne résistent pas à un observateur qui voit une grande partie d'Internet, et DCS ne prétend pas le contraire.

**5. Le bootstrap est personnel.** On entre dans le réseau par un nœud qu'on administre ou qu'administre quelqu'un en qui l'on a confiance. Il n'existe pas de liste publique de points d'entrée.

**6. Le noyau d'abord.** Le réseau des sections I à III se construit et se teste sans aucun des mécanismes de la section IV, qui viennent ensuite.

**7. DCS ne décide pas à la place de l'application.** Le profil de sécurité d'un échange, la présence d'un tunnel, le nombre de relais, la conduite à tenir en cas d'échec sont des choix de l'application. DCS propose pour chacun un défaut sûr, refuse les combinaisons dont il ne saurait pas énoncer la garantie, et sait dire à tout moment ce qu'un canal protège et ce qu'il ne protège pas.

**8. DCS ne transporte que des octets.** Il n'ouvre jamais une charge utile, n'impose aucun format, et ne définit aucune notion applicative au-delà de ce que le chiffrement et le contrôle d'accès à une boîte exigent strictement.

Les deux dernières se répondent et tracent la frontière du document : tout mécanisme qui aurait besoin de comprendre ce qui circule appartient à l'application, pas à DCS.

### Vue d'ensemble

Voici le trajet complet d'une charge utile, de l'appel de l'application jusqu'à sa remise.

L'application ouvre d'abord un **canal** vers une adresse de compte. Elle choisit à cet instant le profil de sécurité (IV.7) et, le cas échéant, le tunnel (IV.5) ; elle ne les changera plus. DCS recherche alors dans le réseau la **fiche** du destinataire — ses appareils, leurs clés, leurs adresses réseau — par un lookup Kademlia (II.2.a). C'est le seul moment où une adresse IP entre en jeu, et elle ne remonte jamais jusqu'à l'application.

Quand l'application confie une charge utile au canal, DCS la chiffre une fois **par appareil** du destinataire, et une fois par autre appareil du compte local, de sorte que tous voient la même chose. Chaque **copie** est scellée : hors de l'appareil auquel elle est destinée, elle ne révèle ni son expéditeur, ni sa nature, ni le canal dont elle relève. Chaque copie est ensuite découpée en **paquets** de taille fixe et émise, directement ou à travers un tunnel de trois relais tirés au hasard, dans lequel aucun relais ne connaît à la fois les deux extrémités.

Si l'appareil visé est allumé, il reçoit sa copie et en accuse réception par une signature. S'il ne répond pas, la copie est confiée à un **gardien** : le serveur du compte destinataire s'il en possède un, sinon la vingtaine de nœuds dont l'identifiant est le plus proche de son adresse — sa **boule**. Les gardiens la conservent jusqu'à une semaine.

Lorsque l'appareil se rallume, il **relève** sa boîte auprès de chacun de ses gardiens, ouvre ce qui lui est destiné, en accuse réception — les gardiens effacent alors — et DCS remet à l'application la charge utile, l'adresse de l'expéditeur, et le canal concerné.

### Vocabulaire

Ces termes ont dans tout le document le sens exclusif qui leur est donné ici.

| Terme | Définition |
| --- | --- |
| Compte | Identité DCS. Son **adresse** est aussi son identifiant de nœud : 256 bits, écrits en 64 caractères hexadécimaux (IV.2). |
| Appareil | Installation de DCS rattachée à un compte. Chaque appareil fait tourner un nœud ; tous les appareils d'un compte portent le même identifiant, celui du compte. |
| Appareil maître | Celui qui détient le secret du compte, et le seul à pouvoir signer la liste des appareils (IV.2). |
| Fiche | Les données publiques d'un compte : preuve d'identité, journal de rotation, liste signée des appareils, adresse réseau signée de chacun (III.1). |
| Journal de rotation | La chaîne des clés d'identité successives du compte, qui relie son adresse à sa clé en vigueur (IV.2). |
| Boule | B(id, ε_β) : les nœuds situés à une distance cyclique au plus ε_β de l'adresse d'un compte, soit environ β nœuds (I.2). |
| Boîte aux lettres | Ce qu'un gardien conserve pour un compte en attendant ses appareils (IV.4). Abrégé en « boîte ». |
| Gardien | Nœud qui tient la boîte d'un compte : un nœud de sa boule, ou son serveur. |
| Remise | Envoi d'une copie à l'appareil destinataire lui-même, allumé, qui en accuse réception. |
| Dépôt | Envoi d'une copie à un gardien, l'appareil ne répondant pas. |
| Relève | Récupération par un appareil, auprès de ses gardiens, de ce qui l'attend. |
| Charge utile | La suite d'octets que l'application confie à DCS. Jamais interprétée (contrainte 8). |
| Copie | Une charge utile chiffrée pour **un** appareil, scellée, découpée en paquets (IV.7). |
| Paquet | L'unité de transport, de taille fixe L (IV.5). |
| Canal | La relation d'échange entre le compte local et un correspondant — ou un ensemble de correspondants pour un canal de groupe. Porte un profil, une option de tunnel, et l'état cryptographique nécessaire (III.3). |
| Profil de sécurité | Ce qui protège un canal, choisi par l'application entre `raw`, `asym` et `asym-groupe` (IV.7). |
| Lien | Le canal chiffré entre deux nœuds voisins du réseau (IV.8). À ne pas confondre avec un canal, qui relie deux comptes. |
| Tunnel, relais, sortie | Un chemin de ℓ relais entre un appareil et sa cible ; la sortie en est le dernier (IV.5). |
| Clé de boîte | La clé qui autorise un dépôt sans preuve de travail (IV.4). |
| Dépôt d'inconnu | Un dépôt sans signature de boîte, payé par une preuve de travail coûteuse et rangé à part (IV.4). |
| Pré-clé | Une clé publique déposée à l'avance, qui permet d'ouvrir une session avec un appareil éteint (IV.7.e). |
| Session | L'état de chiffrement entre **deux appareils** (IV.7.d). |
| Épingle | Le journal et la liste d'appareils d'un autre compte, tels qu'un appareil les a retenus pour refuser tout retour en arrière (IV.2). |
| Serveur de compte | Un appareil du compte, de type serveur, toujours allumé (V.1). Facultatif. |
| Bootstrap | Un compte à part entière qui sert de point d'entrée dans le réseau (V.4). |
| Application | Le logiciel bâti sur DCS. |

### Notations

| Symbole | Définition |
| --- | --- |
| m | Taille d'un identifiant en bits : m = 256, soit 2^m identifiants possibles (III.4). |
| n | Nombre de nœuds actifs. Aucun nœud ne le connaît : chacun l'estime (II.1). |
| k | Taille d'un bucket de la table de routage. |
| α | Nombre de requêtes qu'un lookup garde en vol. |
| q | Nombre de chemins disjoints d'un lookup (IV.3). |
| β | Nombre de nœuds qu'on vise dans une boule. Constante du réseau. |
| ε_β | Rayon d'une boule. Variable : chaque nœud le déduit de β et de son estimation de n. |
| ℓ | Nombre de relais d'un tunnel (IV.5). ℓ = 0 : émission directe. |
| L | Taille fixe d'un paquet. |
| TTL | Durée maximale de conservation d'un paquet par un gardien. |
| W, z | La fonction coûteuse en mémoire et la difficulté de la preuve de travail d'une adresse (IV.2). |
| g | Avance d'un attaquant équipé d'un GPU sur un mobile d'entrée de gamme, pour W. |
| H, H' | Deux fonctions de hachage de 256 bits indépendantes : un même hachage, deux préfixes de domaine. |
| a | Nombre d'appareils d'un compte. |
| c | Nombre de copies d'un envoi sur un canal à deux : a du destinataire + a de l'expéditeur − 1. |
| p | Nombre de membres d'un canal de groupe. |

## I. Le réseau

### 1. Un Kademlia réduit à son annuaire

Le réseau est un Kademlia (Maymounkov et Mazières, 2002) : des identifiants de 256 bits, une table de routage en k-buckets, des lookups itératifs qui divisent la distance à la cible par environ k à chaque saut.

Mais DCS n'est pas une table de hachage distribuée, et c'est une décision, pas une approximation. De Kademlia, DCS ne retient que la fonction d'annuaire — *quels nœuds sont les plus proches de cette clé ?* — parce que c'est tout ce dont il a besoin : résoudre une adresse de compte en appareils joignables, et savoir qui compose une boule. Tout ce qui sert le stockage clé-valeur est retiré : `STORE`, `FIND_VALUE`, la republication périodique des valeurs, la mise en cache le long du chemin de lookup. Ces mécanismes coûteraient du trafic et de la mémoire sans rien apporter, et un magasin clé-valeur ouvert à tous est une invitation à l'abus.

Ce qui reste est l'entretien du réseau lui-même : remplir et rafraîchir les buckets, remplacer les nœuds qui ne répondent plus, et `FIND_NODE`.

### 2. La boule

Deux distances coexistent, et les confondre serait une erreur. Le routage — les buckets, les lookups — emploie la distance XOR de Kademlia, qui lui donne sa structure arborescente. Les boules, elles, emploient une distance cyclique : les identifiants sont vus comme des entiers modulo 2^m, et 0 est voisin de 2^m − 1.

```math
d(x,y) = \min\big(|x-y|,\; 2^m-|x-y|\big), \qquad B(c, r) = \{\, x : d(x,c) \le r \,\}
```

B(c, r) est donc l'intervalle [c − r, c + r] pris modulo 2^m, soit 2r + 1 identifiants. Le schéma suivant montre deux boules de rayon 2 ; celle de centre 0 se prolonge à l'autre extrémité de l'espace des clés, ce que la distance XOR ne permettrait pas de dire.

```text
 2^m−2  2^m−1    0      1      2   |   3      4      5      6      7
 [------- boule de centre 0 ------]
                                   [------- boule de centre 5 ------]
```

β est une constante du réseau, ε_β une variable. Chaque nœud choisit son ε_β de façon qu'une boule contienne à peu près β nœuds actifs, ce qui suppose de connaître n :

```math
\beta \approx n \cdot \frac{2\,\varepsilon_\beta + 1}{2^m}
```

Comme personne ne connaît n, chacun l'estime pour son propre compte (II.1), et deux nœuds n'obtiennent donc pas tout à fait le même rayon. Leurs boules autour d'un même compte ont néanmoins le même centre : elles sont emboîtées, et c'est ce qui les rend utilisables malgré le désaccord (IV.4).

La boule est ce qui permet d'écrire à un compte dont tous les appareils sont éteints sans qu'aucun serveur existe : elle tient sa boîte aux lettres et conserve ses pré-clés. C'est le seul mécanisme de DCS qu'une application ne peut pas désactiver, puisque la contrainte 2 en dépend entièrement.

### 3. Ce que le réseau coûte

Trois paramètres sont choisis — k, β, le TTL — et trois grandeurs sont subies : la mémoire, le temps, le trafic. Augmenter k, β ou le TTL consomme davantage de mémoire et rend le réseau plus résistant au va-et-vient des nœuds ; k et β augmentent aussi le trafic. L'arbitrage central reste celui de toute table de routage : de la mémoire contre du temps.

ℓ est à part. Il ne protège pas le réseau et ne l'aide en rien ; il multiplie par ℓ + 1 le trafic et la latence d'un envoi, au seul bénéfice de la confidentialité des relations. C'est aussi le seul de ces paramètres que l'application choisit.

Les chiffres qui suivent sont des ordres de grandeur par nœud, pour un réseau stable et uniformément peuplé. Ils doivent être confirmés par simulation. On prend n = 10⁶, k = 20, α = 3, β = 20, q = 4, un aller-retour de 100 ms, ℓ = 3, L = 2 Ko, W ≈ 0,5 s par essai et z = 7, deux appareils par compte, une fiche de 0,5 Ko, un contact de table de 120 octets et un contact compact de 50 octets.

**La table de routage domine tout le reste.** Environ log₂ n ≈ 20 buckets sont non vides, de k contacts chacun : 50 Ko de mémoire. Un lookup demande h ≈ ln n / ln k ≈ 4,6 sauts, soit une demi-seconde, et fait circuler q·α·h·k contacts compacts, soit 55 Ko.

```math
S_{\text{table}} \approx k \log_2 n \cdot s_t, \qquad h \approx \frac{\ln n}{\ln k}, \qquad T_{\text{lookup}} \approx h \cdot \mathrm{RTT}, \qquad N_{\text{lookup}} \approx q\,\alpha\,h\,k \cdot s_c
```

Rafraîchir ces vingt buckets une fois par heure revient donc à vingt lookups, soit **environ 25 Mo par jour, quoi que fasse l'application**. À titre de comparaison, une messagerie active — six cents envois et six cents réceptions par jour — représente 4,8 Mo. Le tableau suivant montre l'arbitrage sur k :

| k | Table | Sauts par lookup | Durée d'un lookup |
| --- | --- | --- | --- |
| 8 | 19 Ko | 6,6 | 0,7 s |
| 20 | 48 Ko | 4,6 | 0,5 s |
| 100 | 240 Ko | 3,0 | 0,3 s |

**Un envoi coûte peu, un dépôt coûte cinq fois plus.** Une copie remise directement traverse ℓ + 1 sauts, soit 8 Ko et deux dixièmes de seconde. La même copie déposée dans une boule est répliquée sur β nœuds : 40 Ko, auxquels s'ajoute un lookup de la boule au premier dépôt. Une application dont les deux extrémités sont rarement allumées en même temps doit donc être dimensionnée sur le dépôt et non sur la remise.

**Les boîtes sont bornées par les quotas, pas par l'usage.** Un nœud appartient en moyenne à β boules et tient donc β boîtes. Sans plafond, un compte de deux appareils absents une semaine laisserait 17 Mo chez chacun de ses gardiens ; les quotas de IV.4 ramènent cela à 8 Mo au plus par boîte et 64 Mo par nœud.

```math
S_{\text{boîte}} \approx \rho \cdot T_{\text{garde}} \cdot L, \qquad S_{\text{nœud}} \approx \beta \cdot S_{\text{boîte}}
```

**Un tunnel coûte 14 Ko à l'ouverture** — trois échanges de clés hybrides de 2,3 Ko par saut, chacun traversant les sauts déjà construits — et se renouvelle toutes les dix minutes, soit 2 Mo par jour et par tunnel maintenu. Un relais reçoit ρ ≈ ℓ·σ·n_e/n_r paquets par seconde, soit 0,13 à 0,25 Ko/s dans nos hypothèses.

**La relève** coûte un lookup de la boule, la liste des empreintes chez chaque gardien, et chaque paquet une seule fois : quelques mégaoctets par jour d'absence.

**Une attaque coûte des créations de compte.** Tout se ramène là : une minute de mobile, ou six dixièmes de seconde de GPU si g = 100. Mais la position d'un compte n'est connue qu'après le calcul (IV.2), si bien que placer un nœud dans une boule précise demande en moyenne n/β essais — 8 heures de GPU à un million de nœuds — et en capturer une entière, β fois plus.

Deux conséquences méritent d'être retenues. La première est qu'**un compte coûte au réseau environ 32 Mo par jour avec un appareil, 68 Mo avec deux**, l'essentiel étant l'entretien de la table. La seconde en découle : **une application légère paie le prix d'un nœud complet**. Un objet connecté qui remonte vingt-quatre mesures par jour émet 48 Ko et entretient 25 Mo de table, cinq cents fois son trafic utile. C'est disproportionné, et cela pose la question d'un nœud léger qui renoncerait à tenir une table complète. La réponse n'est pas tranchée (points ouverts).

## II. Les opérations

### 1. Estimer la taille du réseau

Chaque nœud estime n tout seul, sans coordination et sans croire personne sur parole.

Il choisit plusieurs cibles dans l'espace des clés : la sienne, et d'autres tirées au hasard — point qui n'est pas cosmétique, car un attaquant qui aurait entouré le nœud fausserait une estimation fondée sur son seul voisinage. Pour chaque cible i, il cherche les nœuds les plus proches au sens cyclique ; il en trouve c_i, dont le plus lointain est à la distance d_i. Chaque cible lui donne ainsi une densité locale, qu'il extrapole à l'espace entier :

```math
\hat n = \frac{\sum_i (c_i - 1)}{\sum_i 2\,d_i / 2^m}
```

L'erreur relative vaut environ l'inverse de la racine du nombre de nœuds découverts, comme tout comptage : cent nœuds pour ±10 %, quatre cents pour ±5 %. Le nœud recommence périodiquement, et déduit ε_β de son estimation. Ces lookups vers des adresses aléatoires ont un second usage, décrit en IV.5 : ils alimentent la réserve dans laquelle les tunnels tirent leurs relais.

### 2. Les quatre opérations

Les opérations portent le nom de ce qu'elles font sur le réseau, et non de ce que l'application croit faire.

**a) RESOLVE — d'une adresse à des appareils joignables.** Si la fiche cherchée n'est pas déjà en cache, l'appareil la recherche par un lookup de l'adresse, sur q chemins disjoints (IV.3), acheminé par le tunnel du canal lorsque le canal en a un. Il vérifie ensuite la fiche dans l'ordre du moins cher au plus cher (IV.2), la confronte à son épingle s'il en détient une, et obtient la liste des appareils avec leurs clés et leurs adresses réseau. C'est la seule étape où une adresse IP apparaît.

**b) JOIN — entrer dans le réseau.** Le nouveau nœud interroge son bootstrap, qui calcule les positions de ses buckets, les remplit avec ce qu'il connaît et répond. Le bootstrap ne relaie pas la requête plus loin : il ne doit pas devenir un amplificateur de trafic. Le nœud reconstruit ensuite ses buckets par ses propres lookups, d'abord vers son identifiant puis vers chaque bucket, ce qui dilue les nœuds douteux que la table du bootstrap pourrait contenir. Un nœud n'entre dans une table qu'après avoir répondu depuis l'adresse annoncée dans sa fiche et après vérification de sa preuve de travail.

**c) SEND — remettre une charge utile à tous les appareils d'un compte.** L'appareil résout l'adresse, puis vise chaque appareil du destinataire et chacun de ses propres autres appareils. Pour ceux avec lesquels le canal n'a pas de session, il obtient une pré-clé par un tunnel : auprès de l'appareil lui-même s'il est allumé, sinon auprès du serveur du compte, sinon auprès de sa boule. Il chiffre une copie par appareil, la scelle, la découpe en paquets de taille L, et l'envoie. Si l'appareil accuse réception par une signature, c'est terminé. Sinon la copie part chez les gardiens, signée par la clé de boîte du destinataire.

Reste le cas de l'expéditeur qui ne détient pas cette clé, parce qu'il n'a jamais été autorisé. Il ne peut alors émettre qu'un *dépôt d'inconnu* : une charge utile unique, accompagnée d'une preuve de travail nettement plus coûteuse (IV.4). DCS la remontera à l'application en la marquant comme telle, sans rien préjuger de ce qu'il convient d'en faire.

**d) FETCH — récupérer ce qui est arrivé pendant l'absence.** Au rallumage, l'appareil envoie à chacun de ses gardiens une requête signée par sa clé d'appareil, portant un nonce, la date et l'identité du gardien visé : rejouée ailleurs ou plus tard, elle est refusée. Chaque gardien répond par la liste des empreintes qu'il détient — de sorte que quelques nœuds malveillants ne suffisent pas à faire passer une boîte pour vide — et l'appareil ne télécharge chaque paquet qu'une fois. Il tente d'ouvrir chaque copie ; celles qui résistent sont destinées à un autre appareil du compte et restent en place. Il n'accuse réception que de ce qu'il a ouvert, et les gardiens n'effacent qu'à ce moment. DCS remonte enfin chaque charge utile à l'application, avec l'expéditeur et le canal.

## III. Les structures

### 1. La fiche

La fiche est ce qu'un compte publie de lui-même, et elle se vérifie entièrement sans avoir à faire confiance à qui la transmet. Elle contient la preuve d'identité — le résultat w de la preuve de travail et les deux valeurs dont il dépend —, le journal de rotation d'où se déduit la clé d'identité en vigueur, la liste des appareils signée par cette clé, et l'adresse réseau de chaque appareil signée par cet appareil. Pour chaque appareil, la liste donne sa clé d'appareil, sa clé d'identité, son numéro, son type et sa participation au relais. S'y ajoutent les clés publiques de boîte, la version, la date d'expiration et l'identifiant d'algorithme de chaque clé.

Deux absences sont volontaires. La fiche ne porte aucun ordre de priorité entre appareils : il n'y a pas d'appareil principal, tous reçoivent leur copie. Et elle ne porte pas les pré-clés, qui forment un paquet distinct chez les gardiens (IV.7.e), afin qu'une fiche reste courte — une demi-page pour deux appareils, de quoi tenir dans un paquet.

C'est cette structure qui réalise la définition publique d'un compte : une adresse, et des adresses d'appareils signées.

### 2. La table de routage

Les k-buckets de Kademlia, à ceci près que chaque contact porte de quoi vérifier la preuve de travail de son adresse — w, l'adresse réseau, et les deux valeurs dont w dépend —, soit environ 120 octets. Une entrée ne retient qu'une adresse réseau par compte : la dernière vérifiée depuis laquelle l'un de ses appareils a émis. Les autres appareils se retrouvent par la fiche.

### 3. L'état d'un canal

Un canal retient l'adresse du correspondant — ou la liste des membres s'il est de groupe —, le profil, l'option de tunnel et ℓ, l'épingle du correspondant, la clé de boîte reçue de lui, et une session par appareil d'en face. L'ensemble est chiffré sur l'appareil et n'est transmis qu'aux autres appareils du compte.

Ce que le canal ne retient pas importe davantage : aucune charge utile passée, aucun nom, aucune trace d'une relation acceptée ou refusée. Ce qui a été remis à l'application est oublié. L'application tient ce dont elle a besoin, et elle seule (contrainte 8).

### 4. L'espace des clés

m = 256 bits, soit la taille des hachages dont les identifiants sont tirés (IV.2).

## IV. La sécurité

Avant le détail, trois principes et une image.

**Ce qui est public l'est irrémédiablement.** Un identifiant de nœud est un compte, et sa fiche donne l'adresse IP de ses appareils : la présence d'un compte sur le réseau et sa localisation grossière sont visibles de tous. Sur un réseau mobile, l'adresse est partiellement masquée par un NAT partagé et change souvent ; en Wi-Fi, c'est celle du domicile. Ce risque est accepté, faute d'alternative : sans serveur central, il n'existe aucun autre moyen de joindre un appareil.

**Ce qui est protégé l'est par le canal.** La charge utile est protégée par le profil, dès lors qu'il n'est pas `raw`. La relation elle-même — qui écrit à qui — n'est protégée que si le canal passe par un tunnel, et seulement contre un observateur partiel.

**Le défaut est sûr.** Un canal ouvert sans choix explicite est un canal `asym` avec trois relais. Le profil `raw` et l'émission directe restent accessibles, mais jamais par défaut (contrainte 7).

Un paquet porte donc jusqu'à trois couches emboîtées : la session de bout en bout et son enveloppe scellée, qui ne s'ouvrent que sur l'appareil destinataire ; une couche par relais, que chaque relais retire et lui seule ; et le chiffrement du lien, saut par saut.

```text
┌─ Lien entre deux nœuds (IV.8) ────────────────────────────────────┐
│ ┌─ Couche du relais 1 (IV.5) ───────────────────────────────────┐ │
│ │ ┌─ Couche du relais 2 (IV.5) ───────────────────────────────┐ │ │
│ │ │ ┌─ Couche du relais 3 (IV.5) ───────────────────────────┐ │ │ │
│ │ │ │ ┌─ Enveloppe scellée (IV.7) ────────────────────────┐ │ │ │ │
│ │ │ │ │ ┌─ Session : Double Ratchet + SPQR (IV.7) ──────┐ │ │ │ │ │
│ │ │ │ │ │ charge utile de l'application                 │ │ │ │ │ │
│ │ │ │ │ └───────────────────────────────────────────────┘ │ │ │ │ │
│ │ │ │ └───────────────────────────────────────────────────┘ │ │ │ │
│ │ │ └───────────────────────────────────────────────────────┘ │ │ │
│ │ └───────────────────────────────────────────────────────────┘ │ │
│ └───────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
      taille fixe L à chaque saut ; ℓ = 0 retire les couches de relais
```

Avec le profil `raw`, les deux couches intérieures n'existent pas : la sortie du tunnel et les gardiens lisent la charge utile en clair.

### 1. Les adversaires

**Celui qui regarde passer le trafic.** Un fournisseur d'accès, un État, voit ce qui entre et sort d'un nœud. Les liens chiffrés lui retirent le contenu (IV.8) ; le transport interchangeable et les ponts lui compliquent le blocage. S'il voit une grande partie d'Internet, en revanche, il relie les deux extrémités d'un tunnel par simple corrélation temporelle, et DCS n'a rien à lui opposer (IV.6).

**Celui qui peuple le réseau de nœuds à lui.** C'est la menace classique d'un réseau pair à pair : entourer une cible pour l'isoler, ou capturer sa boule pour effacer ce qui lui est destiné. Tout repose ici sur le fait qu'un identifiant coûte une preuve de travail et qu'on ne choisit pas sa position (IV.2), que les tables refusent les nœuds non vérifiés et ne se renouvellent pas trop vite (IV.3), et que la boîte est répliquée et signée (IV.4). Capturer une boule reste possible : cela coûte des heures de GPU sur un grand réseau, quelques minutes sur un petit.

**Celui qui veut remplir les boîtes.** Connaissant une adresse, il peut y déposer. Les dépôts sont donc réservés aux détenteurs de la clé de boîte ; les autres passent par un dépôt d'inconnu, payé par une preuve de travail et rangé dans une file de faible capacité qui ne peut pas déborder sur le reste (IV.4).

**Celui qui exploite des relais.** Avec trois relais tirés au hasard, il lui faut tenir à la fois le premier et le dernier pour relier un expéditeur à son destinataire. Si l'application a choisi l'émission directe, il n'a rien à faire : la relation est publique (IV.5).

**Celui qui prend l'appareil.** Le vol ou la saisie livre les clés de cet appareil, jamais celles du compte : le stockage est chiffré, les pré-clés à usage unique sont effacées après usage, le maître révoque l'appareil, et la rotation permet de reprendre le compte même si c'est le maître qui a été pris (IV.2).

**Celui qui héberge le serveur de compte.** Le serveur est un appareil du compte : il lit sa propre copie de tout, jusqu'à sa révocation. Il ne détient ni le secret du compte ni la clé de rotation, et la boule reste le recours s'il refuse de répondre.

**L'application elle-même.** C'est l'adversaire que la contrainte 7 fait apparaître : rendre le profil et le tunnel à l'application, c'est accepter qu'elle choisisse mal. DCS peut énoncer la garantie de chaque combinaison et refuser celles dont il ne saurait rien dire ; il ne peut pas décider à sa place.

**Enfin, hors de portée.** Un client déjà compromis par un logiciel espion donne accès à tout, et le chiffrement de bout en bout n'en limite que les effets dans le temps. Un utilisateur sous contrainte est hors périmètre. Contre un développeur sous contrainte, il n'y a que des builds reproductibles et signés (IV.12). Contre un futur ordinateur quantique, le chiffrement hybride (IV.10).

Hors ces trois derniers cas, et hors du profil `raw`, la charge utile reste protégée quel que soit l'adversaire.

### 2. L'identité d'un compte

Le principe qui gouverne toute cette section tient en une phrase : **le vol d'un appareil ne doit jamais faire perdre le compte**.

Trois niveaux de clés en découlent. Le secret du compte ne vit que sur l'**appareil maître** ; il détermine la clé d'identité P, dont l'unique usage est de signer la liste des appareils. Chaque **appareil** tire lui-même deux clés qui ne le quittent jamais : une clé d'appareil, qui signe son adresse réseau, ses relèves, ses accusés, ses dépôts de pré-clés et ses réponses de nœud ; et une clé d'identité, qui sert au chiffrement de bout en bout. Leurs parties publiques sont inscrites dans la liste signée par P, et cette inscription tient lieu de certificat. Enfin une **clé de rotation** R₁, tirée à la création, indépendante du secret du compte, dont seule l'empreinte est publiée et dont la valeur est conservée hors ligne sous forme de vingt-quatre mots.

```mermaid
flowchart TD
  R["R₁ : 24 mots hors ligne<br/>(sur aucun appareil)"]
  s["s : secret du compte<br/>(appareil maître seul)"]
  P["P : clé d'identité"]
  L["Liste des appareils<br/>signée par P, durée limitée"]
  D1["Appareil 1 :<br/>clé d'appareil, clé d'identité"]
  D2["Appareil 2 :<br/>clé d'appareil, clé d'identité"]
  s --> P
  R -.->|"rotation : désigne le P suivant"| P
  P -->|"signe"| L
  L -->|"certifie"| D1
  L -->|"certifie"| D2
```

Un appareil secondaire volé ne livre donc que lui-même, et le maître le retire en signant une liste qui ne le contient plus. Un maître volé livre le secret du compte, mais pas R₁ : la rotation permet de reprendre la main.

**L'adresse s'achète.** L'identifiant de nœud, qui est l'adresse du compte, dérive d'une fonction coûteuse en mémoire appliquée à la première clé d'identité et à l'empreinte de la clé de rotation :

```math
w = W(P_0 \,\|\, H(R_1)), \qquad \mathrm{id} = H(w), \qquad \text{valide si } H'(w) < 2^{m-z}
```

La condition signifie que H'(w) commence par z bits nuls. Deux propriétés en découlent, et elles font tout le travail. D'abord, **on ne connaît sa position qu'après avoir payé** : chaque essai coûte un W complet, qu'on cherche une adresse valide ou qu'on vise un endroit précis de l'espace des clés. Un compte ne choisit donc pas son voisinage, et c'est ce qui protège les boules. Ensuite, **l'adresse se certifie elle-même** : qui la reçoit par un canal sûr peut vérifier toutes les clés qu'on lui présentera ensuite, sans autorité d'aucune sorte.

Les paramètres d'Argon2id sont fixés et versionnés — les changer définit un autre réseau. La mémoire est la plus élevée qu'un mobile d'entrée de gamme supporte, pour réduire l'avance d'un GPU ; z est réglé pour qu'une création de compte dure environ une minute sur ce mobile.

**Le journal relie l'adresse à la clé du jour.** L'entrée 0 est le couple (P₀, H(R₁)), que la preuve de travail lie à l'adresse. Chaque entrée suivante est (Rᵢ, Pᵢ, H(Rᵢ₊₁)), signée par Rᵢ, et n'est valide que si H(Rᵢ) était bien l'engagement pris à l'entrée précédente. La clé en vigueur est le P de la dernière entrée, et la fiche voyage toujours avec son journal.

```mermaid
flowchart LR
  id["adresse"] -.-|"preuve de travail"| E0
  E0["Entrée 0<br/>P₀, H(R₁)"] -->|"H(R₁) = engagement"| E1["Entrée 1<br/>R₁, P₁, H(R₂)<br/>signée par R₁"]
  E1 -->|"H(R₂) = engagement"| E2["Entrée 2<br/>R₂, P₂, H(R₃)<br/>signée par R₂"]
```

**La rotation reprend un compte.** Elle s'emploie quand le maître est volé, perdu, ou seulement suspect. L'appareil sur lequel on saisit les vingt-quatre mots devient le nouveau maître : un autre appareil du compte, ou un appareil neuf. Il tire son propre secret et la clé de rotation suivante. Rien de secret n'est requis au départ : le journal et la preuve d'identité sont publics, et un appareil neuf les obtient de la boule du compte, qui les conserve sans limite de durée. L'adresse ne change pas, la preuve de travail n'est pas refaite, et tout ce que signait l'ancienne clé devient caduc. Chaque Rᵢ ne sert qu'une fois : la rotation révèle les mots suivants et impose de détruire les précédents. Un nœud refuse toute clé antérieure à la dernière rotation qu'il connaît, de sorte qu'un ancien Rᵢ retrouvé est sans valeur. Un attaquant qui détient le maître peut usurper le compte jusqu'à la rotation, mais il ne peut pas l'empêcher.

**Encore faut-il que la rotation se sache.** Sinon l'ancienne clé suffirait à usurper le compte auprès de quiconque l'ignore. Le nouveau maître annonce donc la rotation sur chacun de ses canaux ouverts, à chaque appareil de chaque correspondant, et l'annonce attend chez un gardien les appareils éteints. Elle porte le journal complet, la nouvelle liste et, pour ceux qui la détenaient, une nouvelle clé de boîte — l'ancienne étant connue de qui détient l'ancien maître. Elle se vérifie seule, par les signatures des Rᵢ révélés, quel que soit le canal qui la transporte, et se renvoie jusqu'à accusé de réception.

Chaque appareil **épingle** le journal de ses correspondants : il refusera ensuite toute fiche, toute pré-clé et toute charge utile dont le journal serait plus court ou divergent, et mettra son épingle à jour sur un journal plus long. Quand l'épingle change, les appareils absents de la nouvelle liste deviennent périmés : on ne leur écrit plus, et ce qu'ils émettent est refusé. Un compte avec lequel aucun canal n'est ouvert n'est pas prévenu ; il constatera la rotation sur la fiche que lui donnera la boule.

**Toute modification de la liste est signalée.** Ajout, retrait, changement de clé : chaque appareil en informe l'application, et un appareil retiré apprend son retrait. Un attaquant qui détient le maître et touche à la liste est donc visible. S'il n'y touche pas, il lit sans bruit ce qui est destiné au maître — raison pour laquelle la rotation doit être faite dès que le maître fait défaut, sans attendre d'indice.

**La liste expire.** Sa date d'expiration signée, de l'ordre d'une semaine, empêche qu'une ancienne liste contenant un appareil révoqué soit rejouée indéfiniment. Le maître doit donc se montrer au moins une fois par période. Une liste expirée ne certifie plus rien : les appareils ne peuvent plus être joints ni relever, et si le maître ne revient pas, il faut tourner. L'identité, elle, n'expire jamais : les gardiens continuent d'accepter les dépôts, et le compte reste récupérable par ses vingt-quatre mots sans limite de durée. Chaque appareil republie enfin sa propre adresse réseau quand son IP change, signée par sa clé d'appareil et non par P.

**Vérifier une fiche se fait du moins cher au plus cher.** Le format d'abord, puis l'égalité entre l'empreinte de w et l'adresse, puis les z bits nuls, puis les signatures. L'égalité W(P₀ ‖ H(R₁)) = w vient en dernier, car une fausse fiche qui passe le test des z bits ne coûte à son auteur que 2^z hachages ; elle n'est calculée qu'une fois par adresse, puis mise en cache, et seulement si le nœud a une raison de le faire — une place libre dans sa table, ou un compte dont il tient la boîte. Le budget de ces vérifications est global et non compté par adresse IP, qu'un attaquant contournerait par les sorties de tunnels ou une plage IPv6.

Le tableau suivant récapitule les clés du système.

| Clé | Où elle vit | Ce qu'elle fait | Durée de vie |
| --- | --- | --- | --- |
| Secret du compte et identité P | Appareil maître | Signe la liste des appareils | Jusqu'à la rotation suivante |
| Rotation Rᵢ | Hors ligne, 24 mots | Signe une entrée du journal | Un seul usage, puis destruction |
| Clé d'appareil | Chaque appareil ; publique dans la liste | Adresse réseau, relèves, accusés, dépôts de pré-clés, réponses de nœud | Tant que l'appareil est dans la liste |
| Clé d'identité | Chaque appareil ; publique dans la liste | Premier échange, signature des pré-clés, enveloppe scellée | Tant que l'appareil est dans la liste |
| Pré-clés | Tirées par l'appareil ; publiques chez les gardiens | Ouvrir une session avec un appareil éteint | Un usage, ou renouvellement hebdomadaire |
| Session | Chaque paire d'appareils qui communiquent | Chiffrement de bout en bout | Renouvelée en continu |
| Clé de boîte | Publique dans la liste ; secrète chez les comptes autorisés | Autoriser un dépôt sans preuve de travail | Jusqu'à la révocation ou la rotation suivante |
| Clé de tunnel | Une par saut | Chiffrement en couches | Quelques minutes |

Reste à dire ce qu'on fait quand un appareil disparaît. Un appareil secondaire, serveur compris : le maître signe une liste sans lui, et l'expiration se charge d'éliminer les anciennes. Le maître, s'il reste un autre appareil : on y saisit les vingt-quatre mots, il devient maître. Le maître, s'il était seul : même chose sur un appareil neuf ; l'adresse survit, mais tout ce que l'application conservait localement est perdu. Le maître **et** les vingt-quatre mots : le compte est perdu, il faut en créer un autre.

Pour une application, trois choses sont à retenir de cette section. L'adresse se certifie seule, donc il n'y a pas d'autorité de certification à prévoir. La création d'un compte prend une minute, ce qui compte pour qui veut en créer en série — un banc de test, une flotte à provisionner — et DCS expose W et z pour les réseaux d'essai. Enfin les vingt-quatre mots sont l'unique recours : l'application décide comment les présenter et les faire conserver, DCS ne les stocke jamais.

### 3. La tenue des tables de routage

Un attaquant qui crée beaucoup de nœuds peut entourer une cible jusqu'à la couper du réseau, ou se glisser dans une boule. Le coût des identifiants (IV.2) est la première défense ; cinq règles la complètent.

**Un nœud n'entre dans une table qu'à l'adresse d'où il parle.** S'il en annonce une autre, elle est testée : un nonce envoyé là doit revenir signé par sa clé d'appareil. Une adresse inventée, ou celle d'un tiers qu'on voudrait faire inonder, n'entre donc jamais dans les tables — DCS ne peut pas servir d'amplificateur. Un test raté ne pénalise pas l'entrée déjà présente pour ce nœud.

**L'ancienneté protège, mais pas indéfiniment.** Comme dans Kademlia, un nœud ancien et toujours vivant n'est pas évincé au profit d'un nouveau venu ; mais ce privilège s'arrête à une semaine environ. Les tables se renouvellent ainsi, ce qui limite les traces qu'elles conservent. À l'échéance, le remplaçant est tiré au hasard dans le cache et non choisi parmi les plus récents, qu'un attaquant peut fournir en quantité.

**Les lookups suivent q chemins disjoints**, selon l'idée de S/Kademlia : chaque nœud n'est interrogé que par un seul chemin, et le résultat est juste dès qu'un chemin au moins est sain. Comme tous les chemins finissent chez les voisins de la cible, la protection d'une cible revient toujours au coût de son entourage.

**Le bootstrap est un point de confiance assumé** : compromis, il éclipse ceux qui entrent par lui. Le fait que le nouveau nœud reconstruise ensuite ses buckets par lui-même dilue au moins les nœuds douteux qu'un bootstrap honnête aurait pu recevoir.

**L'estimation de n porte sur des cibles tirées au hasard** et pas seulement sur le voisinage : la fausser suppose de placer des nœuds autour de la victime *et* autour de ces cibles, chacun au prix d'une preuve de travail.

Tout cela rend les attaques coûteuses, non impossibles. À un million de nœuds, se placer dans une boule donnée demande environ huit heures de GPU ; à dix mille, quelques minutes. **Un réseau jeune est donc faiblement protégé**, ce qui est l'argument le plus solide en faveur d'un réseau unique partagé par toutes les applications plutôt que d'un réseau par application (points ouverts).

### 4. Les boîtes aux lettres

Quand l'appareil visé répond, il reçoit sa copie et signe. Quand il ne répond pas, la copie va chez un gardien : le serveur du compte s'il en a un, sinon les β nœuds de sa boule. Les gardiens conservent jusqu'au TTL. Sans serveur, la boule est le seul chemin vers un compte éteint — elle ne peut donc pas être optionnelle, à la différence du serveur.

**Pourquoi une boule plutôt que les β plus proches.** Expéditeur et destinataire estiment n chacun de leur côté et n'obtiennent pas le même rayon. Leurs boules ayant le même centre, elles s'emboîtent : avec ±10 % d'erreur, dix-huit nœuds sur vingt sont communs, et un seul suffirait. La règle « les β plus proches » aurait un défaut grave par comparaison : un nœud hostile plus proche y évincerait un nœud honnête, alors que dans une boule de rayon fixé il s'ajoute sans chasser personne. Un nœud accepte de tenir une boîte jusqu'à deux fois son propre rayon, pour absorber l'écart entre estimations.

**Le serveur de compte est un gardien comme un autre.** C'est un appareil du compte, toujours allumé, qui reçoit sa propre copie de tout et tient en plus la boîte des autres appareils. L'expéditeur lui confie les copies des appareils éteints et ne va dans la boule que si le compte n'a pas de serveur ou qu'aucun ne répond. Pour un compte dont le serveur répond, la boule ne contient donc rien, et la capturer ne permet plus d'effacer quoi que ce soit.

**Déposer demande une autorisation.** Le compte possède une clé de boîte, distincte de ses autres clés, dont la partie publique figure dans sa liste signée et la partie secrète est transmise par canal chiffré aux comptes que l'application autorise — ainsi qu'à ses propres appareils. Chaque paquet déposé ou remis est signé par cette clé, avec l'empreinte du paquet et le compte visé : la signature vaut chez tous les gardiens et ne se recycle pas pour un autre paquet. Comme tous les détenteurs signent avec la même clé, le gardien sait que le dépôt est autorisé sans pouvoir dire par qui.

**Révoquer, c'est changer la clé** et la redistribuer à tous les autres. La liste porte alors la nouvelle clé et, pendant vingt-quatre heures, l'ancienne, pour ne pas perdre ce qui était déjà en route. Passé ce délai, un expéditeur refusé garde son paquet jusqu'à ce que la nouvelle clé lui parvienne — elle l'attend dans sa propre boîte. Une rotation, elle, ne laisse aucun délai de grâce, puisque l'ancienne clé est connue de qui détient l'ancien maître. Cesser d'écrire à quelqu'un ne change rien : il peut encore déposer, mais pas relever ; seule la révocation l'arrête.

**Un dépôt sans signature est un dépôt d'inconnu.** Il ne porte qu'une charge utile, accompagnée d'une preuve de travail nettement plus coûteuse, liée au paquet, au compte visé et à la date. Le gardien le range dans une file à part, de faible capacité : un inconnu qui la remplit bloque les autres inconnus, jamais les comptes autorisés. Le déposant joint sa propre clé de boîte pour qu'on puisse lui répondre. DCS remonte le tout à l'application avec la mention « expéditeur non autorisé », et s'arrête là.

**Les quotas font tenir le tout.** Un gardien n'accepte un dépôt que pour un compte dont l'identité est valide et dont il a vérifié la preuve de travail ; l'expiration de la liste des appareils n'y fait pas obstacle. Il vérifie l'empreinte de chaque paquet et limite le nombre de paquets et de dépôts en proportion du nombre d'appareils du compte — **compté au plus quatre**, puisque la liste est signée par le compte lui-même et qu'y ajouter des appareils ne coûte rien. Au plafond global, il n'écarte pas le nouveau venu : il évince le plus vieux paquet de la boîte la plus grosse, et ne refuse le dépôt que si cette boîte est précisément celle du dépôt. Un compte qui sature sa propre boîte n'évince ainsi que ses propres paquets. Tout paquet plus vieux que le TTL disparaît. Et quand un nouveau nœud entre dans la boule d'une boîte, celle-ci lui est recopiée : les boîtes suivent l'arrivée des nœuds.

**Une copie par appareil, sans étiquette.** Un dépôt n'indique pas à quel appareil il est destiné. Chaque appareil relève donc tout, ouvre ce qui s'ouvre, et n'accuse que cela ; le reste attend son destinataire ou le TTL. C'est un coût — chacun télécharge les copies des autres — et une propriété : le gardien ne sait pas combien d'appareils sont actifs ni lesquels.

**Relever est réservé au compte.** La requête est signée par la clé d'appareil et porte la liste signée, un nonce, la date et le gardien visé ; rejouée ailleurs ou plus tard, elle est refusée. L'appareil interroge tous ses gardiens, qui donnent d'abord leurs empreintes — quelques nœuds malveillants ne peuvent donc pas faire passer une boîte pour vide. Un gardien n'efface qu'après un accusé signé, et refuse ensuite de reprendre le même paquet jusqu'au TTL.

**Les gardiens tiennent aussi les pré-clés**, et les nœuds de la boule conservent en outre l'identité du compte — sa preuve d'identité et le plus long journal qu'ils aient vu — sans limite de durée. C'est ce qui rend possible la récupération par les vingt-quatre mots quand tous les appareils ont disparu.

**Que peut un attaquant qui capture une boule ?** Il lui faut y placer des nœuds, à n/β créations de compte chacun : huit heures de GPU à un million de nœuds, cinq minutes à dix mille. Il peut alors effacer des paquets. Il ne peut ni les lire ni savoir qui les a envoyés — sauf en profil `raw`, où il lit tout en clair. La réplication limite les dégâts, et un serveur de compte joignable les annule.

De tout cela, l'application ne voit que deux opérations : **autoriser** un compte, c'est-à-dire lui transmettre la clé de boîte, et **révoquer**. Accepter ou bloquer une relation se ramène à cela ; ce qu'on appelle un contact reste à l'application.

```mermaid
sequenceDiagram
  participant A as Appareil émetteur
  participant G as Gardiens du destinataire<br/>(serveur, sinon boule)
  participant B as Appareil destinataire
  A->>B: copie pour cet appareil (direct ou par tunnel)
  Note over A: pas d'accusé : l'appareil est éteint
  A->>G: dépôt signé par la clé de boîte du destinataire
  Note over G: identité valide ?<br/>signature (sinon : dépôt d'inconnu)<br/>quotas, TTL
  Note over B: se rallume
  B->>G: relève signée (nonce, date, gardien visé)
  G-->>B: empreintes des paquets conservés
  B->>G: demande ceux qu'il n'a pas
  G-->>B: paquets, une fois chacun
  Note over B: ouvre ce qui lui est destiné
  B->>G: accusé signé
  Note over G: efface
```

### 5. Les tunnels

Un tunnel est un circuit à la manière de Tor, sans délai de mélange : ℓ relais tirés au hasard, chiffrement en couches. Il est facultatif, et c'est l'application qui en décide canal par canal (contrainte 7).

**Pourquoi trois relais.** Avec un seul, l'opérateur du relais voit les deux extrémités, et il lui en coûte une minute de preuve de travail pour en exploiter un. Avec deux, la sortie émet en son propre nom et le premier relais connaît l'expéditeur : un attaquant qui tient le premier relais et un nœud de la boule du destinataire les relie avec une probabilité f, et non f². Avec trois, comme dans Tor, le premier ne voit que l'expéditeur et le relais du milieu, la sortie que le relais du milieu et le destinataire ; il faut tenir les deux bouts. Les cellules changent de nonce à chaque saut, faute de quoi le premier et le dernier relais les appareraient à vue.

Le risque résiduel est assumé : si une fraction f des relais est hostile, chaque tunnel a une probabilité f² d'être compromis aux deux bouts — avec f = 10 % et cent quarante-quatre tunnels par jour, la probabilité qu'au moins un le soit dans la journée approche les trois quarts. Le relais de garde fixe de Tor n'est pas repris : les relais sont ici des nœuds ordinaires, mobiles compris, dont la disponibilité ne se garantit pas ; un garde souvent éteint imposerait de nouveaux tirages et annulerait le bénéfice.

**D'où viennent les relais.** Jamais d'une requête émise pour le tunnel : le nœud interrogé juste avant d'être recruté en connaîtrait l'origine, et la sortie relierait le client à tous ses envois. Chaque nœud tient donc une réserve, alimentée par les lookups qu'il fait de toute façon vers des adresses aléatoires pour estimer n (II.1), et un tunnel tire dedans au hasard, parmi les relais d'un tour antérieur. Le tirage ne porte jamais sur la table de routage, biaisée vers l'adresse du nœud, ni sur ses propres appareils ou ceux du destinataire. Pour le fausser, il faut placer des nœuds — donc payer.

**Un tunnel par usage.** Le nœud en maintient un pour lui-même — lookup de sa boule, relève, accusés, dépôt de ses pré-clés, copies vers ses autres appareils — et un par canal. Une sortie n'observe donc jamais à la fois le compte qui relève et ceux à qui il écrit, ni deux correspondants du même appareil. Cela coûte un tunnel par canal actif plutôt qu'un seul pour tout.

**Ce qui passe par le tunnel, et ce qui n'y passe pas.** Y passent les copies, la relève et ses accusés, le dépôt et la demande de pré-clés, et les lookups relatifs au correspondant — sa fiche, sa boule. Acheminer la copie par un tunnel tout en résolvant la fiche en clair ne servirait à rien : les nœuds proches du correspondant sauraient qui le cherche. N'y passe pas l'entretien de Kademlia — entrée dans le réseau, rafraîchissement des buckets, estimation de n, constitution de la réserve, transfert des boîtes entre gardiens —, qui ne révèle aucune relation.

**Ce que la sortie peut et ne peut pas.** Toute réponse qui revient par elle est signée par le nœud qui a répondu, sur la requête et la réponse ; l'accusé d'une remise est signé par l'appareil destinataire, celui d'un dépôt par le gardien. La sortie peut donc retenir une réponse, jamais en forger une : sans accusé signé, l'expéditeur considère la copie comme non remise et la dépose. La sortie ne transmet par ailleurs qu'à des adresses publiques, et refuse le bouclage, les adresses privées, le lien local et la multidiffusion — sans quoi n'importe quelle application lui ferait sonder son réseau local.

**L'émission directe reste possible.** À ℓ = 0, la latence tombe de trois sauts, le trafic est divisé par quatre, les relais ne sont pas sollicités. En échange, les fiches étant publiques, chaque extrémité connaît l'adresse IP de l'autre et leurs fournisseurs d'accès voient la relation. DCS exige que ce choix soit explicite et le porte dans l'état du canal, pour que l'application puisse en avertir son utilisateur.

Enfin, ℓ ne doit pas être écrit en dur : comme k ou β, il doit pouvoir changer pour les tests et les simulations, et les paquets gardent la taille L quel que soit ℓ. Cette taille fixe est elle-même une protection : elle empêche de distinguer un envoi d'un autre, ou de deviner une position dans le tunnel.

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

Un observateur qui ne voit qu'une extrémité — le fournisseur d'accès de l'un ou de l'autre — n'observe qu'un échange avec un relais quelconque. Un observateur qui voit les deux relie les paquets par corrélation temporelle, et c'est l'objet de la section suivante.

### 6. L'observateur global

DCS n'a rien contre lui, et il vaut mieux le dire que de le laisser croire.

Les parades connues sont écartées pour leur coût : un mixnet ajouterait une trentaine de secondes de latence et une centaine de mégaoctets par jour, un trafic de couverture à débit constant dépasserait le gigaoctet quotidien — l'un et l'autre excluent les mobiles, donc la plupart des usages visés.

Reste l'idée des leurres : de fausses relations, chiffrées et acheminées exactement comme les vraies, qui rendraient une relation observée non concluante. Elle supposerait de fabriquer un trafic plausible, donc de savoir à quoi ressemble le trafic réel de l'application — ce que la contrainte 8 interdit à DCS.

Une telle parade appartient donc à l'application, et la seule obligation de DCS est de ne pas lui barrer la route : **rien dans le protocole ne doit distinguer une relation fabriquée d'une relation réelle**, ni un canal ouvert sans trafic d'un canal actif.

### 7. Les profils de sécurité

Un canal porte un profil et un seul, choisi à son ouverture et jamais modifié : changer de profil, c'est ouvrir un autre canal. Surtout, **aucune négociation de profil n'a lieu sur le réseau**, sans quoi un attaquant forcerait le repli vers le plus faible.

| Profil | Ce que l'application fournit | Ce qui chiffre | Ouverture | Copies par envoi |
| --- | --- | --- | --- | --- |
| `raw` | rien | rien ; seuls le lien (IV.8) et le tunnel (IV.5) | immédiate | une par appareil visé |
| `asym` | rien | libsignal : PQXDH, Double Ratchet + SPQR, Sealed Sender | une pré-clé du correspondant | c = a + a′ − 1 |
| `asym-groupe` | la liste des membres | le même, une session par paire d'appareils | une pré-clé par appareil | p × a |

**a) `raw` — l'échappatoire assumée.** Pas de chiffrement de bout en bout. La charge utile traverse le lien chiffré et, s'il y en a un, le tunnel ; elle est en clair pour la sortie, pour les gardiens qui la conservent et pour tout nœud qui la relaie. Chaque paquet reste signé par la clé d'appareil de l'émetteur : on sait de quel appareil il vient, jamais qu'il est confidentiel.

Deux usages le justifient. Des données publiques par nature — une annonce, la découverte d'un service, l'état d'un nœud. Et, bien plus important, l'application qui apporte son propre chiffrement et ne demande à DCS que l'acheminement et l'adressage par compte : c'est le cas de tout déploiement disposant déjà d'une clé partagée, dont la gestion lui appartient alors entièrement.

`raw` est donc un choix, pas un défaut. DCS le marque dans l'état du canal, refuse d'y faire passer une clé de boîte ou une pré-clé, et refuse qu'il porte l'annonce d'une rotation.

**b) `asym` — le profil ordinaire.** DCS ne définit aucune construction de bout en bout : elles viennent toutes du protocole de Signal, employé par **libsignal** sans modification (contrainte 3). PQXDH ouvre une session avec un appareil éteint, à partir de ses pré-clés, par un échange hybride X25519 et ML-KEM-1024. Le Triple Ratchet — Double Ratchet et ratchet post-quantique SPQR en parallèle — chiffre la suite. Sesame fait le multi-appareil, une session par paire. Sealed Sender scelle chaque copie pour son destinataire.

Ce que « adapté à la décentralisation » veut dire tient en ceci : Signal confie quatre choses à son serveur, et DCS les confie au réseau.

| Ce que fait le serveur de Signal | Ce qui le remplace ici |
| --- | --- |
| L'annuaire : d'un compte à ses appareils et leurs clés | La liste des appareils, signée par la clé d'identité du compte (IV.2) |
| Le stock de pré-clés | Les gardiens, un lot différent chez chacun (IV.4) |
| La boîte de chaque appareil | La boîte du compte chez ses gardiens, une copie par appareil (IV.4) |
| Le certificat d'expéditeur | Le compte lui-même : preuve d'identité, journal, liste signée |

```mermaid
sequenceDiagram
  participant A as Appareil émetteur
  participant G as Gardiens du destinataire
  participant B as Appareil destinataire
  B->>G: pré-clés signées + fiche<br/>(un lot différent par gardien)
  A->>G: demande une pré-clé de cet appareil (tunnel + preuve de travail)
  G-->>A: un paquet de pré-clés, retiré du lot
  Note over A: vérifie journal, liste, signatures<br/>PQXDH → clé de session
  A->>B: première copie scellée, avec sa propre clé de boîte<br/>(remise, ou dépôt si l'appareil est éteint)
  Note over B: ouvre, vérifie le certificat d'expéditeur,<br/>dérive la même clé, efface les secrets à usage unique
  Note over A,B: ensuite : Double Ratchet + SPQR
```

**L'enveloppe scellée** mérite qu'on s'y arrête, car elle porte une bonne part de la protection des relations. Toute copie, la première comprise, est scellée pour la clé d'identité de l'appareil visé. Vue de l'extérieur, elle se réduit à une clé publique éphémère suivie d'un chiffré : ni l'expéditeur, ni le type, ni le canal, ni l'état du ratchet ne transparaissent. Et deux copies d'une même charge utile **n'ont aucun octet commun**, de sorte qu'un relais ou un gardien ne peut pas relier entre eux les destinataires d'un même envoi.

L'enveloppe contient, chiffrés, les éléments qui identifient l'expéditeur : sa preuve d'identité, son journal et sa liste signée, où figure sa clé d'identité. Le destinataire les confronte à son épingle. C'est la chaîne de confiance d'un serveur de Signal, avec pour racine la clé de chaque compte plutôt qu'une autorité unique. À la réception, un appareil tente d'ouvrir chaque copie avec sa propre clé ; celle qui résiste est destinée à un autre appareil, ou invalide, et il n'en accuse pas réception. Un dépôt d'inconnu fait exception, mais seulement de l'extérieur : il se reconnaît à l'absence de signature de boîte, et son expéditeur demeure scellé.

**c) `asym-groupe` — le groupe sans clé de groupe.** Un canal de groupe n'a pas de clé propre : il est défini par une liste de membres, et une charge utile de groupe part vers chaque appareil de chaque membre exactement comme sur un canal à deux. Chaque copie bénéficie donc des garanties d'une session à deux, et son auteur est authentifié par la session elle-même : **un membre ne peut pas écrire au nom d'un autre**.

Le prix est p × a copies, soit environ 1,5 Mo pour deux cent cinquante-six membres de trois appareils, d'où un plafond de membres qui reste à confirmer par la mesure. La limite connue est celle de Signal : rien n'empêche un auteur d'envoyer des contenus différents à des membres différents.

DCS tient la liste des membres parce que le chiffrement en dépend, et refuse une copie venant d'un compte qui n'y figure pas. Tout le reste — qui peut modifier la liste, comment une modification s'annonce, ce qu'est un administrateur — appartient à l'application. La façon dont DCS apprend une modification et cesse d'accepter un membre révoqué est le seul endroit où cette frontière reste floue (points ouverts).

**d) Les sessions.** Une session lie **deux appareils**, jamais deux comptes, et son état ne quitte pas l'appareil. Une clé compromise ne permet de lire ni ce qui précède — confidentialité persistante — ni ce qui suit au-delà de quelques allers-retours — auto-réparation —, et ces deux propriétés tiennent face à un ordinateur quantique. Deux appareils d'un même compte qui écrivent au même correspondant ont chacun leurs sessions : partager une chaîne d'envoi reviendrait à chiffrer deux fois sous la même clé. Une session dépourvue de ratchet post-quantique est refusée, sans repli possible.

**e) Les pré-clés.** Chaque appareil publie quatre sortes de pré-clés, toutes signées par sa clé d'identité.

| Pré-clé | Usage | Renouvellement |
| --- | --- | --- |
| Pré-clé signée (X25519) | Tout premier échange | Hebdomadaire environ |
| À usage unique (X25519) | Une par premier échange, tant qu'il en reste | Lot reconstitué quand il s'épuise |
| À usage unique post-quantiques (ML-KEM-1024) | Une par premier échange, tant qu'il en reste | Lot reconstitué quand il s'épuise |
| De dernier recours (ML-KEM-1024) | Quand le lot post-quantique est vide | Hebdomadaire environ |

Elles ne sont pas dans la fiche : chaque appareil les dépose chez ses gardiens, un lot différent par gardien, ce qui ne demande aucun serveur — chaque nœud de la boule retire la pré-clé à usage unique qu'il délivre. Une demande vise toujours un appareil précis, passe par le tunnel du canal, et porte une preuve de travail modérée ; elle s'adresse d'abord à l'appareil lui-même s'il est allumé, puis au serveur de son compte, puis à sa boule. Le paquet de pré-clés se vérifie seul, puisqu'il voyage avec la preuve d'identité, le journal et la liste des appareils. Le secret d'une pré-clé à usage unique est effacé dès le déchiffrement du premier envoi qui l'emploie ; celles qui servent plusieurs fois gardent la liste des premiers envois reçus pour rejeter les rejeux. Un gardien qui délivrerait deux fois la même pré-clé à usage unique cesse de recevoir des lots.

**f) Le multi-appareil.** Il repose sur Sesame, dans sa variante à une clé d'identité par appareil, et vaut pour tous les profils puisqu'il ne tient qu'à une règle : une copie par appareil. L'émetteur chiffre donc pour chaque appareil du destinataire **et** pour chacun de ses propres autres appareils ; voir ses propres envois sur son autre téléphone n'est pas un mécanisme à part, c'est le cas général.

Là où Signal fait refuser par son serveur un envoi qui oublie un appareil, DCS s'en remet aux destinataires : celui qui reçoit une copie établie d'après une liste périmée renvoie sa liste signée, que l'expéditeur vérifie, épingle, et complète en envoyant aux appareils manquants ce qu'ils n'ont pas reçu. Un appareil retiré de la liste devient périmé chez tous ceux qui connaissent la nouvelle : il ne reçoit plus rien, ni de ses correspondants ni de son propre compte, et ce qu'il émet est refusé. Un appareil ajouté, lui, ne reçoit que ce qui est émis après son arrivée ; DCS ne rejoue rien, et si l'application veut transmettre un historique, elle l'envoie comme une charge utile ordinaire.

```mermaid
flowchart LR
  A1["Appareil émetteur"] -->|"copie, session A1-B1"| B1["Appareil 1 du destinataire"]
  A1 -->|"copie, session A1-B2"| B2["Appareil 2 du destinataire"]
  A1 -->|"copie, session A1-A2"| A2["Autre appareil de l'émetteur"]
```

**g) Vérifier un correspondant.** Comme l'adresse dérive de la première clé d'identité et de l'empreinte de la clé de rotation, une adresse reçue par un canal sûr suffit à vérifier le journal, donc la clé en vigueur, donc la liste des appareils et leurs clés. À défaut, la confiance repose sur le premier échange, et DCS expose une empreinte de soixante chiffres dérivée des deux adresses, que l'application peut faire comparer. Cette empreinte ne change ni lors d'une rotation ni lors de l'ajout d'un appareil : ces événements produisent des alertes (IV.2), pas une empreinte différente.

**h) Ce que ces profils ne font pas.** L'enveloppe scellée n'est pas post-quantique : qui enregistre le trafic aujourd'hui et cassera X25519 demain apprendra qui écrivait à qui — jamais le contenu. C'est aussi la limite de Signal. Le nombre de paquets d'une copie reste visible, et avec lui l'ordre de grandeur de la charge utile. Enfin libsignal n'est pas publiée à l'intention de tiers et son interface peut changer sans préavis : DCS en fige une version.

### 8. Le transport

Deux objectifs : qu'un fournisseur d'accès ne lise rien entre deux nœuds, et qu'un État ne bloque pas DCS trop facilement.

Tout lien entre deux nœuds est chiffré et authentifié par une poignée de main de type Noise ou TLS 1.3, avec un échange hybride X25519 et ML-KEM-768 ; chaque extrémité prouve par sa clé d'appareil et sa fiche qu'elle appartient bien à son compte. Un nœud chargé répond au premier message par un cookie — un code d'authentification de l'adresse source sous un secret renouvelé toutes les deux minutes, sans calcul coûteux ni état à garder ; l'initiateur le renvoie, prouvant qu'il reçoit bien à cette adresse, et ce n'est qu'alors que le nœud fait l'échange de clés et alloue une session. C'est le mécanisme de WireGuard. Le nombre de poignées de main en cours est plafonné globalement, et non par adresse IP, qu'un attaquant ferait varier à volonté.

La couche de transport est remplaçable, à la manière des *pluggable transports* de Tor, pour qu'on puisse ajouter un camouflage là où DCS est bloqué — du TLS imitant un navigateur, du WebRTC, un flux d'apparence aléatoire. Et comme les fiches sont publiques, un adversaire peut recenser et bloquer toutes les adresses IP du réseau : dans un pays qui censure, un appareil ne se publie pas et entre par un pont, c'est-à-dire son bootstrap personnel, dont l'adresse circule de proche en proche sans jamais être publiée.

Le lien protège tout le trafic entre deux nœuds, y compris celui d'un canal `raw` : un fournisseur d'accès ne lit jamais une charge utile. Il ne protège de rien au-delà du saut suivant.

### 9. Les paramètres

Valeurs indicatives, à confirmer par simulation.

| Symbole | Ce qu'il règle | Valeur |
| --- | --- | --- |
| m | Taille d'un identifiant | 256 bits |
| β | Nœuds visés dans une boule | 20 |
| k | Taille d'un bucket | 20 |
| α | Requêtes concurrentes d'un lookup | 3 |
| q | Chemins disjoints par lookup | 4 ; 8 si plus de 10 % des nœuds semblent hostiles |
| ℓ | Relais par tunnel | 3 par défaut ; 0 sur demande explicite |
| L | Taille d'un paquet | 2 Ko |
| W | Argon2id, paramètres fixes et versionnés | la mémoire la plus élevée qu'un mobile d'entrée de gamme supporte (64 Mo) ; ≈ 0,5 s par essai |
| z | Difficulté de la preuve de travail | 7, soit ≈ 1 min par compte |
| g | Avance d'un GPU sur ce mobile | ≈ 100, à mesurer |
| TTL | Conservation chez un gardien | 7 jours |
| | Durée de vie d'un tunnel | ≈ 10 min |
| | Expiration de la liste des appareils | ≈ 7 jours |
| | Plafond d'ancienneté en table | ≈ 7 jours |
| | Quota d'une boîte | ≈ 1 000 paquets et 500 dépôts par heure, par appareil compté au plus 4 ; ≈ 64 Mo par nœud |
| | Dépôts d'inconnu par boîte | quelques dizaines, à quelques secondes de preuve de travail chacun |
| | Grâce de l'ancienne clé de boîte | 24 h ; aucune après une rotation |
| | Renouvellement des pré-clés durables | ≈ 1 semaine |
| | Pré-clés à usage unique par appareil et par gardien | ≈ 16 de chaque sorte |
| | Membres d'un canal de groupe | 256 au plus, à confirmer |

Une distinction importe : m, β, k, W et z **définissent le réseau** — deux valeurs différentes font deux réseaux qui ne se parlent pas. Le profil et ℓ, eux, se choisissent canal par canal.

### 10. Le quantique

Un ordinateur quantique casserait les courbes elliptiques et diviserait par deux, en bits, la solidité des hachages et des clés symétriques. La menace immédiate n'est pas qu'il existe, c'est qu'on enregistre aujourd'hui un trafic qu'on lira plus tard. Elle pèse donc sur la confidentialité, et non sur les signatures, qui n'ont à résister que le temps de leur usage. DCS associe en conséquence, dès l'origine, un algorithme classique et un algorithme post-quantique partout où la confidentialité est en jeu, conformément aux recommandations de l'ANSSI.

Les identifiants font 256 bits et les clés symétriques aussi : il en reste 128 face au quantique. Les liens et les tunnels emploient X25519 et ML-KEM-768, de sorte qu'un trafic enregistré reste illisible. Le bout en bout emploie PQXDH avec ML-KEM-1024, le Double Ratchet et SPQR — et comme un canal de groupe n'a pas d'autre clé que celles des sessions, il en hérite sans rien de plus. L'enveloppe scellée, en revanche, reste en X25519 seul, comme chez Signal : c'est l'identité de l'expéditeur qu'un déchiffrement futur exposerait, jamais le contenu. Les signatures enfin — fiches, relèves, pré-clés — restent classiques, parce qu'elles ne courent aucun risque rétroactif et qu'une signature post-quantique alourdirait la fiche de plusieurs kilooctets.

La migration est prévue plutôt que promise. La fiche ne porte aucune clé post-quantique ; celles-ci vivent dans les pré-clés, à part. Chaque clé et chaque signature porte un identifiant d'algorithme. Et la migration s'appuiera sur le journal de rotation : l'engagement H(R) étant un hachage, il résiste au quantique, et une rotation peut introduire une clé ML-DSA sans changer l'adresse. Chaque nœud décidera ensuite de refuser ou non les signatures classiques — un compte migré dont la boule les accepte encore reste exposé à des relèves falsifiées.

Ce qui restera vulnérable mérite d'être nommé : le jour venu, un attaquant pourra usurper un compte auprès de qui ne le connaît pas encore, par une fausse fiche et de fausses pré-clés, et relever ou vider sa boîte ; et s'il a conservé des enveloppes scellées, il en identifiera les expéditeurs. Le contenu, lui, et les sessions déjà établies, restent protégés. Avant 2035, échéance fixée par le NIST pour le retrait de ces algorithmes, les signatures devront passer à ML-DSA ou Falcon, en hybride avec Ed25519.

### 11. L'ordre de construction

Le réseau des sections I à III se construit d'abord, sans rien de la section IV (contrainte 6) : identifiants et géométrie, table de routage, lookups, estimation de n, transport en clair, simulateur. Viennent ensuite les identités — preuve de travail, fiches signées, journal, épingles — et le durcissement des tables. Puis les boîtes : boules, gardiens, dépôt, relève, clé de boîte, quotas, et le chiffrement des liens. Puis les profils, `raw` d'abord et `asym` ensuite, en même temps que les tunnels — qui arrivent naturellement à ce stade, les buckets étant remplis et les relais donc disponibles. Puis les groupes. Puis la stabilisation de l'interface de la section V. Le camouflage du transport vient en dernier, là où DCS est bloqué.

Une application peut être écrite à partir de la quatrième étape ; les trois premières n'offrent rien d'utilisable.

### 12. La chaîne de production

Une bibliothèque compromise à la source compromet toutes les applications qui en dépendent, et tous leurs utilisateurs : l'exigence est plus forte que pour un logiciel isolé. Les builds sont donc reproductibles et signés par plusieurs personnes, et chaque version s'accompagne de la liste de ses dépendances, où figure la version figée de libsignal.

## V. L'interface du développeur

Cette section dit ce que DCS offre et ce qu'il laisse. Elle ne donne pas le contrat exact — noms, types, signatures —, qui fera l'objet d'un document séparé quand le code existera.

### 1. Comptes et appareils

Une adresse désigne un compte, auquel plusieurs appareils peuvent être rattachés. Chacun figure dans la liste signée du compte et reçoit sa propre copie de tout : il n'y a ni appareil principal ni ordre de priorité.

Deux types existent. Un appareil **mobile** — le type par défaut — est celui dont on suppose qu'il sera éteint une partie du temps : un téléphone, un ordinateur, un objet connecté. Un appareil **serveur** est celui dont on garantit qu'il ne le sera pas ; il reçoit sa copie comme les autres, et tient en plus la boîte du compte pour eux.

Le serveur de compte est un appareil du compte comme un autre : il figure dans sa liste et n'occupe aucune position propre dans l'espace des nœuds. Il ne faut pas le confondre avec un bootstrap, qui est un compte à part entière, même si une seule machine peut tenir les deux rôles. Il reste facultatif : il améliore la disponibilité et décharge la boule, sans rien garantir qu'elle ne garantisse déjà.

Le premier appareil est le maître : lui seul détient le secret du compte et signe la liste. C'est en général un mobile, et non le serveur.

L'**appairage** d'un appareil supplémentaire passe par un QR code et un échange de clés authentifié par mot de passe, avec un code à comparer sur les deux écrans et une acceptation sur le maître. Le nouvel appareil tire ses propres clés ; le maître lui donne un numéro et signe la nouvelle liste. Le secret du compte n'est jamais transféré. DCS fournit le mécanisme ; la présentation, et ce qu'on transmet au nouvel appareil au-delà des clés, appartiennent à l'application. Le **retrait** est symétrique : le maître signe une liste sans lui, l'appareil retiré l'apprend et s'arrête.

Tout appareil relaie par défaut ; l'application peut l'en dispenser, par exemple sur une plateforme qui l'interdit en arrière-plan, ou pour un mobile hors Wi-Fi.

### 2. Ce que l'application demande à DCS

| Domaine | Opérations |
| --- | --- |
| Compte | créer — preuve de travail, vingt-quatre mots —, récupérer par ces mots, tourner, lire son état |
| Appareils | appairer, lister, retirer, déclarer son type et sa participation au relais |
| Réseau | entrer par un bootstrap, lire l'état du réseau : nœuds connus, estimation de n, rayon des boules, gardiens, tunnels ouverts |
| Canal | ouvrir vers une adresse en choisissant profil et ℓ, ouvrir un canal de groupe, fermer, lire l'état et les garanties |
| Autorisation | donner sa clé de boîte à un compte, la révoquer, la renouveler |
| Envoi | émettre une charge utile, suivre son acheminement : remise, dépôt, accusé, échec |
| Réception | recevoir les charges utiles avec leur expéditeur, leur canal et, le cas échéant, la mention « expéditeur non autorisé » ; relever à la demande |
| Paramètres | m, β, k, α, q, ℓ, L, W, z, TTL, pour les tests et les réseaux de simulation |

Deux règles traversent le tout. **Aucune adresse IP n'est exposée**, ni à l'émission, ni à la réception, ni dans l'état du réseau : l'application ne manipule que des adresses de comptes. Et **chaque canal sait énoncer sa garantie** : son état porte son profil, son ℓ, et ce qu'il protège ou non, de sorte qu'une application puisse l'afficher sans réimplémenter le raisonnement de IV.7.

### 3. Ce que DCS ne fera pas

Les conversations, l'historique, les accusés de lecture, l'édition : cela suppose de comprendre ce qui circule, et appartient à l'application. Les contacts, les annuaires par pseudonyme, la recherche d'utilisateur : DCS ne connaît que des adresses, et un annuaire est une application de DCS, non une fonction de DCS. La gestion d'un groupe au-delà de sa liste de membres — rôles, droits, titre, invitations : l'application. Les salons, forums et flux : des applications à part entière. Les pièces jointes, les appels, la vidéo : ce sont des charges utiles, éventuellement nombreuses, et DCS n'offre que le découpage en paquets. Les notifications push : elles dépendent des passerelles de l'éditeur ; DCS signale qu'une copie vient d'être déposée pour un appareil, et l'application en fait ce qu'elle veut. L'interface graphique, enfin, va de soi.

Un mot sur ce qui n'est pas traité plutôt que délégué : **la traversée de NAT**. Un appareil derrière un NAT entre dans le réseau et en sort, mais n'est joignable directement que sur son réseau local ; ce qui lui est destiné attend chez ses gardiens jusqu'à ce qu'il relève. C'est une limite réelle, pas une délégation.

### 4. Les bootstraps

Un bootstrap est un nœud toujours allumé qui constitue un compte à part entière, avec sa fiche et sa position dans l'espace des nœuds — à la différence d'un serveur de compte, qui est un appareil d'un compte.

Il est le point d'entrée dans le réseau, il ne relaie pas les requêtes à la place du nœud, et il sert de pont là où DCS est bloqué. Il est de confiance par défaut et le réseau n'en répond pas : compromis, il éclipse ceux qui entrent par lui, même si la reconstruction des buckets par le nouveau nœud dilue ce qu'un bootstrap honnête aurait pu recevoir de douteux.

Il est enfin personnel (contrainte 5) : celui de l'utilisateur, d'un proche, ou celui de l'éditeur de l'application pour ses propres utilisateurs. Ce dernier cas mérite d'être regardé en face, car il recrée un point central de disponibilité et d'observation : DCS doit permettre d'en déclarer plusieurs, et l'application doit le dire à ses utilisateurs.

### 5. Les applications visées

La première est une messagerie, qui exerce DCS sur tout : les trois profils, le multi-appareil, les groupes, les tunnels.

Trois autres orientent les choix de la section IV sans être développées ici. La synchronisation entre les appareils d'une même personne, qui n'est qu'un canal du compte vers lui-même. Une flotte d'objets connectés, un appareil par compte, émission directe, souvent éteints — c'est elle qui pose la question du nœud léger. Et l'échange entre services sans adresse publique stable, des appareils de type serveur qui ne s'éteignent pas.

## Points ouverts

| N° | Section | Question |
| --- | --- | --- |
| 1 | IV.5 | **Quelle valeur par défaut pour ℓ ?** Trois ici. Zéro serait plus rapide et quatre fois moins coûteux, mais rendrait publiques les relations de toute application qui ne se pose pas la question. |
| 2 | IV.7 | **Le profil se choisit-il par canal ou par envoi ?** Par canal ici. Par envoi permettrait une annonce `raw` et une charge utile `asym` sur la même relation, au prix d'une garantie plus difficile à énoncer. |
| 3 | V.2 | **Bibliothèque ou démon local ?** Un démon partage un nœud — donc une table de routage et des tunnels — entre plusieurs applications ; une bibliothèque les isole mais multiplie les nœuds sur une machine, et donc les comptes. Rien du contrat d'interface ne peut s'écrire avant d'avoir tranché. |
| 4 | V.1, IV.2 | **Un compte par application, ou un compte par personne partagé entre elles ?** Partagé, il relie les usages aux yeux du réseau ; séparé, il multiplie les preuves de travail. |
| 5 | IV.7.c | **Comment DCS apprend-il qu'un membre a quitté un groupe ?** Il tient la liste parce que le chiffrement en dépend, sans interpréter l'état applicatif du groupe : reste à dire qui a autorité pour la modifier et comment un membre révoqué cesse d'être accepté. |
| 6 | IV.7.c, IV.9 | **Jusqu'où monte p × a ?** À mesurer sur mobile et sur les tunnels avant de fixer le plafond de membres. |
| 7 | V.4 | **Que faire du bootstrap fourni par un éditeur ?** À cadrer, pour ne pas recréer un serveur central de fait. |
| 8 | IV.4, I.3 | **Les quotas et les ordres de grandeur sont-ils justes ?** À régler par simulation, ainsi que W et la mesure de g sur GPU. |
| 9 | I.3, V | **Faut-il un nœud léger ?** Une application légère paie 25 Mo de table par jour pour 48 Ko de trafic utile. Un nœud qui renoncerait à tenir une table complète s'en remettrait à son serveur ou à son bootstrap, ne relaierait plus, ne garderait plus de boîte : c'est une entorse à la contrainte 2, à cadrer. |
| 10 | IV.3 | **Un réseau, ou un par application ?** Un petit réseau est faiblement protégé — quelques minutes de GPU pour capturer une boule à dix mille nœuds. Un réseau unique est plus sûr et moins cher, mais relie les usages aux yeux des observateurs. Lié au point 4. |
| 11 | IV.10 | **Quand migrer les signatures ?** L'enveloppe scellée n'est pas post-quantique, et les signatures devront passer à ML-DSA ou Falcon avant 2035. |
| 12 | — | **Sous quelle licence ?** libsignal est en AGPL-3.0, et une bibliothèque sous AGPL impose cette licence à toute application qui s'y lie. C'est lourd pour un composant destiné à des développeurs tiers, et à trancher avant la première publication. |

## Pistes écartées

| Piste | Pourquoi elle est écartée |
| --- | --- |
| Table de hachage distribuée complète | DCS n'a besoin que de la fonction d'annuaire de Kademlia (I.1) ; le reste coûte sans rien rendre, et un magasin clé-valeur ouvert attire l'abus. |
| Clés de nœud distinctes du compte, pseudonymes tournants | Contraire à la contrainte 1. Deux couches d'identité, c'est quelque chose à corréler. |
| Profils symétriques à clé pré-partagée | Ni confidentialité persistante ni auto-réparation : la clé compromise ouvre tout le passé enregistré et tout l'avenir jusqu'au renouvellement. La révocation d'un participant impose un renouvellement hors bande que DCS ne peut ni déclencher ni vérifier. En groupe, tous chiffrant sous la même clé, l'authenticité exigerait une signature par paquet, et surtout les copies d'un même envoi partageraient leur chiffré : un gardien qui en voit deux saurait que leurs destinataires sont dans le même groupe, ce que l'enveloppe scellée ne révèle jamais. Le schéma serait enfin proche des Sender Keys, écartées plus bas. Une application qui a réellement une clé partagée emploie `raw` et chiffre elle-même : c'est exactement à cela que `raw` sert. |
| Négociation du profil entre les deux extrémités | Un attaquant forcerait le repli vers le plus faible. Le profil est fixé à l'ouverture, par l'application seule. |
| Profil `raw` par défaut, ou tunnel désactivé par défaut | Contraire à la contrainte 7 : le défaut doit être sûr. Les choix faibles restent accessibles, jamais implicites. |
| Interprétation de la charge utile par DCS | Contraire à la contrainte 8. Chaque champ interprété devient une surface d'attaque et un format imposé à toutes les applications. |
| Exposition des adresses IP à l'application, même en lecture seule | C'est l'objet même de DCS. Une application qui les voit finit par s'en servir, et la garantie tombe. |
| Mixnet (Sphinx, délais, boucles) | Une trentaine de secondes de latence et une centaine de mégaoctets par jour et par compte : hors de portée des mobiles (IV.6). |
| Trafic de couverture à débit constant | Plus d'un gigaoctet par jour et par compte : exclut les mobiles (IV.6). |
| Relais de garde fixe, comme dans Tor | Les relais sont des nœuds ordinaires, souvent éteints ; un garde indisponible impose de nouveaux tirages et annule le bénéfice. Le risque f² est accepté (IV.5). |
| Tirer un relais par un lookup émis pour le tunnel | Le relais ainsi trouvé a été interrogé juste avant : il connaît l'origine, et la sortie relie le client à tous ses envois (IV.5). |
| Liste de relais échangée entre nœuds, diversité d'adresses IP | Un nœud malveillant fausse la liste. Le tirage par adresse aléatoire et la vérification d'adresse suffisent (IV.3, IV.5). |
| Relever auprès des β nœuds les plus proches | Un nœud hostile plus proche évince un nœud honnête ; la boule de rayon fixé assure le recouvrement (IV.4). |
| Réserver le stockage des boules aux serveurs | Contraire à la contrainte 2 : tout doit fonctionner sans serveur. |
| Écrire le bout en bout dans DCS | Contraire à la contrainte 3 : libsignal fournit ces constructions, déjà analysées et auditées. |
| Groupes à clé d'époque distribuée par un créateur | Schéma spécifique, sans confidentialité persistante à l'intérieur d'une époque. Avec Sesame, chaque copie a les garanties d'une session à deux (IV.7.c). |
| Sender Keys, MLS | Sender Keys : vues divergentes entre membres, pas d'auto-réparation après compromission. MLS : son arbre n'économise rien sans diffusion, et il y a une copie par destinataire dans les deux cas. |
| Bootstraps publics | Contraire à la contrainte 5. |
| Paquet unique remis à un appareil prioritaire qui réexpédie aux autres | Un appareil devrait croire ce qu'un autre lui transmet, et le compte dépendrait de l'appareil prioritaire. Avec Sesame, chacun reçoit sa copie de l'expéditeur lui-même (IV.7.f). |
