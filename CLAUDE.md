# Reprise rapide (lire en premier)

Le dépôt contient **quatre parties indépendantes**, servies par le même process
Node (`server.js`) et déployées ensemble sur Render (plan gratuit,
auto-deploy depuis `main`, service `srv-d93orn57vvec73deij20`,
`https://copas-online.onrender.com`) :

| Partie | URL | Code | Règle |
|---|---|---|---|
| Jeu de cartes Copas Online | `/` | `server.js`, `game/`, `public/client.js`, `public/style.css` | **NE PAS MODIFIER** sans demande explicite de l'utilisateur |
| Emploi du temps AED (PWA iPhone + notifications push) | `/edt/` | `public/edt/`, `server/edt/` | voir section "EDT" plus bas |
| Maintien en éveil | `/ping`, `/ping/status` | `server/edt/keepalive.js` | voir section "EDT" → "Maintien en éveil" |
| Tableau nutrition (caché) | `/nutrition` | `nutrition.js`, `nutrition-page/` | voir section "Nutrition" |

- L'utilisateur n'est pas développeur : expliquer simplement, en français.
- Tests : `npm test` (un test du moteur du jeu est connu comme instable,
  relancer s'il est le seul à échouer — voir "Comment tester").
- Le plan gratuit Render **endort le serveur après 15 min sans requête
  entrante**. Serveur endormi = plus aucune notification EDT. D'où `/ping`
  (appelé par cron-job.org) + l'auto-ping (voir la section EDT).
- Variables d'environnement Render utilisées : `VAPID_PUBLIC_KEY`,
  `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`, `PUSH_SUBSCRIPTION`, `SUPABASE_URL`,
  `SUPABASE_SERVICE_ROLE_KEY` ; `RENDER_EXTERNAL_URL` est fournie
  automatiquement par Render (utilisée par l'auto-ping). Modifier une
  variable sur Render ne redéploie PAS tout seul : relancer un déploiement.

---

# Copas Online (jeu de cartes)

## Qu'est-ce que ce projet

Jeu de cartes multijoueur en temps réel (3 ou 4 joueurs), variante portugaise
de la Sueca centrée sur les copas (cœurs) : le but est d'en ramasser le moins
possible. Jouable depuis le téléphone de chaque joueur via un simple lien de
salon. Voir `README.md` pour les instructions d'installation/lancement côté
utilisateur — ce fichier-ci est pour la reprise du développement.

**État actuel : fonctionnel et déployé.** Plusieurs parties complètes (3 et 4
joueurs, jusqu'à la fin à 30 points) ont été jouées et testées en conditions
réelles par l'utilisateur, avec plusieurs bugs trouvés et corrigés en cours de
route (détails plus bas). Depuis, un mode joueurs bots (voir plus bas) a été
ajouté et testé (parties solo + parties mixtes humains/bots complètes), ainsi
qu'une section règles du jeu, des animations supplémentaires (pose de carte
avec nom du joueur, tas des plis joués) et plusieurs corrections successives
des animations de pioche. Une session de retouches UI/UX supplémentaire a
suivi le 2026-07-06 (voir décisions techniques ci-dessous pour le détail) :
rythme des bots ralenti et synchronisé avec les animations, noms de bots fixes
(Tia/Romaric/Cyrano/Rose), compteur de copas de la manche en cours (moi +
adversaires), bouton pour inverser le sens de tri de la main, boutons
"Quitter"/"Règles" compactés en icônes harmonisées, bannière "phase de
pioche" allégée, correctif `100dvh` pour la barre d'adresse Safari sur
iPhone. Le 2026-07-09, plusieurs pistes ont été essayées pour rendre mon
tour plus visible (halo autour de ma main, puis halo autour du contour de
l'écran, vibration du téléphone au passage de tour) avant d'être
entièrement abandonnées sur demande de l'utilisateur, qui a préféré revenir
à l'indicateur d'origine (bordure dorée simple sur les cartes jouables +
message de statut texte) — voir "Fausses pistes essayées puis abandonnées"
ci-dessous. Le 2026-07-10, une session dense a ajouté : un cinquième bot
("Bot Sergio") avec un niveau de jeu nettement supérieur aux 4 autres (voir
décisions techniques ci-dessous), après une première tentative par
déduction statistique + tirages aléatoires abandonnée en cours de route au
profit d'un accès direct à l'état réel de la partie (voir "Fausses
pistes") ; l'alignement des 4 cartes du pli sur une seule ligne à 4 joueurs
(colonnes de grille dynamiques selon le nombre de joueurs, au lieu de 3
fixes) ; un pseudo désormais obligatoire sur l'écran du mode solo (comme
pour créer/rejoindre, nécessaire pour que l'easter egg Capu/Capucine/Kpu et
l'affichage du nom fonctionnent aussi en solo) ; un chat textuel en temps
réel entre joueurs du salon (voir décisions techniques ci-dessous) ; et le
retrait de l'emoji robot 🤖 à côté du nom des bots partout où il
apparaissait (le préfixe "Bot" et la colombe 🕊️ de Bot Rose, qui font
partie du nom lui-même, restent inchangés) ; une refonte de la disposition
de l'écran de jeu en "table" (voir décisions techniques ci-dessous),
confirmée par l'utilisateur ("ça me convient bien pour l'instant" —
validation initiale, pas encore un essai prolongé en partie complète) ; et
un net renforcement du niveau de Bot Sergio (voir décisions techniques
ci-dessous, section Bot Sergio), qui passe d'un lookahead à 2 plis à une
recherche exacte de fin de manche, puis (sur demande explicite après
mesure de ses statistiques sur 50 parties) une profondeur de recherche
encore étendue spécifiquement à 3 joueurs — testé et validé par
simulation uniquement (`game/botAI_expert.test.js`), pas encore rejoué par
l'utilisateur en conditions réelles. Toujours le 2026-07-10, plusieurs
allers-retours ont affiné le badge "points en suspens" (`.suspended-float`
dans `style.css`) : d'un bandeau texte complet ("X en suspens") à une
pastille ronde compacte ("+X"), puis correction d'un rectangle vert
parasite causé par un anneau `box-shadow` mal adapté à sa nouvelle forme,
puis rendue tapable (essai d'une info-bulle au tap, remplacée ensuite sur
demande par une expansion de la pastille elle-même qui affiche "X points
en suspens" en toutes lettres avant de se réduire à nouveau au second
tap) — voir décisions techniques ci-dessous pour le détail complet. Tout
est testé et confirmé fonctionnel par l'utilisateur à ces dates, sauf
mention contraire
ci-dessous. Le 2026-07-18, le chat textuel du salon a été complété par des
messages vocaux courts (bouton micro, `MediaRecorder`, 30 secondes max) —
voir "Décisions techniques importantes" ci-dessous (section chat) pour le
détail. Vérifié par un script socket.io-client (envoi/réception, historique,
rejets de taille/durée/payload invalide) et un script Playwright (micro
simulé via les flags Chromium dédiés, permission refusée, viewport mobile) ;
pas encore rejoué par l'utilisateur avec un vrai micro en conditions
réelles.

## Stack et architecture

- **Node.js ≥ 18**, aucune base de données, aucun build step (JS servi tel quel).
- **Serveur** : `server.js` — Express (fichiers statiques de `public/`) +
  Socket.io (temps réel). État de toutes les parties en cours gardé **en
  mémoire** dans un objet `rooms` (pas de persistance disque/DB — un redémarrage
  du serveur perd toutes les parties en cours).
- **Moteur de jeu** : `game/engine.js` — logique pure des règles (distribution,
  plis, scores), sans dépendance réseau/UI, testée isolément dans
  `game/engine.test.js` (`npm test`).
- **Client** : `public/client.js` — vanilla JS sans framework ni build, un seul
  gros fichier avec un pattern `state` + `render()` (re-génère `innerHTML` à
  chaque changement d'état). `public/style.css` pour le style, `public/index.html`
  le squelette HTML minimal.
- **Déploiement** : Render (plan gratuit), voir section dédiée plus bas.
- **Repo GitHub** : `github.com/simplea277/copas-online`, branche `main`. Push
  sur `main` déclenche normalement un redéploiement auto sur Render (à vérifier
  si ça semble ne pas se déclencher — l'auto-deploy peut être désactivé côté
  dashboard Render).

### Décisions techniques importantes

- **Identité joueur découplée du socket.id.** Chaque joueur a un `playerId`
  (UUID stable, utilisé comme clé partout dans le moteur — mains, scores) et un
  `socketId` (connexion courante, qui change à chaque reconnexion). Un
  `sessionToken` (secret, jamais diffusé aux autres joueurs) permet de
  reprendre sa place via l'événement `session:resume`, stocké côté client dans
  `localStorage` (`copas:session` = `{code, sessionToken}`). Voir la fonction
  `leaveGame()` dans `client.js` pour l'invalidation propre de cette session
  (bouton "Quitter la partie").
- **Tous les gestionnaires Socket.io sont enveloppés dans un try/catch**
  (`withErrorHandling` dans `server.js`) + validation des payloads entrants
  (carte jouée, nom, code de salon) avant de les passer au moteur. Nécessaire
  car une exception non rattrapée dans un handler socket.io faisait planter
  **tout le process Node**, déconnectant tous les joueurs de toutes les
  parties en cours (bug de prod corrigé, voir historique ci-dessous).
- **Enseignes portugaises dessinées en SVG inline** (`SUIT_SVG` dans
  `client.js`) à la place des symboles ♠♥♦♣ : épées (bleu azulejo), coupes
  (rouge), deniers (or/bronze), bâtons (brun). Couleurs définies en variables
  CSS (`--suit-espadas`, `--suit-copas`, `--suit-ouros`, `--suit-paus`) dans
  `style.css`, cohérentes avec le thème vert tapis / or / ivoire.
- **Tri de la main côté client uniquement** (`sortHand()` dans `client.js`) :
  copas → ouros → espadas → paus (ordre des enseignes toujours fixe), force
  croissante ou décroissante dans chaque enseigne selon `state.handSortDesc`.
  Le moteur ne trie rien ; c'est purement un tri d'affichage sur
  `hand.myHand` avant rendu. Bascule via le bouton "Tri" (`#btn-sort-toggle`,
  au-dessus à gauche de `.my-hand-wrap`) ; préférence mémorisée dans
  `localStorage` (`copas:handSortDesc`), volontairement absente de la remise
  à zéro de `leaveGame()` pour persister entre parties/rechargements. Le
  bouton est en miroir exact du compteur de copas de la manche en cours
  (voir plus bas) — même ligne, même boîte visuelle (`.my-copas-count` /
  `.my-sort-toggle-btn` partagent les mêmes valeurs de padding/bordure/
  arrondi/taille de police dans `style.css`) : si l'un des deux est retouché
  visuellement, l'autre doit suivre pour rester assorti. **Piège déjà
  rencontré une fois** : lors d'une harmonisation, le style du bouton "Tri"
  a été appliqué par erreur au compteur de copas au lieu de l'inverse — la
  référence stylistique du couple, c'est le compteur de copas (petit badge
  compact, coins à 10px, padding 2px 7px sauf le padding horizontal du
  bouton "Tri" élargi à 13px pour que le texte respire), pas le bouton.
- **Fin de manche anticipée dès que les 10 copas ont toutes été jouées**
  (`engine.js`, `resolveTrick()`) : plus besoin d'attendre que toutes les
  mains soient vides si le score est déjà scellé. `result.earlyEnd` distingue
  ce cas d'une fin normale, affiché à l'utilisateur dans l'overlay de fin de
  manche (`game:handOver` → `earlyEnd`).
- **Animations cosmétiques (distribution + pioche) pilotées par des petites
  machines à états dans `client.js`** (`state.dealAnim`, `state.drawAnim`,
  `state.justDrawnStage`), toutes suivant le même pattern : un id incrémental
  (`dealAnimCounter`) permet à toute étape en cours de se rendre obsolète
  proprement (vérifiée à chaque `setTimeout`) si un état plus récent arrive
  entre-temps, sans jamais bloquer le jeu ni planter. Toutes respectent
  `prefers-reduced-motion` en sautant directement à l'état final. Éléments
  volants créés dynamiquement dans `#deal-anim-layer` (`pointer-events:none`),
  positionnés via `getBoundingClientRect()` sur des ancres `data-anchor`
  posées sur les éléments concernés (`.opponent`, `.score-chip` du donneur,
  `.my-hand-wrap`, `.draw-pile`).
  - Distribution initiale (début de manche) : cartes envoyées une par une en
    tournant autour de la table (`computeDealSequence`), puis à 3 joueurs une
    étape "pile" dépose la pioche restante au centre.
  - Pioche visible à 3 joueurs (`.draw-pile`) : une seule carte dos face
    cachée avec le nombre restant affiché dessus (pas un badge à part),
    alignée en bas sur les cartes du pli en cours.
  - Pioche en fin de pli (plis 1-3) : après l'affichage du pli résolu,
    rejoue une mini-distribution depuis `.draw-pile` vers chaque joueur.
    **Le contenu réel d'une carte piochée n'est envoyé qu'au joueur
    concerné** (`server.js` émet `game:trickResolved` par socket, pas en
    broadcast room-wide : `myDrawnCard` = contenu réel pour moi, `drawOrder`
    = liste publique des ids sans contenu pour rejouer l'animation chez les
    autres). Ma carte piochée s'affiche ~2,2s face visible au-dessus de ma
    main (`.just-drawn-ghost`) avant de s'intégrer lentement (~1s) avec un
    halo doré (`.pcard.just-drawn`) — timings réglés sur plusieurs allers-
    retours avec l'utilisateur. Le dernier souci connu sur cette animation
    (un flash parasite de la carte dans la main juste avant le ghost, voir
    bug corrigé plus bas) est réglé et confirmé par l'utilisateur.
  - Badge donneur (`.dealer-badge`, jeton doré "D") sur l'opponent-chip ou le
    score-chip de `hand.players[hand.dealerIndex]`, recalculé à chaque rendu.
- **Animation de pose de carte dans le pli en cours** (`beginTrickCardArrival`
  dans `client.js`) : chaque carte jouée (la mienne comme celles des
  adversaires) vole visuellement depuis la position du joueur qui l'a posée
  (`data-anchor="player-X"`, déjà posé sur `.opponent`/`.my-hand-wrap`)
  jusqu'à son emplacement dans `.trick-slots`, plutôt que d'apparaître
  instantanément (~650ms, cf. `TRICK_ARRIVE_MS`). Contrairement aux autres
  vols du projet (clones indépendants dans `#deal-anim-layer`), celle-ci est
  rendue **directement à sa place** dans la grille, animée par un
  `@keyframes` CSS paramétré par carte via des variables CSS
  (`--arrive-dx`/`--arrive-dy`) + un `animation-delay` négatif basé sur le
  temps écoulé (même principe que `.just-drawn-ghost`) : nécessaire pour
  survivre à un `render()` intercurrent (un autre joueur qui joue pendant que
  celle-ci vole encore) sans jamais disparaître puis réapparaître (voir bug
  corrigé plus bas). Le nom du joueur s'affiche au-dessus de chaque carte
  (`renderTrickSlot`) tant que le pli reste visible au centre, qu'il soit en
  cours de constitution ou déjà résolu (juste avant l'envol vers le tas des
  plis joués).
- **Tas des "plis joués" animé** (`.trick-pile-stack`, `runTrickPileAnim`) :
  widget discret sur le bord droit qui grossit au fil de la manche, avec un
  effet de pile négligée (rotation/décalage aléatoires par carte, voir
  `.trick-pile-stack .trick-pile-card` dans `style.css`) plutôt que des dos
  de carte parfaitement alignés. Un clic affiche le dernier pli résolu (les
  vraies cartes + le gagnant), un second clic referme.
- **Mode joueurs bots** (`game/botAI.js` + `server.js`) : un salon peut être
  complété avec des bots (bouton "Compléter avec des bots" dans la salle
  d'attente, événement `room:fillBots`) ou lancé directement en solo contre
  l'ordinateur. `chooseBotCard(hand, playerId)` implémente une heuristique
  simple (jamais de coup illégal, testé par simulation dans
  `botAI.test.js`) : évite les copas à l'ouverture, gère différemment un pli
  "dangereux" (contient des copas) selon qu'il peut ou non éviter de le
  gagner, défausse la copa la plus haute quand il ne peut pas suivre.
  - **Noms fixes, piochés sans doublon** : `BOT_NAMES` dans `server.js` =
    `['Bot Tia', 'Bot Romaric', 'Bot Cyrano', 'Bot Rose 🕊️', 'Bot Sergio']`
    (liste demandée par l'utilisateur, y compris l'emoji colombe sur "Rose" —
    le seul emoji de nom de bot qui subsiste, voir plus bas). `pickBotNames()`
    mélange les noms non déjà utilisés dans le salon et les distribue un par
    un ; repli (concaténation d'un numéro) si jamais plus de bots que de noms
    sont nécessaires (cas qui ne devrait pas arriver vu `maxPlayers` ≤ 4).
    Aucun emoji robot générique à côté du nom (badge `botBadge()`/
    `.bot-badge` retiré le 2026-07-10, y compris dans le lobby et les
    score-chips) : seul le préfixe "Bot" distingue un bot d'un humain à
    l'affichage désormais.
  - **Rythme en deux temps** (`scheduleBotTurnIfNeeded`) : d'abord le temps
    qu'il reste avant la fin estimée des animations client en cours
    (`room.animationBusyUntil`, mis à jour par `markAnimationBusy()` à
    chaque distribution/pose de carte/résolution de pli — durées calquées
    sur les constantes réelles de `client.js`, voir `dealAnimDurationMs()`/
    `trickResolveAnimDurationMs()` dans `server.js`), puis un temps de
    réflexion (`botThinkDelayMs`) de **900-1400ms** si un seul coup est
    possible, sinon **~1500-3000ms**. Remplace l'ancien délai fixe
    (700-1500ms sans lien avec les animations), qui pouvait faire jouer un
    bot pendant qu'une animation cliente n'était pas terminée. `handleCardPlay`
    (factorisé) gère aussi bien un coup humain (`game:playCard`) qu'un coup
    de bot, et rappelle `scheduleBotTurnIfNeeded` après chaque coup pour
    enchaîner naturellement d'un bot au suivant.
  - **Bot Sergio, niveau "expert"** (`game/botAI_expert.js`, distinct de
    `game/botAI.js` utilisé par les 4 autres bots) : pioché comme les autres
    dans `BOT_NAMES` (donc pas garanti dans chaque partie), mais reconnu via
    `makeBot()` → `expert: name.startsWith(EXPERT_BOT_NAME)` et dispatché
    vers la bonne IA dans `scheduleBotTurnIfNeeded` (`server.js`). Choix
    assumé : contrairement aux 4 autres bots (et à un joueur humain), Sergio
    a un accès direct à l'état RÉEL complet de la manche — `hand.hands[id]`
    de chaque adversaire et `hand.drawPile` au grand complet — plutôt que de
    déduire/deviner ces informations. Cet accès ne nécessite aucun paramètre
    supplémentaire : `room.currentHand` (passé tel quel à `chooseBotCard`)
    contient déjà tout ça côté serveur ; seule `handViewForPlayer()` (jamais
    modifiée pour ce chantier) filtre ce qui part réellement vers chaque
    client (uniquement `myHand` + `handSizes`, jamais les mains d'autrui ni
    `drawPile`), donc rien ne fuite vers aucun client quel que soit le
    joueur — confirmé par un test d'intégration en conditions réelles
    (partie complète via socket.io-client, tous les payloads reçus côté
    client scannés pour d'éventuelles clés `hands`/`drawPile`, aucune
    trouvée). Toujours seulement des coups légaux (`engine.getPlayableCards`
    — filet de sécurité supplémentaire dans `scheduleBotTurnIfNeeded` qui
    revalide et se replie sur `botAI` simple si jamais ce n'était pas le
    cas). Délai de réflexion identique aux autres bots (`botThinkDelayMs`)
    avec un bonus fixe de +400ms.
    - **v1 (2026-07-10, initiale) : lookahead à 2 plis.** Pour chaque coup
      légal, simule 2 plis à l'avance avec les VRAIES cartes des autres
      joueurs (heuristique simple de `botAI.js`) et retient le coup qui
      minimise les copas récoltées par Sergio sur cette fenêtre (2e pli
      pondéré à moitié). ~64% (4 joueurs) / ~58% (3 joueurs) de victoires
      sur 50 parties contre des bots simples.
    - **v2 (2026-07-10, même jour) : recherche exacte de fin de manche.**
      Remplace le lookahead à 2 plis par une recherche exhaustive
      (minimax à un seul agent branchant + élagage + table de
      transposition, voir les commentaires détaillés en tête de
      `game/botAI_expert.js`) dès qu'il reste au plus
      `exactSearchMaxRemainingTricks(numPlayers)` plis à jouer — sinon repli
      sur le lookahead à 2 plis (v1, conservé tel quel dans le même
      fichier), hors de portée d'une recherche exacte jusqu'au bout aussi
      tôt dans la manche. Simplification clé qui rend la recherche exacte
      calculable :
      les AUTRES joueurs sont modélisés comme suivant l'heuristique simple
      de `botAI.js` en politique FIXE et déterministe (un seul coup à
      explorer à leur tour, aucun branchement) — seuls les tours de Sergio
      branchent réellement sur tous ses coups légaux, ce qui réduit
      l'arbre à une seule décision répétée plutôt qu'un vrai minimax
      adversarial à N joueurs. Élagage par minorant (`nodeLowerBound`) :
      dès qu'un adversaire a pris au moins une copa dans la simulation, un
      balayage complet des 10 copas devient impossible pour Sergio, ce qui
      rend le coût du nœud strictement croissant sur le reste de la plage
      — un minorant beaucoup plus utile que le simple 0 global utilisé tant
      que ce n'est pas encore le cas. Un budget de temps dur
      (`EXACT_SEARCH_TIME_BUDGET_MS`, 200ms — la recherche est
      synchrone/bloquante, Node étant mono-thread, donc tout le serveur en
      pâtirait si ce budget était plus généreux) fait abandonner
      proprement la recherche exacte au profit du lookahead à 2 plis si
      jamais dépassé ; en pratique, jamais observé au-delà de quelques ms
      même dans le scénario le plus défavorable construit exprès pour ce
      chantier (6 plis restants, branchement maximal — voir
      `botAI_expert.test.js`).
      **Évaluation d'un dénouement de manche tenant compte des points en
      suspens** (`evaluateFinalCost`, remplace un simple comptage de copas) :
      reproduit exactement la mécanique de `engine.applyHandResultToScores`
      pour Sergio seul — 0 copa efface tout suspens existant (coût 0,
      activement recherché s'il y a un suspens à effacer) ; 1-9 copas
      réalise tout le suspens existant EN PLUS de ces copas (coût très
      élevé) ; 10 copas d'un coup n'ajoute rien au score réel immédiat,
      seulement au suspens, pondéré à `SUSPENDED_RISK_WEIGHT` (0.5, choix
      empirique) plutôt que compté plein pot — ce qui fait naturellement
      préférer un balayage complet des 10 copas à en réaliser plus de 5
      normalement, y compris SANS suspens préexistant (0.5×10 = 5 < 6, 7,
      8 ou 9), une "tolérance" pour le cas où prendre les 10 est le seul
      moyen d'éviter pire. Testé par simulation de dizaines de parties
      complètes (`game/botAI_expert.test.js`, seuils de non-régression
      relevés en conséquence) : ~80-94% de victoires (4 joueurs) / ~78-96%
      (3 joueurs) sur plusieurs essais de 50 parties contre des bots
      simples, nette amélioration par rapport à la v1 (~64%/~58%), sans
      jamais tenter de coup illégal ni ralentissement perceptible mesuré
      (quelques ms par décision en pratique, budget dur à 200ms).
    - **v3 (2026-07-10, même jour) : profondeur de recherche exacte
      étendue spécifiquement à 3 joueurs, sur demande explicite de
      l'utilisateur après avoir mesuré ses statistiques sur 50 parties
      (25 à 3, 25 à 4 joueurs) — Sergio y ressortait nettement plus
      faible qu'à 4 joueurs (76% de victoires contre 100%, 1,88 copa/
      manche en moyenne contre 0,78). Deux raisons identifiées : une
      manche à 3 joueurs compte 13 plis (pas 10, à cause de la pioche),
      donc une même profondeur ABSOLUE que celle utilisée à 4 joueurs y
      couvre une part plus petite de la manche ; et surtout, à 3 joueurs,
      la pioche restante (`hand.drawPile`) est déjà connue de Sergio en
      intégralité — contenu ET ordre de tirage exacts, rien n'y est
      caché ni aléatoire une fois la manche distribuée (voir l'en-tête du
      fichier) — ce qui rend une recherche exacte bien plus loin dans la
      manche tout aussi fiable qu'en fin de manche, sans l'incertitude
      qu'on associerait normalement à une "pioche". `exactSearchMax
      RemainingTricks(numPlayers)` distingue donc désormais 3 joueurs (10
      plis, contre 6 par défaut à 4) ; la profondeur a été choisie par
      mesure empirique directe plutôt qu'au jugé, en testant plusieurs
      valeurs (6 à 13) sur des lots de 20-40 parties complètes avec le
      vrai budget de temps de 200ms : le taux de victoire progresse
      nettement jusqu'à 9-10 (93-100% observé), puis la profondeur 11
      commence déjà à déclencher occasionnellement le budget de temps
      (quelques décisions à 202ms sur ~3000, donc un repli sur le
      lookahead à 2 plis dans ces cas précis) pour un gain marginal — 10
      a été retenue comme le point où le gain reste net (~93-100% de
      victoires contre ~76-90% à profondeur 6) tout en gardant une marge
      confortable sous le budget de temps (max observé ~116ms sur
      plusieurs centaines de parties de test, contre un budget dur de
      200ms). Testé (`botAI_expert.test.js`, seuils de non-régression
      relevés en conséquence à 3 joueurs : >85% de victoires, contre >70%
      avant ce chantier) : ~93-100% de victoires sur plusieurs essais de
      50 parties à 3 joueurs, sans dépassement de budget observé y
      compris dans un scénario construit exprès au plafond de profondeur
      (10 plis restants, branchement maximal). Profondeur à 4 joueurs
      volontairement inchangée (6) : non demandée par l'utilisateur, déjà
      quasi imbattable (100% de victoires sur le lot de 50 parties
      mesuré), et l'argument "pioche déjà connue" ne s'applique de toute
      façon pas à 4 joueurs (pas de pioche du tout dans ce mode).
- **Colonnes de `.trick-slots` dynamiques selon `hand.numPlayers`**
  (`.trick-slots-3`/`.trick-slots-4` dans `style.css`, classe posée par
  `renderGame()` dans `client.js`) : les cartes du pli en cours tiennent
  désormais toutes sur une seule ligne quel que soit le nombre de joueurs —
  avant, la grille était fixée à 3 colonnes, ce qui renvoyait la 4ᵉ carte à
  la ligne suivante en partie à 4 joueurs.
- **Pseudo obligatoire sur l'écran du mode solo** (`renderSolo()` dans
  `client.js`) : même champ/suggestions/validation que sur les écrans
  "Créer"/"Rejoindre", au lieu d'un repli silencieux sur `'Moi'` côté
  serveur. Nécessaire pour que le pseudo choisi (et donc l'easter egg
  Capu/Capucine/Kpu, voir plus bas) fonctionne aussi en solo.
- **Easter egg de tour pour les pseudos Capu/capu/Capucine/capucine/
  Kpu/kpu** (`EASTER_EGG_NAMES` dans `client.js`) : quand c'est mon tour et
  que mon pseudo (comparaison exacte, sensible à la casse, contre cette
  liste précise) correspond, le message de statut devient
  "À TOI DE JOUER CAPUCINE !!!" en majuscules et en taille très démesurée
  (`clamp()`, calée empiriquement à 390×844 — voir le commentaire dans
  `style.css` juste au-dessus de `.status-line-mega` pour le seuil exact
  au-delà duquel ça provoque un défilement vertical constaté en
  conditions réelles, à ne pas dépasser sans retester à cette taille
  d'écran précise) avec un halo doré clignotant (`text-shadow` animé,
  respecte `prefers-reduced-motion`). Uniquement visible sur l'écran de ce
  joueur précis, jamais chez les autres. Un second texte ("C'est ton
  tour !", ajouté puis retiré peu après sur demande de l'utilisateur — trop
  d'éléments démesurés à la fois) et plusieurs paliers de taille ont été
  essayés en cours de route avant d'aboutir à cette version ; sans rapport
  avec le chantier "halo de tour" général (voir "Fausses pistes" plus bas),
  parti d'une demande similaire ("rendre mon tour plus visible") mais visant
  tous les joueurs plutôt que ces pseudos précis, et entièrement abandonné.
- **Chat textuel du salon** (`server.js` + `client.js` + `style.css`,
  2026-07-10) : panneau compact accessible en lobby et en partie, diffusé
  par Socket.io à `room.code` (`chat:send` → `chat:message`), avec un
  historique en mémoire côté serveur (`room.chatMessages`, plafonné à
  `MAX_CHAT_HISTORY` = 100 entrées, jamais persisté au-delà — comme le
  reste de l'état du jeu). Validation/nettoyage serveur indépendants de
  toute limite côté client (`sanitizeChatText` dans `server.js`) : 200
  caractères max (`MAX_CHAT_MESSAGE_LENGTH`), caractères de contrôle
  retirés (`CONTROL_CHARS_PATTERN`, construit via `String.fromCharCode`
  plutôt qu'une séquence d'échappement `\u`/`\x` dans le code source — un
  bug d'édition a un jour introduit de vrais octets de contrôle littéraux
  dans `server.js` en essayant d'écrire ce genre de séquence directement,
  cassant le fichier ; `String.fromCharCode` évite cette classe de
  problème), message vide/non-string rejeté. Les bots ne peuvent
  techniquement pas envoyer de message (`chat:send` vérifie
  `!player.isBot`), aucun socket réel de leur côté de toute façon.
  - **DOM du chat entièrement hors du cycle `render()`/`app.innerHTML`**
    (`#chat-root`, créé une fois par `ensureChatRoot()` dans `client.js` et
    attaché directement à `<body>`, jamais régénéré ensuite) : nécessaire
    car `render()` réécrit tout le `innerHTML` de `#app` à chaque
    changement d'état (tour d'un adversaire, animations...), ce qui
    détruisait et recréait le panneau de chat (et donc son `<input>`) à
    chaque coup joué par quelqu'un d'autre — perte du focus et du texte en
    cours de frappe à chaque interruption. Un nouveau message arrivé
    (`chat:message`) est ajouté au DOM existant via `appendChatMessage()`
    (un seul `appendChild`, jamais de reconstruction de la liste), sans
    jamais appeler `render()` ni toucher à l'`<input>`. Les messages sont
    insérés via `textContent` (pas `innerHTML`) : jamais interprétés comme
    du HTML, aucun échappement manuel requis (testé avec une tentative
    d'injection `<img src=x onerror=...>`, affichée telle quelle en texte).
    Ouverture/fermeture du panneau via l'attribut `[hidden]` sur
    `.chat-panel` (jamais retiré du DOM) — `.chat-panel[hidden] { display:
    none; }` explicite dans `style.css`, sinon le `display:flex` de la
    classe l'emporterait sur le comportement par défaut du navigateur pour
    `[hidden]`.
  - **Bulle positionnée dynamiquement au-dessus du bouton "Tri"**
    (`repositionChatWidget()`, mesure `#btn-sort-toggle` via
    `getBoundingClientRect()` à chaque render du jeu + au resize) plutôt
    qu'une position fixe en dur, car la position réelle de ce bouton varie
    selon l'écran (hauteur de viewport, 3 vs 4 joueurs, bannière de phase
    spéciale...). Repli sur une position fixe bas-gauche quand ce bouton
    n'existe pas encore (lobby, avant que la partie ne démarre).
  - Historique initial reçu via `room:create`/`room:join`/`session:resume`
    (`res.chat`, champ ajouté à leurs callbacks côté serveur) ; seed
    unique via `initChatForRoom()`, qui appelle `renderChatHistory()` une
    fois pour construire la liste de départ (seul endroit qui reconstruit
    tout le DOM des messages d'un coup).
  - **Messages vocaux courts (2026-07-18), en complément du texte.** Bouton
    micro (`#btn-chat-mic`) dans `.chat-form` ; un clic démarre
    l'enregistrement (`startVoiceRecording()` dans `client.js`, demande la
    permission au navigateur à ce moment précis via `getUserMedia`, jamais
    avant), un second clic (`#btn-chat-recording-stop`) ou l'écoulement de
    `MAX_VOICE_DURATION_MS` (30s, `MediaRecorder` s'arrête tout seul) envoie
    le clip ; `#btn-chat-recording-cancel` annule sans envoyer. Pendant
    l'enregistrement, `.chat-form` est masqué au profit de
    `#chat-recording-bar` (pastille qui pulse via `@keyframes`, respecte
    `prefers-reduced-motion`, décompte du temps restant) plutôt que les deux
    affichés en même temps.
    - **Permission refusée gérée proprement** : `getUserMedia` qui rejette
      (utilisateur qui bloque le micro) affiche une alerte claire au lieu de
      laisser une exception JS non gérée ; testé en simulant un rejet de
      `getUserMedia` via `page.addInitScript` (Playwright), pas seulement en
      théorie.
    - **Encodage/transport** : le clip (`Blob` de `MediaRecorder`, type
      choisi parmi `audio/webm;codecs=opus`/`audio/webm`/`audio/mp4`/
      `audio/ogg;codecs=opus` selon ce que `MediaRecorder.isTypeSupported`
      accepte, repli sur le défaut du navigateur sinon — utile pour Safari,
      qui ne supporte pas webm/opus) est encodé en base64 côté client
      (`blobToBase64`) et envoyé via un nouvel événement `chat:sendVoice`
      (à côté de `chat:send` existant, jamais fusionnés : formes de payload
      trop différentes). Le serveur reconstruit une data URL
      (`data:<mimeType>;base64,<...>`) stockée directement dans le message
      (`message.audio`), utilisable telle quelle comme `src` d'un `<audio>`
      côté client (`renderVoiceMessageEl`, lecteur play/pause ▶/⏸ + durée
      affichée, un seul `<audio>` par bulle créé une fois). Chaque message a
      désormais un `type` (`'text'` ou `'voice'`, ajouté aussi aux messages
      texte pour que le client puisse distinguer les deux au rendu).
    - **Limites, des deux côtés** : `MAX_VOICE_DURATION_MS` (30000) borne la
      durée déclarée (avec `VOICE_DURATION_GRACE_MS` = 2000 de tolérance
      côté serveur pour la latence de l'encodeur/horloge client, jamais plus
      généreux que ça) ; `MAX_VOICE_AUDIO_BYTES` (2 Mo décodés, dupliqué
      identique côté client et serveur — le client vérifie la taille avant
      même d'envoyer pour un retour immédiat, le serveur revalide
      indépendamment car un client ne fait jamais confiance) filtre d'abord
      sur la longueur de la chaîne base64 (~4/3 de la taille réelle) avant
      de décoder quoi que ce soit côté serveur, pour ne pas dépenser de
      CPU/mémoire à décoder un payload déjà hors limite. **`maxHttpBufferSize`
      de socket.io relevé à 4 Mo** (`new Server(server, { maxHttpBufferSize:
      ... })`) : la limite par défaut (1 Mo) est plus basse que la taille
      d'un clip audio encodé en base64 dans le payload JSON et aurait coupé
      la connexion sur tout envoi par ailleurs valide — piège découvert en
      testant un envoi de clip proche de la limite.
    - Un bot ne peut techniquement pas envoyer de message vocal (même garde
      `!player.isBot` que pour `chat:send`, aucun socket réel de leur côté
      de toute façon).
    - Testé par un script socket.io-client (envoi/réception avec la bonne
      data URL/durée/expéditeur, historique transmis à un joueur qui
      rejoint après coup, rejet propre d'un clip trop volumineux/d'une
      durée hors limite/d'un payload malformé, le serveur continue de
      fonctionner normalement après ces erreurs) et un script Playwright
      (micro simulé via `--use-fake-device-for-media-stream`/
      `--use-fake-ui-for-media-stream`, scénario desktop 2 joueurs,
      permission refusée, viewport mobile 390×844 sans défilement
      horizontal parasite). **Pas encore rejoué par l'utilisateur avec un
      vrai micro en conditions réelles** (voir "Ce qu'il reste à faire").
- **Section "Règles du jeu"** (`renderRulesOverlay` dans `client.js`) :
  overlay accessible depuis l'accueil (onglets 3/4 joueurs, celui à 3 actif
  par défaut) et depuis une partie en cours (version correspondant au nombre
  de joueurs réel de la manche, sans onglets). Contenu verbatim fourni par
  l'utilisateur (`RULES_INTRO_HTML`, `RULES_3P_HTML`, `RULES_4P_HTML`),
  incluant les noms portugais des figures (Dama/Rei).
- **Compteur de copas de la manche en cours** (`hand.tricksWonCopas`, déjà
  calculé côté serveur, remis à zéro à chaque nouvelle manche) : affiché
  pour moi (`.my-copas-count`, au-dessus à droite de `.my-hand-wrap`) et
  pour chaque adversaire (`.copas-count` dans son siège, voir `.seat`
  ci-dessous), au format `+X` avec l'icône SVG `SUIT_SVG.copas` (jamais un
  emoji cœur).
  Couleur dédiée `--copas-bright` (`#ff6b6b`, rouge vif) plutôt que `--copas`
  (rouge brique pensé pour l'ivoire des cartes, peu lisible sur le tapis
  vert). Le nombre de cartes en main des adversaires (`X cartes`) a été
  retiré de leur chip à la même occasion (jugé peu utile).
- **Boutons "Quitter"/"Règles" compactés en icônes** (`.hud-btn`/
  `.hud-btn-face` dans `style.css`) : croix ✕ et libellé "Règles" dans des
  pilules de même échelle (34px de haut), chacune portée par un élément
  `<button>` de 40x40px minimum (zone tactile mobile) contenant une face
  visuelle plus petite centrée dedans. Le bouton "Quitter" n'est pas rendu
  du tout tant que l'overlay des règles est ouvert (évite qu'il reste
  cliquable par-dessus). `.table-wrap` a un `padding-top: 60px` calé pour
  que la rangée de sièges du haut (et le badge donneur qui déborde de 8px
  au-dessus du siège concerné) passe toujours sous ces boutons fixes, y
  compris à 4 joueurs où le siège central touche le bord supérieur du tapis
  (voir la refonte de disposition en "table" plus bas, qui a hérité de ce
  padding sans le changer).
- **`100dvh` (avec repli `100vh`) sur `#app`** (`style.css`) : `100vh` seul
  ne tient pas compte de la barre d'adresse Safari sur iPhone, provoquant un
  défilement vertical parasite quand elle apparaît/disparaît au scroll.
- **Refonte de l'écran de jeu en disposition "table"** (2026-07-10,
  `client.js`/`style.css`) : chaque joueur (adversaire ou moi) est
  désormais représenté par un seul bloc visuel cohérent — nom, score total,
  copas de la manche, mini-main (dos de cartes) ou main complète pour moi,
  badge donneur, surbrillance de tour — au lieu des deux rangées séparées
  d'avant (`.score-bar` pour tout le monde + `.opponents-row` pour les
  seuls adversaires, chacun affichant une partie de l'info). Les anciennes
  classes `.opponent`/`.score-chip`/`.opponents-row`/`.score-bar` ont été
  remplacées par `.seat` (bloc générique réutilisé pour adversaires et moi)
  + `.table-oval` (le tapis) + `.table-seats-3`/`.table-seats-4` (disposition
  des sièges adverses selon `hand.numPlayers`) + `.seat-me`/`.my-seat-wrap`
  (mon propre siège, au-dessus de ma main).
  - **Disposition des sièges adverses dérivée de l'index dans `others`**
    (lui-même dans l'ordre fixe de `hand.players`, jamais rotaté d'une
    manche à l'autre) plutôt que de l'ordre de jeu du tour : le siège
    visuel de chacun reste stable pendant toute la partie. À 3 joueurs
    (`table-seats-3`, 2 adversaires) : simple rangée `justify-content:
    space-between`, symétrique de part et d'autre en haut du tapis — déjà
    proche de la disposition d'avant, juste posée sur le fond du tapis. À 4
    joueurs (`table-seats-4`, 3 adversaires) : grille CSS à 3 colonnes
    (gauche / centre / droite) plutôt qu'un positionnement absolu avec
    calculs trigonométriques — le siège du centre-haut reste net en haut,
    les 2 sièges de côté ont un `margin-top` pour suggérer un arc autour du
    tapis. Le choix de la grille CSS (plutôt que de l'absolu) a été fait
    pour rester robuste aux différentes tailles d'écran sans calcul de
    position manuel.
  - **`.table-oval` : un simple panneau très arrondi (`border-radius:
    28px`), pas une véritable ellipse géométrique.** Un vrai
    `border-radius: 50%` sur une boîte rectangulaire aurait coupé les
    coins de la boîte et fait "flotter" les sièges de côté hors de la
    zone verte visible aux coins (l'ellipse inscrite s'écarte du
    rectangle près des coins, exactement là où les sièges de côté à 4
    joueurs sont positionnés) — un rectangle très arrondi avec un dégradé
    radial + une bordure dorée lit tout aussi bien comme "tapis de table"
    tout en gardant chaque siège entièrement lisible, y compris dans les
    coins, à toutes les tailles d'écran testées.
  - **Mon siège (`.seat-me`) distingué visuellement des sièges adverses par
    une teinte or** (fond + bordure `rgba(200,155,60,...)`) plutôt que le
    ton ivoire neutre des sièges adverses (`.seat`) — cohérent avec le
    reste des accents dorés déjà présents sur le site (bordure des cartes
    jouables, badge donneur, bouton "Tri"...). `.seat-me` est en ligne
    (nom + score côte à côte, compact) plutôt qu'en colonne comme les
    sièges adverses, posé juste au-dessus de `.my-hand-wrap` dans un
    conteneur `.my-seat-wrap` commun.
  - **Aucun changement au JS d'animation** (distribution, pioche, pose de
    carte dans le pli, vol vers le tas des plis joués) : tout ce code
    mesure ses points de départ/arrivée via `getBoundingClientRect()` sur
    les éléments `[data-anchor="player-X"]`, jamais via une position CSS
    supposée fixe — ces attributs `data-anchor` ont simplement été
    conservés sur les nouveaux éléments `.seat`/`.my-hand-wrap` à leur
    nouvel emplacement, sans toucher au calcul des animations elles-mêmes.
  - Testé via un script Playwright temporaire (parties solo 3 et 4
    joueurs, mobile 390×844 et desktop 1280×900) : aucun défilement
    horizontal ni vertical dans aucune configuration
    (`document.documentElement.scrollWidth/Height` == `clientWidth/
    Height`), badge donneur/surbrillance de tour/compteur de copas/score
    tous visibles et positionnés correctement sur chaque siège. Un
    artefact repéré en cours de route (cartes de distribution mal
    positionnées) s'est avéré être un effet du script de test lui-même
    (redimensionnement du viewport pendant qu'une animation de vol de
    carte était en cours, alors que ces vols utilisent des coordonnées
    pixel figées au départ du vol) — confirmé sans rapport avec le
    changement de disposition via une passe de test sans redimensionnement
    en cours d'animation.
- **Badge "points en suspens" (`.suspended-float`, `style.css`/
  `client.js`) : plusieurs itérations le même jour (2026-07-10).**
  1. D'abord un bandeau texte complet ("X en suspens") repositionné en
     haut à droite du siège concerné (`.seat`, voir refonte en table
     ci-dessus) — jugé trop imposant par l'utilisateur.
  2. Remplacé par une pastille ronde compacte ("+X", juste le chiffre).
     Un anneau `box-shadow: 0 0 0 2px var(--felt)` repris du badge donneur
     (pensé pour un cercle de taille fixe sur fond uniforme) a d'abord créé
     un petit rectangle vert parasite bien visible : la pastille est une
     pilule à largeur VARIABLE (2 chiffres l'élargissent) posée au coin du
     siège, à cheval sur son fond clair et le tapis plus sombre juste à
     côté — l'anneau y ressortait au lieu de se fondre. Retiré, ne garde
     qu'une ombre portée neutre.
  3. Rendue tapable/cliquable : zone tactile élargie à 40x40px
     (`.suspended-wrap`/`.suspended-hit`, même recette que `.hud-btn`)
     autour de la pastille visible, plus petite. Premier essai : une
     info-bulle "Points en suspens" séparée qui s'ouvrait à côté au tap —
     remplacée sur demande explicite de l'utilisateur par un comportement
     différent (voir 4).
  4. **Version retenue : la pastille s'agrandit ELLE-MÊME sur place**
     (`.suspended-float.expanded`, transition CSS) pour afficher "X points
     en suspens" en toutes lettres (X = le vrai chiffre du joueur), et se
     réduit à nouveau au second tap (sur elle ou ailleurs sur la page).
     Piège technique rencontré : CSS ne peut animer proprement une
     transition que si les deux états (avant/après) ont des valeurs
     numériques explicites, jamais `width`/`height`/`top`/`left: auto` —
     `.suspended-float` est donc positionné en absolu avec des coordonnées
     numériques précises dans les DEUX états plutôt que centré par
     flexbox comme le premier essai. Un enfant flexbox non protégé par
     `flex-shrink: 0` se fait aussi comprimer bien en dessous de sa
     largeur déclarée par son conteneur (40px) — piège rencontré en cours
     de route, la bulle agrandie se retrouvait tassée sur bien plus de
     lignes que nécessaire tant que ce n'était pas corrigé.
     **Le point d'ancrage de l'agrandissement change selon la position du
     siège**, pour toujours grossir vers le centre ouvert du tapis plutôt
     que vers un siège voisin ou hors de l'écran : sièges adverses (rangée
     du haut) vers le bas, mon siège (en bas de l'écran) vers le haut,
     sièges de coin (gauche/droite) horizontalement vers l'intérieur du
     tapis plutôt que vers le bord. Les valeurs exactes (ex. 138px de
     descente pour le siège du haut) ont été calées par mesure réelle des
     dimensions de siège via Playwright, pas estimées à l'œil — un premier
     réglage à 122px laissait un chevauchement d'environ 1px avec le siège
     adjacent à 4 joueurs (à cause du `margin-top` des sièges de coin,
     voir refonte en table ci-dessus), corrigé après coup en mesurant
     précisément la hauteur maximale réelle des sièges plutôt qu'en
     resupposant une valeur.
  Testé (Playwright) sur mobile et desktop, 3 et 4 joueurs, sur les 4
  positions de siège avec des points en suspens simultanés partout :
  texte correct, aucun débordement d'écran, aucun chevauchement avec un
  autre siège, fermeture fiable au reclic et au clic extérieur.

## Fausses pistes essayées puis abandonnées

- **Halo lumineux doré pour indiquer mon tour (myTurn).** Le 2026-07-09,
  plusieurs variantes ont été essayées en session pour renforcer
  l'indicateur visuel de tour au-delà de la bordure dorée déjà présente sur
  les cartes jouables : halo diffus autour de la zone de ma main
  (`.my-hand-wrap`, puis un cadre `.my-hand-frame` dédié pour coller à la
  largeur réelle des cartes plutôt qu'à la largeur pleine écran), puis halo
  diffus autour de tout le contour de l'écran (`.turn-glow-overlay`, en
  `box-shadow` inset plein viewport). Une vibration du téléphone au moment
  du passage de tour a aussi été essayée à la même occasion. **Toutes ces
  pistes ont été entièrement retirées sur demande explicite de
  l'utilisateur** (aucune trace de code résiduelle, vérifié par diff avec le
  commit d'avant ce chantier) — l'indicateur de tour reste donc uniquement
  la bordure dorée sur `.my-hand .pcard.playable` + le message de statut
  texte ("À toi de jouer !" / "Au tour de X…"), comme avant cette session.
  À ne pas réintroduire une variante similaire sans que l'utilisateur ne le
  redemande explicitement.
- **IA du bot Sergio : déduction par cartes vues + Monte Carlo, avant l'accès
  direct à l'état réel.** Le 2026-07-10, deux approches intermédiaires ont
  précédé la version finale (voir décisions techniques ci-dessus) :
  1. Une IA à règles fixes déduisant les cartes encore en jeu et les "vides"
     de couleur des adversaires à partir de `hand.playedCards` (mémoire des
     cartes vues), avec des heuristiques manuelles (forcer un adversaire
     vide, prendre la main avec une carte garantie imbattable...). Mesurée
     par simulation de parties complètes contre le bot simple : ces
     heuristiques se sont révélées **neutres voire légèrement
     défavorables** une fois testées à grande échelle (~28% de victoires à
     4 joueurs, à peine au-dessus du hasard) — prendre systématiquement la
     main s'est avéré coûter plus cher que ça ne rapporte, en exposant
     Sergio à hériter des copas qu'un adversaire vide peut défausser sans
     jamais risquer de remporter le pli lui-même.
  2. Un remplacement par recherche Monte Carlo (détermination aléatoire des
     mains adverses compatibles avec les vides déduits + rollout jusqu'à la
     fin de la manche, 16 tirages par coup candidat) : très efficace en
     simulation pure (~65-97% de victoires), mais reposait sur une main
     adverse **devinée** au hasard alors que le serveur connaît déjà la
     vraie main — inutilement complexe pour le gain obtenu, remplacé sur
     demande explicite de l'utilisateur par l'accès direct decrit plus haut
     (plus simple, plus rapide, et tout aussi voire plus efficace).
  `hand.playedCards` (ajouté à `engine.js` pour la 1ère tentative) a été
  conservé même si l'approche finale ne l'utilise plus : historique complet
  des cartes jouées depuis le début de la manche, potentiellement utile pour
  une future fonctionnalité (undo, replay, stats...), et son ajout est
  purement additif (aucun test existant cassé).

## Bugs corrigés (et pourquoi, pour éviter de les réintroduire)

1. **Crash serveur global sur payload malformé.** Un `game:playCard` (ou
   `room:create`/`room:join`) avec des données invalides/absentes levait une
   exception non rattrapée dans le handler socket.io → tout le process Node
   plantait → tous les joueurs de toutes les parties déconnectés. Corrigé par
   try/catch systématique + validation des cartes/noms/codes avant appel au
   moteur (`server.js`).
2. **Pas de reconnexion après refresh/coupure réseau.** Tout était indexé par
   `socket.id`, qui change à chaque reconnexion → main/score perdus. Corrigé
   par le système `playerId` (stable) + `sessionToken` (secret) +
   `session:resume`, décrit plus haut.
3. **Impossible de quitter une partie en cours.** Conséquence du point 2 : le
   token de session restait valide indéfiniment, donc tout rechargement de
   page ramenait automatiquement dans l'ancienne partie. Ajout d'un bouton
   "Quitter la partie" (`leaveGame()` + événement serveur `room:leave`, qui
   invalide le `sessionToken`) et de garde-fous côté client pour ignorer les
   évènements tardifs de l'ancien salon une fois revenu à l'accueil.
4. **Fin de manche prématurée à 3 joueurs (copas perdues).** `resolveTrick()`
   dans `engine.js` terminait la manche dès que 10 plis étaient joués, quel
   que soit le nombre de joueurs. Or à 3 joueurs, la pioche de 9 cartes
   distribuées pendant les 3 premiers plis rallonge la manche à **13 plis**
   (39 cartes ÷ 3), pas 10 : la manche s'arrêtait 3 plis trop tôt, avant que
   toutes les copas n'aient été jouées (scores de manche ne totalisant pas
   10). Corrigé en basant la fin de manche sur l'état réel des mains (toutes
   vides) plutôt qu'un compteur fixe. Test de régression dans
   `engine.test.js` : simule une manche complète (3 et 4 joueurs) et vérifie
   que le total des copas vaut toujours 10.
