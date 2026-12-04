Crée une application web interactive en 3D temps réel (fichier HTML/CSS/JS tout-en-un utilisant Three.js via importmap CDN) représentant une maquette vivante, ultra-détaillée et la plus réaliste possible de Saint-Pétersbourg, inspirée du concept de diorama urbain interactif. Pousse le réalisme architectural, lumineux et atmosphérique au maximum des capacités de WebGL/Three.js, sans aucun fichier ni texture externe (100 % procédural).

1. DIRECTION ARTISTIQUE & RÉALISME VISUEL (PBR)

- Esthétique : diorama architectural photoréaliste fidèle aux matériaux, proportions et couleurs historiques de Saint-Pétersbourg (enduits baroques vert émeraude, ocre, jaune impérial, blanc cassé et terre cuite ; quais et soubassements en granit gris-rose ; ferronneries noir mat ; coupoles dorées à la feuille et céramiques émaillées).
- Rendu physique réaliste : utilise `MeshStandardMaterial` et `MeshPhysicalMaterial`, le tone mapping `ACESFilmicToneMapping`, des ombres douces `PCFSoftShadowMap`, un `FogExp2` atmosphérique subtil et un environnement de réflexion procédural (`PMREMGenerator`) pour que l'or, le verre, la céramique et l'eau reflètent crédiblement le ciel.
- Textures procédurales haute précision : génère via HTML5 Canvas (`CanvasTexture`) des textures détaillées (avec `bumpMap` / `roughnessMap` et `emissiveMap` nocturnes) pour éviter tout aspect plastique uni : façades avec fenêtres vitrées, pavés de la Place du Palais, blocs de granit des quais, briques, et motifs en mosaïque de la Grande Mosquée.
- Eau réaliste (Neva et canaux Moïka, Fontanka, Griboïedov) : eau sombre bleu-gris typique de la Baltique utilisant un shader personnalisé (ondulations multi-fréquences animées, effet Fresnel réaliste, reflets spéculaires du soleil/lune et reflets vacillants des lumières urbaines sur l'eau).
- Trois ambiances lumineuses naturelles commutables via l'interface :
  - Jour Baltique : lumière naturelle des hautes latitudes, soleil légèrement rasant, ciel bleu clair avec nuages subtils, ombres nettes et contrastes réalistes.
  - Nuits Blanches (White Nights) : crépuscule réaliste de juin à Saint-Pétersbourg, soleil très bas sur l'horizon nord, ciel dégradé or pâle, abricot et bleu crépusculaire, brume fluviale légère, début d'allumage des réverbères et façades.
  - Nuit Impériale : ciel nocturne profond avec lune et étoiles discrètes, mise en valeur des monuments par éclairages architecturaux réalistes (projecteurs au sol blanc chaud et ambre, fenêtres éclairées de façon aléatoire, réverbères historiques avec léger halo naturel).

2. ARCHITECTURE & MONUMENTS INCONTOURNABLES
   Reproduis une géographie cohérente et lisible de la Neva, de ses îles et de ses quais en granit bordés de balustrades en fonte et d'escaliers descendant vers l'eau :

- ★ PIÈCE MAÎTRESSE — La Grande Mosquée de Saint-Pétersbourg (Île Petrogradsky) :
  Accorde-lui le plus haut niveau de détail géométrique et textural de la scène, fidèle à son architecture inspirée du Gour Emir de Samarcande :
  - Façade monumentale en granit gris de Finlande taillé à bossage rustique.
  - Grande coupole côtelée en céramique majolique bleu turquoise émaillée (reflets réalistes vernissés grâce au `clearcoat`), surmontée de son croissant doré et éclairée de l'extérieur par des projecteurs architecturaux la nuit.
  - Deux minarets jumeaux élancés (49 m à l'échelle) couronnés de galeries ajourées et de coupoles turquoise.
  - Portail monumental (pishtaq) orné de motifs géométriques et calligraphiques en céramique bleue, blanche et or générés par texture Canvas détaillée, précédé d'un parvis arboré réaliste.

- Le Palais d'Hiver (Musée de l'Ermitage) & la Place du Palais : façade baroque vert turquoise impérial, colonnes blanches, chapiteaux dorés et statues sur la corniche, faisant face à la place pavée avec la Colonne d'Alexandre (granit poli et ange en bronze) au centre et l'hémicycle jaune ocre de l'Arc de l'État-Major surmonté de son quadrige en bronze.
- La Cathédrale Saint-Sauveur-sur-le-Sang-Versé : architecture néo-russe le long du canal Griboïedov, murs en brique rouge et ocre, multiples coupoles en bulbe torsadées recouvertes d'émaux polychromes et de cuivre doré.
- La Cathédrale Saint-Isaac : architecture néoclassique monumentale, portiques à colonnes monolithiques en granit rouge poli, péristyle circulaire et immense dôme doré réaliste.
- La Forteresse Pierre-et-Paul : sur son île face à l'Ermitage, remparts bastionnés en étoile (brique et granit) et cathédrale surmontée de sa très haute flèche dorée effilée (122,5 m à l'échelle).
- La Perspective Nevski (Nevsky Prospekt) : grande avenue rectiligne bordée d'immeubles historiques aux façades variées, de réverbères classiques en fonte, avec la Cathédrale Notre-Dame-de-Kazan (colonnade semi-circulaire en pierre claire) et la Maison Singer (style Art nouveau surmontée de son globe en verre et métal éclairé chaleureusement la nuit).
- Le Pont du Palais (Palace Bridge / Dvortsovy Most) : pont métallique en fonte gris-vert foncé composé de travées arquées. La nuit et durant les Nuits Blanches (ou sur commande manuelle), la travée centrale se lève réellement en deux tabliers synchronisés, les barrières et feux de signalisation arrêtent automatiquement la circulation, puis des navires cargos fluviaux et bateaux passent sous le pont avant sa fermeture.
- Repères emblématiques complémentaires : le Croiseur Aurore amarré sur la Grande Nevka (coque gris naval, cheminées et canons historiques, proche de la Grande Mosquée), la flèche dorée de l'Amirauté, les Colonnes Rostrales rouge terre cuite à la pointe de l'île Vassilievski (avec proues en bronze et véritables flammes vacillantes au sommet la nuit), les parcs arborés (Jardin d'Alexandre) et la silhouette torsadée en verre du Lakhta Center visible au loin dans la brume sur la baie de la Neva.

3. VIE URBAINE, NATURE & MÉTÉO

- Trafic routier réaliste : véhicules contemporains variés (berlines, bus municipaux bleus de Saint-Pétersbourg) et tramways sur la Perspective Nevski et les ponts, avec phares blancs à l'avant et feux rouges à l'arrière allumés automatiquement dès le crépuscule.
- Trafic fluvial : bateaux-mouches vitrés (_teplokhod_) naviguant sur la Neva et les canaux, ainsi que cargos fluviaux traversant la Neva la nuit lors de la levée du Pont du Palais, avec légers sillages sur l'eau.
- Vie sur les quais : piétons réalistes animés (marche fluide) se promenant sur les quais, la Place du Palais, devant la Grande Mosquée et sur Nevsky Prospekt, ainsi que quelques mouettes planant au-dessus du fleuve.
- Météo commutable : temps clair, légère brume baltique ou chute de neige naturelle (flocons réalistes portés par une légère brise).

4. AMBIANCE SONORE RÉALISTE & MUSIQUE (WEB AUDIO API)

- Synthétise intégralement via la Web Audio API (aucun fichier audio externe) un paysage sonore discret et immersif :
  - Sons environnementaux subtils : clapotis doux de la Neva, souffle léger du vent, carillon lointain occasionnel et corne de brume grave lorsqu'un navire franchit le pont levé.
  - Thème musical néoclassique léger et sobre (piano doux et cordes synthétisées inspirées du romantisme russe), modulé selon l'heure de la journée.
- Propose dans l'interface des contrôles simples : Play/Pause, volume global et option pour activer/couper séparément la musique ou l'ambiance sonore.

5. INTERFACE UTILISATEUR & CONTRÔLES

- HUD minimaliste et élégant de style architectural/muséal (panneau translucide sombre et sobre, typographie raffinée, entièrement pliable pour profiter du plein écran).
- Visite guidée interactive : menu de téléportation avec transitions de caméra fluides vers chaque monument (bouton principal mis en avant pour la Grande Mosquée de Saint-Pétersbourg, suivi de l'Ermitage, Saint-Sauveur, Saint-Isaac, Pont du Palais, Perspective Nevski et Forteresse Pierre-et-Paul).
- Interaction 3D (Raycasting) : cliquer directement sur un monument dans la scène ouvre une fiche culturelle concise présentant son histoire, ses dates et son architecture.
- Contrôles dédiés : `OrbitControls` amortis avec limites réalistes (impossible de passer sous le sol ou sous l'eau), bouton « Mode Cinématique » (survol lent et fluide de la ville), sélecteur d'heure (Jour / Nuits Blanches / Nuit), sélecteur météo et bouton manuel d'ouverture/fermeture du Pont du Palais.

6. CONTRAINTES TECHNIQUES & PERFORMANCES

- Code complet dans un seul fichier `.html` autonome, directement exécutable dans un navigateur moderne (Three.js chargé via `importmap` depuis un CDN fiable).
- Optimisation stricte pour 60 FPS : utilisation d'`InstancedMesh` pour les immeubles secondaires, arbres, lampadaires, véhicules et piétons, nettoyage propre des géométries et gestion fluide du redimensionnement de fenêtre.
- Génère le code complet, propre, sans omissions ni placeholders, prêt à être exécuté.
