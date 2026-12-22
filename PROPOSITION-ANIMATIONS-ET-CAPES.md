# CapePack — mouvements des capes et nouvelle collection

**Cadrage demandé le 22 décembre 2026.** Ce dossier concerne le pack cosmétique des capes de Claud SMP. Préserver toutes les capes et possibilités existantes.

## Objectifs
1. Modifier les mouvements **du tissu / de la cape**, pas seulement faire défiler des textures.
2. Ajouter de nouvelles capes originales.
3. Assurer un fonctionnement de base sans mod client obligatoire, avec animation enrichie facultative lorsque le support client existe.
4. Garder la charge serveur et client bornée, sans ArmorStand, sans avantage de gameplay et avec objectif Paper 1.21.11 / Java 21 / 20 TPS.

## Limites techniques à respecter
- Un Resource Pack Vanilla seul ne modifie pas librement les os ou la physique de la cape cosmétique portée par le joueur.
- Ne pas promettre une cape officielle de compte Minecraft par simple Resource Pack.
- Déterminer le mécanisme de rendu *réellement présent dans les ZIP* : modèle attaché, accessoire ItemDisplay, texture, mod existant ou autre. Ne pas réinventer ou remplacer sans audit.
- Si rendu serveur par displays : interpolation douce, distances de visibilité bornées, mise à jour et nettoyage appropriés, contrôle du nombre d'entités et du tick ; contraintes de rotation autour du joueur et de physique réelle à expliciter.
- Si rendu client facultatif : calcul local d'animation de la cape, paramètres LOD, aucune donnée client autoritaire ; repli cosmétique Vanilla.
- Il faut inspecter et préserver l'archive source existante avant de modifier des ressources. Aucun fichier ZIP ou JAR n'est remplacé par cette proposition.

## Comportements à prototyper
| Situation | Mouvement souhaité | Sécurité |
|---|---|---|
| Immobile | Léger flottement quasi imperceptible | Pas d'animation agressive |
| Marche | Balancement court et régulier | Sans clipping notable |
| Sprint | Cape repoussée vers l'arrière, oscillation progressive | Amplitude plafonnée |
| Saut | Retard d'inertie, puis rattrapage | Pas de saccade |
| Chute | Cape tirée vers le haut selon vitesse | Interpolation et limites |
| Elytra | Position cohérente, évite intersection, transitions fluides | Respecte animations vanilla |
| Eau | Déplacement plus lent, rendu « lourd » | Aucun effet gameplay |
| Arrêt brusque | Petit dépassement amorti (spring-damper) | Aucun tremblement infini |
| Accroupi | Cape rapprochée du dos | Préserve lisibilité |
| Téléportation / reconnexion | Réinitialisation de la simulation | Pas de cape laissée dans le monde |

**Modèle physique recommandé pour prototype client :** ressort amorti avec angle/translation bornés et lissage dépendant du temps ; vitesse et accélération du joueur utilisées uniquement visuellement. Prévoir réglage d'intensité (0–100 %), réduction du mouvement et qualité graphique.

## Six propositions de capes originales
1. **Marée Zéro** : nacre, horizon inversé, onde turquoise remontante, emblème anneau brisé.
2. **Éclipse solaire** : noir encre, anneau cuivre/or, dégradé pixel art, reflets discrets.
3. **Jardin céleste** : feuillages cyan, branches dorées, petites étoiles géométriques.
4. **Forge stellaire** : plaques ardoise et braises orangées, fissures lumineuses non clignotantes.
5. **Givre antique** : bleu glacier, fractales pixel art, bordure ivoire, aucune transparence gênante.
6. **Cartographe du Vide** : fond bleu nuit, carte céleste asymétrique, coordonnées fictives et marques de navigation.

Chaque motif doit avoir une silhouette identifiable, une variante simple faible performance, une source éditable, un export PNG valide et un aperçu réel. Uniquement décoratif, pas d'effet sur la visibilité d'ennemis ou d'objets.

## Vérification préalable obligatoire
- Télécharger et inventorier les cinq ZIP de la release `v1` de `ohmyglobe666-pixel/capes-pack`; repérer l'archive source complète, les licences et les fichiers d'animation existants.
- Comparer les versions et ne jamais choisir sur la taille seule. Conserver l'original intact, travailler sur branche dédiée et produire un ZIP indépendant nommé/versionné.
- Examiner intégration avec le moteur client éventuel et avec `CapesPerso-1.2.1.jar` uniquement si ce dernier gère réellement l'affichage ; ne pas supposer que le JAR fait partie du pack.
- Tests visuels : marche, sprint, saut, chute, nage, élytres, accroupissement, déconnexion/reconnexion, changement de monde, TP, faibles FPS.
- Contrôler compatibilité Vanilla / Paper 1.21.11, cache/LOD et coûts mesurés. Pas de suppression d'une cape ni d'une feature pour contourner un bug.

## État réel
**Cadrage uniquement :** aucune texture finale créée, aucune archive téléchargée ni modifiée, aucun moteur de physique codé, aucune compilation ou validation en jeu. La mise en œuvre nécessite l'inspection des ZIP publiés sur GitHub.
