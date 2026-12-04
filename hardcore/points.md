# 🏆 Points et classement

> Tout se compte en kills : 1 kill vaut 10 points.

## ⚡ En bref

- Kill : **+10**. Mort : **−10**, quelle que soit la cause.
- Pendant la **Purge** (19 h à 22 h), kills, morts et primes comptent **double**.
- Le score d'une alliance est la somme des points que ses membres ont marqués chez elle, multipliée par un **coefficient de taille**.
- Classement en direct : `/classement` ouvre l'écran du classement en jeu. Il est aussi sur [mineria.fr/cup](https://mineria.fr/cup).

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
| [TeamFight](evenements.md) | +1 par tranche de 5 minutes où tu te bats dans l'arène, +100 au meilleur tueur |
| Coffre au trésor | Aucun point, seulement du butin |

Pendant la Purge et dans l'arène du TeamFight, un kill vaut 20, une mort −20 et une prime 20. La survie et les autres événements ne sont pas doublés.

Les points de survie ne tombent pas si tu es AFK ou dans la zone du spawn. `/survie` affiche le temps avant ton prochain point.

{% hint style="info" %}
Être actif, c'est jouer pour de bon : te déplacer en regardant autour de toi, miner, construire, te battre. Écrire dans le chat, taper des commandes ou te laisser porter par une monture ou un wagonnet ne suffit pas.
{% endhint %}

## Les règles à connaître

- **Kill volé par la lave** : si un ennemi t'a frappé dans les 20 dernières secondes, c'est lui qui obtient le kill, même si tu meurs d'une chute ou dans la lave.
- **Victime en négatif** : tuer un joueur dont le score est sous zéro ne rapporte rien.
- **Ancien coéquipier** : tuer un joueur qui a fait partie de ton alliance ne rapporte rien.
- **Multi-compte** : tuer un compte qui joue depuis ta machine ne rapporte rien, et enchaîner les comptes d'une même personne non plus.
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

Le calcul s'affiche sur chaque ligne du classement : `2 081 × 85 %`, puis le score, ici 1 769.

Le coefficient suit le **plus grand nombre de membres** que l'alliance a eu. Exclure quelqu'un à la fin ne le fait pas remonter.

Un joueur qui quitte son alliance lui laisse les points qu'il a gagnés ou perdus chez elle. Les points marqués avant de la rejoindre ne comptent pas pour elle.

### En cas d'égalité

1. L'alliance qui a le plus de kills.
2. Puis celle qui a le moins de morts.
3. Puis celle qui a atteint le score en premier.

### Joueurs sans alliance

Tu apparais dans le classement des joueurs, pas dans celui des alliances. Tu y entres dès ton premier point gagné ou perdu. Seul le classement des alliances donne droit au cash prize.

### Récompense

Les trois premières alliances se partagent **500 €**, versés à leur chef. Le staff valide le classement final avant la remise. Une alliance qui s'arrange avec une autre pour s'échanger des kills peut être disqualifiée : elle sort alors du classement.

***

## Le classement en jeu

`/classement` ouvre l'écran du classement. Tu le trouves aussi dans le menu **Échap** (touche **L**).

- Deux onglets : **Alliances** et **Joueurs**. Le podium en tête, puis 8 lignes par page.
- Ta ligne reste affichée en bas, même si tu es loin dans le classement.
- La **recherche** trouve un joueur ou une alliance par son nom.
- Clique sur une ligne pour voir son aperçu, puis ouvre la **fiche de l'alliance** ou les **stats complètes** du joueur.
- Passe la souris sur un **?** pour lire la règle.

Devant chaque pseudo, le classement, la fiche et les stats affichent le [grade](../general/grades.md) du joueur.

## La fiche d'une alliance

`/f info` ouvre la fiche de ton alliance, `/f info <alliance>` celle d'une autre. Tu y vois son rang, son score et son calcul, ses points par source, et cinq chiffres :

| Chiffre | Ce qu'il montre |
| --- | --- |
| Membres | L'effectif, le maximum atteint et le nombre de membres en ligne |
| Kills | Les kills de l'alliance |
| Morts | Les morts de l'alliance |
| Power | Le power sur son maximum. La mention **Raidable** apparaît à 0 |
| Territoires | Les chunks posés sur la limite |

La liste des membres indique qui est en ligne, le chef et les points que chacun a marqués pour l'alliance. Clique sur un membre pour voir ses stats.

Une alliance qui n'est pas classée porte la mention **Hors classement**. La fiche d'un joueur seul n'est visible que par lui.

## Tes stats

`/stats` ouvre tes stats, `/stats <joueur>` celles d'un autre joueur. Le menu **Échap** y mène aussi (touche **S**), et tu peux chercher un autre joueur depuis l'écran.

Tu y vois tes points, ton rang, ta [prime](traque.md) et ta [protection](combat.md) en cours, tes points par source, tes kills, tes morts et ton alliance.

Les kills affichés sont ceux qui ont rapporté des points. Les morts sous protection ne sont pas comptées.

L'écran se met à jour tout seul. Quand la Cup est terminée, le classement est figé.

***

## ⌨️ Commandes

| Commande | Effet | Accès |
| --- | --- | --- |
| `/classement` | Ouvre le classement des alliances | Tous |
| `/classement alliances [page]` | Classement des alliances, à la page voulue | Tous |
| `/classement joueurs [page]` | Classement des joueurs, avec les points par source | Tous |
| `/classement alliance <nom>` | Fiche d'une alliance : score, sources de points et membres | Tous |
| `/f info [alliance]` | Fiche de ton alliance, ou de celle indiquée | Tous |
| `/stats [joueur]` | Ouvre tes stats ou celles d'un joueur : points, rang, sources de points, prime et protection | Tous |
| `/survie` | Temps avant ton prochain point de survie | Tous |
