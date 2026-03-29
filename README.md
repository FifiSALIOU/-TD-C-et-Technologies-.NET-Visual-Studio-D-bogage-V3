# Boutique Diayma — Compte rendu de TP (EDI)

Application web **ASP.NET Core MVC** (e‑commerce de démonstration). Ce README regroupe les livrables demandés : description de la solution, exécution, anomalies observées, points d’arrêt, et **question 8** (chemin d’exécution avant l’affichage des produits) avec une **explication claire de la méthode utilisée** et du **résultat obtenu**.

---

## Sommaire

1. [Structure de la solution](#1-structure-de-la-solution)  
2. [Environnement technique](#2-environnement-technique)  
3. [Exécuter l’application](#3-exécuter-lapplication)  
4. [Exploration — deux anomalies signalées](#4-exploration--deux-anomalies-signalées)  
5. [Points d’arrêt (tâche 7)](#5-points-darrêt-tâche-7)  
6. [Question 8 — Travail réalisé et résultat](#6-question-8--travail-réalisé-et-résultat)  
7. [Publication (rappel TP)](#7-publication-rappel-tp)

---

## 1. Structure de la solution

| Élément | Contenu |
|--------|---------|
| **Solution** | `Diayma.sln` |
| **Projet** | Un seul projet : **`Diayma`** (`P2FixAnAppDotNetCode/Diayma.csproj`) |
| **Sources** | Dossier `P2FixAnAppDotNetCode/` (contrôleurs, modèles, vues, `Startup.cs`, etc.) |

---

## 2. Environnement technique

- **Framework cible :** `netcoreapp2.0` (fichier `Diayma.csproj`).  
- **SDK sur la machine :** commande `dotnet --version`.  

Les avertissements du compilateur (framework ancien, vulnérabilités NuGet sur d’anciens paquets) sont **attendus** sur ce sujet pédagogique et n’empêchent pas la compilation locale.

---

## 3. Exécuter l’application

Dans un terminal :

```bash
cd P2FixAnAppDotNetCode
dotnet restore
dotnet build
dotnet run
```

Ouvrir l’URL indiquée (ex. `http://localhost:62929`). La **page d’accueil** = liste des produits (`ProductController` / `Index`).

**Débogage :** après lecture du code, une session **F5** sous **VS Code / Cursor** a été réalisée (configuration de lancement web **Diayma**) pour vérifier la pile d’appels. **Avant** un nouveau build ou **F5**, arrêter toute exécution en cours (**Ctrl+C** ou arrêt du débogage) pour éviter le verrouillage de `Diayma.dll`.

---

## 4. Exploration — deux anomalies signalées

### Bug 1 — Devise / montants

| | |
|--|--|
| **Contexte** | Page liste des produits (accueil). |
| **Attendu** | Cohérence entre le symbole **€** et des prix crédibles en euros. |
| **Observé** | Exemples : clé USB **1 000,00 €**, téléphone **130 000,00 €** — ordre de grandeur peu crédible en euros ; le symbole semble inadapté aux valeurs affichées. |

### Bug 2 — Liste « Langue »

| | |
|--|--|
| **Contexte** | Pied de page, même page. |
| **Attendu** | Le sélecteur reflète la langue réellement affichée si l’UI est déjà localisée. |
| **Observé** | La liste reste sur **« Sélectionnez »** alors que les libellés et boutons sont **en français**. |

---

## 5. Points d’arrêt (tâche 7)

Points d’arrêt placés dans l’éditeur (**sans modifier le code**) aux emplacements suivants :

| Réf. | Fichier | Ligne |
|------|---------|-------|
| a) | `P2FixAnAppDotNetCode/Components/CartSummaryViewComponent.cs` | 12 |
| b) | `P2FixAnAppDotNetCode/Controllers/ProductController.cs` | 15 |
| c) | `P2FixAnAppDotNetCode/Controllers/OrderController.cs` | 17 |
| d) | `P2FixAnAppDotNetCode/Controllers/CartController.cs` | 15 |
| e) | `P2FixAnAppDotNetCode/Startup.cs` | 20 |

---

## 6. Question 8 — Travail réalisé et résultat

### 6.1 Énoncé rappelé (TP)

> *Quels sont les **namespaces**, **classes** et **méthodes** visités avant l’affichage des produits sur l’écran d’accueil du navigateur ? Utiliser les modes « pas à pas détaillé », « pas à pas principal » ou « pas à pas sortant » selon le contexte. Réponses détaillées dans le README.*

### 6.2 Ce qui a été fait concrètement (méthode)

1. **Lecture du code** des fichiers `Program.cs`, `Startup.cs`, `ProductController.cs`, `ProductService.cs`, `ProductRepository.cs`, le layout `_Layout.cshtml` et les composants associés, pour connaître la chaîne logique théorique.  
2. **Débogage avec F5** : lancement de l’application sous le débogueur (VS Code / Cursor), ouverture du site dans le navigateur, **requête GET** sur l’URL d’accueil.  
3. Lorsque l’exécution s’arrête sur un **point d’arrêt** (par exemple constructeur de `ProductController`, ou ligne `GetAllProducts` selon la configuration des points d’arrêt), consultation de la **pile d’appels** (*Call Stack*) pour voir **dans quel ordre** les méthodes ont été appelées.  
4. Utilisation des raccourcis du TP :  
   - **F11** (*pas à pas détaillé*) pour **entrer** dans `GetAllProducts()` et suivre le code métier ;  
   - **F10** (*pas à pas principal*) pour avancer sans entrer dans le code interne du framework lorsque ce n’est pas utile ;  
   - **Maj+F11** (*pas à pas sortant*) pour **revenir** à l’appelant après être descendu dans une méthode.  
5. **Rédaction ci‑dessous** : les tableaux répondent directement à la question (*quels* namespaces / classes / *méthodes*, et *quand* dans le cycle de vie — démarrage, requête, rendu de la page).

**En résumé pour le correcteur :** la question 8 est traitée par **analyse du dépôt** + **exécution contrôlée sous débogueur** ; les tableaux sont le **résultat** attendu par l’énoncé.

### 6.3 Modes de pas à pas (rappel raccourcis VS Code)

| Énoncé TP | Raccourci | Rôle |
|-----------|-----------|------|
| Pas à pas **détaillé** | **F11** | Entrer dans la fonction appelée. |
| Pas à pas **principal** | **F10** | Exécuter la ligne courante sans entrer dans l’appel (souvent pour sauter du code système). |
| Pas à pas **sortant** | **Maj+F11** | Terminer la méthode courante et revenir à l’appelant. |

### 6.4 Résultat : ordre d’exécution (namespaces, classes, méthodes)

#### A) Au premier lancement de l’application

| Ordre | Namespace | Classe | Méthode / élément |
|------|------------|--------|-------------------|
| 1 | `P2FixAnAppDotNetCode` | `Program` | `Main`, puis `BuildWebHost` |
| 2 | `P2FixAnAppDotNetCode` | `Startup` | Constructeur (ligne 20, `Configuration`) |
| 3 | `P2FixAnAppDotNetCode` | `Startup` | `ConfigureServices` |
| 4 | `P2FixAnAppDotNetCode` | `Startup` | `Configure` (dont route par défaut `Product` / `Index`) |

#### B) Lors de l’affichage de la liste des produits (requête vers `/`)

| Ordre | Namespace | Classe | Méthode |
|------|------------|--------|---------|
| 1 | `P2FixAnAppDotNetCode.Controllers` | `ProductController` | Constructeur |
| 2 | `P2FixAnAppDotNetCode.Controllers` | `ProductController` | `Index()` |
| 3 | `P2FixAnAppDotNetCode.Models.Services` | `ProductService` | `GetAllProducts()` |
| 4 | `P2FixAnAppDotNetCode.Models.Repositories` | `ProductRepository` | `GetAllProducts()` |

Puis **`return View(products);`** envoie les données au moteur de vues.

#### C) Pendant le rendu HTML (layout + vue)

| Namespace | Classe | Méthode |
|-----------|--------|---------|
| `P2FixAnAppDotNetCode.Components` | `CartSummaryViewComponent` | `Invoke()` |
| `P2FixAnAppDotNetCode.Components` | `LanguageSelectorViewComponent` | `Invoke(ILanguageService)` |

Le layout affiche d’abord l’en‑tête (panier), puis le corps de la page (`@RenderBody()` = tableau des produits), puis le pied de page (langue).

### 6.5 Synthèse en une phrase

**Avant que les produits apparaissent complètement à l’écran**, le programme passe par **`Program` → `Startup` → routage MVC vers `ProductController.Index` → `ProductService` / `ProductRepository` pour charger la liste → puis génération de la page Razor** (layout + composants + vue liste).

---

## 7. Publication (rappel TP)

```bash
cd P2FixAnAppDotNetCode
dotnet publish -c Release -r win-x64 --self-contained true -o ./publish
```

Compresser le dossier `publish` et fournir le lien de partage demandé (Drive / OneDrive), en plus du lien **GitHub** sur Classroom.

---

*README à jour pour la correction du TP — projet `BoutiqueDiayma2025`.*