5. **Écran bloqué sur "Chargement de la partie" après la manche finale.**
   Quand la dernière manche amenait un joueur à 30 points, le serveur vidait
   `room.currentHand` puis diffusait quand même un `hand:update` à `null` à
   tout le monde (dans `broadcastHandState`), écrasant l'écran de résultat
   final juste après l'avoir affiché. Corrigé en ne diffusant plus de
   `hand:update` quand `room.currentHand` est vide, + garde-fous côté client
   (`room:update`/`hand:update` ne doivent pas écraser un résultat de fin de
   partie en cours d'affichage).
6. **Repop/redémarrage de l'animation de la carte piochée ("double
   apparition").** `render()` régénère tout le `innerHTML` à chaque
   changement d'état (tour d'un adversaire, fin d'un envol...), ce qui
   remontait l'élément `.just-drawn-ghost`/`.pcard.just-drawn` et relançait
   son animation CSS depuis 0% à chaque fois. Corrigé en pilotant l'entrée
   par une fenêtre de temps précise (`justDrawnStageStartedAt`) avec
   `animation-delay` négatif pour reprendre au bon endroit si un `render()`
   intercurrent recrée l'élément en plein vol.
7. **Clignotement du compteur de pioche + décompte non séquencé.** Le
   compteur (phase des 3 premiers plis, 3 joueurs) sautait à sa valeur finale
   dès l'arrivée de `hand:update` (déjà décrémenté côté serveur), puis
   "revenait en arrière" le temps de l'animation avant de reconverger — un
   va-et-vient au lieu d'une transition propre. Corrigé en figeant
   l'affichage dès `game:trickResolved` (pas seulement au démarrage de
   l'animation 1400ms plus tard) et en décrémentant carte par carte en phase
   avec le vol de chaque carte. Ajout d'un id de séquence
   (`pendingDrawAnimId`) posé dès `trickResolved` : si un pli s'enchaîne plus
   vite que la séquence d'animation du précédent (~2,6s, arrive vite avec des
   bots ou joueurs rapides), l'ancienne séquence se détecte périmée et
   s'arrête proprement au lieu de continuer à décrémenter un compteur qui ne
   lui appartient plus. Ce même pattern d'id de séquence a ensuite servi de
   modèle pour les bugs 8 et 9 ci-dessous.
