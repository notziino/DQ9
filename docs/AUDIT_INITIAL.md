# Audit initial — DQ9

Date : 2026-12-12. État : cartographie et audit statique initial, non qualification de l'exécutable.

## Référence et périmètre

- Fork : [notziino/DQ9](https://github.com/notziino/DQ9), main public.
- Upstream : [birabittoh/DQ9Recompiled](https://github.com/birabittoh/DQ9Recompiled).
- HEAD des deux dépôts vérifié par git ls-remote : `96034110232421c8af8136cb1141ba2be06808df` (tag v1.1.4).
- Framework : `ext/ndsrecomp`, commit `da95b4b0651a23cc2c8ffb32617361f197f83b63`.
- Réseau : `ext/recomp-net`, commit `7a4d330ecf995b881d167234da3c0b01675fd512`.
- Sources du titre et deux sous-modules directs récupérés. Sous-modules imbriqués du framework (arm-recomp-core, Plume, FreeBIOS) non initialisés. Ne pas confondre inventaire des sources, lecture ciblée et audit exhaustif.
- Aucun changement fonctionnel. Branche principale conservée intacte ; ce document est sur une branche dédiée.

## 1. Modèle d'exécution

Ce n'est pas une réécriture du RPG en C++ : le code ARM9/ARM7 du jeu est recompilé statiquement en code hôte, tandis que le runner reproduit les services et périphériques de la Nintendo DS (horloge virtuelle, mémoire, interruptions, GPU, audio, stockage, Wi-Fi). Le README annonce un démarrage sans interpréteur pour le build standard ; le script permet une variante avec interpréteur. La compatibilité de chaque scène n'a pas été démontrée par cet audit.

Chaîne : ROM appartenant au joueur → validation du code/révision/taille et SHA-1 → extraction des images CPU et overlays → analyse statique des entrées et appels inter-images → génération de banques C et tables de dispatch → compilation C/C++ → liaison du runner, des banques et des hooks. Les ROM US et JP ont des recettes de conversion vers la référence européenne ; JP expérimental. FreeBIOS et firmware généré évitent les dumps BIOS/firmware par défaut.

Sources : README.md, game.toml, CMakeLists.txt, tools/prepare_dq9.py, tools/static_scan_dq9.py, tools/gen_bank.py, scripts/build.py ; framework docs/dispatch_architecture.md, docs/midasm-hooks.md.

## 2. Frontières de responsabilité

| Domaine | Emplacement | Règle de modification |
|---|---|---|
| Règles originales, progression et contenu | Code issu de la ROM, données locales | Ne pas réécrire sans besoin défini |
| Améliorations propres à DQ9 | src/hooks/*.cpp, config/hooks/*.toml | Privilégier les hooks ciblés |
| Interface et traduction des options | options_row.cpp, camp_options.cpp, res/lang, language.cpp | Conserver intégration au jeu |
| Matériel virtuel, rendu et entrées | ext/ndsrecomp/runner | Modifier le framework seulement si la cause y est |
| Recompilation et génération de banques | ext/ndsrecomp/recompiler, tools, CMake | Ne pas éditer les fichiers générés |
| Réseau | runner/src/wifi_net.cpp, runner/src/net, ext/recomp-net | Préserver le protocole et vérifier en multijoueur réel |
| Packaging, mise à jour, CI | scripts/build.py, recomplauncher.json, .github/workflows | Isoler les builds du fork |

Les hooks sont compilés à des frontières d'instructions, identifiées par banque, adresse et mode ARM/Thumb, avec validation SHA-1 de l'image. Le générateur vérifie les cibles et signatures. Les adresses sont nécessaires au reverse engineering, pas un anti-pattern à supprimer mécaniquement. Un hook mal placé peut altérer un registre, une branche ou la mémoire du jeu. Option DQ9_HOOKS=OFF / --no-hooks : référence utile, non preuve automatique de fidélité.

## 3. Inventaire des fonctions DQ9

44 fichiers suivis dans src/hooks (dont en-têtes), 11 733 lignes de .cpp.
- Présentation : screen_layouts, billboard_quads, battle_targets, text_box_size, grotto_draw.
- Caméra et commandes : camera_rotation, camera_zoom, zoom_indoors, analog_movement, mouse_menus, fast_forward.
- Cadence et audio : frame_rate, sound_catchup.
- Interface : options_row, camp_options, profile_page, appearance_edit, language, ja_convert, ja_font.
- Confort et progression : skip_intros, text_instant, quest_limit, recent_commands, gathering_spots, battle_multipliers, quit_to_title, inn_guests.
- Services/réseau : netplay_host, game_chat, canvass_exchange, local_wireless_diag, wfc_downloads, discord_presence.
- Correction technique : heap_leak (chargeur d'arrière-plan).
Inventaire des modules lu ; chaque fonction et toutes les branches d'exécution n'ont pas été auditées.

## 4. Rendu, ergonomie et performances

screen_layouts.cpp contient déjà le mode Over : carte en coin, transparence, commandes et stats de bataille intégrées, adaptations portrait/paysage, exceptions titre/cinématiques/pages plein écran. Le moteur gère la composition 2D/3D et le rendu HD. Le code documentaire décrit plusieurs chemins de rendu, dont OpenGL compute et Plume. L'amélioration de résolution 3D ne crée pas de nouveaux détails de textures ni de modèles. Le choix du renderer et la qualité sur GPU réel restent à mesurer.

frame_rate.cpp : Off = cadence originale 30 images/s ; Fast = interpolation vers 60, avec retard d'une image 3D ; Accurate = demande de rendu réel à 60 en modifiant la boucle VBlank et certains timings, notamment ARM9 et accès cartouche. Risques à vérifier : dialogues, effets lents en bataille, audio, transitions, donjons, temps de jeu, cadence en coop. Ne pas viser 120/240 FPS natifs sans comprendre l'horloge de simulation.

Le stick analogique dispose d'un hook de direction continue ; le runtime SDL gère les contrôles. Souris, clavier et stylet virtuel sont déjà proposés. Vérifier parcours complet à la manette et non uniquement déplacement.

Le runner expose NDS_FRONTEND_LATENCY_TRACE : CSV de temps de boucle, émulation, présentation, files et audio. Ce n'est pas à lui seul une mesure bout-en-bout input-to-photon. Comparer modes Off/Fast/Accurate, frametimes et latence réelle sur une séquence identique.

Sources : game.toml, src/hooks/screen_layouts.cpp, frame_rate.cpp, analog_movement.cpp, framework runner/src/frontend.cpp, frontend_latency.h, docs/graphics-quality.md.

## 5. Sauvegardes et coop

Sauvegarde native EEPROM brute 64 KiB, distincte des save states du moteur. battery_save.cpp écrit un fichier temporaire puis le remplace ; ce mécanisme ne démontre ni protection contre toutes les interruptions ni compatibilité avec toutes les versions. Préserver les .sav et tester sur des copies. Les save states du runner sont soumis à une politique réseau restrictive : pas de capture/restauration de connexions actives. Ne pas tenter de restaurer un état mémoire au milieu d'une session.

Coop : le jeu conserve son Rapportal et les règles de DQ9. LAN UDP, pairs explicites, instances distinctes sur une machine ; netplay sur Internet via salons, STUN direct ou relais. Le framework et recomp-net assurent le transport ; le hook netplay_host décode les informations propres au jeu. Les DLC/WFC locaux sont distincts du transport coop. Vérifier à deux et jusqu'à quatre joueurs : entrée/sortie, combat, transitions, déconnexion/reconnexion et sauvegardes. Les limites originales de progression hôte/invité doivent être établies en jeu avant de proposer une campagne partagée.

Sécurité : l'URL de salon par défaut est ws:// et le client lobby_ws.cpp ne prend pas en charge wss:// dans cette version. Confidentialité et intégrité du signaling non garanties par TLS ; préférer une configuration LAN/VPN privée pour essais, sans exposer de ports publics. Aucun service externe contacté pour valider un salon. Validation du décodage des annonces à approfondir. Ne pas traiter ces observations comme une preuve d'exploitation.

Sources : game.toml, netplay_host.cpp, framework runner/src/battery_save.cpp, net/online_lobby.cpp, net/lobby_ws.cpp, docs/savestate-network-policy.md.

## 6. Build, dépendances et distribution

Le build nécessite Python, CMake, Ninja, clang, SDL3, dépendances récursives et une ROM légitimement détenue. Génération volumineuse (README : environ 1 Go de C). Le serveur audité n'avait que 11 Go libres et les commandes cmake/ninja/clang n'étaient pas trouvées ; pas d'installation ni build lancé. Poste de jeu non accessible durant l'audit.

La CI amont référence un dépôt privé de ROM via ASSETS_REPO/ASSETS_TOKEN ; le fork ne reçoit pas les secrets du projet original. Ne pas importer la ROM, données extraites, sauvegardes, banques générées ni identifiants dans le dépôt. Prévoir build local et une CI sans ROM pour vérifications possibles. Les scripts de packaging et l'updater pointent encore sur l'amont ; un futur build modifié devra être isolé (dossier de données, identifiant/version, politique d'update), pour éviter remplacement ou mélange des sauvegardes. L'updater vérifie un SHA-256 lorsqu'il est fourni ; audit complet de la chaîne de distribution non réalisé.

Licence des sources MIT ; runner lié à melonDS GPL-3.0-or-later, respecter licences, notices et obligations de fourniture du code correspondant si distribution. Aucun binaire distribué dans cette passe.

## 7. Niveau de preuve

- Vérifié : identité des commits, accès au fork, arborescence, manifests, scripts, documentation, lectures ciblées du code.
- Inventorié : 72 fichiers sous runner/tests et 41 sous tests de recomp-net (pas un nombre de tests exécutés). Tests de sauvegarde, routage écran, frontend, GPU, réseau et ordonnanceur repérés. Aucun résultat de test revendiqué.
- Non vérifié : compilation, démarrage du jeu, qualité visuelle, FPS et latence mesurés, intégralité de la progression, stabilité et interopérabilité coop, sécurité complète.
- Pas de décision de gameplay, d'interface ou de direction artistique validée par cet audit.

## 8. Prochaine étape proposée (validation propriétaire)

1. Construire une version de référence reproductible sur le PC de jeu, sans écraser installation ni sauvegardes.
2. Comparer référence originale et fork sans changement ; documenter version, réglages, captures et scènes de référence.
3. Vérifier écran unique, manette, 60 FPS et coop réelle.
4. Discuter des modifications souhaitées, classer confort/présentation/mécaniques ; un chantier ciblé à la fois avec critère de réussite explicite.
5. Conserver un lien avec upstream ; ne créer un fork du framework que si une modification nécessaire l'exige.

Ne pas merger ni développer les modifications de gameplay sur la seule base de ce document. Le propriétaire tranche sur l'expérience de jeu.
