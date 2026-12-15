# Projet Wireframe : Page d'accueil

Reproduction d'une maquette avec HTML et Tailwind CSS, réalisée à 4 avec Git et GitHub.

## Lancer le projet

Ouvre `index.html` dans ton navigateur. Une connexion Internet est nécessaire pour charger Tailwind.

## Outils

- HTML pour la structure
- Tailwind CSS (via CDN) pour tout le style : aucun fichier CSS à écrire
- Le script Tailwind est déjà dans le `<head>` de `index.html`, ne le supprime pas

## Répartition du travail

Le fichier `index.html` contient 4 sections. Chacun écrit uniquement sa section.

| Zone | Contenu de la maquette | Section HTML | Propriétaire |
|---|---|---|---|
| A | 2 blocs côte à côte + 1 bandeau pleine largeur (angles droits) | `<section id="haut">` | *Babacar Seck* |
| B | Grille de 6 cartes arrondies (3 colonnes x 2 lignes) | `<section id="cartes">` | *Fallou Niang* |
| C | 1 grand bloc pleine largeur + 4 cercles alignés | `<section id="visuel">` | *Pape Madieng Niang* |
| D | 2 blocs arrondis, 1 bloc large + 2 cercles, 2 cercles + 1 bloc large | `<section id="bas">` | *Fatou Sy Diop* |
| Global | Squelette de la page, `<head>`, Tailwind | `index.html` | *Babacar Seck* |

Chef de projet : squelette, `<head>`, relecture et fusion des Pull Requests.

## Consignes de design

- Les formes sont celles de la maquette.
- Zone A : angles droits, donc pas de classe `rounded-*`.
- Zones B et D : coins arrondis avec `rounded-xl`.
- Cercles : `rounded-full` sur un bloc carré (`w-24 h-24` par exemple).
- Bordures blanches fines : `border-2 border-white`.

### Les couleurs

- Bacground : `#BF7272`
- Border : `#FFF`

## Git : comment on travaille

**Branches**

- `main` : version finale, protégée.
- `develop` : intégration, protégée. On passe par une Pull Request.
- Chacun crée sa branche à partir de `develop`.

**Procédé pour chacun**

```
git switch develop
git pull origin develop
git switch -c [nom-de-ta-branche]
# ... travail dans ta section ...
git add index.html
git commit -m "feat: ajoute la zone [nom]"
git push -u origin [nom-de-ta-branche]
```

Puis une Pull Request vers `develop`. Le chef de projet relit et fusionne.

**Règles**

- Toujours faire `git pull origin develop` avant de commencer.
- Tout le monde touche `index.html`, donc chacun ne modifie que sa section.
- Commits au format `feat:`.
- Une Pull Request = une zone, petite et fréquente.
- Aucun push direct sur `main` ou `develop`.

## Ordre de travail

1. **Babacar Seck** pousse le squelette : `index.html` avec les 4 sections vides et le script Tailwind.
2. Chacun récupère `develop` et crée sa branche à partir de `develop`.
3. Chacun code sa zone en parallèle.
4. Les Pull Requests sont fusionnées dans `develop`.

## Auteurs

- `Babacar Seck`
- `Fallou Niang`
- `Pape Madieng Niang`
- `Fatou Sy Diop`