8. **Flash parasite de la carte piochée dans la main avant son animation
   ghost.** `hand:update` (carte déjà dans `myHand` côté serveur) arrivait et
   se rendait avant que le code d'animation ne prenne le relais : la carte
   piochée s'affichait donc brièvement mélangée aux autres cartes de la
   main, disparaissait, puis l'animation de vol se relançait correctement.
   Corrigé en ajoutant un stade intermédiaire `'pending'` posé immédiatement
   dans le handler `game:trickResolved` (la carte est retirée de la main dès
   cet instant, rien affiché à la place) plutôt que d'attendre `startDrawAnim`
   1400ms plus tard.
9. **Disparition parasite des cartes du pli pendant l'animation de pose de
   carte.** Introduit par la fonctionnalité elle-même (voir plus haut) : la
   carte volante vivait d'abord en clone externe dans `#deal-anim-layer`,
   une couche entièrement régénérée à chaque `render()`. Si un autre joueur
   posait sa carte pendant qu'une carte précédente était encore en vol, son
   clone se faisait détruire en plein vol pendant que la vraie carte restait
   cachée, jusqu'à ce que son propre minuteur la révèle bien plus tard — les
   autres cartes du pli disparaissaient donc un instant avant de réapparaître.
   Corrigé en rendant la carte qui arrive directement à sa place dans
   `.trick-slots` (voir plus haut), plus deux bugs connexes découverts en
   creusant : un filtrage par `hand.tricksPlayed` qui changeait de valeur
   avant la fin de l'animation de la dernière carte d'un pli (basculé sur un
   filtrage par index seul), et les N-1 autres cartes déjà posées qui se
   fiaient à `hand.currentTrick` (déjà vidé à ce moment-là) — figé désormais
   via `state.trickBeingResolved`. Confirmé résolu par l'utilisateur en test
   réel (2026-07-06) ; un cas résiduel plus rare persiste sous stress-test
   avec bots très rapides, voir section suivante.
