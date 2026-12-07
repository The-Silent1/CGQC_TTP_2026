---
icon: '6'
---

# Med I - Les premiers soins

## Bases

### Le système ACE Médical

Le système médical que nous utilisons est beaucoup plus complexe que le système du jeu de base. Ça utilise les mêmes objets mais ça rajoute plusieurs fonctionnalités.

Dans le but de garder ça simple, on va se concentrer principalement sur les premiers soins pour commencer.

### Les rôles

Tout le monde peut faire les premiers soins de base : tourniquet, bandage, chest seal, gérer la position du blessé. C'est suffisant pour stabiliser quelqu'un en attendant.

Comme Cadet ou Soldat, c'est là que ton rôle se termine : faire les premiers soins sur toi-même ou sur un autre joueur pour le stabiliser. Le medic se chargera du reste.

### Menu médical - Ctrl+H

{% columns %}
{% column %}
Une façon rapide de choisir le bon traitement sans gosser avec la hotbar qui n'est pas fiable.

Ctrl+H, choisis l'option désirée et tu vas avoir le bon item dans les mains.

Il suffit d'appuyer sur R pour te soigner toi-même, ou d'appliquer sur un blessé.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/image (21).png" alt="Le menu médical, ouvert avec Ctrl+H"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Ton IFAK

Ton IFAK contient tout ce qu'il faut pour les premiers soins (contenu dans [Arsenal et loadouts](arsenal-et-loadouts.md)) :

* **Tourniquets et field dressings :** arrêter les saignements (voir Hémorragie massive plus bas).
* **Chest seals :** traiter un pneumothorax.
* **Splints :** immobiliser une fracture, une fois les saignements arrêtés.
* **Ammonium carbonate :** réveiller un blessé inconscient, une fois qu'il est stabilisé.

### Position du blessé

{% columns %}
{% column %}
La position au sol du blessé peut avoir des effets néfastes sur sa survie.

Les options ont chacune des avantages et des inconvénients selon la situation.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/image (25).png" alt="Les options de position du blessé : sur le dos, recovery position gauche ou droite"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

#### Back

<table data-header-hidden><thead><tr><th width="138">Type</th><th></th></tr></thead><tbody><tr><td>Avantages</td><td>La position sur le dos permet de bien voir le patient et de procéder à un CPR. Parfait pour travailler sur un patient.</td></tr><tr><td>Inconvénient</td><td>Le patient peut avaler sa langue ou s'étouffer avec son vomi dans cette position. Important de garder le menton relevé (lift chin). Le medic peut ensuite poser un King LT.</td></tr></tbody></table>

#### Recovery position - Left/Right

Place le patient sur le côté.

<table data-header-hidden><thead><tr><th width="138">Type</th><th></th></tr></thead><tbody><tr><td>Avantages</td><td>Empêche le patient de s'étouffer. Parfait pour un patient stabilisé mais en attente d'un medic.</td></tr><tr><td>Inconvénient</td><td>Impossible de faire un CPR et certains traitements avancés.</td></tr></tbody></table>

## Communication

Dans tous les cas, tu communiques ton état. Ton binôme doit savoir que tu es touché pour pouvoir te couvrir pendant que tu te patches. Ton TL doit être au courant pour ajuster sa stratégie, mobiliser l'autre binôme et contacter le medic si nécessaire.

### Vocal

Au minimum un _« Je suis touché, j'me patch! »_ crié à ton binôme pour une blessure mineure. Le reste peut attendre après le combat immédiat.

### Radio

Dès que quelqu'un est au sol ou hors combat pendant plus que quelques secondes, tu avises ton supérieur sur la 343 : _« Ici Beaulieu, Tremblay est au sol, je commence les soins. »_

## Soins individuels

Si tu reçois une blessure, tu es probablement en combat actif. Si tu es encore conscient, tes blessures sont relativement mineures. Que de bonnes nouvelles!

Ta priorité est de te donner le minimum de soins pour ne pas mourir dans l'immédiat et de <mark style="color:$primary;">**gagner le combat**</mark>. Les soins supplémentaires peuvent attendre un calme dans la tempête.

En gros il y a 3 variations, selon l'intensité des contacts :

