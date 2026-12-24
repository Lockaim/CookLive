# Mode cuisine
 
Application web de recettes pas à pas, à utiliser en cuisinant. Un seul fichier HTML, sans dépendance.
 
## Fonctions
 
- Portions ajustables et liste de mise en place à cocher
- Une étape par écran : boutons, flèches du clavier ou swipe
- Minuteurs créés à partir des durées écrites dans les étapes
- Thème clair ou sombre, écran maintenu allumé si le navigateur le permet
- Import de recettes en JSON, enregistrées dans le navigateur et synchronisables par gist
 
## Synchroniser entre appareils
 
1. Sur GitHub, ouvrez **Settings → Developer settings → Personal access tokens** et créez un jeton avec la seule permission **Gists** (lecture et écriture).
2. Dans l’application, ouvrez « Synchroniser mes appareils », collez le jeton, puis « Synchroniser ».
3. Faites de même sur les autres appareils, avec le même jeton.
 
Les recettes sont enregistrées dans un gist secret, `mode-cuisine.json`. Un gist secret n’est pas privé : toute personne qui a son adresse peut le lire. Ne commitez jamais le jeton.
 
## Importer une recette avec Gemini
 
1. Copiez le prompt ci-dessous dans Gemini et ajoutez votre recette à la fin (texte, photo ou capture).
2. Copiez le JSON obtenu.
3. Dans l’application, ouvrez « Importer une recette (JSON) », collez, puis « Enregistrer la recette ».
4. Comparez les quantités, les températures et les temps avec la recette d’origine.
 
### Prompt
 
```text
Convertis la recette fournie à la fin de ce message en JSON.
 
Réponds uniquement avec le JSON : aucune phrase avant ou après, aucune balise Markdown.
 
Format exact (les valeurs ci-dessous sont un exemple) :
{
  "titre": "Crêpes",
  "preparation": 10,
  "cuisson": 20,
  "portions": 4,
  "ingredients": [
    { "nom": "Farine", "q": 250, "u": "g" },
    { "nom": "Œufs", "q": 4, "u": "" }
  ],
  "etapes": [
    { "texte": "Mélangez la farine et les œufs.", "ingredients": ["Farine", "Œufs"] },
    { "texte": "Laissez reposer la pâte 30 min.", "ingredients": [] }
  ]
}
 
Règles :
- "preparation" et "cuisson" sont des nombres entiers de minutes.
- "portions" est un nombre supérieur ou égal à 1.
- "q" est toujours un nombre (0.5 et non "1/2"). "u" est l'unité, ou "" pour les éléments comptés.
- Pour un ingrédient « au goût » sans quantité, mets "q": 1 et "u": "pincée".
- Chaque nom d'ingrédient est unique. Si un ingrédient sert plusieurs fois, liste-le une fois avec la quantité totale.
- Les noms dans "etapes[].ingredients" sont copiés à l'identique depuis "ingredients".
- Quand la quantité n'est utilisée qu'en partie à une étape, précise la part dans "texte".
- Une action principale par étape, en phrases courtes à l'impératif.
- Écris chaque durée avec un seul nombre et son unité : "90 min" et non "1 h 30", "10 min" et non "8 à 10 min". Indique le repère de cuisson dans le texte.
- Conserve les températures et les temps de cuisson de la recette. Si "portions", "preparation" ou "cuisson" manquent, estime-les.
- N'ajoute aucun ingrédient absent de la recette.
- Traduis en français si nécessaire.
 
Recette :
```
 
## Lancer en local
 
```bash
python3 -m http.server 8000
```
 
Puis ouvrez `http://localhost:8000`.
 