10. **Chevauchement du bouton "Règles" et des score-chips sur mobile.** Le
    `padding-top` de `.table-wrap` n'avait été calé que pour l'ancien bouton
    "Quitter" (texte, ~24px de haut) ; insuffisant une fois ce bouton (et
    "Règles") transformés en icônes avec une zone tactile de 40px (voir
    `.hud-btn` plus haut), plus le badge donneur qui déborde de 8px au-dessus
    du score-chip concerné. Le premier/dernier chip (le plus proche d'un
    bord) passait donc sous le bouton, surtout à 4 joueurs. Corrigé en
    augmentant ce `padding-top` à 60px.
11. **Adversaires parfois placés au mauvais siège autour de la table
    (2026-07-18).** `others` (la liste des adversaires à afficher, voir
    `renderGame()` dans `client.js`) était calculé par
    `hand.players.filter(p => p !== myId)` — un simple filtre sur le
    tableau brut, dans l'ordre fixe de `hand.players` (l'ordre du tour de
    table), qui ne dépend PAS de ma propre position dans ce tableau. Le
    siège "haut-gauche" (premier élément de `others`) tombait donc bien sur
    le joueur suivant dans le sens du jeu si j'étais moi-même le premier
    élément de `hand.players`, mais sur n'importe quel autre joueur sinon —
    par exemple avec `hand.players = [Alice, Bob, Carol, Dave]`, Bob voyait
    `[Alice, Carol, Dave]` (l'ordre brut moins lui-même) au lieu de l'ordre
    de jeu correct en partant de lui, `[Carol, Dave, Alice]`. Corrigé en
    faisant pivoter `hand.players` pour commencer juste après `myId`
    (`hand.players.slice(myIndex + 1).concat(hand.players.slice(0, myIndex))`)
    avant de l'assigner à `others`, sans toucher au mapping
    index-vers-position déjà correct (`SEAT_POSITIONS_BY_OPPONENT_COUNT`,
    voir "Décisions techniques importantes" ci-dessus). `hand.players` et ma
    propre position dedans étant fixes pour toute la manche, chaque joueur
    garde un siège stable pendant toute la partie, comme avant — seul
    l'ordre de calcul était en cause, pas la stabilité. Testé via un script
    Playwright temporaire (parties réelles à 3 et 4 joueurs humains, une
    page par joueur, lecture de `hand.players` + comparaison de l'ordre visuel
    des sièges sur CHAQUE page) : les 4 perspectives différentes (une par
    joueur) confirmées correctes aux deux effectifs.

## Ce qu'il reste à faire / à surveiller

- **À valider par l'utilisateur à son retour (absent plusieurs jours à
  partir du 2026-07-13)** — tout le reste de cette session (2026-07-10) a
  été testé automatiquement (Playwright, simulations de parties complètes)
  mais pas encore rejoué en conditions réelles :
  - La refonte de l'écran de jeu en disposition "table" (sièges autour
    d'un tapis) — déjà confirmée une première fois ("ça me convient bien
    pour l'instant"), mais pas encore éprouvée sur un essai prolongé en
    partie complète.
  - Le niveau renforcé de Bot Sergio (recherche exacte de fin de manche,
    profondeur étendue à 3 joueurs) — jamais rejoué par l'utilisateur en
    vraie partie, seulement en simulation.
  - Le badge "points en suspens" dans sa version finale (pastille qui
    s'agrandit sur place au tap/clic) — jamais eu l'occasion d'apparaître
    en vraie partie (il faut qu'un joueur ramasse ses 10 copas d'une
    manche pour le déclencher), testé uniquement en injectant un état de
    score fictif côté client via Playwright.
  Repartir de ces trois points en priorité à la reprise, avant d'entamer
  du nouveau travail.
- **Messages vocaux du chat (2026-07-18) : jamais testés avec un vrai micro
  en conditions réelles.** Entièrement vérifié par simulation (script
  socket.io-client pour le protocole serveur, script Playwright avec micro
  simulé — voir "Décisions techniques importantes", section chat), mais pas
  encore par l'utilisateur sur un vrai téléphone/navigateur : à valider en
  priorité au prochain retour (enregistrement, permission refusée, lecture
  côté destinataire, sur mobile ET desktop).
- **Limitations connues du README, toujours valables** : une seule partie à
  la fois par salon ; les salons inactifs sont supprimés après 5 minutes si
  tout le monde s'est déconnecté (voir `setTimeout` dans le handler
  `disconnect` de `server.js`).
