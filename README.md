# Rocket Baguette — site concept

> **Ceci est un site concept, non officiel.**
> Il s'agit d'une proposition de refonte du site de [Rocket Baguette](https://rocketbaguette.com), réalisée de ma propre initiative. Elle n'est ni commandée, ni validée, ni affiliée à Rocket Baguette.

## Le projet

Rocket Baguette est la web TV française de l'esport Rocket League qui organise et diffuse des compétitions, partage les actualités et propose du contenu autour de la scène. Ce concept imagine une page d'accueil centrée sur les évènements en cours.

La page d'accueil comprend :
- le lecteur Twitch en direct
- l'évènement en cours (programme, matchs à venir et bracket)
- les pick'ems du crew
- les actualités et le flux X
- les compétitions organisées par Rocket Baguette
- la présentation du crew
- les awards, la boutique et les décals
- les réseaux

Le contenu reproduit la situation réelle du RLCS Club Kick-Off (du 9 au 13 décembre 2026) telle qu'elle était le vendredi 11 décembre 2026 à 15h30, en plein troisième jour de compétition. Les dates sont figées à ce jour-là : la page montre toujours ce moment précis, quel que soit le jour de la visite. Le lecteur, lui, affiche la vraie chaîne Twitch de Rocket Baguette.

À l'ouverture, une pop-up d'accueil résume ce contexte pour Rocket Baguette.

Seule la page d'accueil est réalisée pour l'instant, les autres pages restent à concevoir. Les liens sont neutralisés sauf ceux renvoyant vers la boutique et le circuit RBRS qui s'ouvrent sur le site externe correspondant.

## Crédits

- Design et développement : vozaft
- Le nom, le logo, les photos du crew et les liens vers les réseaux appartiennent à Rocket Baguette et ne sont utilisés ici qu'à titre de démonstration.
- Les équipes, résultats et horaires du bracket sont ceux du RLCS Club Kick-Off au 11 décembre 2026, à titre d'illustration.
- Les posts X affichés sont de vrais posts de Rocket Baguette du 11 décembre 2026, leurs chiffres d'interactions sont ajustés à l'heure de la démo.

## Structure

```
index.html      Page d'accueil
404.html        Page d'erreur
css/style.css   Styles compilés (ne pas modifier à la main)
scss/           Sources SCSS
img/            Logo, visuels des posts X et photos du crew
```

Compilation des styles :

```
sass scss/style.scss css/style.css
```
