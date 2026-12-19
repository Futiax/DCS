# DCS - Decentralized Communication System
[AGPL3.0]

## Présentation

DCS est une couche de transport pair à pair, chiffrée de bout en bout, adressée par identité, résistante à la censure et à l'analyse de trafic. Les extrémités sont des comptes auto-certifiants ; l'application ne dépend d'aucun serveur central. La livraison est asynchrone : un destinataire dont tous les appareils sont hors ligne reçoit les paquets à son retour en ligne.

## Réseau

Le réseau distingue deux classes de nœuds :
- **nœuds d'infrastructure** (serveurs, Raspberry Pi, connexions filaires stables et joignables) : ils portent la DHT, les boules, les pré-clés et les relais du mixnet ;
- **nœuds clients** (mobiles, postes derrière NAT) : ils ne participent ni à la DHT ni aux boules et se connectent à leur serveur personnel (s'ils en ont un) ou à des nœuds d'entrée.

Kademlia réduit à `FIND_NODE` est utilisé comme base. Le routage et le stockage partagent la même métrique **XOR** : les **boules** sont concentriques autour de l'adresse et les lookups convergent exactement vers elles.

```math
d(x,y) = x \oplus y, \qquad B(c, r) = \{\, x : d(x,c) \le r \,\}
```

Le rayon ε est ajusté pour qu'une boule contienne environ β nœuds d'infrastructure, à partir d'une estimation locale de la taille du réseau, sans coordination :

```math
\hat n = \frac{\sum_i c_i - 1}{\sum_i d_i / 2^m}
```

$c_i$ est le nombre de nœuds trouvés autour de la cible $i$ (hors soi-même si la cible est l'identifiant propre), et $d_i$ la distance du plus lointain. Les cibles sont tirées uniformément dans l'espace des identifiants.

Deux nœuds estiment des rayons différents, mais leurs boules concentriques sont emboîtées. Lors du churn ou d'une variation de ε, les gardiens synchronisent et migrent l'état de la boule.

**Durcissement des tables de routage :**
- l'adresse réseau est vérifiée par un nonce signé, ce qui interdit l'amplification ;
- le privilège d'ancienneté est plafonné, et le remplaçant est tiré au hasard dans le cache ;
- les lookups empruntent $q$ chemins disjoints, comme dans S/Kademlia ;
- une diversité réseau (/24 IPv4, /48 IPv6, ASN) est imposée dans les k-buckets, les boules et le choix des relais (avec preuve de travail renforcée pour le rôle de nœud d'infrastructure).

Un cache local mémorise également les nœuds contactés par les applications pour accélérer les échanges récurrents.

## Identité

L'adresse est le résultat d'une preuve de travail.

```math
w = \mathrm{Argon2id}(P_0 \,\|\, H(R_1) \,\|\, \mathrm{nonce}), \qquad \mathrm{id} = H(w), \qquad \text{valide si } H'(w) < 2^{m-z}
```

**Clés :**
- le secret du compte, présent sur le seul appareil maître, détermine la clé de compte $P$. $P$ ne signe que la liste des appareils, laquelle expire pour borner le rejeu d'une liste révoquée ;
- chaque appareil tire une clé d'appareil — qui signe son adresse réseau, ses relèves, ses accusés, ses pré-clés et ses réponses de nœud — ainsi qu'une clé d'identité Signal. Leur inscription dans la liste tient lieu de certificat ;
- une phrase secrète conservée hors ligne dérive la paire de clés de récupération $(R_1^{\text{priv}}, R_1)$, où $R_1$ désigne la **clé publique** engagée dans la preuve de travail.

```mermaid
flowchart TD
  R["phrase hors ligne → (R₁ priv, R₁ pub)"]
  s["secret du compte (maître seul)"]
  P["P : clé de compte"]
  L["liste des appareils<br/>signée par P, expirante"]
  D1["appareil 1 : clé d'appareil, clé d'identité"]
  D2["appareil 2 : clé d'appareil, clé d'identité"]
  s --> P
  R -.->|"rotation"| P
  P -->|"signe"| L
  L --> D1
  L --> D2
```

Le journal est une chaîne d'engagements par hachage ; l'entrée $i$, $(R_i, P_i, H(R_{i+1}))$, révèle la clé publique $R_i$ et est signée par la clé privée $R_i^{\text{priv}}$. Une rotation invalide l'ancien maître tout en conservant l'adresse et la preuve de travail. Elle est annoncée sur tous les canaux ouverts, et les correspondants épinglent le journal.

La boule conserve la preuve d'identité et le journal sur un TTL long renouvelé périodiquement par le compte (ou son serveur personnel), afin de permettre la récupération depuis un appareil jamais connecté tout en bornant la croissance du stockage. En cas de fourche (deux entrées valides distinctes pour un même rang $i$), les gardiens et les correspondants conservent la preuve de duplicité et gèlent la mise à jour au lieu d'accepter aveuglément la chaîne la plus longue.

```mermaid
flowchart LR
  id["adresse"] -.-|"preuve de travail"| E0
  E0["P₀, H(R₁)"] -->|"engagement"| E1["R₁, P₁, H(R₂)<br/>signée par R₁ priv"]
  E1 -->|"engagement"| E2["R₂, P₂, H(R₃)<br/>signée par R₂ priv"]
```

## Boîtes aux lettres

Les gardiens sont le serveur personnel du compte s'il existe et répond, sinon la boule. La boule conserve les paquets jusqu'au TTL.

L'accès est contrôlé et repose sur une clé de boîte partagée entre les comptes autorisés. Chaque dépôt est signé avec son empreinte, le compte visé et une date/TTL (anti-rejeu par déduplication sur la fenêtre de validité). Pour révoquer l'accès d'un compte, la clé de boîte est changée via un journal de rotation.

Un expéditeur sans clé de boîte paie une preuve de travail liée au paquet, au compte et à la date. Son dépôt va dans une file isolée, de capacité bornée et non prioritaire.

Lorsque l'espace alloué est plein, le gardien évince le plus vieux paquet de la plus grosse boîte.

Pour relever, une requête signée et non rejouable est envoyée au gardien par l'appareil. Les gardiens publient d'abord les empreintes disponibles, puis l'appareil télécharge les paquets manquants. Un accusé de réception signé par l'appareil n'efface que les **empreintes explicitement acquittées** par cet appareil, afin de préserver les copies destinées aux autres appareils du compte.

```mermaid
sequenceDiagram
  participant A as Émetteur
  participant G as Gardiens (serveur, sinon boule)
  participant B as Destinataire (appareil)
  A->>B: copie (directe ou mixnet)
  Note over A: pas d'accusé
  A->>G: dépôt signé par la clé de boîte (empreinte, compte, TTL)
  B->>G: relève signée (nonce, date, gardien)
  G-->>B: empreintes, puis paquets manquants
  B->>G: accusé signé (liste d'empreintes)
  Note over G: efface uniquement les empreintes acquittées
```

## Mixnet et trafic de couverture

Le routage est en oignon **par paquet, sans état** (format type Sphinx), sur $\ell$ relais d'infrastructure et des cellules de taille fixe $L$. Les charges utiles dépassant $L$ (PQXDH, certificats, groupes) sont fragmentées en plusieurs cellules.

Les relais sont tirés dans une réserve alimentée par les lookups aléatoires de l'estimation de $n$, sous contrainte de diversité réseau (/24, /48, ASN). Des relais d'entrée (*guards*) persistants peuvent être utilisés contre l'attaque du prédécesseur, tandis que les sauts suivants varient par paquet.

**Mixage dans les relais :**
- chaque relais place les paquets entrants dans une file de priorité ordonnée par $t_{\text{sortie}} = t_{\text{local}} + \Delta$, où $\Delta$ est un délai aléatoire tiré selon une **loi exponentielle** (borné côté relais). Aucun horodatage absolu de l'expéditeur n'est utilisé pour l'ordonnancement ;
- un filtre anti-rejeu (cache ou filtre de Bloom par époque de clé) rejette tout paquet déjà traité par le relais.

**Trafic de couverture (boucles sur soi-même) :**
- l'émission suit un processus de Poisson de rythme moyen constant (avec file d'attente et tolérance de rafales contrôlée) ;
- lorsqu'aucun message applicatif n'est en attente, le nœud émet un **paquet en boucle vers sa propre boîte aux lettres** à travers $\ell$ relais : le dépôt est signé avec sa propre clé de boîte et chiffré en Sealed Sender pour lui-même avec un indicateur interne « factice » invisible pour les relais et les gardiens ;
- le paquet en boucle est relevé, acquitté puis rejeté silencieusement comme un message ordinaire. Il masque simultanément l'émission et la réception, nourrit les files de mixage sans exception de contrôle d'accès, et permet de détecter la censure d'un relais ;
- lorsque le compte dispose d'un serveur personnel (Raspberry Pi / VPS), ce serveur porte le flux de couverture en continu ; un mobile autonome bascule sur un profil basse consommation documenté.

```mermaid
sequenceDiagram
  participant A as Émetteur (ou son serveur)
  participant R1 as Mix 1
  participant R2 as Mix 2
  participant R3 as Sortie
  participant G as Gardien (destinataire ou soi-même)
  A->>R1: E_R1(E_R2(E_R3(copie scellée)))
  Note over R1: file de priorité (t_local + Δ exp.) + anti-rejeu
  R1->>R2: E_R2(E_R3(copie scellée))
  Note over R2: file de priorité (t_local + Δ exp.) + anti-rejeu
  R2->>R3: E_R3(copie scellée)
  Note over R3: file de priorité (t_local + Δ exp.) + anti-rejeu
  R3->>G: copie scellée (vraie ou boucle factice)
```

## Chiffrement de bout en bout

Un profil de sécurité est décidé à l'ouverture d'un canal de communication.

| Profil | Construction | Copies par envoi |
| --- | --- | --- |
| `raw` | aucune ; réservé aux applications apportant leur propre E2E ou aux données publiques (visible en clair par la sortie et le gardien) | une par appareil |
| `asym` | libsignal : PQXDH (X25519 + ML-KEM-1024), Double Ratchet + SPQR, Sesame, Sealed Sender (enveloppe hybride PQ, ou v1 avec limite documentée sur les métadonnées) | $a + a' - 1$ |
| `asym-groupe` | fan-out par paires sur `asym` | $p \times a$, $p \le p_{\max}$ |

Pour les groupes, la liste des membres est une chaîne authentifiée dont l'autorité initiale provient du créateur, avec possibilité de délégation d'administration afin d'éviter le blocage du groupe en cas de perte du compte créateur.

Le réseau assume les fonctions du serveur de Signal :
- l'annuaire est remplacé par la liste signée ;
- le stock de pré-clés est confié aux gardiens (avec un lot distinct par gardien, dimensionné pour la taille des clés ML-KEM-1024) ;
- la file par appareil devient la boîte du compte ;
- le certificat d'expéditeur est remplacé par la preuve d'identité, le journal et la liste.

```mermaid
sequenceDiagram
  participant A as Émetteur
  participant G as Gardiens
  participant B as Destinataire
  B->>G: pré-clés signées (lot distinct par gardien)
  A->>G: demande (mixnet + preuve de travail)
  G-->>A: bundle, pré-clé à usage unique retirée
  Note over A: vérifie journal, liste, signatures<br/>puis PQXDH
  A->>B: première copie scellée (remise ou dépôt)
  Note over A,B: Double Ratchet + SPQR
```

Un paquet porte quatre couches emboîtées :

```text
┌─ Transport enfichable (UDP natif / HTTPS TLS 1.3 / QUIC H3) ───────────┐
│ ┌─ Lien Noise (X25519 + ML-KEM-768) ─────────────────────────────────┐ │
│ │ ┌─ Mix 1 ────────────────────────────────────────────────────────┐ │ │
│ │ │ ┌─ Mix 2 ────────────────────────────────────────────────────┐ │ │ │
│ │ │ │ ┌─ Mix 3 ────────────────────────────────────────────────┐ │ │ │ │
│ │ │ │ │ ┌─ Sealed Sender ────────────────────────────────────┐ │ │ │ │ │
│ │ │ │ │ │ ┌─ Double Ratchet + SPQR ────────────────────────┐ │ │ │ │ │ │
│ │ │ │ │ │ │ charge utile (ou marqueur boucle factice)      │ │ │ │ │ │ │
│ │ │ │ │ │ └────────────────────────────────────────────────┘ │ │ │ │ │ │
│ │ │ │ │ └────────────────────────────────────────────────────┘ │ │ │ │ │
│ │ │ │ └────────────────────────────────────────────────────────┘ │ │ │ │
│ │ │ └────────────────────────────────────────────────────────────┘ │ │ │
│ │ └────────────────────────────────────────────────────────────────┘ │ │
│ └────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘
          cellules de taille fixe L dans le mixnet ; ℓ = 0 retire les couches mix
```

## Transport et anti-censure

Les liens sont chiffrés par Noise en échange hybride X25519 + ML-KEM-768, et authentifiés par la clé d'appareil et la fiche. Le nombre de poignées de main concurrentes est plafonné.

Pour résister aux pare-feux restrictifs, au DPI et à la censure par protocole, Noise s'appuie sur une couche de **transports enfichables** annoncés dans la fiche du nœud :
- **UDP natif** (par défaut entre nœuds d'infrastructure non censurés) : un nœud surchargé répond d'abord par un cookie sans état (MAC de l'adresse source sous un secret renouvelé périodiquement). La poignée de main prend en compte le dépassement d'un MTU UDP standard induit par ML-KEM-768 ;
- **Camouflage HTTPS** (TCP/443 via TLS 1.3 + HTTP/2 ou WebSocket, et UDP/443 via QUIC / HTTP/3) :
  - empreinte TLS réaliste (type uTLS), SNI et ALPN conformes (`h2`, `h3`) ;
  - regroupement ou bourrage variable au niveau des enregistrements TLS/QUIC pour masquer la signature de taille fixe $L$ des cellules ;
  - **résistance au sondage actif (*active probing*)** : l'entrée en session DCS exige un jeton authentifié dérivé de la clé publique du nœud. Toute connexion HTTPS sans jeton valide reçoit une réponse web anodine (page statique ou relais transparent vers un site légitime). Le certificat TLS provient soit d'un nom de domaine standard (ACME), soit d'un emprunt de certificat sans domaine (type REALITY) ;
- **Extensibilité** : l'interface de transport permet d'ajouter d'autres profils (ponts privés, DoH, etc.) sans modifier Noise ni les couches supérieures.

## Architecture

Le cœur est un démon par appareil. Il assure le fonctionnement de DCS (identité, réseau, mixnet, boîtes, chiffrement E2E). Les applications sont des processus distincts qui partagent le compte et le nœud. Elles sont isolées par un identifiant d'application scellé dans chaque copie, et le démon authentifie les processus locaux sur son IPC afin qu'une application ne puisse pas usurper l'identifiant d'une autre.