- **Pas de gestion propre d'un abandon en cours de partie par un joueur
  autre que via le bouton "Quitter"** : si quelqu'un ferme simplement l'onglet
  sans cliquer "Quitter" et ne revient jamais, la partie reste bloquée en
  attendant son tour pour les autres joueurs (pas de timeout/remplacement
  automatique). À envisager si ça devient gênant en usage réel.
- **État 100% en mémoire** : un redéploiement/redémarrage du serveur Render
  (ou la mise en veille + réveil du plan gratuit) fait perdre toutes les
  parties en cours. Acceptable pour l'usage actuel (parties entre amis,
  courtes), mais à garder en tête si le projet grandit.
- **Pas de suite de tests end-to-end automatisée dans le repo** : toutes les
  vérifications de bout en bout (Socket.io multi-joueurs, Playwright pour le
  rendu visuel) ont été faites manuellement en session via des scripts
  temporaires (`*.tmp.js`, supprimés après usage) et des dépendances installées
  avec `--no-save` puis désinstallées. Si des régressions reviennent souvent,
  envisager de committer un vrai test end-to-end réutilisable plutôt que de
  recréer ce genre de script à chaque fois.
- **Vérifier que l'auto-deploy Render est bien actif** avant de pousser en
  supposant que ça se redéploie tout seul (sinon : Manual Deploy dans le
  dashboard Render).
