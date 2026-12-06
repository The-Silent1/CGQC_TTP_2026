---
description: Recommandé surtout si tu joues aussi en dehors du groupe
icon: '0'
---

# Optionnel - Profil Custom

Pour éviter les problèmes de conflits de keybinds, je te suggère fortement de suivre la procédure suivante qui va te permettre de sortir ton profil de ton dossier documents. Un profil séparé garde tes keybinds et tes mods CGQC sans toucher à ceux que tu utilises sur les autres serveurs. Ça permet aussi d'installer les mods sur un disque de ton choix au lieu de directement dans le dossier documents de ton C:

{% columns %}
{% column width="58.333333333333336%" %}
## Copier ton profil existant

Il va falloir copier ton profil existant ailleurs si tu ne veux pas perdre tes keybinds et autres settings.

Tu vas trouver ton profil dans :

<mark style="color:$primary;">**`C:\Users\TonNom\Documents\My Games\ArmaReforger\`**</mark>

Trouve un endroit où tu as un peu d'espace disque car ça va contenir les mods aussi. Crée un dossier CGQC à cet endroit. Idéalement un disque secondaire, autre que ton C:.

Coupe (Ctrl+X) les trois dossiers qui se trouvent dans ton dossier Reforger (`addons`, `logs`, `profile`) et déplace-les dans le nouveau dossier CGQC. Prends note de l'endroit où tu as mis ton dossier CGQC.

Assure-toi d'avoir bougé `addons`, `logs` et `profile` et que ton dossier <mark style="color:$primary;">**`C:\Users\TonNom\Documents\My Games\ArmaReforger\`**</mark> est donc vide.

Dans mon cas j'ai déplacé le tout dans un dossier "CGQC" directement sur mon D:.

Donc mon path : <mark style="color:$primary;">**`D:\CGQC\`**</mark> — le tien sera probablement différent selon ton setup.
{% endcolumn %}

{% column width="41.666666666666664%" %}
<div align="left"><figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure></div>

***

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column width="50%" %}
## Ajouter le lien à ton raccourci

Le raccourci que Steam met sur ton bureau ne permet pas d'ajouter d'option, il faut donc en créer un vers le jeu lui-même. Dans Steam, fais un right-click sur Arma Reforger › Gérer › Parcourir les fichiers locaux, puis right-click sur `ArmaReforgerSteam.exe` › Créer un raccourci. Mets ce raccourci sur ton bureau et renomme-le "CGQC Reforger". C'est avec ça que tu vas partir le jeu pour joindre notre serveur. Utilise le raccourci normal ou directement Steam si tu vas jouer sur un autre serveur.

Fais un right-click sur le raccourci CGQC et ajoute la ligne suivante à la fin de la section Target :

<mark style="color:$primary;">**`-profile "X:\ton\path"`**</mark>

Donc dans mon exemple, j'ajoute :

<mark style="color:$primary;">**`-profile "D:\CGQC"`**</mark>

That's it. Tant que tu démarres le jeu avec le bon raccourci tu vas avoir ton setup CGQC ready to go, alors que si tu utilises le raccourci "normal" tu vas avoir ton setup standard.

Ça va conserver les mods que tu as déjà, tes settings et tes keybinds existants.
{% endcolumn %}

{% column width="50%" %}
<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

***

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Tester et confirmer que ça fonctionne

* Démarre Reforger avec le nouveau raccourci. Tu devrais avoir tes mods et tes contrôles. Ton setup CGQC est fonctionnel.
* Démarre Reforger directement de Steam, ou avec un raccourci "normal" → Tu devrais avoir un popup comme si c'était la première fois que tu démarres le jeu. C'est ton profil "normal" que tu peux utiliser pour jouer ailleurs. Assure-toi d'ajuster tes settings car c'est littéralement comme si tu venais d'installer le jeu.

***