<figure><img src="../../.gitbook/assets/soins-individuels-scenarios.svg" alt="Soins individuels, trois scénarios selon l'intensité du contact. Scénario 1, contact direct et létal : continue de te battre; ignore la douleur, tu gères ça après; gagne le combat d'abord. Scénario 2, contact direct, quelques secondes de couverture : 1. tourniquet sur le membre, stoppe le saignement, 10 s max, tête ou torse : bandage direct; 2. retourne au combat, le tourniquet tient, bandage dès que possible, appelle un medic. Scénario 3, contact indirect, une minute ou deux : 1. tourniquet sur le membre si pas déjà fait, tête ou torse : bandage direct; 2. bandage permanent, remplace le tourniquet par un bandage, puis retire-le; 3. Check Injury, confirme l'arrêt du saignement, pas de « bleeding » : bon signe."><figcaption></figcaption></figure>

## Secours au blessé

Ton camarade est au sol. Il est inconscient ou hors de combat et ne peut pas se soigner lui-même. Tu as plus de temps et plus d'accès qu'en soins individuels, mais aussi plus de responsabilités. Ta priorité est de stabiliser le blessé et de le maintenir en vie le temps que le medic arrive. Tu ne cherches pas à tout régler : tu cherches à éviter qu'il meure le temps que la cavalerie arrive.

C'est ici que le concept de priorité devient important.

### Sécurité

Ton binôme est au sol. Ton premier réflexe va être de te précipiter sur lui : c'est une erreur. Un deuxième blessé empire grandement la situation.

**Assure ta sécurité et celle du blessé avant tout.** Termine d'abord le combat immédiat. Mets-le à couvert si possible, avise ton TL, et commence les soins seulement quand la situation le permet.

### Position

Range ton arme (Tab+Z) et place le blessé sur le dos pour avoir accès à toutes ses blessures.

### MARCH

<figure><img src="../../.gitbook/assets/march.svg" alt="Priorités MARCH, dans l'ordre : M, hémorragie massive (tourniquet, bandage); A, voies aériennes (clear vomit, lift chin); R, respiration (chest seal); C, circulation (check pulse, CPR si 0); H, hypothermie (pas simulé). Ctrl+H : menu médical. Check Injury pour confirmer l'état. Appelle le medic dès que possible."><figcaption></figcaption></figure>

{% stepper %}
{% step %}
#### Hémorragie massive

Stoppe le sang en premier. Tourniquet sur les membres, bandage sur la tête et le torse. Fais un Check Injury pour identifier toutes les blessures et confirmer l'arrêt du saignement.

Dès que tu as le temps, remplace les tourniquets par des bandages et retire-les : un tourniquet laissé en place cause de la douleur au patient.

<figure><img src="../../.gitbook/assets/image (32).png" alt="Points d'interaction sur un blessé, visibles en maintenant ALT : les blessures ressortent en couleur"><figcaption></figcaption></figure>

{% hint style="info" %}
Si tu maintiens ALT en regardant la victime, tu vas non seulement voir chacun des points d'interaction, mais tu vas aussi voir rapidement où se trouvent les blessures.
{% endhint %}
{% endstep %}

{% step %}
#### Voies aériennes

* Vérifie les voies respiratoires du blessé et dégage au besoin (Clear vomit).
* Mets la tête en position arrière (lift chin).
{% endstep %}

{% step %}
#### Respiration

Si tu vois « PNEUMOTHORAX » dans le Check Injury : applique un chest seal.
{% endstep %}

{% step %}
#### Circulation

Check pulse : si c'est 0, c'est un arrêt cardiaque. Même si tu n'es pas certain de comment réanimer quelqu'un, procède immédiatement à un CPR.
{% endstep %}

{% step %}
#### Hypothermie

Pas simulé pour l'instant.
{% endstep %}
{% endstepper %}

### CPR

{% stepper %}
{% step %}
#### Position

Patient sur le dos, lift chin.
{% endstep %}

{% step %}
#### CPR

Perform CPR sur le torse du patient.

Fais 30 compressions, en les comptant toi-même : regarde l'animation et compte les poussées.
{% endstep %}

{% step %}
#### Check pulse

Check pulse : si c'est 0, recommence.
{% endstep %}
{% endstepper %}

<mark style="color:$primary;">**Après un CPR, tu as 10 secondes pour vérifier le pouls (check pulse). Si c'est encore 0, recommence.**</mark>

#### Recovery

Une fois que check pulse retourne plus que 0, tu peux arrêter le CPR. Place la victime en « Recovery position » gauche ou droite pour éviter que la victime avale sa langue en attendant le medic.

## Plus d'information

[https://anvil.acemod.org/dev/components/medical/#ace-medical-core](https://anvil.acemod.org/dev/components/medical/#ace-medical-core)

{% hint style="info" %}
Cette matière est évaluée à la certification [C-MED-1 · Médical I](certifications/c-med-1-medical-i/README.md).
{% endhint %}