- **Cas résiduel rare sur l'animation de pose de carte (bug 9 ci-dessus) :**
  sous stress-test avec des bots jouant à un rythme très rapide et régulier
  (300ms-1,4s, sans pause humaine), une carte du pli peut encore parfois
  disparaître brièvement (~300-650ms) avant de réapparaître, le plus souvent
  juste au moment où un pli se résout et que le suivant démarre. Cause
  exacte non identifiée malgré une investigation poussée (plusieurs
  hypothèses corrigées en cours de route, voir bug 9). **Confirmé résolu par
  l'utilisateur en conditions de jeu réelles** (rythme humain, 2026-07-06) ;
  à ne rouvrir que si ça revient en usage réel, en repartant du principe que
  le déclencheur est un chevauchement entre la fenêtre d'affichage du pli
  résolu (1400ms) et le pli suivant qui démarre côté serveur avant qu'elle
  ne soit passée côté client.
- **Chantier "historique des parties" (base de données) : pas encore
  commencé.** Voir section "Prochaines étapes" ci-dessous. Le jeu de cartes
  lui-même reste 100% en mémoire (voir plus haut) tant que ce chantier n'a
  pas démarré — Supabase existe désormais dans le code (voir section
  "Nutrition" plus bas), mais uniquement pour la table `nutrition_products`,
  sans rapport avec les parties de Copas. Le même projet Supabase
  (`copas-nutrition`) pourrait héberger une future table dédiée à
  l'historique des parties, sans avoir à recréer de compte.

## Prochaines étapes prévues

- **Historique des parties persistant.** Actuellement, tout est en mémoire
  et perdu au moindre redémarrage serveur (voir plus haut) — aucune partie
  jouée n'est conservée nulle part une fois terminée. Idée évoquée par
  l'utilisateur : une base de données Supabase pour garder trace des parties
  passées (scores, date, joueurs) et pouvoir les consulter plus tard. Pas
  encore commencé : à cadrer avec l'utilisateur (quelles infos garder par
  partie/par manche ? consultable par qui — seulement les joueurs de la
  partie, ou une liste globale ?) avant d'introduire une dépendance externe
  (compte Supabase, clé API, schéma de table) dans un projet qui n'en a
  aucune aujourd'hui.
- **Section "histoire du site" avec photos.** Une page/section à ajouter
  (accueil ou séparée) racontant l'histoire du projet, avec des photos —
  contenu et emplacement exact à définir avec l'utilisateur le moment venu.
- **Autres retouches visuelles éventuelles**, au fil des retours de
  l'utilisateur en conditions de jeu réelles (ce projet avance surtout par
  petites itérations ciblées après une session de jeu, plutôt que par de
  grosses refontes planifiées à l'avance).

## Comment tester

```bash
cd copas-game
npm install
npm test        # engine.test.js + botAI.test.js + botAI_expert.test.js — doivent tous passer
npm start        # démarre le serveur sur le port 3000 (ou $PORT)
```

Ouvrir `http://localhost:3000` dans plusieurs onglets pour simuler plusieurs
joueurs.

**`npm test` a un test flaky préexistant, sans rapport avec les sessions de
développement récentes** : "Simulation complète d'une manche à 3 (ou 4)
joueurs..." échoue occasionnellement (observé plusieurs fois lors de
sessions différentes, toujours résolu par une simple relance) — cause
exacte non creusée, vraisemblablement une combinaison de mains rare dans la
simulation aléatoire. Si `npm test` échoue sur CE test précis et sur rien
d'autre, relancer avant de creuser plus loin. **Constaté le 2026-12-01 :
échoue désormais ~9 fois sur 10, y compris sur `main` sans aucune
modification** (vérifié dans un worktree propre) — n'est plus "occasionnel".
Comme `npm test` enchaîne les fichiers avec `&&`, cet échec empêche les
tests suivants (bots, EDT) de tourner : lancer alors directement
`node server/edt/schedule.test.js` et `node server/edt/keepalive.test.js`.
Non corrigé (le jeu ne doit pas être modifié sans demande explicite) — à
proposer à l'utilisateur.

**Pour un test de bout en bout plus poussé** (comme fait au fil de cette
session) : installer temporairement `socket.io-client` et/ou `playwright` avec
`npm install --no-save <package>`, écrire un script Node dans le dossier du
projet (pas ailleurs, sinon problèmes de résolution de module) qui simule
plusieurs clients (création de salon, jointure, parties jouées automatiquement
en choisissant toujours la première carte jouable), puis désinstaller la
dépendance temporaire et supprimer le script une fois fini. C'est la méthode
qui a permis de détecter/vérifier les bugs 1, 2, 4 et 5 ci-dessus — utile pour
toute modification future touchant au moteur de jeu ou à la synchronisation
Socket.io.

Playwright (`chromium`) doit être installé une fois via
`npx playwright install chromium` s'il ne l'est pas déjà (~150 Mo, mis en
cache dans `%LOCALAPPDATA%\ms-playwright` sous Windows).

## Comment redéployer (Render)

**Depuis le 2026-07-10, l'utilisateur préfère un commit + push automatique**
une fois une fonctionnalité implémentée et auto-vérifiée (tests + script
Playwright/socket.io-client temporaire, voir "Comment tester" plus haut),
**sans attendre un "commit et push" explicite à chaque fois** — contraire à
la préférence précédente ("ne jamais committer sans demande explicite").
Rester quand même prudent : ce feu vert couvre le cycle normal
implémenter → tester → committer → pousser → vérifier le déploiement Render
sur `main`, pas les opérations destructives/ambiguës (force push, reset
--hard, etc.), qui continuent de nécessiter une confirmation explicite comme
d'habitude.

Le déploiement se fait via GitHub → Render :

1. Committer et pousser sur `main` :
   ```bash
   git add <fichiers>
   git commit -m "..."
   git push origin main
   ```
2. Render (`github.com/simplea277/copas-online` connecté à un Web Service
   Render, plan gratuit) redéploie automatiquement sur push si l'auto-deploy
   est activé. Sinon : dashboard Render → le service → **Manual Deploy** →
   **Deploy latest commit**.
3. Build command : `npm install` — Start command : `npm start`.
4. Le plan gratuit met le serveur en veille après inactivité : le premier
   chargement après une veille peut prendre 30-60 secondes.

Depuis le 2026-07-06, une clé API Render est disponible **localement** dans
`.env` à la racine du repo (`RENDER_API_KEY=...`), gitignorée (vérifié
`.env` bien listé dans `.gitignore`, jamais commitée/poussée) — pas besoin
de redemander la clé à l'utilisateur tant que ce fichier existe. Vérifier un
déploiement :

```bash
set -a && source .env && set +a
curl -s -H "Authorization: Bearer $RENDER_API_KEY" \
  "https://api.render.com/v1/services/srv-d93orn57vvec73deij20/deploys?limit=1"
```

Service id du web service `copas-online` : `srv-d93orn57vvec73deij20`.
Attendre `deploy.status == "live"` avec `deploy.commit.id` correspondant au
commit poussé (séquence typique : `build_in_progress` → `update_in_progress`
→ `live`, ~30-45s en pratique). Si `.env` est absent (nouvel environnement,
clé expirée...), redemander une clé fraîche à l'utilisateur plutôt que de
supposer qu'une ancienne fonctionne encore.

---

# Section "Nutrition" (chantier séparé, sans rapport avec le jeu de cartes)

## Qu'est-ce que c'est

Ajoutée le 2026-07-26, à la demande de l'utilisateur, **complètement
indépendante du jeu Copas** ci-dessus — partage juste le même serveur Express
et (potentiellement) la même base Supabase. Un tableau partagé de produits
alimentaires avec leurs valeurs nutritionnelles (calories, protéines,
glucides/sucres, lipides/acides gras saturés, fibres, sel, vitamines/
minéraux), alimenté à la main par l'utilisateur et quelques proches, sans
système de compte.

