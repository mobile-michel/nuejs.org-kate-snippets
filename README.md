# Les Snippets dans Kate - Guide Complet

11 février 2026 - Kate v25.12.1 - "Fragments" en français

Documentation en anglais: [https://docs.kde.org/stable_kf6/en/kate/kate/kate-application-plugin-snippets.html](https://docs.kde.org/stable_kf6/en/kate/kate/kate-application-plugin-snippets.html)

Installation des fichiers *.xml dans ~/.local/share/ktexteditor_snippets/data/.

## Introduction

Le plugin **Snippets** de Kate est un outil qui vous permet de gagner du temps en ajoutant la prise en charge des « snippets » (morceaux de code source, code machine ou texte réutilisables). Ce plugin supporte la complétion de code et JavaScript pour des fonctionnalités avancées.

**Auteur original** : Joseph Wenninger

---

## Vue d'ensemble

Les snippets sont des modèles de texte prédéfinis qui peuvent :
- Contenir des champs éditables
- Inclure des variables dynamiques
- Exécuter du code JavaScript
- Naviguer automatiquement entre les champs avec la touche Tab

---

## Utilisation des Snippets

### Insérer un snippet

#### Méthode 1 : Depuis le panneau des snippets
1. Cliquer sur l'icône `Page+` dans le bandeau à droite
2. Le panneau des snippets affiche tous les snippets disponibles pour le type de fichier actuel
3. Double-cliquez sur un snippet pour l'insérer dans le document

#### Méthode 2 : Via la complétion de code (recommandé)
1. Appuyez sur `Ctrl+Space` pour ouvrir la fenêtre de complétion
2. Commencez à taper le nom du snippet (avant ou après avoir appuyé sur la touche)
3. Sélectionnez le snippet souhaité dans la liste
4. Le snippet s'insère automatiquement avec indentation correcte

### Navigation dans les champs

Une fois qu'un snippet est inséré :
1. Si le snippet contient des variables (autres que `${cursor}`), le curseur se place automatiquement sur la première occurrence
2. Modifiez le contenu du champ
3. Appuyez sur `Tab` pour passer au champ suivant
4. Appuyez sur `Shift+Tab` pour revenir au champ précédent

---

## Création de Snippets

### Accéder à la configuration

1. **Menu** → `Configuration` → `Configurer Kate`
2. Sélectionnez l'onglet **Modules externes** (Plugins en anglais)
3. Recherchez et activez le module **Scripts et fragments de code** (Snippets en anglais)

### Structure d'un snippet

Un snippet est composé de trois éléments principaux :

#### 1. Nom (Name)
Le nom du snippet qui apparaît dans les listes de complétion et le panneau des snippets.

#### 2. Raccourci (Shortcut)
Un raccourci clavier personnalisé pour insérer le snippet rapidement. Les raccourcis personnalisés fonctionnent correctement dans les versions récentes de Kate.

#### 3. Contenu du snippet (Snippet Content)
Le texte qui sera inséré dans le document. Peut contenir des variables et des expressions JavaScript.

---

## Variables et Expressions dans les Snippets

### Types de variables

#### `${field_name}` - Champs éditables simples
```
<div>${content}</div>
```
Crée un champ éditable. Vous pouvez naviguer entre les occurrences identiques avec Tab.

#### `${field_name=default}` - Champs avec valeur par défaut
```
<input type="${type=text}">
```
Spécifie une valeur par défaut qui peut être n'importe quelle expression JavaScript.

#### `${field_name=text}` - Valeur par défaut fixe
```
<div class="${className=container}">
```
Insère une chaîne de caractères fixe comme valeur par défaut.

#### `${func(field1, field2)}` - Appels de fonction
```
${upper(name)}
```
Évalue une fonction JavaScript sur chaque modification et contient son résultat.

#### `${cursor}` - Position finale du curseur
```
<button>${text}</button>${cursor}
```
Marque la position finale du curseur après que tous les champs aient été remplis.

### Exemple : Header Guard en C++

Pour créer un snippet générant une protection de header automatique :

**Nom** : `HeaderGuard`
**Type de fichier** : `C++`

**Contenu** :
```
#ifndef ${headerguard}
#define ${headerguard}

${cursor}

#endif
```

**Avec script** (pour générer automatiquement le nom) :
```javascript
function headerguard() {
  var name = document.fileName().split('/').pop();
  return name.toUpperCase().replace(/\./g, '_');
}
```

---

## Dépôts de Snippets (Repositories)

### Créer un dépôt

Un dépôt est un conteneur pour grouper vos snippets :

1. Ouvrir la configuration des snippets
2. Créer un nouveau dépôt
3. Spécifier :
   - **Nom** : Identifiant du dépôt
   - **Types de fichier** : Pour quels types appliquer (HTML, CSS, JavaScript, C++, etc.)
   - **Auteur** : Votre nom
   - **Licence** : La licence utilisée (BSD, GPL, etc.)

### Emplacements des dépôts

**Dépôts personnels** (prioritaires) :
```
~/.local/share/ktexteditor/snippets/
```

**Dépôts système** :
```
/usr/share/katepart/snippets/
```

---

## Fonctionnalités Avancées

### Scripts JavaScript

Les snippets supportent du code JavaScript complet pour des transformations dynamiques.

#### Exemple : Convertir le nom de fichier en majuscules
```javascript
function filename_upper() {
  var basename = document.fileName().split('/').pop();
  return basename.split('.')[0].toUpperCase();
}
```

#### Variables disponibles dans les scripts

Les fonctions JavaScript ont accès à :
- `document.fileName()` - Nom du fichier actuel
- `document.url()` - URL du fichier
- `document.encoding()` - Encodage du document
- `view.selectedText()` - Texte actuellement sélectionné
- `document.text()` - Contenu complet du document

### Mirroring de champs

Quand vous utilisez le même nom plusieurs fois, les champs se synchronisent automatiquement :

```
<div class="${className}">
  <p class="${className}"></p>
</div>
```

Modifier le premier `${className}` met à jour automatiquement le deuxième.

---

## Undo/Redo

Les versions récentes de Kate offrent un support complet pour l'annulation des modifications dans les snippets. Contrairement aux versions antérieures, vous pouvez maintenant annuler l'ensemble des modifications d'un snippet en une seule opération.

---

## Test des Snippets

### Bouton "Test snippet"

La boîte de dialogue d'édition des snippets inclut un bouton **"Test snippet"** qui vous permet :
- De tester votre snippet immédiatement
- De vérifier que les variables et fonctions fonctionnent correctement
- De déboguer avant de sauvegarder

### Aide en ligne rapide

Un bouton **"More"** dans la boîte de dialogue d'édition affiche une aide contextuelle introduisant les fonctionnalités principales du langage de snippet.

---

## Interface Simplifiée

Récemment, l'interface utilisateur a été simplifiée :
- Suppression des options inutiles
- Ajout d'une aide rapide en ligne pour les débutants
- Amélioration de la clarté générale

---

## Configuration avancée

### Via fichiers de configuration

Les snippets sont stockés au format XML. Pour les utilisateurs avancés :

**Format des fichiers** :
```xml
<snippets name="MesSnippets" filetype="html" authors="Votre Nom" license="BSD">
  <!-- Snippets définition -->
</snippets>
```

### Variable d'environnement

Les scripts peuvent accéder à des informations contextuelles :
- Les fonctions sont exécutées dans une portée contenant tous les champs éditables comme variables locales
- Exemple : un snippet contenant `${field}` crée une variable `field` accessible dans les scripts
- Utiliser la syntaxe `${func(field)}` ou `${field2=func(field)}`

---

## Conseils et bonnes pratiques

1. **Nommage** : Utilisez des noms simples et mémorables
2. **Organisation** : Créez des dépôts séparés par type de langage
3. **Documentation** : Incluez des noms explicites pour vos champs
4. **Valeurs par défaut** : Fournissez toujours une valeur par défaut utile
5. **Tab avant espace** : Généralement plus rapide que la complétion
6. **Tester régulièrement** : Utilisez le bouton "Test snippet" avant de valider

---

## Intégration avec l'API KTextEditor

Pour les développeurs utilisant KTextEditor dans leurs applications :

```cpp
bool insertTemplate(const KTextEditor::Cursor& insertPosition, 
                    const QString& templateString, 
                    const QString& script = QString());
```

Cette fonction permet d'insérer des modèles (snippets) par programmation.

---

## Ressources supplémentaires

- **Documentation KDE** : https://docs.kde.org/
- **Blog KDE sur les Snippets** : Recherchez « Snippets in Kate » sur le blog officiel
- **API Scripting Kate** : Consultez la documentation officielle pour l'API JavaScript complète
- **GitHub Kate** : https://github.com/KDE/kate pour le code source

---

## Historique et évolution

- **KDE 4.4** : Introduction du plugin Snippets par Joseph Wenninger
- **KDE 4.5+** : Améliorations et nouvelles fonctionnalités
- **Kate 5** : Portage complet et nettoyage du code
- **Kate moderne** : Interface simplifiée avec aide en ligne et test de snippets intégré

---

*Document créé à partir de la documentation officielle KDE sur les snippets de Kate (kate-application-plugin-snippets.html)*
