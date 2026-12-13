# Spotify Wrapped (Wavvy Wrapped 2026)

**Résolu par :** mouillekhiya

**Catégorie :** Web / Stéganographie
**Cible :** https://capture-the-wrapped.tuctf.com

## Énoncé

> Spotify Wrapped 2026 released this week and, while everyone was distracted looking for their "listening twin," it appears they might have missed a hidden CTF flag. Can you find it?

## Ma démarche

Le site est une copie d'un "Spotify Wrapped" appelé **Wavvy Wrapped 2026** : un diaporama avec les top artistes, top chansons, minutes écoutées, etc.

### Première fausse piste : le SVG

En inspectant la page, je tombe sur une icône en SVG avec un attribut `d="M3 9v6h4l5 5V4L7 9H3z..."`. J'ai cru que c'était un indice, mais en fait ça dessine juste une **icône de haut-parleur** 🔊. C'est un élément normal de l'interface. Par contre ça m'oriente vers une idée : il y a du **son** dans ce challenge.

![Le SVG du haut-parleur](images/01-svg-haut-parleur.png)

### Network vide = tout est en statique

Je vais dans l'onglet **Network** avec le filtre Fetch/XHR, et… rien. Le site ne fait aucun appel à une API. Donc les données (chansons, etc.) sont écrites directement dans les fichiers chargés par la page.

![L'onglet Network est vide](images/02-network-vide.png)

### Le faux flag dans le code source

Dans l'onglet **Elements**, je trouve un commentaire HTML laissé par un "dev" :

```html
<!-- TODO(dev): remove before launch -> TUCTF{n1c3_try_but_th1s_1s_n0t_1t} -->
```

Le texte du flag dit lui-même "nice try but this is not it" : c'est un **leurre**, à ne pas soumettre. Juste en dessous je repère la vraie piste intéressante :

```html
<audio id="player" preload="none" src="audio/t1.mp3"></audio>
```

![Le faux flag + la balise audio](images/03-source-html-faux-flag.png)

### Les fichiers audio

J'ouvre `app.js` et je cherche `mp3`. Je trouve la liste des top chansons, avec 5 fichiers de `t1.mp3` à `t5.mp3` :

![La liste des chansons dans app.js](images/04-liste-chansons.png)

Un truc saute aux yeux : la chanson "Concrete Sunrise" (`t3.mp3`) a **1337 écoutes**. `1337` = "leet" = elite en langage hacker. Dans un CTF c'est jamais un hasard, donc je pars sur `t3.mp3`.

### Analyse de t3.mp3

Je télécharge le fichier et je commence par les métadonnées :

```bash
exiftool t3.mp3
```

![exiftool sur t3.mp3](images/05-exiftool.png)

Rien d'intéressant dans les métadonnées (le `Copyright Flag: False` et l'`Encoder: LAME` sont des champs MP3 standards). Donc le secret est dans le son lui-même → **spectrogramme**.

Je génère le spectrogramme avec ffmpeg :

```bash
ffmpeg -i t3.mp3 -lavfi showspectrumpic=s=1920x1080 spectro.png
```

Et là, dans les hautes fréquences, au-dessus de la musique, il y a du texte caché :

![Spectrogramme complet](images/06-spectrogramme-complet.png)

Il est trop petit pour être lu, donc je zoome sur le passage où il apparaît (vers 45s) :

```bash
ffmpeg -ss 40 -t 25 -i t3.mp3 -lavfi showspectrumpic=s=2400x1200 zoom.png
```

![Le flag dans le spectrogramme](images/07-spectrogramme-flag.png)

## Flag

```
TUCTF{XJLAPTVNBKLEYLU}
```

## Ce que je retiens

- Dès qu'un challenge contient de l'audio, faire le spectrogramme tout de suite (Audacity en mode spectrogramme, ou `ffmpeg showspectrumpic`).
- Les faux flags dans les commentaires HTML existent pour piéger ceux qui cherchent vite fait.
- `1337` dans un tas de chiffres normaux = indice volontaire.