**Accès caché, pas protégé.** La page vit à `/nutrition` — aucun lien ni
bouton nulle part ailleurs sur le site n'y mène (ni depuis l'accueil du jeu,
ni depuis aucun écran de partie). N'importe qui connaissant/tapant cette URL
précise voit et modifie le même tableau : ce n'est **pas** une protection par
mot de passe ou compte, seulement une absence de lien visible (l'utilisateur
l'a explicitement demandé ainsi). À garder en tête si le tableau venait à
contenir un jour une information plus sensible que des valeurs nutritionnelles.

## Décision importante : pas d'extraction automatique par photo (abandonnée)

La demande initiale prévoyait : prendre en photo l'étiquette nutritionnelle
d'un produit, envoyer la photo à l'API Claude (`/v1/messages`, image en
base64, réponse contrainte en JSON via `output_config.format` /
`json_schema` pour un parsing fiable) pour extraire automatiquement les
valeurs, puis les présenter dans un formulaire pré-rempli à corriger avant
confirmation.

**Abandonnée en cours de route** : l'API Claude (console.anthropic.com,
distincte de l'abonnement Claude Pro) nécessite un compte payant à l'usage
avec un crédit minimum de 5$ à l'achat. Face à ce coût, l'utilisateur a
préféré une solution **100% gratuite** : saisie manuelle uniquement, sans
extraction automatique et sans prise de photo du tout (les deux options
« garder la photo comme référence visuelle » et « OCR gratuit type
Tesseract.js » ont été proposées et écartées au profit de la simplicité —
voir la conversation d'origine si l'utilisateur souhaite reconsidérer l'une
de ces pistes plus tard). **Aucune clé API Anthropic n'est donc nécessaire
pour cette fonctionnalité** — seule une base Supabase (gratuite) est requise.
Si une extraction par photo est redemandée un jour, repartir de ce chantier
initial (prompt d'extraction, schéma JSON, formulaire de confirmation) plutôt
que de re-designer depuis zéro.

## Stack et architecture

- **Route serveur** (`nutrition.js` à la racine, monté depuis `server.js`) :
  - `GET /nutrition` → sert `nutrition-page/index.html` (route explicite,
    volontairement pas un fichier nommé `nutrition.html` dans `public/` pour
    éviter qu'il soit *aussi* servi statiquement à une URL devinable comme
    `/nutrition.html` en plus de `/nutrition`).
  - `nutrition-page/` (dossier séparé de `public/`, servi en statique via
    `app.use('/nutrition', express.static(...))`) contient `index.html`,
    `nutrition.js`, `nutrition.css` — page vanilla JS sans framework, même
    esprit que `public/client.js` (un `state` + une fonction `render()` qui
    régénère `#app`), mais fichiers entièrement séparés du jeu de cartes.
  - `GET /api/nutrition/products` (liste), `POST /api/nutrition/products`
    (ajout), `DELETE /api/nutrition/products/:id` (suppression) : lisent/
    écrivent directement dans Supabase **côté serveur uniquement** — le
    client ne parle jamais directement à Supabase, seulement à ces 3 routes.
  - `express.json()` ajouté globalement dans `server.js` pour ces routes
    REST (le reste du site n'en avait pas besoin, tout passant par
    Socket.io).
- **Persistance : Supabase** (même compte/projet que celui prévu pour
  l'historique des parties de cartes, voir plus haut dans ce fichier — une
  seule base, deux tables séparées). Table `nutrition_products` (schéma
  complet dans `supabase/nutrition_schema.sql`, à exécuter une fois dans le
  SQL Editor de Supabase) : `id` (uuid), `name`, les colonnes numériques
  nutritionnelles, `serving_size` (texte libre, optionnel), `vitamins_
  minerals` (jsonb, tableau libre de `{name, amount}`), `created_at`.
- **Client Supabase créé uniquement si les variables d'environnement
  existent** (`nutrition.js`, variable module-scope `supabase`) : si
  `SUPABASE_URL`/`SUPABASE_SERVICE_ROLE_KEY` sont absentes de `.env`, les 3
  routes API répondent proprement `503` avec un message clair plutôt que de
  planter au démarrage — permet au reste du serveur (jeu de cartes) de
  continuer à fonctionner normalement même si Supabase n'est pas encore
  configuré. Testé : démarrage du serveur, `/nutrition` (200), `/nutrition/
  nutrition.js` (200), `/api/nutrition/products` (503 avec message clair
  tant que Supabase n'est pas configuré), `/` du jeu (200, inchangé).
- **Clé `service_role` Supabase, jamais `anon`** : utilisée uniquement côté
  serveur (`nutrition.js`), jamais transmise au client — le navigateur ne
  parle qu'aux routes `/api/nutrition/*` de notre propre serveur. Pas de
  Row Level Security à configurer côté Supabase pour cette table tant que
  seul le serveur y accède directement avec cette clé.
- **`dotenv` ajouté comme dépendance** (`require('dotenv').config()` en
  toute première ligne de `server.js`) : nécessaire pour que
  `SUPABASE_URL`/`SUPABASE_SERVICE_ROLE_KEY` (et `RENDER_API_KEY`, déjà
  présent) soient lus depuis `.env` par le process Node lui-même — avant ce
  chantier, `.env` n'était utilisé que manuellement via `source .env` en
  ligne de commande pour les vérifications de déploiement Render, jamais
  chargé par le serveur.
- **Validation/sanitisation côté serveur** (`nutrition.js`) : nom du produit
  requis et tronqué à 200 caractères, champs numériques optionnels convertis
  en `null` si vides/invalides (jamais `NaN` envoyé à Supabase), vitamines/
  minéraux plafonnées à 20 entrées avec noms/valeurs tronqués — indépendante
  de toute validation côté client, même principe que `sanitizeChatText` pour
  le chat du jeu de cartes.

## État : terminé et déployé (2026-08-05)

Le projet Supabase (`copas-nutrition`) a été créé par l'utilisateur, le
schéma `supabase/nutrition_schema.sql` exécuté (table créée sans RLS,
cohérent avec l'accès service_role uniquement décrit plus haut). Note :
Supabase a migré vers un nouveau format de clés (`sb_publishable_...` /
`sb_secret_...` au lieu des anciens JWT `anon`/`service_role`) — la clé
`sb_secret_...` fonctionne sans changement avec `@supabase/supabase-js` via
`SUPABASE_SERVICE_ROLE_KEY`, aucune adaptation de code nécessaire.

`SUPABASE_URL`/`SUPABASE_SERVICE_ROLE_KEY` ajoutées à `.env` en local, testé
de bout en bout (ajout/liste/suppression d'un produit via `curl` puis
confirmé par l'utilisateur via l'interface `/nutrition` dans son
navigateur). Les mêmes variables ont été ajoutées aux variables
d'environnement du service Render (`copas-online`) via l'API Render.

**Piège découvert en déployant** : ajouter/modifier des variables
d'environnement via l'API Render (`PUT .../env-vars`) ne déclenche PAS de
redéploiement automatique du service — celui-ci continue de tourner avec
l'ancien process tant qu'un déploiement n'est pas explicitement relancé
(`POST .../deploys`). Repéré parce que `/api/nutrition/products` répondait
encore 503 en prod juste après l'ajout des variables, alors qu'un premier
essai en local fonctionnait déjà. À refaire pour toute variable d'env
ajoutée/modifiée sur Render à l'avenir : changer la variable ⟶ déclencher un
déploiement manuel ⟶ vérifier que le déploiement passe à `live` avant de
retester.

Prod vérifiée fonctionnelle (`https://copas-online.onrender.com/nutrition`,
`/api/nutrition/products` répond 200).

## Ce qu'il reste à faire

- Rien de bloquant. Usage courant désormais : ajouter des produits au fil de
  l'eau via `/nutrition`, aucune action de développement nécessaire pour ça.
- Si le besoin s'en fait sentir : reconsidérer l'extraction automatique par
  photo (OCR gratuit type Tesseract.js, ou API Claude si l'utilisateur
  accepte le coût), voir section "Décision importante" ci-dessus.

---

# Section "EDT" (chantier séparé, sans rapport avec le jeu de cartes)

## Qu'est-ce que c'est

Ajoutée le 2026-09-29, à la demande de l'utilisateur, **complètement
indépendante du jeu Copas** — partage juste le même serveur Express/process
Node et le même déploiement Render. Une PWA (Progressive Web App) installable
sur l'écran d'accueil de l'iPhone de l'utilisateur, qui affiche son emploi du
temps de poste AED (agent·e éducatif·ve, mardi à vendredi) en temps réel
(poste précédent/actuel/suivant, compte à rebours) et envoie des
**une** notification push 2 minutes avant chaque changement de poste (y
compris la fin de service). Jusqu'au 2026-11-25 il y en avait deux (3 min
puis 30 s avant), remplacées sur demande de l'utilisateur par une seule à
2 min (`NOTIFICATION_OFFSETS` dans `push.js`, texte dans
`messageForEvent` de `schedule-core.js` : "Dans 2 min : CIRCULATION
(10h10 – 11h10)" / "Fin de service dans 2 min").

**Accès caché, comme `/nutrition`.** La page vit à `/edt/` — aucun lien
depuis le reste du site. Contrairement à `/nutrition`, il n'y a pas
vraiment d'enjeu de confidentialité ici (emploi du temps personnel, pas de
données d'autrui) : c'est juste resté cohérent avec le pattern déjà en place.

## Stack et architecture

- **Fichiers dédiés, aucune modification du code du jeu** (seulement 3
  lignes ajoutées dans `server.js` : les deux `require` et le montage des
  routes/démarrage de la boucle push, sur le même modèle que
  `nutritionRouter`) :
  - `public/edt/` : `index.html`, `edt.css`, `edt.js` (client vanilla JS,
    pattern `state`+`render()` comme `public/client.js` du jeu),
    `schedule-core.js` (logique horaire **pure et partagée**, voir plus
    bas), `sw.js` (service worker), `manifest.json`, `icons/` (icônes PNG
    générées par un script temporaire, à remplacer par une vraie icône si
    envie — voir "Ce qu'il reste à faire").
  - `server/edt/` : `schedule.js` (données : grille hebdo, tableau horaires
    lycée, `OFF_PERIODS`), `push.js` (web-push + boucle de planification),
    `routes.js` (montage Express), `schedule.test.js` (tests unitaires).
- **`public/edt/schedule-core.js` : module UMD partagé tel quel entre le
  client (`<script src="/edt/schedule-core.js">`, expose `window.EdtCore`)
  et le serveur (`require(...)` depuis `server/edt/schedule.js`)** —
  volontairement sans dépendance externe (Luxon envisagé mais écarté :
  `Intl.DateTimeFormat` suffit et évite une dépendance de plus). Contient
  toute la logique testable : conversion heure de Paris ⇄ UTC (avec heure
  d'été/hiver), poste précédent/actuel/suivant, jours de repos/off,
  recherche du prochain jour travaillé, calcul des évènements de
  notification. Une seule source de vérité pour cette logique, jamais
  dupliquée entre client et serveur.
  - **Heure de Paris sans dépendance** : le décalage Paris/UTC pour une
    date donnée est échantillonné à midi UTC ce jour-là
    (`parisOffsetMinutesForDate`), plage sans ambiguïté car la France
    métropolitaine est toujours en avance sur UTC (+1h hiver, +2h été,
    jamais 0 ni négatif) et les transitions heure d'été/hiver ont lieu tôt
    le matin, loin de midi. `parisWallTimeToInstant` convertit une heure
    civile de Paris (ex: "10h10 le 14 juillet 2026") en instant UTC exact à
    partir de ce décalage — utilisé par `push.js` pour calculer l'instant
    précis de chaque notification.
- **Données de l'emploi du temps** (`server/edt/schedule.js`) : grille
  hebdomadaire mardi-vendredi transcrite telle que fournie par
  l'utilisateur (contiguïté vérifiée par un test dédié — chaque poste
  s'enchaîne exactement où le précédent finit, sans trou ni chevauchement).
  `OFF_PERIODS` (vacances/jours fériés) est un tableau vide à remplir
  manuellement par l'utilisateur au fil du temps (format `{start, end,
  label}` en `YYYY-MM-DD`, bornes incluses, documenté en commentaire dans
  le fichier) — pendant une période listée là, l'app affiche "Repos" et
  aucune notification n'est envoyée, comme un jour de repos hebdomadaire.
- **Notifications push (`web-push`, clés VAPID)** :
  - `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY`/`VAPID_SUBJECT` lues depuis
    l'environnement (jamais commitées). Générées une fois via
    `npx web-push generate-vapid-keys`, transmises à l'utilisateur en
    conversation — **à ajouter manuellement dans le dashboard Render**
    (voir "Variables d'environnement à ajouter sur Render" transmis au
    moment de ce chantier).
  - **Abonnement push gardé en mémoire, jamais persisté sur disque** (le
    disque de Render gratuit est effacé à chaque veille/redémarrage). Repli
    au démarrage sur la variable d'environnement `PUSH_SUBSCRIPTION`
    (JSON) : après avoir cliqué "Activer les notifications" dans l'app
    (réglages ⚙), la page affiche l'abonnement en JSON avec un bouton
    "Copier", à coller dans cette variable sur Render pour qu'il survive
    aux redémarrages. La page renvoie aussi automatiquement l'abonnement
    existant au serveur à chaque ouverture (`registerServiceWorkerAndResend
    Subscription` dans `edt.js`), au cas où le serveur l'aurait perdu.
  - **Boucle de planification côté serveur** (`push.js`, `setInterval` 5s,
    `unref()`-ée pour ne pas empêcher le process de s'arrêter proprement) :
    à chaque tick, si aujourd'hui est un jour travaillé (et hors période
    off), calcule les évènements de la journée (chaque début de poste + la
    fin de service) via `core.getNotificationEvents`, et pour chacun,
    vérifie si l'instant "2 min avant" tombe dans les 60
    dernières secondes (`TOLERANCE_MS`, rattrape un tick manqué après un
    réveil/redémarrage sans jamais envoyer une notif très en retard).
    `sentKeys` (Set en mémoire, clé = date+évènement+décalage) empêche tout
    doublon ; purgée chaque jour des clés d'un jour différent
    (`pruneSentKeys`) pour ne pas grossir indéfiniment.
  - **Absence (malade, etc.), ajoutée le 2026-12-01** : section "Absence
    (malade…)" en tête des Réglages ⚙ — bouton "Absent aujourd'hui" ou
    "absent jusqu'au [date]" (60 jours max), bouton "Annuler l'absence".
    Tant que la date du jour (heure de Paris) est ≤ `absentUntil`, `tick()`
    n'envoie aucune notification (`setAbsentUntil`/`getAbsentUntil` dans
    `push.js`, routes `GET`/`POST /edt/api/absence` dans `routes.js`) ; une
    absence passée s'efface toute seule. Bandeau orange "🤒 Absent ·
    notifications coupées…" en haut de la vue Maintenant tant qu'elle dure.
    **Gardée en mémoire seulement côté serveur** (comme l'abonnement) : la
    page la mémorise aussi dans le téléphone (`localStorage`,
    `edt:absentUntil`) et la renvoie au serveur à chaque ouverture
    (`syncAbsenceWithServer` dans `edt.js`) s'il l'a oubliée. Limite connue :
    si le serveur redémarre pendant une absence ET que l'app n'est pas
    rouverte, les notifications reprennent jusqu'à la prochaine ouverture.
    Rendue rare par l'auto-ping ; si ça gêne, persister dans Supabase (table
    à créer, déjà configuré pour /nutrition). Testé : `schedule.test.js`,
    simulation d'une journée (0 notif le jour d'absence, 19 le lendemain
    mercredi), Playwright iPhone (boutons, bandeau, redémarrage serveur puis
    réouverture de l'app → absence renvoyée, annulation, plusieurs jours).
    Piège rencontré : le `display: block` des boutons des Réglages l'emporte
    sur l'attribut `[hidden]` → règle `#absence-section [hidden] { display:
    none; }` en fin de `edt.css`.
  - **Abonnement expiré (404/410)** : logué clairement côté serveur et
    l'abonnement en mémoire est effacé (`subscription = null`), plutôt que
    de continuer à tenter d'envoyer dans le vide.
- **Maintien en éveil : `GET /ping`, `GET /ping/status` et auto-ping**
  (`server/edt/keepalive.js`, monté depuis `server.js` via
  `app.use(keepalive.router)` + `keepalive.start()`, sans rapport avec le
  jeu) :
  - `GET /ping` répond `"ok"` (200), comme depuis le début : c'est ce
    qu'appelle cron-job.org toutes les 10 min. Chaque appel est noté en
    mémoire (date + source déduite du User-Agent : `cron-job.org`, `auto`
    ou `autre` — jamais le User-Agent complet) et logué (`[ping] reçu
    (cron-job.org)`, visible dans les logs Render).
  - `GET /ping/status` (JSON) : heure de démarrage du serveur, dernier
    appel de cron-job.org, résultat du dernier auto-ping, 20 derniers
    pings. Affiché de façon lisible dans les Réglages ⚙ de `/edt/`
    (section "État du serveur", ligne en rouge si cron-job.org n'a pas
    appelé depuis plus de 20 min ou si l'auto-ping échoue). Un "Serveur
    allumé à l'instant / depuis 3 min" alors qu'on ne l'a pas redéployé =
    il s'était endormi.
  - **Auto-ping** : toutes les 10 min (`KEEPALIVE_INTERVAL_MS` pour changer),
    le serveur appelle sa propre adresse publique `RENDER_EXTERNAL_URL/ping`
    (variable fournie automatiquement par Render ; `KEEPALIVE_URL` la
    remplace si définie). La requête ressort sur Internet et repasse par
    l'entrée de Render, donc compte comme trafic entrant : tant que le
    process tourne, il ne s'endort plus, même si cron-job.org tombe en
    panne. **Limite** : un serveur déjà endormi ne peut pas se réveiller
    tout seul — cron-job.org reste nécessaire comme filet de sécurité pour
    le réveiller (après une panne Render, par exemple). En local (aucune de
    ces deux variables), l'auto-ping est simplement désactivé.
  - Testé par `server/edt/keepalive.test.js` (dans `npm test`) + serveur
    réel lancé en local avec `KEEPALIVE_URL=http://127.0.0.1:PORT`.
  - **Quota Render à garder en tête** : 750 heures d'instance gratuites par
    mois et par compte Render (workspace), tous services gratuits
    confondus. Un service éveillé 24h/24 consomme 720-744 h/mois : ça passe
    pour UN service, mais un deuxième service gratuit éveillé sur le même
    compte épuise le quota et Render suspend alors TOUS les services
    gratuits jusqu'au 1er du mois suivant (à vérifier dans le dashboard
    Render → Billing si le site devient complètement injoignable).
- **Interface mobile uniquement** (`public/edt/edt.css`/`edt.js`) : en-tête
  fixe (jour + horaires de la journée), vue "Maintenant" au centre
  (poste précédent grisé / poste actuel en très grand avec compte à rebours
  mis à jour chaque seconde / poste suivant), barre d'onglets en bas
  (Maintenant/Journée/Semaine/Horaires lycée), mode sombre automatique
  (`prefers-color-scheme`), safe-area iPhone respectée (encoche + barre du
  bas). Une couleur par type de poste (`LABEL_COLORS` dans
  `schedule-core.js` — Grille en rouge, Pause en vert, etc.) appliquée en
  style inline sur les badges/puces de poste.
  - Réglages (installation/notifications) regroupés dans un panneau
    accessible via l'icône ⚙ de l'en-tête plutôt qu'un 5ᵉ onglet, pour ne
    pas alourdir la barre principale — non explicitement demandé sous
    cette forme, mais nécessaire pour loger le bouton "Activer les
    notifications", le message d'aide à l'installation (`navigator.
    standalone` false) et le JSON d'abonnement à copier quelque part dans
    l'interface.

## État : implémenté, déployé et confirmé fonctionnel en conditions réelles (2026-09-29)

Codé, testé automatiquement (`server/edt/schedule.test.js`, ajouté à
`npm test` — logique horaire : poste actuel/précédent/suivant, heure de
Paris hiver/été, jours de repos, jours off, contiguïté de la grille,
calcul des évènements de notification, normalisation de `VAPID_SUBJECT`
voir bug ci-dessous) et vérifié par requêtes HTTP directes en local et en
prod. **Installation sur l'écran d'accueil, activation des notifications
et réception confirmées par l'utilisateur sur son iPhone** le jour même,
après correction du bug VAPID ci-dessous.

**Icônes PWA actuelles : simples placeholders générés par script** (cercle
doré sur fond bleu nuit avec un repère façon aiguilles d'horloge, généré
par un script Node temporaire supprimé après usage — voir historique de
commit si besoin de le reproduire), pas une vraie icône designée. À
remplacer si l'utilisateur veut quelque chose de plus soigné.

## Bug corrigé (et pourquoi, pour éviter de le réintroduire)

**Configuration VAPID silencieusement invalide malgré des clés
correctes.** Juste après le premier déploiement, l'utilisateur obtenait
"clé VAPID absente côté serveur" en appuyant sur "Activer les
notifications", alors que `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY` étaient
bien présentes sur Render. Cause : `VAPID_SUBJECT` ne contenait que
l'adresse e-mail (`tardiswho08@gmail.com`), sans le préfixe `mailto:`
qu'exige `webpush.setVapidDetails` (sinon : exception `Vapid subject is
not a valid URL`) — exception attrapée par le `try/catch` de `push.js`,
qui laissait `configured` à `false` sans rien casser d'autre.
`/edt/api/vapid-public-key` renvoyait donc bien une clé publique (lue
indépendamment de `configured`) mais avec `configured: false`, d'où la
confusion. Le service worker (`sw.js`) n'a aucun handler `fetch` — la
mise en cache a été écartée comme cause possible dès le diagnostic.
Corrigé dans `server/edt/push.js` par une normalisation défensive
(`normalizeVapidSubject` : ajoute `mailto:` automatiquement si le sujet
ne commence par `mailto:`/`http://`/`https://`) plutôt que de compter
uniquement sur une valeur bien formée côté Render — donc robuste même si
la variable est recollée sans le préfixe à l'avenir. Un log de démarrage
a été ajouté à cette occasion (présence de chaque variable VAPID/
`PUSH_SUBSCRIPTION`, jamais leur valeur) pour diagnostiquer ce genre de
problème plus vite la prochaine fois.

**Endpoint d'abonnement push tronqué (sans `https://`), même jour, juste
après la correction ci-dessus.** Une fois VAPID reconnu comme configuré,
`configured: true`, la clé publique correcte renvoyée par `/edt/api/
vapid-public-key`, le bouton "Envoyer une notification test" échouait
quand même, avec côté serveur une erreur `web-push` peu explicite :
`VAPID audience is not a url. null//null`. Cause : la valeur de
`PUSH_SUBSCRIPTION` collée sur Render contenait
`"endpoint": "web.push.apple.com/..."` au lieu de `"endpoint":
"https://web.push.apple.com/..."` — le préfixe `https://` avait été perdu
quelque part entre le bouton "Copier" de l'app et le collage dans le
champ Render (piste la plus probable : Safari tronque `https://` à
l'affichage dans certains champs, notamment sa barre d'adresse ; un
copier-coller repassant par un tel endroit peut le perdre pour de bon).
Corrigé en deux temps : (1) réparation ponctuelle de la valeur déjà en
place sur Render, directement via l'API Render (`PUT .../env-vars/
PUSH_SUBSCRIPTION`) plutôt que de redemander à l'utilisateur de recopier
à la main (même risque de troncature en chemin) — suivi d'un déploiement
manuel puis d'une notification test confirmée reçue ; (2) ajout de
`isValidSubscription()` dans `push.js` (endpoint présent ET en `https://`,
clés `p256dh`/`auth` présentes), appelée à la fois à la lecture de
`PUSH_SUBSCRIPTION` au démarrage (log d'erreur explicite si invalide,
abonnement traité comme absent plutôt qu'accepté tel quel puis échouant
bien plus tard à l'envoi) et dans `POST /edt/api/subscribe` (400 explicite
au lieu d'accepter n'importe quoi) — pour détecter ce genre de corruption
immédiatement la prochaine fois, au lieu d'un message d'erreur `web-push`
qui ne pointe pas vers la vraie cause. **Vérifié robuste à un vrai
redémarrage** : le déploiement qui a suivi ce correctif a lui-même vidé la
mémoire du serveur (comme le fait la mise en veille Render chaque nuit) —
la notification test envoyée juste après ce redémarrage a bien été reçue,
confirmant que le repli sur `PUSH_SUBSCRIPTION` fonctionne de bout en bout
après une coupure.

**Notifications arrêtées : cron-job.org ne gardait plus le site éveillé
(2026-11-25).** Signalé par l'utilisateur : "le truc qui ping le site
toutes les 10 minutes ne fonctionne plus, donc site pas réveillé = pas de
notification". Diagnostic :
- Le code de `/ping` n'avait **pas changé** depuis sa création (commit
  `ee82ef3`, 2026-09-29) et répondait correctement en local ; aucun commit
  après le 2026-09-29. La panne venait donc de l'extérieur (cron-job.org
  ou Render), pas du code. Le site en prod n'était pas joignable depuis
  l'environnement de la session Claude (réseau restreint), donc la cause
  exacte côté cron-job.org n'a pas pu être lue directement.
