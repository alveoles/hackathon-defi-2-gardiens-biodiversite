# Défi 2 — Les gardiens de la biodiversité

> Hackathon Alvéoles × Epitech — mercredi 2 décembre, TechSud (Saint-Pierre)

## Le défi

Développer un outil de **reconnaissance photo** d'une sélection de **4 à 5 plantes endémiques de La Réunion**.

## Objectif

Prendre une photo d'une plante et savoir s'il s'agit de l'une des espèces endémiques sélectionnées, et laquelle.

## Livrable attendu

- Un modèle de reconnaissance qui fonctionne
- Une démo live : photo → espèce identifiée
- Un README qui explique comment lancer le projet

## Ressources

- **Les 4 plantes** : bois de maman, mafatambwa, bois d'osto, bois de Judas.
- `maquettes/` : les 10 écrans de l'app (version du 1er décembre).
- `ressources/contenu/plantes.json` : les données des 4 plantes, à brancher directement dans l'app.
- `ressources/contenu/contenu-4-plantes.md` : le même contenu en lecture, avec les règles.
- `ressources/photos/<plante>/` : les photos de chaque plante.
- `ressources/photos/cles/` : une photo par clé d'identification.
- Les vidéos de Raymond Lucas (clés d'identification et origine du nom de chaque plante) sont à télécharger via le lien SwissTransfer envoyé par Jonathan.

**La fiche d'une plante a deux onglets**
1. **Clés d'identification** (ouvert par défaut) : la vidéo des clés de Raymond, la silhouette de la plante, puis ses clés en cartes numérotées. Quand on touche une clé, sa photo s'ouvre (`reconnaitre.cles[].photo`).
2. **Origine du nom** : la vidéo où Raymond raconte l'origine du nom, puis le récit en texte et son crédit.

**Règles de contenu**
- Pas de nom scientifique dans l'app.
- Pas d'onglet Usage dans l'app. Les récits de Raymond restent tels quels.
- Crédit sous chaque récit : « Raymond Lucas · entretien Lign7 Studio ».
- Une valeur `null` dans le JSON = à vérifier : afficher un texte provisoire, ne rien inventer.

🚧 Encore en préparation : starter code.

## Démarrer

1. Cliquer sur **Use this template** pour créer le repo de votre équipe
2. Travailler en branches + Pull Requests, rien en direct sur `main`
