# 🎉 Événements

> Chaque soir, quatre événements s'enchaînent. Le week-end, il y en a aussi l'après-midi.

## ⚡ En bref

- Tous les horaires sont en **heure de Paris**.
- `/programme` ouvre le programme : événements en cours, à venir, terminés ou annulés.
- La **Purge** double les points de combat. Les autres événements donnent des points à part.
- Les **coffres au trésor** ne donnent pas de points, seulement du butin.

***

## Le programme

| Événement | Vendredi | Samedi et dimanche |
| --- | --- | --- |
| Capture du drapeau | Départ entre 18 h 00 et 18 h 35 | Départ entre 16 h 00 et 16 h 35, puis entre 18 h 00 et 18 h 35 |
| Purge | 19 h à 22 h | 19 h à 22 h |
| Météorite | 20 h | 15 h et 20 h |
| TeamFight | 21 h 15 à 21 h 45 | 21 h 15 à 21 h 45 |
| Coffre au trésor | Toutes les heures à partir de 19 h | Toutes les heures, jusqu'à dimanche 23 h |
| Fin de carte | | Dimanche à 22 h |

Chaque événement est rappelé dans le chat avant son départ.

## Purge

Chaque soir de **19 h à 22 h**, les kills, les morts et les primes comptent **double**.

Rien d'autre ne change : les territoires et le spawn restent protégés, la survie et les autres événements gardent leurs points habituels.

## Capture du drapeau

Durée : **40 minutes**.

- Le drapeau est donné au hasard à un joueur actif, hors zone protégée et connecté depuis au moins 10 minutes.
- Le porteur gagne **2 points par minute**, sauf s'il est AFK, dans la zone du spawn ou dans un territoire protégé.
- Sa position est publique et une bannière flotte au-dessus de sa tête.
- Tue-le pour prendre le drapeau.
- S'il meurt seul, le drapeau va au dernier joueur qui l'a frappé dans les 20 secondes, sinon à l'ennemi le plus proche.
- S'il quitte la partie, le drapeau passe à un autre joueur.

Le porteur ne peut pas entrer dans un territoire, aller dans le Nether, se téléporter, changer de serveur, ouvrir un Enderchest, monter sur une monture ni utiliser une émeraude magique.

Il faut au moins **10 joueurs issus de 3 alliances**, sinon l'événement est annulé.

## Météorite

Durée : **1 heure**.

1. Une annonce prévient de la chute. L'impact a lieu 2 minutes plus tard, entre 1 000 et 1 500 blocs du spawn.
2. Le point d'impact est révélé 1 minute avant.
3. La météorite contient **60 minerais d'Aria**. Chaque minerai rapporte **2 points** et des pépites d'Aria.

Il te faut une pioche. Un coup casse un seul minerai, quel que soit l'outil ou l'enchantement.

`/meteorite` affiche le classement des mineurs. Si tu te fais tuer, tu gardes tes points mais tes pépites tombent avec le reste.

Au bout d'une heure, les minerais restants se changent en pierre. La météorite ne tombe jamais sur un territoire.

## TeamFight

Chaque soir de **21 h 15 à 21 h 45**, dans une arène.

- `/warp` t'y envoie après 5 secondes sans bouger. Impossible en combat.
- Mêlée générale, sans limite par alliance.
- Kills, morts et primes comptent **double**, comme pendant la Purge.
- **+1 point** par tranche de 5 minutes où tu as donné ou reçu un coup dans l'arène.
- **+100 points** au meilleur tueur, s'il a fait au moins 3 kills sur 3 victimes différentes. En cas d'égalité, les 100 points sont partagés.
- Mourir dans l'arène te fait perdre ton équipement et tes points, mais **ne te bannit pas** : tu peux revenir avec `/warp`.
- Dans l'arène : pas de construction, pas de boussole, pas d'Enderchest. Les perles sont autorisées.

À la fin, tous les joueurs de l'arène sont renvoyés au hasard sur la carte.

Il faut au moins **10 joueurs issus de 3 alliances**, sinon l'événement est annulé.

## Coffres au trésor

Un coffre apparaît **toutes les heures**, du vendredi 19 h au dimanche 23 h. Ses coordonnées sont annoncées à tout le serveur.

- Il s'ouvre **15 minutes** après son apparition.
- Une fois ouvert par un joueur, il disparaît 30 minutes plus tard.
- Il est incassable et on ne peut pas construire autour.

S'il y a moins de 10 joueurs connectés, seuls les coffres de 19 h, 21 h et 23 h apparaissent, plus ceux de 14 h et 16 h le samedi et le dimanche. Les autres sont marqués **Annulé** dans le programme.

| Butin | Présence |
| --- | --- |
| Émeraude magique | Toujours |
| Chopes de cervoise (1, 2 ou 4) | Toujours |
| Pépites et lingots d'Aria | Souvent |
| Armure, épée ou pioche en Aria | Parfois |
| Œuf de villageois | Parfois |
| Objet légendaire | Rare |
| Anneau | Rare |

Les objets sont décrits dans [Carte, Nether et équipement](monde.md).

## Fin de carte

Dimanche à **22 h**, les territoires perdent leur protection jusqu'à la fin. À **minuit**, le classement est figé et le serveur ferme.

***

## ⌨️ Commandes

| Commande | Effet | Accès |
| --- | --- | --- |
| `/programme` (aussi `/events`) | Ouvre le programme : événements en cours et à venir | Tous |
| `/warp` (aussi `/teamfight`, `/tf`) | Rejoint l'arène pendant le TeamFight | Tous |
| `/meteorite` | Classement des mineurs de la météorite | Tous |