- **Cause confirmée par l'utilisateur (mail de cron-job.org)** : "your
  cronjob has been disabled automatically because of too many failed
  executions" — dernière tentative le 2026-10-01 à 09:10 GMT, statut
  `503 Service Unavailable`, **26 échecs consécutifs** (≈ 4h20 d'affilée à
  raison d'un appel toutes les 10 min). Le site renvoyait donc 503 pendant
  plusieurs heures ce matin-là (incident/redémarrage côté Render — aucun
  commit ni déploiement ce jour-là, cause exacte côté Render non vérifiée,
  pas d'accès aux logs) ; cron-job.org a désactivé la tâche et ne l'a
  JAMAIS réactivée d'elle-même : le site s'endormait donc depuis le
  2026-10-01. Remède : réactiver la tâche dans le compte cron-job.org (à
  refaire à chaque nouveau mail de ce type).
- Mécanisme (pour mémoire) : la tâche se **désactive toute
  seule après une série d'échecs consécutifs** (d'après des sources tierces,
  ~15-25 échecs ; un échec = réponse hors 2xx, ou plus de 30 s sans
  réponse — délai max de cron-job.org). Or un réveil de Render prend ~1
  min, plus que ces 30 s : chaque redéploiement/panne Render où le site
  était endormi comptait comme un échec. Autres pistes : adresse saisie en
  `http://` (redirection 3xx vers https, peut compter comme échec selon le
  réglage), compte cron-job.org désactivé.
- Cause possible côté Render : quota de 750 h/mois épuisé (voir plus haut)
  si un autre service gratuit tourne sur le même compte.
- Vrai défaut de conception, lui corrigé dans le code : tout reposait sur
  UN service externe, sans aucun moyen de voir s'il fonctionnait.
  Correctif : auto-ping + `/ping/status` + section "État du serveur" dans
  les Réglages (voir "Maintien en éveil" plus haut). Demandé à
  l'utilisateur en parallèle : vérifier/réactiver la tâche sur
  cron-job.org (historique des exécutions, message d'erreur).

## Ce qu'il reste à faire

- `cron-job.org` configuré par l'utilisateur sur `/ping` (intervalle 10
  min, sous le seuil de mise en veille de 15 min de Render). Depuis
  2026-11 il n'est plus le seul à garder le serveur éveillé (auto-ping,
  voir plus haut) mais reste nécessaire pour le RÉVEILLER s'il s'endort.
- **À confirmer après le déploiement du correctif du 2026-11-25** (voir
  bug ci-dessous) : dans `/edt/` → ⚙ → "État du serveur", vérifier que
  l'auto-ping est "OK" et que "Serveur allumé depuis..." grandit au fil des
  heures sans revenir à zéro (sinon : le serveur s'endort encore).
- `OFF_PERIODS` remplies pour l'année scolaire 2026-2027 (voir
  `server/edt/schedule.js`), à compléter pour les années suivantes.
- Icônes PWA à remplacer par quelque chose de plus soigné si envie (voir
  ci-dessus).
