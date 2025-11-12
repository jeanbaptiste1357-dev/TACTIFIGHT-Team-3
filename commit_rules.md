# 🧭 Règles de Commit GitHub

## 1. Faire des commits petits et ciblés
- Chaque commit doit faire **une seule chose** (ex. corriger un bug, ajouter une fonctionnalité, mettre à jour la documentation).
- Évitez de mélanger des changements sans rapport dans un même commit.

## 2. Rédiger des messages de commit clairs
Utilisez ce format :
```
<type>: <résumé court>

[description plus longue facultative]
```

### Exemples
```
feat: ajouter l’API de connexion utilisateur
fix: corriger une faute de frappe dans le titre de la page d’accueil
docs: mettre à jour le README avec les étapes d’installation
refactor: simplifier la logique de connexion à la base de données
test: ajouter des tests unitaires pour le service utilisateur
```

### Types courants
- **feat** — nouvelle fonctionnalité  
- **fix** — correction de bug  
- **docs** — modifications de documentation uniquement  
- **style** — mise en forme, aucun changement de code  
- **refactor** — changement de code sans correction ni nouvelle fonctionnalité  
- **test** — ajout ou correction de tests  
- **chore** — tâches de maintenance, CI, scripts de build, etc.

## 3. Utiliser la forme impérative
- ✅ « ajouter la validation de connexion »  
- ❌ « ajouté la validation de connexion »

## 4. Garder la première ligne courte
- Limitez à **50 caractères ou moins**.  
- Ajoutez des détails dans le corps du message si nécessaire (avec un retour à la ligne à 72 caractères).

## 5. Référencer les tickets ou issues
Quand c’est pertinent, mentionnez le numéro du ticket :
```
fix: gérer les valeurs nulles dans l’API (#42)
```

## 6. Pas de code cassé
- Ne commitez que du code fonctionnel et compilable (sauf sur une branche WIP).

## 7. Relire avant de pousser
- Vérifiez avec `git diff` avant de commiter.
- Utilisez `git commit --amend` pour corriger votre dernier commit si nécessaire.

