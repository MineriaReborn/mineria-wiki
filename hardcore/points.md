# 🏆 Points et classement

> Tout se compte en kills : 1 kill vaut 10 points.

## ⚡ En bref

- Kill : **+10**. Mort : **−10**, quelle que soit la cause.
- Pendant la **Purge** (19 h à 22 h), kills, morts et primes comptent **double**.
- Le score d'une alliance est la somme des points de ses membres, multipliée par un **coefficient de taille**.
- Classement en direct : `/classement` et [mineria.fr/cup](https://mineria.fr/cup).

***

## Le barème

| Source | Points |
| --- | --- |
| Kill | +10 |
| Mort | −10 |
| Tuer un joueur qui a une [prime](traque.md) | +10 en plus du kill |
| Survie | +1 toutes les 20 minutes de jeu actif, 10 par jour au maximum |
| [Capture du drapeau](evenements.md) | +2 par minute passée à porter le drapeau |
| [Météorite](evenements.md) | +2 par minerai d'Aria extrait |
| [TeamFight](evenements.md) | +1 toutes les 5 minutes de présence active, +100 au meilleur tueur |
| Coffre au trésor | Aucun point, seulement du butin |

Pendant la Purge et dans l'arène du TeamFight, un kill vaut 20, une mort −20 et une prime 20. La survie et les autres événements ne sont pas doublés.

Les points de survie ne tombent pas si tu es AFK ou dans la zone du spawn. `/survie` affiche le temps avant ton prochain point.

## Les règles à connaître

- **Kill volé par la lave** : si un ennemi t'a frappé dans les 20 dernières secondes, c'est lui qui obtient le kill, même si tu meurs d'une chute ou dans la lave.
- **Victime en négatif** : tuer un joueur dont le score est sous zéro ne rapporte rien.
- **Ancien coéquipier** : tuer un joueur qui a fait partie de ton alliance ne rapporte rien.
- **Plancher** : personne ne descend sous −100 points.
- **Protection** : pendant les 10 minutes qui suivent une réapparition, une mort ne compte ni pour toi ni pour ton tueur. Détails dans [Mort et combat](combat.md).
- **Vie** : si tu reviens avec une Vie, tu ne perds que la moitié des points de cette mort.

## Le classement des alliances

Chaque membre au-delà de 5 retire 5 % au score de l'alliance.

| Membres | Coefficient |
| --- | --- |
| 5 ou moins | 100 % |
| 6 | 95 % |
| 7 | 90 % |
| 8 | 85 % |

Le calcul s'affiche tel quel dans le classement :

`Alpha · 8 membres · 2 081 x 85 % = 1 769`

Le coefficient suit le **plus grand nombre de membres** que l'alliance a eu. Exclure quelqu'un à la fin ne le fait pas remonter.

Un joueur qui quitte son alliance lui laisse les points qu'il a gagnés ou perdus chez elle.

### En cas d'égalité

1. L'alliance qui a le plus de kills.
2. Puis celle qui a le moins de morts.
3. Puis celle qui a atteint le score en premier.

### Joueurs sans alliance

Tu apparais dans le classement des joueurs, pas dans celui des alliances. Seul le classement des alliances donne droit au cash prize.

### Récompense

Les trois premières alliances se partagent **500 €**, versés à leur chef. Le staff valide le classement final avant la remise. Une alliance qui s'arrange avec une autre pour s'échanger des kills peut être disqualifiée.

***

## ⌨️ Commandes

| Commande | Effet | Accès |
| --- | --- | --- |
| `/classement` | Classement des alliances, avec le calcul de chaque score | Tous |
| `/classement joueurs` | Classement individuel, avec les points par source | Tous |
| `/classement alliance <nom>` | Détail d'une alliance et points de ses membres | Tous |
| `/stats [joueur]` | Points, rang, sources de points, prime et protection | Tous |
| `/survie` | Temps avant ton prochain point de survie | Tous |
