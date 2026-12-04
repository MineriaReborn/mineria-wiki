# 🏰 Alliances et territoires

> Une alliance, c'est jusqu'à 8 joueurs, 2 chunks protégés et un power à surveiller.

## ⚡ En bref

- **Choisis bien ton alliance** : si tu la quittes, tu finis la Cup seul. Seul un joueur exclu par son chef peut en retrouver une.
- Une alliance possède **2 chunks** collés. Un joueur seul en possède **1**.
- Chaque mort retire **1 power**. À **0**, le territoire n'est plus protégé.
- Dimanche à 22 h, **toutes les protections tombent**.

***

## Créer et rejoindre

| Règle | Détail |
| --- | --- |
| Taille | 8 membres maximum |
| Nom | 3 à 16 lettres sans accent ou chiffres, définitif |
| Invitation | Envoyée par le chef, valable 2 minutes |
| Invitation refusée | En combat, ou pendant une capture du drapeau, une météorite ou un TeamFight |
| Territoire solo | Retiré quand tu crées ou rejoins une alliance, après confirmation |
| Dissolution | Impossible |

Avant d'inviter du monde, regarde le [coefficient de taille](points.md) : à partir du 6e membre, le score de l'alliance est réduit.

## Le chef

Le chef invite, exclut, pose les territoires et le home. Il peut passer son rôle avec `/f leader <joueur>`.

S'il quitte l'alliance ou reste absent plus de 24 h, le membre le plus ancien devient chef.

## Quitter ou être exclu

- `/f leave` demande une confirmation : le départ est définitif. Tu ne peux plus rejoindre ni créer d'alliance.
- Un joueur exclu avec `/f kick` reste libre : il peut rejoindre une autre alliance ou créer la sienne.
- Quitter ou exclure est impossible en combat (le tien ou celui du joueur exclu), et pendant une capture du drapeau, une météorite ou un TeamFight.
- Tuer un ancien coéquipier ne rapporte rien à l'alliance qu'il a quittée, même s'il en a rejoint une autre.
- L'alliance garde les points que tu as marqués chez elle, en bien comme en mal.
- Le coefficient de taille ne remonte pas après un départ ou une exclusion.

## Le blason

Le blason est l'emblème de ton alliance, en pixel art. Seul le **chef** peut le changer, avec `/f blason`, **une fois toutes les 24 h**.

L'atelier propose trois onglets : **Dessiner**, **Importer** une image et **Modèles**.

Tout le monde voit ton blason :

| Endroit | Ce qui s'affiche |
| --- | --- |
| Nametag | À côté du nom de l'alliance, au-dessus des joueurs |
| Panneau **Hardcore** | Dans l'en-tête, le blason de ton alliance. Dans le top des alliances, celui de chaque alliance |
| Hologramme du classement, au spawn | Devant chaque alliance |
| Menu **Échap** | Sur la carte de ton alliance |
| Classement en jeu | Sur chaque alliance, sa fiche et les stats de ses membres |
| [mineria.fr/cup](https://mineria.fr/cup) | Dans le classement du site |

Sans blason, le classement affiche les initiales de l'alliance. Un joueur seul n'a pas de blason. Le staff peut retirer ou verrouiller un blason.

## Entre membres

- Aucun dégât entre membres : coups, flèches, potions, feu.
- Le chat d'alliance est l'onglet **Allié** du chat : il apparaît dès que tu as une alliance (voir [Chat](../general/chat.md)).
- La [boussole](traque.md) ne pointe jamais un coéquipier.

## Le home d'alliance

Le chef le pose avec `/f sethome`, dans le territoire de l'alliance. `/f home` t'y ramène après **10 secondes sans bouger**. Impossible en combat. La téléportation est annulée si tu bouges ou si tu prends des dégâts.

C'est le seul moyen de rentrer à la base : il n'y a ni `/home`, ni `/spawn`, ni `/back`, et les lits ne fixent pas ta réapparition.

***

## Poser un territoire

Place-toi dans le chunk voulu et tape `/f claim`. `/f map` affiche la carte des territoires autour de toi.

| Règle | Détail |
| --- | --- |
| Nombre | 2 chunks par alliance, qui se touchent. 1 chunk pour un joueur seul. |
| Monde | Monde normal uniquement, pas le Nether |
| Distance du spawn | Au moins 200 blocs |
| Distance d'un autre territoire | Au moins 100 blocs |
| Refusé si | Tu es en combat, un joueur d'une autre alliance est à moins de 50 blocs, ou un événement se déroule à moins de 100 blocs |
| Déplacer | `/f unclaim` retire le chunk où tu te trouves. Tu ne peux en reposer un qu'après 24 h. |

## Ce que protège un territoire

Un ennemi ne peut rien y casser, rien y poser et rien y ouvrir : coffres, fours, portes, leviers, enclumes. Les explosions n'y détruisent rien. L'eau, la lave et les pistons ne franchissent pas la limite.

Deux joueurs ne peuvent pas entrer dans un territoire protégé, même le leur : le **porteur du drapeau** et un joueur qui a une **prime** sur la tête.

{% hint style="warning" %}
Un territoire ne protège pas des coups : le PvP y reste actif.
{% endhint %}

## Power et raids

| Règle | Valeur |
| --- | --- |
| Power maximum | Nombre de membres + 1 |
| Mort d'un membre | −1 |
| 15 minutes sans mort | +1 |

À **0 de power**, l'alliance est annoncée **raidable** à tout le serveur. Son territoire n'est plus protégé : n'importe qui peut casser, poser et ouvrir les coffres. La protection revient dès que le power repasse à 1.

Une mort pendant la [protection de réapparition](combat.md) ne retire pas de power.

Le chunk reste à l'alliance : on ne peut pas le lui prendre, seulement le piller.

## La fin de carte

Dimanche à **22 h**, plus aucun territoire n'est protégé, quel que soit le power. Tout peut être cassé, posé et ouvert jusqu'à la fin de la Cup, à minuit.

***

## ⌨️ Commandes

`/alliance` fonctionne à la place de `/f`.

| Commande | Effet | Accès |
| --- | --- | --- |
| `/f create <nom>` | Crée ton alliance. Demande une confirmation si tu as un territoire solo | Joueur sans alliance |
| `/f invite <joueur>` | Invite un joueur | Chef |
| `/f join <alliance>` | Accepte une invitation. Demande une confirmation si tu as un territoire solo | Joueur invité |
| `/f leave` | Quitte l'alliance, après confirmation | Membre |
| `/f kick <joueur>` | Exclut un membre | Chef |
| `/f leader <joueur>` | Donne le rôle de chef | Chef |
| `/f sethome` | Pose le home dans le territoire | Chef |
| `/f home` | Te téléporte au home | Membre |
| `/f claim` | Revendique le chunk où tu es | Chef, ou joueur seul |
| `/f unclaim` | Retire le chunk où tu es, après confirmation | Chef, ou joueur seul |
| `/f blason` | Ouvre l'atelier du blason | Chef |
| `/f map` | Affiche ou masque la carte des territoires | Tous |
| `/f info [alliance]` | Ouvre la [fiche](points.md) de ton alliance, ou celle de l'alliance ou du joueur connecté indiqué | Tous |
| `/f list` | Liste les alliances | Tous |
