# 3D Printer

**Résolu par :** mouillekhiya

**Catégorie :** Misc
**Cible :** `nc chal.tuctf.com 30003`

## Énoncé

> An employee at a fortune 100 company has been periodically visiting the companies 3D printing lounge the past week. The companies security team was tipped that this individual may be a possible insider threat trying to exfiltrate company secrets to its competitor across the street. We need your help in finding out what this employee was doing on one of the identified printers.

## Ma démarche

Je me connecte au service :

```bash
nc chal.tuctf.com 30003
```

La machine répond `Marlin 2.1.2` quand j'envoie n'importe quoi. **Marlin**, c'est le firmware très répandu des imprimantes 3D. Donc je parle à une imprimante 3D, et elle refuse mes mots en anglais (`Unknown command: "START"`).

![Connexion, Marlin répond](images/01-connexion-marlin.png)

### Le bon langage : le G-code

Les imprimantes 3D se pilotent en **G-code** : une lettre + un nombre (`G28`, `M105`, `M115`…). Je cherche dans la doc Marlin (marlinfw.org) les commandes liées à la **carte SD**, puisque l'énoncé parle de ce que l'employé a "fait" sur l'imprimante, donc probablement des fichiers imprimés.

`M20` liste les fichiers de la carte SD :

```
M20
```

![Liste des fichiers avec M20](images/02-M20-liste-fichiers.png)

```
Wrench.GCO
3dbenchy.GCO
rocky.GCO
PROJ_HAILMARY_REV_15c.GCO
PROJ_ELROND_v3.GCO
HSG_ENCL_v3_FINAL.GCO
```

Les trois premiers sont des modèles de test classiques (le Benchy est LE bateau de test des imprimantes 3D). Les trois `PROJ_...` / `HSG_...` ressemblent à des projets internes d'entreprise → c'est ce que l'employé exfiltre.

### Sélectionner et "imprimer" un fichier

- `M23 <fichier>` sélectionne un fichier
- `M24` lance l'impression (ce qui renvoie le contenu du G-code ligne par ligne)

```
M23 PROJ_ELROND_v3.GCO
M24
```

![M23 sélectionne le fichier](images/03-M23-selection.png)

L'impression renvoie des milliers de lignes de G-code. L'en-tête est généré par Cura et contient les dimensions de l'objet (très fin et plat), ce qui est bizarre pour une "pièce" :

![En-tête du G-code](images/04-entete-gcode.png)

### Récupérer les 3 fichiers dans des .txt

Comme c'est long, j'automatise la capture des 3 fichiers suspects. Premier essai raté (0 ligne, les commandes partaient trop vite). La version qui marche attend que le serveur soit prêt et laisse le temps à l'impression de défiler :

```bash
for f in PROJ_HAILMARY_REV_15c PROJ_ELROND_v3 HSG_ENCL_v3_FINAL; do
  (sleep 2; printf "M23 $f.GCO\n"; sleep 1; printf "M24\n"; sleep 90) \
    | timeout 100 nc chal.tuctf.com 30003 > $f.txt
  echo "$f.txt terminé ($(wc -l < $f.txt) lignes)"
done
```

![Recapture réussie](images/05-recapture.png)

Je nettoie les réponses de l'imprimante (`ok`, `echo`) pour avoir du G-code propre :

```bash
grep -v -E "^(ok|echo)" PROJ_ELROND_v3.txt > PROJ_ELROND_v3.gcode
```

### Visualiser le parcours de la tête

Un objet "fin et plat", c'est louche. J'ouvre les 3 `.gcode` dans un visualiseur de G-code en ligne et je regarde vue de dessus : la tête d'impression **écrit du texte**. Chaque fichier contient un morceau du flag :

| Fichier | Morceau |
|---------|---------|
| `PROJ_ELROND_v3` | `tuctf{` |
| `PROJ_HAILMARY_REV_15c` | `r3DW1r3_r360117` |
| `HSG_ENCL_v3_FINAL` | `H_Pr1N7}` |

![Partie 1 du flag](images/06-gcode-partie1.png)
![Partie 2 du flag](images/07-gcode-partie2.png)
![Partie 3 du flag](images/08-gcode-partie3.png)

> Note : au premier essai mes captures étaient coupées (impressions arrêtées trop tôt), il a fallu relancer avec un `sleep` plus long pour avoir les morceaux complets, notamment la `}` finale.

## Flag

```
TUCTF{r3DW1r3_r360117H_Pr1N7}
```

Ça se lit "Redwire regolith print" (impression 3D de régolithe, la poussière lunaire) — le projet secret exfiltré.

## Ce que je retiens

- Un service qui répond "Marlin" = imprimante 3D → ça se pilote en **G-code**.
- Les commandes SD de Marlin : `M20` (liste), `M23` (sélection), `M24` (impression).
- Un fichier de G-code n'est pas qu'un objet : visualisé, le parcours de la tête peut dessiner du texte. Toujours **voir** l'objet, pas juste lire les coordonnées.
