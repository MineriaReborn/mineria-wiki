# ⌨️ Commandes de la Cup

> Les commandes propres à la Cup, celles qui sont bloquées en combat et celles qui n'existent pas ici.

## ⚡ En bref

- Les commandes d'alliance commencent par `/f`.
- En combat, les téléportations et les commandes de confort sont bloquées.
- `/home`, `/spawn`, `/back`, `/tpa` et `/kit` n'existent pas sur la Cup.

***

## Les commandes de la Cup

| Commande | Effet | Accès |
| --- | --- | --- |
| `/f` | Commandes d'alliance et de territoire, détaillées dans [Alliances et territoires](alliances.md) | Tous |
| `/classement` | Classement des alliances | Tous |
| `/classement joueurs` | Classement individuel | Tous |
| `/classement alliance <nom>` | Détail d'une alliance | Tous |
| `/stats [joueur]` | Points, rang, sources de points, prime et protection | Tous |
| `/survie` | Temps avant ton prochain point de survie | Tous |
| `/playtime` | Ton temps de jeu | Tous |
| `/wanted` | Joueurs qui ont une prime et temps restant | Tous |
| `/programme` | Ouvre le programme : événements en cours et à venir | Tous |
| `/meteorite` | Classement des mineurs de la météorite | Tous |
| `/warp` | Rejoint l'arène pendant le TeamFight. Ne sert à rien d'autre. | Tous |
| `/resetstats` | Utilise un Reset Stats | Joueur qui en possède un |

Les commandes de chat et de signalement (`/msg`, `/r`, `/ignore`, `/report`, `/list`) fonctionnent comme partout : voir [Commandes](../general/commandes.md). Les commandes de grade restent celles de ton [grade](../general/grades.md).

## Bloquées en combat

| Commande | Hors combat |
| --- | --- |
| `/f home` | Autorisée, 10 secondes sans bouger |
| `/warp` | Autorisée pendant le TeamFight, 5 secondes sans bouger |
| `/hub` | Autorisée |
| `/monture` | Autorisée |
| `/feed` | Autorisée, 5 minutes entre deux |
| `/repair` | Autorisée |
| `/craft` | Autorisée |
| `/corbeille` | Autorisée |

Le ticket du Nether ne fonctionne pas non plus en combat.

{% hint style="info" %}
Sous l'effet d'une potion qui empêche la téléportation, `/f home`, `/warp` et le ticket du Nether sont refusés.
{% endhint %}

## Supprimées sur la Cup

| Commandes | Ce qui les remplace |
| --- | --- |
| `/home`, `/sethome`, `/delhome` | `/f home` |
| `/spawn`, `/back` | Rien : on rentre par le home d'alliance |
| `/tpa` et ses réponses | Rien |
| `/top`, `/near` | La [boussole](traque.md) |
| `/suicide` | Rien |
| `/kit` | Le kit de réapparition : boussole et 5 steaks |
