---
layout: post
title: "Mappy Hour à la montagne : tout schuss vers une terrasse au soleil"
tags: [project, gis, algorithms, gpu, debugging]
header_image: /assets/img/mappy-montagne-hero.png
unlisted: true
permalink: /blog/preview/6d2f90b8/mappy-hour-montagne
sitemap: false
---

La saison de ski commence, et l'hiver passé, je me suis mis au snowboard. Il était donc temps d'apporter un peu de technologie en altitude.

Je précise pour le snowboard, parce que sinon, un type qui calcule au quart d'heure près l'ensoleillement de tous les bars de Verbier, ça fait tout de suite alcoolique. Alors que là, c'est du sport. Il se trouve juste que nos sessions terrasse déménagent de la plaine à la montagne en même temps que moi.

[Mappy Hour](/mappy-hour) sait déjà dire quelle terrasse est au soleil à l'heure de l'apéro à Lausanne. Il suffisait donc d'ajouter Verbier, La Tzoumaz et Haute-Nendaz à la liste, de lancer le calcul avant d'aller dormir et de se réveiller avec trois stations toutes neuves. Un copier-coller de configuration, en somme.

Évidemment.

## 2,5 %, c'est beaucoup ou c'est rien ?

Un petit rappel pour ceux qui prennent la télécabine en marche. Mappy Hour ne calcule pas les ombres au moment où tu ouvres la carte. Il les a calculées avant, pour chaque position du soleil, et rangées dans [un atlas](/blog/preview/a1c5d3e7/rainbow-tables-atlas) : un gros livre d'images, une par position. Le territoire est découpé en **tuiles** de 250 mètres de côté, avec un point tous les mètres.

Pour aller vite, la carte graphique prend des raccourcis. Pour vérifier qu'elle ne raconte pas n'importe quoi, je garde une **référence** : un calcul lent, point par point, sur le processeur. Je prends quelques points de contrôle, je compare les deux, et je tolère 2 % de désaccord.

Au centre de Verbier : **2,5 %**.

On pourrait hausser les épaules. Un demi-pourcent de trop, la belle affaire. J'avais même une explication toute prête dans ma documentation, qui mettait ce genre d'écart sur le compte d'une petite divergence entre les deux moteurs. Le genre de phrase qu'on écrit une fois et qu'on ne relit jamais.

J'ai quand même voulu savoir d'où venait ce demi-pourcent. En tirant sur le fil, j'ai trouvé quatre bugs.

## Sur un malentendu, ça peut marcher

Premier réflexe : l'atlas est l'accusé, la référence est le juge. Si les deux ne sont pas d'accord, c'est l'atlas qui a tort.

Sauf que la plupart des désaccords avaient la même tête. La référence disait « soleil », l'atlas disait « ombre », et entre le point et le soleil, il y avait une montagne.

Le juge était aveugle. Mon script de contrôle construisait son calcul sans lui donner les montagnes lointaines. Il voyait les bâtiments, les arbres, le relief à moins de 500 mètres, et au-delà, plus rien. À Lausanne, l'horizon est assez dégagé pour que personne ne remarque. À Verbier, il annonçait un grand soleil à travers un massif alpin.

Une fois les montagnes rendues à la référence, l'écart est passé d'environ 2 % à **0,76 %** sur les deux tuiles que j'ai revérifiées. Sans toucher à l'atlas.

J'aurais pu m'arrêter là, content. Mais un juge aveugle ne se contente pas de condamner des innocents. Il laisse aussi passer les coupables. Si mon contrôle n'avait jamais vu une montagne, il n'avait jamais vérifié leurs ombres non plus.

## La montagne, c'est une ligne

Avant de chercher le coupable, un mot sur la façon dont on calcule l'ombre d'une montagne.

On ne trace pas un rayon à travers les Alpes pour chaque point et chaque minute. On triche intelligemment. Depuis un point donné, dans une direction donnée, tout ce qui compte est la hauteur de la crête. Si le soleil passe au-dessus, tu es au soleil. S'il passe en dessous, tu remets ta veste.

