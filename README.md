# Métro Paris — version petit PC

Version autonome et allégée du [simulateur Métro Paris](https://metro-paris-simulator.openai.chatgpt.site/?play), récupérée depuis son code JavaScript et ses ressources publiques.

## Lancer le jeu

Aucune compilation n’est nécessaire. Depuis ce dossier :

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Ouvrir [http://127.0.0.1:8000/?play&quality=eco](http://127.0.0.1:8000/?play&quality=eco).

Le dossier peut aussi être déployé sur GitHub Pages ou dans tout serveur HTTP statique.

## Modes graphiques

- `eco` : mode recommandé pour les petits PC. Il est choisi automatiquement sur les configurations détectées comme modestes.
- `high` : qualité standard.
- `ultra` : qualité maximale.

Forcer un mode avec l’URL :

```text
?play&quality=eco
?play&quality=high
?play&quality=ultra
```

Le sélecteur **Graphics** du jeu permet aussi de changer de mode. Le changement recharge la page pour reconstruire les ressources correctement.

## Optimisations du mode `eco`

- détection plus large des PC modestes : moins de 8 cœurs ou 4 Go de mémoire détectés ;
- résolution native limitée à 1× le pixel ratio de l’écran, avec ajustement automatique si le PC est trop lent (plancher 0,5×) ;
- cadence de rendu plafonnée à 24 images/seconde, y compris pendant la conduite ;
- HUD et paramètres audio limités à cette cadence en mode éco ;
- distance de caméra réduite à 300 m ;
- trois tronçons de décor chargés autour du train au lieu de cinq ;
- ombres, post-traitements et antialiasing désactivés ;
- ville 3D et modèles décoratifs Museum/Nursery non chargés ;
- textures normal et roughness remplacées par des textures uniformes de 1×1 pixel.

Les modes `high` et `ultra` conservent les ressources d’origine.

## Structure

- `index.html` : page d’entrée ;
- `assets/` : code JavaScript, styles et polices ;
- `data/` : réseau, horaires et données géographiques ;
- `art/` : textures, modèles et environnements ;
- `audio/` : sons et attributions ;
- `cinema/` : bande-annonce et illustrations de la page d’accueil.

## Sources et mentions

Jeu original : [Métro Paris — Paris Métro Simulator](https://metro-paris-simulator.openai.chatgpt.site/?play).

Les données de transport proviennent d’Île-de-France Mobilités, les données géographiques d’OpenStreetMap et les sons sont documentés dans [`audio/sources.json`](audio/sources.json). Les environnements et textures utilisent des ressources de Poly Haven. Voir les mentions incluses dans le jeu pour le détail des licences et des crédits.

Projet non officiel, sans affiliation avec la RATP ou Île-de-France Mobilités.
