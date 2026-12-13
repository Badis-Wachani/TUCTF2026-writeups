# Stale Press

**Résolu par :** [J0s3ph](https://ctfd.tuctf.com/users/16)

**Catégorie :** Web

## TL;DR

Le blog du club de robotique tourne sur une **version obsolète de WordPress**. `wpscan` révèle la version, qui est vulnérable à un exploit public (**wp2shell**) donnant un **RCE**. À la racine `/`, un binaire `readflag` donne le flag.

## Ma démarche

### 1. Reconnaissance : attention au piège

En fouillant le site, `robots.txt` référence un fichier de **backup** qui contient un mot de passe de base de données. Ça a l'air énorme… mais ça ne mène nulle part. C'est un **red herring** (fausse piste).

Le site est un WordPress, donc on passe à une énumération spécialisée.

### 2. Énumération avec wpscan

`wpscan` est un scanner fait pour WordPress. En mode agressif :

```bash
wpscan --url http://<cible> --enumerate vp,vt,u --plugins-detection aggressive --api-token <token>
```

- `vp` : plugins vulnérables
- `vt` : thèmes vulnérables
- `u` : utilisateurs

Beaucoup d'infos remontent (utilisateurs, thème, plugins), mais **l'info utile est la version de WordPress**.

### 3. Exploitation : wp2shell

Cette version est vulnérable à **wp2shell**, un exploit public. En le lançant, on obtient directement une **exécution de code à distance (RCE)** : un shell sur le serveur en tant que `www-data`.

### 4. Récupération du flag

Depuis le shell, il y a beaucoup de pistes, mais la bonne est à la racine `/` : un fichier exécutable `readflag`.

```bash
cd /
./readflag
```

## Flag

```
TUCTF{n0b0dy_upd4t3d_th3_r0b0t1cs_bl0g}
```

« Nobody updated the robotics blog », ce qui résume bien le challenge.

## Remédiations

- **Mettre à jour** WordPress, ses thèmes et ses plugins.
- Ne jamais laisser de backup (`*.bak`, `*~`, `.sql`) dans le webroot, et encore moins le référencer dans `robots.txt`.
- Appliquer le moindre privilège pour `www-data` et éviter les binaires setuid inutiles.

## Ce que je retiens

- Sur un CMS, commencer par trouver **la version** et chercher les exploits publics.
- Un mot de passe trouvé trop facilement n'est pas forcément la solution.
