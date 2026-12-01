---
icon: '6'
---

# Med-I - Les premiers soins

## Le système ACE Médical

Le système médical que nous utilisons est beaucoup plus complexe que le système du jeux de base. Ça utilise les mêmes objets mais ça rajoute plusieurs fonctionalités.

Dans le but de garder ça simple, on va se concentrer principalement sur les premiers soins pour commencer.

### Les rôles&#x20;

Tout le monde peut faire les premiers soins de base — tourniquet, bandage, chest seal, gérer la position du blessé. C'est suffisant pour stabiliser quelqu'un en attendant.

Comme simple soldat c'est la que ton rôle se termine. Te faire les premier soin sur toi-même ou sur un autre joueur pour le stabiliser: le medic se chargera du reste.&#x20;

### Menu Médical - Ctrl + H

{% columns %}
{% column %}
Une façon rapide de choisir le bon traitement sans gosser avec la hotbar qui n’est pas fiable.&#x20;

Ctrl-H, choisissez l’option désirée et vous allez avoir le bon item dans vos mains.

&#x20;Suffit d’appuyer sur “R” pour vous soigner vous même, ou d’appliquer sur un blessé.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Position du blessé

{% columns %}
{% column %}
La position au sol du blessé peut avoir des effet néfaste sur sa survie.

Les options ont chacunes des avantages et des inconvénients selon la situation.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

#### Back

<table data-header-hidden><thead><tr><th width="138">Type</th><th></th></tr></thead><tbody><tr><td>Avantages</td><td>La position sur le dos permet de bien voir le patient et de procéder à un CPR. Parfait pour travailler sur un patient.</td></tr><tr><td>Inconvénient</td><td>Le patient peut avaler sa langue ou s’étouffer avec son vomis dans cette position. Important d’élever le menton ou d’utiliser un King LT.</td></tr></tbody></table>

#### Recovery position - Left/Right

Place le patient sur le côté.&#x20;

<table data-header-hidden><thead><tr><th width="138">Type</th><th></th></tr></thead><tbody><tr><td>Avantages</td><td>Empêche le patient de s’étouffer. Parfait pour un patient stabilisé mais en attente d’un medic.</td></tr><tr><td>Inconvénient</td><td>Impossible de faire un CPR et certains traitements avancés.</td></tr></tbody></table>

## Communication

Dans tous les cas, tu communiques ton état. Ton binôme doit savoir que tu es touché pour pouvoir te couvrir pendant que tu te patches. Ton TL doit être au courant pour ajuster sa stratégie, mobiliser l'autre binôme et contacter le medic si nécessaire.

### **Vocal**&#x20;

Au minimum un "Je suis touché, j'me patch !" crié à ton binôme pour une blessure mineure. Le reste peut attendre après le combat immédiat.

### **Radio**

Dès que quelqu'un est au sol ou hors combat pendant plus que quelques secondes, tu avises ton supérieur sur le 343.&#x20;

## Soins Individuels

Si tu reçois une blessure, tu es probablement en combat actif. Si tu es encore conscient, tes blessures sont relativement mineures. Que de bonnes nouvelles!&#x20;

Ta priorité est de te donner le minimum de soins pour ne pas mourir dans l'immédiat et de <mark style="color:$primary;">**gagner le combat**</mark>. Les soins supplémentaires peuvent attendre un calme dans la tempête.

En gros il y a 3 variations, selon l'intensité des contacts:

<figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>



## Secours au Blessé

Ton camarade est au sol. Il est inconscient ou hors de combat et ne peut pas se soigner lui-même. Tu as plus de temps et plus d'accès qu'en soins individuels, mais aussi plus de responsabilités. Ta priorité est de stabiliser le blessé et de le maintenir en vie le temps que le medic arrive. Tu ne cherches pas à tout régler — tu cherches à éviter qu'il meure le temps que la cavalerie arrive.

C'est ici que le concept de priorité devient important.

### Sécurité

Ton binôme est au sol. Ton premier réflexe va être de te précipiter sur lui — c'est une erreur. Un deuxième blessé empire grandement la situation.

**Assure ta sécurité et celle du blessé avant tout.** Fini le combat immédiat. Mets-le à couvert si possible, avise ton TL, et commence les soins seulement quand la situation le permet.

### Position

Commence par ranger ton arme (Tab+Z) et place la victime sur le dos pour voir l'accès nécessaire pour travailler.&#x20;

## M-A-R-C (h)

<figure><img src="../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
### Hémorragie Massive

Stoppe le sang en premier. Tourniquet sur les membres, bandage sur la tête et le torse. Fais un Check Injury pour identifier toutes les blessures et confirmer l'arrêt du saignement.

<figure><img src="../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Tip: Si tu maintiens ALT en regardant la victime tu vas non-seulement voir chacun des points d'intéraction, mais tu vas aussi voir rapidement ou se trouve les blessures.&#x20;
{% endhint %}
{% endstep %}

{% step %}
### Voies Respiratoires

* Vérifie les voies respiratoires du blessé et dégage au besoin (Clear vomit).&#x20;
* Met la tête en position arrière (lift chin).
{% endstep %}

{% step %}
### Respiration

Si tu vois "PNEUMOTHORAX" dans le Check Injury -> Applique un Chest Seal
{% endstep %}

{% step %}
### Circulation

Check pulse -> si c'est 0, c'est un arrêt cardiaque. Même si tu n'es pas certain de comment réanimer quelqun procède immédiatement à un CPR.
{% endstep %}

{% step %}
### Hypothermie

Pas simulé (pour l'instant. Muaaahahahaha).
{% endstep %}
{% endstepper %}

## CPR

{% stepper %}
{% step %}
### Position

Patient sur le dos, lift chin
{% endstep %}

{% step %}
### CPR

Perform CPR sur le torse du patient

Compte 30 compressions
{% endstep %}

{% step %}
### Check Pulse

Check pulse -> Si c'est 0, recommence.&#x20;
{% endstep %}
{% endstepper %}

<mark style="color:$primary;">**Tu as 10secs de répis après un CPR avant d'avoir besoin de recommencer.**</mark>

### Recovery

Une fois que check pulse retourne plus que 0, tu peux arrêter le CPR. Place la victime en "Recovery position" gauche ou droite pour éviter que la victime avale sa langue en attendant le medic.&#x20;

## Plus d'information

WIP \
Liens vers Medical-II et Reference

[https://anvil.acemod.org/dev/components/medical/#ace-medical-core](https://anvil.acemod.org/dev/components/medical/#ace-medical-core)
