---
icon: '5'
---

# Navigation terrestre

Dans Reforger, <mark style="color:$primary;">**la carte n'affiche pas ta position**</mark>. En mission, tu as souvent un ATAK sur la poitrine, avec le suivi des forces amies (BFT), ou un DAGR. Mais tu ne peux pas compter dessus : à la formation et à la certification de navigation, tu as seulement la carte et la boussole. Tu dois savoir où tu es avec la carte, la boussole et le terrain. C'est une compétence de base pour tout le monde, pas seulement pour les leaders.

## Lire la carte

### Les coordonnées

N'importe quel point de la carte peut être désigné par ses **coordonnées** (*grid*). Une coordonnée à **6 chiffres** désigne un carré de 100 m × 100 m :

<mark style="color:$primary;">**054 212**</mark>

* **Les 3 premiers chiffres** : l'axe horizontal, lu en bas ou en haut de la carte. On les lit **en premier**.
* **Les 3 derniers chiffres** : l'axe vertical, lu sur les côtés de la carte.

Truc : **on entre dans la maison avant de monter l'escalier**. L'horizontale avant la verticale.

On peut être plus précis avec 8 chiffres (10 m × 10 m), voire 10 chiffres (1 m × 1 m).

<figure><img src="../../.gitbook/assets/nav-coordonnees.svg" alt="Les coordonnées : une grille de carrés de 100 m. On lit d'abord l'axe horizontal, en bas de la carte (054), puis l'axe vertical, sur le côté (212). Le carré 054 212 est mis en évidence. La maison avant l'escalier. 6 chiffres désignent un carré de 100 m; 8 chiffres, 10 m."><figcaption></figcaption></figure>

### Le relief

* **Lignes de contour** : chaque ligne relie des points de même altitude. Lignes serrées : pente raide. Lignes espacées : terrain plat ou pente douce. L'intervalle entre deux lignes change selon la map et le niveau de zoom.
* **Points d'élévation** : les chiffres sur la carte donnent l'altitude d'un point précis, souvent au sommet d'une colline ou au fond d'une vallée. Avec les lignes de contour, ils te donnent une bonne idée du relief.

<figure><img src="../../.gitbook/assets/nav-relief.svg" alt="Le relief : une colline sur la carte et vue de côté. Du côté où les lignes de contour sont serrées, la pente est raide; du côté où elles sont espacées, la pente est douce. Chaque ligne relie des points de même altitude."><figcaption></figcaption></figure>

***

## La boussole

Sors ta boussole avec <mark style="color:$primary;">**K**</mark>, ou ton raccourci (voir [Keybinds](../cadet/keybinds.md)). Elle est graduée en **degrés**, de 0 à 359, avec les points cardinaux : N, NE, E, SE, S, SO, O, NO.

Pour une lecture précise, vise avec la boussole (<mark style="color:$primary;">**clic droit**</mark>) et aligne le fil du viseur sur ton repère.

