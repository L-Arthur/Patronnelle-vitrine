# Patronnelle

Logiciel de **patronage 2D** et de **gestion de stock** pour un atelier de maroquinerie.
Il est **utilisé au quotidien** par une artisane pour dessiner ses patrons, les imprimer à l'échelle et suivre ses matières.

> **Code source privé.** Cette page présente le projet. Le code peut être montré sur demande, par exemple en entretien ou lors d'une revue technique.

![Une pièce avec sa marge de couture, ses points de piqûre et le calcul des surfaces](captures/patron.png)

## Ce que fait l'application

- **Dessin à l'échelle** : lignes, rectangles, cercles, courbes de Bézier, miroir, trous, avec accrochage aux points.
- **Pièces** : marge de couture, ligne et points de piqûre, sens de la matière, surface nette et surface de coupe.
- **Assemblage** : couture de deux côtés avec le même nombre de trous.
- **Prototype 3D** pour voir le patron en volume avant de couper.
- **Export PDF à l'échelle 1:1** pour l'impression, et **export DXF**.
- **Stock** des matières, avec le coût et la consommation de chaque projet.
- **Livre des recettes** de micro-entreprise, avec les taux et les échéances de l'année.
- **Installateur Windows**, sans droits d'administrateur (macOS en préparation).

## Technique

- **.NET 10**, C#, **Avalonia** (interface multiplateforme), MVVM
- **Architecture en couches** par module : géométrie (Core), édition et accrochage (Cao), Stock, Gestion, Export, interface (App)
- **EF Core** et SQLite, avec sauvegardes automatiques de la base
- **Plus de 1 300 tests automatisés** (xUnit), répartis dans 6 projets de tests
- Développé avec des **agents IA**

## Auteur

Arthur Lepley, Ingénieur Études & Développement C# / .NET : [github.com/L-Arthur](https://github.com/L-Arthur)
