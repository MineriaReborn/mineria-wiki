# 🧭 Boussole et primes

> La boussole te mène à l'ennemi le plus proche. L'émeraude magique t'en cache. La prime fait de toi une cible.

## ⚡ En bref

- La boussole est **active 8 minutes toutes les 20 minutes**.
- Tant qu'elle est active, l'**Enderchest** et l'**entrée au Nether** sont bloqués.
- L'**émeraude magique** te rend introuvable pendant 8 minutes.
- Après un kill, tu portes une **prime d'une heure** : celui qui te tue gagne 10 points de plus.

***

## La boussole

Tu en reçois une à chaque réapparition, et elle ne tombe pas à ta mort. Si tu la perds, elle se fabrique :

| | | |
| --- | --- | --- |
| | Lingot de fer | |
| Lingot de fer | Redstone | Lingot de fer |
| | Lingot de fer | |

Fais un clic droit avec la boussole : elle pointe l'**ennemi le plus proche** et t'indique son pseudo et sa distance approximative. Elle ne pointe jamais un coéquipier.

### Les phases

Le début et la fin de chaque phase sont annoncés dans le chat et à l'écran. La phase en cours et son temps restant sont affichés en haut du panneau **Hardcore**.

| Phase | Durée | Effet |
| --- | --- | --- |
| Active | 8 min | La boussole fonctionne. Enderchest et entrée au Nether bloqués. |
| Inactive | 12 min | La boussole ne pointe rien. |

### La portée

| Joueurs connectés | Portée |
| --- | --- |
| 5 ou moins | 1 000 blocs |
| 6 à 25 | 800 blocs |
| Plus de 25 | 500 blocs |
| Dans le Nether | 200 blocs, boussole toujours active |

### Le délai entre deux utilisations

| Grade | Délai |
| --- | --- |
| Guerrier | 20 secondes |
| VIP, SuperVIP, Héros | 10 secondes |

{% hint style="info" %}
La boussole ne fonctionne pas dans l'arène du TeamFight. Les Shadow NPC, eux, sont toujours visibles.
{% endhint %}

## L'émeraude magique

Fais un clic droit avec l'émeraude : tu es **introuvable à la boussole pendant 8 minutes**. Tu es le seul prévenu.

- Il faut attendre **30 minutes** entre deux émeraudes.
- L'effet te suit dans le Nether.
- Elle ne cache ni le drapeau, ni ta prime, ni l'annonce de ton entrée au Nether.
- Le porteur du drapeau ne peut pas s'en servir.

### Où la trouver

Dans chaque [coffre au trésor](evenements.md), et sur un kill qui rapporte des points. Elle tombe alors au sol avec le butin de la victime.

| Grade du tueur | Chance par kill |
| --- | --- |
| Guerrier | 10 % |
| VIP | 20 % |
| SuperVIP | 30 % |
| Héros | 40 % |

## Les primes

Chaque kill qui rapporte des points te met une **prime d'une heure** sur la tête. Tout le serveur est prévenu. Les primes se cumulent : deux kills, deux heures.

- Le joueur qui te tue gagne **10 points de plus** (20 pendant la Purge). Toi, tu ne perds rien de plus qu'une mort normale.
- Tant que tu as une prime, **tu ne peux entrer dans aucun territoire**, même le tien.
- Le temps ne s'écoule que si tu es connecté, actif, hors du spawn et qu'**au moins 5 ennemis** sont en ligne.
- La prime disparaît quand un ennemi te tue et que ta mort compte. Tu la gardes si tu meurs sous [protection de réapparition](combat.md), avec un score négatif, ou sans qu'un ennemi t'ait tué (chute, lave, monstre).

`/wanted` liste les joueurs recherchés et le temps qu'il leur reste.

***

## ⌨️ Commandes

| Commande | Effet | Accès |
| --- | --- | --- |
| `/wanted` (aussi `/prime`, `/bounty`) | Liste les 20 joueurs recherchés | Tous |
