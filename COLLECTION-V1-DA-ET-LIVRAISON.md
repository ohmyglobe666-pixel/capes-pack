# CapePack — Collection graphique V1 (22 décembre 2026)

Six textures de capes **effectivement générées dans le chat**, pack expérimental ZIP remis à Clément. Assets créés séparément des archives historiques `capes-pack`; les ZIP de la release v1 n'ont pas pu être inspectés ou modifiés.

## Six identités et palettes
| Cape | Direction artistique | HEX (fond → accents) |
|---|---|---|
| Marée Zéro | Nacre cassée, courants turquoise, horizon inversé | `#101C2B`, `#20515A`, `#57E5D4`, `#E3E9DF`, `#B99A65` |
| Éclipse solaire | Soleil occulté, astrolabe, cuivre ancien | `#100E18`, `#392339`, `#C17B46`, `#F7D88B`, `#E9AE5C` |
| Jardin céleste | Arbre cosmique, feuilles turquoise, étoiles | `#0D2132`, `#174C55`, `#42C9AF`, `#C7F4DC`, `#E2BD75` |
| Forge stellaire | Acier fendu, fissure de chaleur orange | `#171B25`, `#353C4B`, `#C35B35`, `#FFA65A`, `#F2D8A7` |
| Givre antique | Architecture glaciaire, flocon géométrique | `#10283E`, `#235A7E`, `#75CDE2`, `#E7FBFF`, `#A9A7EF` |
| Cartographe du Vide | Carte stellaire, constellations et compas | `#101327`, `#252B51`, `#778CC6`, `#D5E4F6`, `#BFA074` |

## Artefacts V1 générés
- 6 fichiers PNG 64×32 avec UV de cape.
- 6 fichiers PNG 256×128 HD.
- 6 grands aperçus + planche récapitulative.
- 6 JSON de **prototypage d'états** (idle, marche, sprint, saut, chute, accroupi, nage, élytres), **non importables directement dans ClaudMotion**, sans runtime compilé.
- `pack.mcmeta` Minecraft Java 1.21.11, format de ressource `75.0`.
- Manifeste JSON, README, et source Python pour reproduire et retoucher.

**L'archive ZIP générée est fournie directement dans la conversation ChatGPT, pas encore publiée en binaire sur GitHub.** Ce dépôt ne référence pas de nouveau téléchargement d'asset et conserve les releases d'origine intactes.

## Ce qui reste à intégrer
Ces PNG sont placés dans un namespace indépendant `claud_capes`, sans remplacement du rendu Vanilla. Aucun pack installé seul ne donne une cape officielle au joueur. Il faut relier ces ressources au moteur CapesPerso/ClaudMotion réellement utilisé, après inspection de l'archive historique et contrôle de licence / dépendances.

ClaudMotion : références `MotionRig`, `MotionPhysics`, `MotionLOD` du cahier des charges, plus les skills `design-art-direction`, `design-pixel-art`, `design-resourcepack-layout`, `design-asset-validation`, `design-asset-delivery`, `design-animation-keyframes`. Aucun essai en jeu réalisé.

## Validation déjà effectuée dans le chat
- ZIP généré (29 fichiers, environ 133 Ko), toutes les 12 textures lisibles aux dimensions annoncées.
- JSON parsables, structure ZIP vérifiée, planche d'aperçu examinée.
- **Non effectués :** import réel ClaudMotion Studio, visualisation de la cape portée, rendu Minecraft 1.21.11, mesures de TPS/FPS, fusion au pack existant.

Statut : **V1 artistique réalisée et livrée dans le chat**, **intégration de jeu à faire**.

## Mise à jour du 27 décembre 2026
- Le ZIP V1 du chat n'ayant jamais été déposé ici, les six capes ont été **redessinées** d'après les palettes ci-dessus : `capes/` (512×256, 16 images animées, compatibles élytres) et `capes-legeres/` (256×128, fixes).
- Les cinq ZIP de la release v1 ont été inventoriés : tous sains ; le plus complet est `capesperso-65b5d6251f.zip` (16 capes). Aucun n'a été modifié.
- Le mécanisme réel est le plugin CapesPerso (ItemDisplay). Le mouvement du tissu est dans sa version 1.3.0.
- Reste à faire : essai sur un vrai serveur et vérification visuelle en jeu.