Le radar DUI en bas de ton écran te donne aussi ta direction d'un coup d'œil (voir [Travail d'équipe](../soldat/le-binome-et-le-fireteam.md)).

### L'azimut : précis, mais relatif

Un azimut est très précis, mais **il n'est utile qu'à ceux qui sont proches de toi**. Si tu vois un ennemi à 20° et que ton coéquipier est 100 m à l'ouest, ton azimut ne lui sert à rien. Dis *« 20 degrés de ma position »*, ou donne plutôt un repère sur le terrain.

### L'azimut inverse

Pour revenir sur tes pas ou indiquer la direction opposée :

* Moins de 180 : **azimut + 180** (70 → 250)
* 180 ou plus : **azimut − 180** (300 → 120)

<figure><img src="../../.gitbook/assets/nav-azimut-inverse.svg" alt="L'azimut inverse, en degrés. Sur la boussole, l'azimut 70 et son inverse 250 pointent dans des directions opposées. Moins de 180 : ajoute 180 (70 donne 250). 180 ou plus : enlève 180 (300 donne 120). L'inverse pointe dans la direction opposée : pour revenir sur tes pas."><figcaption></figcaption></figure>

### Les mils

Une graduation plus fine : **6400 mils** pour un tour au lieu de 360°. Ta boussole est en degrés : en navigation, travaille en degrés. Les mils servent surtout aux appuis, comme les mortiers.

***

## Les outils de la carte

### Le rapporteur

Quand la carte est ouverte, un bouton fait apparaître le **rapporteur**. Il mesure l'azimut entre deux points, en degrés et en mils, et sa **règle** mesure la distance.

### Tes lignes

Tu peux tracer des lignes sur ta carte. Elles sont **privées** : toi seul les vois. Pour partager une ligne avec ton équipe, trace-la sur ton ATAK.

### Les marqueurs

À la formation de navigation, on n'utilise pas de marqueurs partagés. En mission :

* **Garde le texte court et clair.**
* **N'encombre pas la carte de tout le monde** : les marqueurs visibles par tous servent surtout au commandement.

***

## Se localiser

La carte ne te montre pas où tu es : tu le déduis.

1. **Associe la carte au terrain.** Repère autour de toi ce que tu peux trouver sur la carte : une colline, une route, un croisement, un bâtiment, une rivière. Oriente-toi, puis cherche sur la carte l'endroit d'où tu verrais la même chose.
2. **Si ça ne suffit pas, fais une résection.** Choisis deux repères que tu vois et que tu trouves sur la carte. Prends l'azimut vers chacun, calcule l'inverse, et trace ces lignes à partir des repères. Tu es là où elles se croisent (voir l'image plus bas).

***

## Aller d'un point à un autre

{% stepper %}
{% step %}

### Sur la carte

Avec le rapporteur, mesure l'**azimut** et la **distance** de ta position jusqu'à ta destination.
{% endstep %}

{% step %}

### Démarre tes ranger beads

Les **ranger beads** comptent la distance pour toi : elles avancent d'une bille tous les 100 m. Mets-les dans un emplacement de ton équipement rapide, sors-les avec la touche de chiffre correspondante et <mark style="color:$primary;">**maintiens R**</mark> : tu peux les démarrer, les consulter ou les remettre à zéro. Démarre-les au départ.
{% endstep %}

{% step %}

### Marche à l'azimut

Prends l'azimut à la boussole et choisis un repère sur cette ligne (un arbre, un rocher, un bâtiment). Marche jusqu'à lui, puis choisis le suivant. Quand une route, une rivière ou une crête suit ton chemin, longe-la.
{% endstep %}

{% step %}

### Vérifie

Consulte tes ranger beads (maintiens R) : le nombre de billes te dit combien de centaines de mètres tu as faites. Compare avec la carte et le terrain. Si tu ne vois pas ta destination à la distance prévue, arrête-toi et localise-toi.
{% endstep %}
{% endstepper %}

***

## Trouver une position par intersection

Pour localiser un point **éloigné ou inaccessible**, une position ennemie ou une zone dangereuse, à partir d'au moins deux positions connues (trois, c'est mieux).

{% stepper %}
{% step %}

### Première position

D'une position connue, prends l'**azimut** vers le point inconnu avec ta boussole.
{% endstep %}

{% step %}

### Trace la ligne

Sur ta carte, trace une ligne à partir de ta position, dans cet azimut.
{% endstep %}

{% step %}

### Deuxième position

Déplace-toi vers une deuxième position connue et recommence.
{% endstep %}

{% step %}

### L'intersection

Le point inconnu est là où les lignes se croisent. Détermine sa coordonnée.
{% endstep %}
{% endstepper %}

<figure><img src="../../.gitbook/assets/nav-intersection.svg" alt="Intersection et résection, sur la carte. Intersection : de deux positions connues, tu prends l'azimut vers un point éloigné (35 et 330) et tu traces les lignes; l'ennemi est là où elles se croisent. Résection : tu prends l'azimut vers deux repères que tu vois sur la carte (330 et 35), tu traces leurs inverses (150 et 215) à partir des repères; tu es là où elles se croisent. Deux lignes suffisent, trois c'est mieux."><figcaption></figcaption></figure>

{% hint style="info" %}
L'intersection est souvent faite par deux soldats à deux positions différentes en même temps. Chacun donne son azimut et sa position, et le leader trace les deux lignes sur sa carte. En mission, il peut les partager sur l'ATAK.
{% endhint %}
