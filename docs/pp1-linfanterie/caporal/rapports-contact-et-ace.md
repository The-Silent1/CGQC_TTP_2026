---
icon: '3'
---

# Rapports de contact et ACE

Comme Soldat, tu signales déjà les contacts. Comme Caporal, tu les donnes dans un format fixe en quatre parties, et tu sais faire le point sur ton état et celui de ton équipe avec l'ACE report. Ces deux rapports rendent les réponses uniformes et faciles à traiter pour un leader occupé.

## Le rapport de contact

Par défaut à la voix, ou sur la 343 si ton fireteam est hors de portée de voix. Le rapport contient jusqu'à quatre parties : on donne d'abord l'essentiel, puis les détails si le temps le permet.

{% stepper %}
{% step %}
### Alerte

<mark style="color:$primary;">**« Contact ! »**</mark>
{% endstep %}

{% step %}
### Orientation

Quelques mots pour donner la direction, celle qui sera utile au plus de soldats possible.

* **Direction relative** : utile en déplacement, quand tout le monde va dans la même direction. *« Contact ! Droite ! »*
* **Point cardinal** : utile en position fixe. *« Contact ! Nord-ouest ! »*
* **Azimut** : précis, pour ceux qui sont assez proches de toi. *« Contact ! Azimut 128 ! »* Pour lire un azimut, voir [Navigation terrestre](landnav-i-navigation-terrestre.md).
{% endstep %}

{% step %}
### Description

Quelques mots pour décrire le contact : *« Patrouille ! »*, *« Véhicule blindé ! »*, *« Soldat ! »*
{% endstep %}

{% step %}
### Information

Si le temps le permet :

* **Distance** : *« … environ 300 mètres ! »*
* **Azimut précis** : *« … azimut 321 ! »*
* **Actions** : *« … il nous engage ! »* / *« … ils ne bougent pas. »*
* **Position précise** : *« … sur le toit de la maison blanche ! »*
{% endstep %}
{% endstepper %}

### Contact lourd ou contact léger

Comme Soldat, tu sais déjà quand tirer d'abord (contact lourd, *hard contact*) et quand parler d'abord (contact léger, *soft contact*). L'appel suit la même logique : sous le feu, tu donnes seulement l'alerte et l'orientation, puis tu tires. Quand tu as le temps, tu prends l'azimut et la distance et tu fais l'appel complet.

<figure><img src="../../.gitbook/assets/rapport-contact.svg" alt="Les deux appels de contact. Contact lourd (hard) : l'ennemi t'engage, ou va le faire. Tu cries l'alerte et l'orientation : « Contact ! Nord-ouest ! » Ensuite tu tires tout de suite; description et information viennent quand tu peux, entre deux rafales. Contact léger (soft) : il ne t'a pas vu, il n'y a pas de tir. Tu as le temps, tu donnes les quatre parties : « Contact ! Azimut 321 ! Patrouille de quatre ! 300 mètres, ils ne nous ont pas vus. » Ensuite tu le gardes en joue, tu ne tires pas et tu attends les ordres."><figcaption></figcaption></figure>

{% content-ref url="../soldat/mouvement-et-reaction-au-contact.md" %}
[mouvement-et-reaction-au-contact.md](../soldat/mouvement-et-reaction-au-contact.md)
{% endcontent-ref %}

***

## L'ACE report

**ACE** = **A**mmo / **C**asualties / **E**quipment.

Une façon rapide de transmettre l'état d'un soldat ou d'une équipe, sans détails complexes et au final peu utiles. Sur la radio, on dit « médical » pour les casualties.

Quand ton TL demande un ACE, chacun répond dans l'ordre d'affichage avec l'ammo et le médical, et ajoute l'équipement seulement si quelque chose a changé. Ton TL combine les réponses et donne un rapport concis au SL.

> **SL**, sur la longue portée : *« Spartan-1, ACE report. »*
>
> **TL** : *« Spartan-1, standby. »*
>
> **TL**, sur la 343 : *« ACE. »*
>
> **Beaulieu** : *« Ammo vert, médical vert. »*
>
> **Tremblay** : *« Ammo jaune, médical vert, LAT utilisé. »*
>
> **TL**, sur la longue portée : *« Spartan, ici Spartan-1 : ammo jaune, médical vert, 0 jetables. »*

<figure><img src="../../.gitbook/assets/ace-report.svg" alt="ACE report. A · Ammo : ce qui te reste, 6 chargeurs de réserve plus celui dans l'arme. Vert : 4 à 6 chargeurs, tout va bien. Jaune : 3 chargeurs, correct pour un engagement, pense au ravitaillement. Rouge : 1 ou 2 chargeurs, le ravitaillement devient la priorité. Noir : seulement celui dans l'arme, on redistribue dans l'équipe. C · Casualties, sur la radio on dit « médical ». Vert : tout le monde va bien et bouge. Jaune : blessés légers, encore mobiles. Rouge : au moins un blessé immobile, on le soigne ou on le porte avant de bouger. Noir : des morts, ou l'équipe ne peut plus combattre. E · Equipment : pas de couleur, seulement ce qui a changé ou manque, « LAT utilisé », « 0 jetables »."><figcaption></figcaption></figure>

### A : Ammo

Le nombre exact importe peu : c'est un **ratio**. Tu pars avec 6 chargeurs de réserve, plus celui dans l'arme. Mentionne la MG séparément si son niveau est très différent.

| Code  | Chargeurs de réserve | Signification                                        |
| ----- | -------------------- | ---------------------------------------------------- |
| Vert  | 4 à 6                | Tout va bien.                                        |
| Jaune | 3                    | Correct pour un engagement. Pense au ravitaillement. |
| Rouge | 1 ou 2               | Le ravitaillement devient la priorité.               |
| Noir  | 0                    | Seulement celui dans l'arme. On redistribue dans l'équipe. |

### C : Casualties (« médical »)

| Code  | Signification                                                        |
| ----- | -------------------------------------------------------------------- |
| Vert  | Tout le monde va bien et bouge.                                      |
| Jaune | Blessés légers, encore mobiles.                                      |
| Rouge | Au moins un blessé immobile : on le soigne ou on le porte avant de bouger. |
| Noir  | Des morts, ou l'équipe ne peut plus combattre.                       |

Un blessé qui a besoin d'un medic tout de suite, tu le dis sans attendre l'ACE.

### E : Equipment

Pas de code de couleur, et seulement si quelque chose a changé depuis le dernier engagement ou manque : *« LAT utilisé »*, *« 0 jetables »*.

***

## Plus d'information

{% content-ref url="comms-ii-procedures-radio.md" %}
[comms-ii-procedures-radio.md](comms-ii-procedures-radio.md)
{% endcontent-ref %}

{% content-ref url="landnav-i-navigation-terrestre.md" %}
[landnav-i-navigation-terrestre.md](landnav-i-navigation-terrestre.md)
{% endcontent-ref %}
