# ⚔️ Mort et combat

> Mourir te sort du jeu quelques minutes et coûte des points. Voici ce qui se passe, et les règles du combat.

## ⚡ En bref

- Une mort = **−10 points**, un **ban de 15 à 30 minutes** et ton inventaire au sol.
- Une **Vie** te fait revenir tout de suite et divise la perte de points par deux.
- Après chaque réapparition, tu es **protégé 10 minutes** : mourir ne te coûte rien.
- En combat pendant **30 secondes** après chaque coup : plusieurs commandes sont bloquées, et te déconnecter laisse un **Shadow NPC** à ta place.

***

## Quand tu meurs

- Tu perds **10 points** (20 pendant la Purge).
- Ton inventaire et ton expérience tombent au sol. Seule ta boussole reste.
- Si un joueur t'a tué, ta **tête** tombe aussi et un éclair frappe : il s'entend à 100 blocs.
- Ton alliance perd **1 power**.
- Tu es expulsé jusqu'à la fin de ton ban.

| Grade | Durée du ban |
| --- | --- |
| Guerrier | 30 min |
| VIP | 25 min |
| SuperVIP | 20 min |
| Héros | 15 min |

Un grade acheté pendant la Cup s'applique tout de suite.

## Les Vies

Les Vies s'achètent sur [mineria.fr](https://mineria.fr).

- Reconnecte-toi pendant ton ban : une Vie est utilisée et tu reviens tout de suite.
- Tu récupères **la moitié des points** perdus pour cette mort.
- **5 Vies par jour** au maximum.
- S'il reste moins d'une minute de ban, aucune Vie n'est utilisée.

L'écran de ban affiche le temps restant, les points perdus et tes Vies disponibles.

## Reset Stats

Le Reset Stats s'achète aussi sur mineria.fr et s'utilise avec `/resetstats`.

- Tes kills et tes morts affichés reviennent à zéro.
- Un score **négatif** remonte à 0. Un score **positif** ne change pas.

## La réapparition

Tu réapparais à un endroit au hasard du monde normal : jamais dans un territoire, jamais à moins de 150 blocs d'un joueur, jamais près d'un événement en cours. Tu reçois une **boussole** et **5 steaks**.

Le point choisi est toujours sûr : sol ferme, tête à l'air libre, loin de la lave, du feu et de l'eau profonde. Le temps de le trouver, tu restes sur place sans pouvoir bouger, attaquer ni prendre de dégâts.

Pour rentrer à ta base, utilise le [home d'alliance](alliances.md).

### La protection de 10 minutes

Pendant 10 minutes, si tu meurs :

- tu ne perds aucun point et tu n'es pas banni ;
- ton tueur ne gagne rien ;
- ton alliance ne perd pas de power.

{% hint style="warning" %}
On peut quand même t'attaquer et te tuer : tu perds alors ton inventaire. Et la protection ne repart pas à zéro après une mort protégée.
{% endhint %}

La protection s'arrête dès que tu **frappes un joueur**, **mines la météorite**, **portes le drapeau**, **ouvres un coffre au trésor** ou **entres dans l'arène** du TeamFight.

***

## Le combat tag

Chaque coup donné ou reçu te met en combat pendant **30 secondes**. Pendant ce temps, tu ne peux pas :

- utiliser un ticket du Nether ;
- te téléporter avec `/f home` ou `/warp` ;
- utiliser `/hub`, `/feed`, `/repair`, `/craft`, `/corbeille` ou une monture ;
- créer un territoire ni inviter dans ton alliance.

La liste complète est dans [Commandes](commandes.md).

## Déconnexion et Shadow NPC

Si tu te déconnectes en combat, ou avec un ennemi à portée de [boussole](traque.md), un **Shadow NPC** reste à ta place pendant **30 secondes**.

- S'il meurt, c'est une vraie mort : points, ban, inventaire au sol.
- Son tueur gagne le kill comme contre un joueur.
- Si tu te reconnectes avant, tu reprends ta place, toujours en combat.

## Perles, pommes et potions

| Objet | Règle |
| --- | --- |
| Perle de l'Ender | Autorisée partout, 16 secondes entre deux |
| Pomme de Notch | 2 min 30 entre deux |
| Pomme dorée | Aucun délai |
| Cervoise | 5 minutes entre deux |
| `/feed` | 5 minutes entre deux |

Potions désactivées : **Force II**, **Poison** et **Dégâts instantanés**. Elles ne se brassent pas, et une potion trouvée n'a aucun effet. Tout le reste est autorisé.

La potion d'invisibilité cache aussi ton pseudo.

Les enchantements sont plafonnés : voir [Carte, Nether et équipement](monde.md).

## Après un kill

Si le kill rapporte des points, tu gagnes **Vitesse III pendant 1 minute** et tu peux faire tomber une [émeraude magique](traque.md). Tu reçois aussi une [prime](traque.md) sur la tête.

***

## ⌨️ Commandes

| Commande | Effet | Accès |
| --- | --- | --- |
| `/resetstats` | Utilise un Reset Stats de ta réserve | Joueur qui en possède un |
| `/stats` | Ouvre tes stats, avec ta protection restante et ta prime | Tous |
