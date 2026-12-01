---
description: Recommandé surtout si tu joues aussi en dehors du groupe
icon: '0'
---

# Optionel - Profil Custom

Pour éviter les problèmes de conflits de keybinds, je te suggère fortement de suivre la procédure suivante qui va te permettre de sortir ton profil de ton dossier documents. Ça permet aussi d'installer les mods sur un disque de ton choix au lieu de directement dans le dossier documents de ton C:

{% columns %}
{% column width="58.333333333333336%" %}
## Copier ton profil existant

Il va falloir copier ton profil existant ailleurs si tu ne veux pas perdre tes keybinds et autres settings.

Tu vas trouver ton profil dans :&#x20;

<mark style="color:$primary;">**`%user%\Documents\My Games\ArmaReforger\`**</mark>

Trouve un endroit où tu as un peu d'espace disque car ça va contenir les mods aussi. Crée un dossier CGQC à cet endroit. Idéalement un disque secondaire, autre que ton C:.

Coupe (Ctrl+X) les trois dossiers qui se trouvent dans ton dossier Reforger (addons/logs/profile) et déplace-les dans le nouveau dossier CGQC. Prends note de l'endroit où tu as mis ton dossier CGQC.

Assure-toi d'avoir bougé Addons/Logs/Profile et que ton dossier <mark style="color:$primary;">**`%user%\Documents\My Games\ArmaReforger\`**</mark> est donc vide.

Dans mon cas j'ai déplacé le tout dans un dossier "CGQC" directement sur mon D:.

Donc mon path : <mark style="color:$primary;">**`D:\CGQC\`**</mark> — le tien sera probablement différent selon ton setup.
{% endcolumn %}

{% column width="41.666666666666664%" %}
<div align="left"><figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure></div>

***

<figure><img src="../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>


{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column width="50%" %}
## **Ajouter le lien à ton raccourcis**

Fais une copie de ton raccourci pour Reforger et renomme-le "CGQC Reforger". C'est avec ça que tu vas partir le jeu pour joindre notre serveur. Utilise le raccourci normal ou directement Steam si tu vas jouer sur un autre serveur.

Fais un right-click sur le raccourci CGQC et ajoute la ligne suivante à la fin de la section Target :&#x20;

<mark style="color:$primary;">**`-profile "X:\\ton\\path\\"`**</mark>

Donc dans mon exemple, j'ajoute :&#x20;

<mark style="color:$primary;">**`-profile "D:\CGQC"`**</mark>





That's it. Tant que tu démarres le jeu avec le bon raccourci tu vas avoir ton setup CGQC ready to go, alors que si tu utilises le raccourci "normal" tu vas avoir ton setup standard.

Ça va conserver les mods que tu as déjà, tes settings et tes keybinds existants.
{% endcolumn %}

{% column width="50%" %}
<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

***

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

\--


{% endcolumn %}
{% endcolumns %}

## **Tester et Confirmer que ça fonctionne**

* Démarre Reforger avec le nouveau raccourci. Tu devrais avoir tes mods et tes contrôles. Ton setup CGQC est fonctionnel.&#x20;
* Démarre Reforger directement de Steam, ou avec un raccourci "normal" → Tu devrais avoir un popup comme si c'était la première fois que tu démarres le jeu. C'est ton profil "normal" que tu peux utiliser pour jouer ailleurs. Assure-toi d'ajuster tes settings car c'est littéralement comme si tu venais d'installer le jeu.

***