On fait le tour de l'horizon, une mesure par degré, et on obtient une silhouette : 360 hauteurs, valables toute l'année.

![À gauche, la hauteur d'une crête vue depuis une terrasse. À droite, la silhouette réelle des crêtes à Haute-Nendaz et la trajectoire du soleil le 28 décembre](/assets/img/mappy-montagne-principe.png)

Regarde bien la courbe de droite. C'est la vraie silhouette vue de Haute-Nendaz et la vraie trajectoire du soleil le 28 décembre. Il ne passe pas franchement au-dessus de la crête. Il la frôle. Pendant des heures.

En plaine, le soleil franchit l'horizon une fois le matin, une fois le soir. Une petite erreur de hauteur coûte quelques minutes. Ici, la même erreur peut coûter l'après-midi.

## Une silhouette pour les loger toutes

Alors, elle était comment, ma silhouette ?

Calculée une seule fois, au centre de la tuile, puis appliquée aux 62 500 points. À Lausanne, c'est une excellente idée : que tu sois d'un côté ou de l'autre d'un carré de 250 mètres, les montagnes de l'autre côté du lac ont exactement la même tête. J'en étais même assez fier : [pas mal de tuiles se partageaient carrément la même](/mappy-hour-deep-dive).

Au pied d'une montagne, déplace-toi de 250 mètres et la crête d'en face change de place par rapport au soleil. Un bout de la tuile est au soleil, l'autre à l'ombre. Avec une seule silhouette, tout le carré bascule d'un coup.

![La même tuile de Haute-Nendaz le 28 décembre à 12 h 18 : la référence, une seule silhouette, cent silhouettes, et trente-six silhouettes mélangées](/assets/img/mappy-montagne-silhouettes.png)

*28 décembre, 12 h 18, en ne comptant que l'ombre des montagnes. D'après la référence, 42 % de la tuile est au soleil. Avec une seule silhouette, elle est entièrement à l'ombre : tout le monde rentre, il n'y a rien à voir. Les deux cartes de droite, c'est la suite : la correction retenue, puis une piste pour plus tard.*

Deuxième problème, au même endroit. Pour trouver la crête, on avance dans une direction et on relève l'altitude. Tous les **500 mètres** (et pas 250, comme je l'affirmais fièrement dans l'article précédent). Un sommet qui a le bon goût de tomber entre deux relevés n'existe pas.

![Profil réel du relief depuis Haute-Nendaz : les relevés tous les 500 mètres manquent le haut de la crête](/assets/img/mappy-montagne-relief.png)

Dans cette direction, la crête est à 19,1°. Mon programme la voyait à 17,3°. Raboter une montagne de presque deux degrés, il faut le faire.

En comparant avec une silhouette calculée au point exact, sur sept lieux et quatre dates, la facture est tombée : **12 minutes de soleil fausses par jour** en moyenne, **27** le 28 décembre. Au centre de Haute-Nendaz ce jour-là, presque **deux heures**.

Pour une app dont le seul métier est de te dire quand il y a du soleil, c'est gênant.

## Non, ce n'est pas l'altitude

Avant de corriger, j'avais une théorie. Verbier est en altitude, donc c'est l'altitude. Et si ce n'est pas l'altitude, c'est la pente. C'est propre, ça se raconte bien.

J'ai mesuré sur 53 tuiles, du Léman à Interlaken et Locarno. À altitude égale, la pente n'a presque aucun lien avec l'erreur. Et Interlaken ruine les deux théories d'un coup : moins de 600 mètres d'altitude, un fond de vallée presque plat, et l'erreur y est bien là.

Ce qui compte, c'est le décalage de la crête quand on se déplace, et le fait que le soleil la rase ou non. Ma belle théorie est partie rejoindre les autres.

## Cent silhouettes pour le prix d'une

La correction tient en deux lignes. Une silhouette par carré de **25 mètres**, donc cent par tuile au lieu d'une. Et un relief relevé tous les **30 mètres** quand il est proche, tous les 60 puis tous les 150 quand il s'éloigne. Rater une bosse de 50 mètres à un kilomètre, c'est dramatique. À cinquante kilomètres, le soleil s'en fiche.

Pourquoi 25 mètres et pas 10 ? Parce que j'ai mesuré ça aussi :

| Un carré tous les | Silhouettes par tuile | Erreur moyenne par jour |
|---|---:|---:|
| 250 m | 1 | 6,5 min |
| 50 m | 25 | 1,8 min |
| **25 m** | **100** | **1,1 min** |
| 10 m | 625 | 0,9 min |

*Ici, le relief est déjà lu finement : on ne mesure que l'effet du nombre de silhouettes.*

En dessous de 25 mètres, on paie six fois plus de calcul pour gagner douze secondes.

Sur les sept lieux et les quatre dates du début, les deux corrections réunies font passer l'erreur de **12,3 à 1,4 minute par jour**. Le prix : moins d'une seconde par tuile. Une silhouette ne dépend pas du soleil, on la calcule une fois et elle sert pour toutes les positions. J'avais fait une économie de bouts de chandelle, et sur le soleil en plus.

Trois stations, 702 tuiles, une nuit de calcul. Au matin, tout était prêt.

## La tournée des bars

Restait à vérifier. Des points de contrôle, c'est rigoureux, mais personne ne boit une bière sur un point de contrôle.

J'ai donc pris les **14 bars** qu'OpenStreetMap connaît dans la région de Verbier, Le Châble compris. Pour chacun, 37 jours répartis sur l'année, un instant tous les quarts d'heure. Et pour le juge, cette fois, plus de silhouette du tout : un vrai rayon lancé vers le soleil à travers le relief, jusqu'à 120 kilomètres. Chat échaudé.

Résultat : **99 %** d'accord. Et côté montagnes, la silhouette calculée au bar et le rayon donnent la même réponse dans plus de 99,9 % des cas. L'affaire était classée.

Il restait 7 minutes d'écart par jour. J'aurais pu appeler ça du bruit. Mais un arrondi, ça se trompe un peu dans tous les sens. Là, sur les bâtiments, l'atlas voyait trop d'ombre **227 fois**, et pas assez **26 fois**.

Une erreur qui penche toujours du même côté, ce n'est pas du bruit. C'est un bug qui a de la constance.

## Le soleil prend des photos floues

Pour l'ombre des bâtiments, on ne lance pas de rayons. On utilise [un shadow map](/blog/preview/a3b7d912/gpu-shadow-odyssey) : on place un appareil photo à la place du soleil. Ce qu'il voit est éclairé. Ce qu'il ne voit pas est à l'ombre.

![À gauche, le soleil voit un point et pas l'autre, caché derrière un bâtiment. À droite, le bord de l'ombre devient un escalier de pixels](/assets/img/mappy-montagne-photo-soleil.png)

Le problème, c'est que la photo a des pixels. Et que le bord d'une ombre ne passe jamais poliment entre deux pixels.

Mon code regardait donc les quatre pixels les plus proches du point. Si **un seul** était à l'ombre, le point était à l'ombre. Ce n'était pas une étourderie. C'était même commenté : il s'agissait de ne pas rater les bords. Mission accomplie, au-delà de toute espérance.

Quatre pixels, et chacun a un droit de veto. Forcément, l'ombre gagne toujours. Elle débordait, le plus souvent de 10 à 20 centimètres, tout le long de son bord. Ça paraît ridicule, mais une ombre avance lentement. Elle arrivait un peu trop tôt, repartait un peu trop tard, et à force d'arrondir au quart d'heure, une terrasse mal placée y perdait son dernier verre.

## Passer du veto au vote

La solution : les quatre pixels votent. Plus un pixel est proche du point, plus sa voix pèse. Il faut la moitié des voix pour déclarer l'ombre.

![Trois règles appliquées au même bord d'ombre : avec le veto l'ombre déborde partout, avec un seul pixel elle suit un escalier, avec le vote les erreurs sont plus petites et des deux côtés](/assets/img/mappy-montagne-trois-regles.png)

*En rouge, l'ombre en trop. En bleu, celle qui manque.*

On aurait pu faire plus simple et ne garder que le pixel où tombe le point. J'ai essayé : c'est presque aussi bon. Mais le vote est un peu meilleur, et le temps de calcul est le même. La carte graphique lisait déjà les quatre pixels. Elle donnait juste raison au premier qui râlait.

Pour en avoir le cœur net, j'ai convoqué un juge encore plus strict : des rayons lancés sur exactement les mêmes bâtiments 3D que ceux de la carte graphique, au triangle près. Sur 56 000 cas dans le quartier des bars, l'ancienne règle mettait trop d'ombre **390 fois**, et pas assez **une fois**. Avec le vote : **71 contre 54**. Trois fois moins d'erreurs, et elles ne penchent presque plus.

Ce juge a aussi trouvé trois points à l'ombre toute la journée, toute l'année. Ils sont 25 centimètres *sous* le toit plat d'un bâtiment presque enterré. Pour mon modèle, on y prend l'apéro dans le béton. Le vote n'y peut rien, ce sera pour la prochaine fois.

Sur les bars, d'après mes essais, l'erreur due aux bâtiments passe de **5,4 à 2,9 minutes par jour**. Au bar le plus mal loti, L'Alternatif au Châble, de 12,2 à 4,5.

Je me voyais déjà repartir pour une nuit de calcul. Sauf que l'atlas range les montagnes, les bâtiments et les arbres dans des couches séparées. Il suffit donc de refaire les bâtiments, puis de réassembler le tout. Avant d'oser, j'ai lancé la manœuvre avec l'ancienne règle, pour voir si je retombais sur mes pattes : **un bit de différence sur 1,46 milliard**. Moins de dix secondes par tuile, au lieu d'une cinquantaine. Le calcul tourne pendant que j'écris ces lignes.

## Et le serveur, dans tout ça ?

Mappy Hour tourne sur [un petit NUC](/self-hosting-nuc-zero-euro). J'avais une crainte : à force de raffiner les ombres, est-ce que je n'allais pas le mettre à genoux ?

Non. Cent silhouettes ou une seule, veto ou vote, tout se joue sur la machine qui prépare l'atlas. Le NUC continue de lire le même genre de fichier, de la même façon. Il ne sait même pas qu'il s'est passé quelque chose.

Il reste une piste plus ambitieuse : sortir les montagnes de l'atlas et les comparer à la position exacte du soleil au moment de l'affichage. Ce serait plus précis quand le soleil rase une crête. Aux bars, on gagnerait une demi-minute par jour. Mais cette fois, le NUC aurait un petit calcul de plus à faire à chaque affichage, et je ne l'ai pas encore mesuré chez lui. Je garde l'idée au frais. En cette saison, ce n'est pas ce qui manque.

## Le contrôle aussi se contrôle

Le plus instructif, ce ne sont pas les silhouettes ni les pixels. C'est que mon garde-fou était cassé depuis le début, et que rien ne clignotait. Il rendait des chiffres plausibles, avec deux décimales. J'avais même rédigé une explication pour les justifier.

Tant que je restais en plaine, mes raccourcis sur le relief étaient bons. Ils reposaient tous sur la même hypothèse, que je n'avais jamais formulée : les montagnes sont loin. Le veto des quatre pixels, lui, n'a même pas cette excuse : il fait très probablement déborder les ombres à Lausanne aussi. À mesurer.

Et la référence a encore ses limites. Elle partage sa carte du relief avec l'atlas : si la carte se trompe, les deux se tromperont ensemble, dans un accord parfait. Pour trancher, il faudra une mesure indépendante. S'asseoir en terrasse, commander quelque chose, et noter l'heure exacte à laquelle le soleil passe derrière la crête.

C'est un travail ingrat, mais il faut bien que quelqu'un s'y colle.
