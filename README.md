# TUCTF 2026 — Write-ups de l'équipe

On a fait le **TUCTF 2026 à trois** : **mouillekhiya**, **KYLEX** et **[J0s3ph](https://ctfd.tuctf.com/users/16)**.

Ici on a gardé les **5 challenges qu'on a trouvés les plus intéressants**, expliqués simplement. Chaque write-up se termine par une partie **« Ce que je retiens »** pour que même un débutant reparte avec une astuce.

## Challenges

| Challenge | Catégorie | Résolu par | L'astuce en une phrase |
|-----------|-----------|------------|------------------------|
| [3D Printer](./3D-Printer) | Misc | mouillekhiya | Parler G-code à une imprimante 3D et *regarder* ce qu'elle dessine |
| [Spotify Wrapped](./Spotify-Wrapped) | Web / Stégano | mouillekhiya | Le flag est caché dans le *spectrogramme* d'un MP3 |
| [DNS Exfiltration](./DNS-Exfiltration) | Forensic / Réseau | mouillekhiya | Des sous-domaines en hexadécimal, à remettre dans l'ordre |
| [Christmas Delivery](./Christmas-Delivery) | Misc | KYLEX | Se partager du carburant… à soi-même |
| [Stale Press](./Stale-Press) | Web | J0s3ph | Un WordPress jamais mis à jour = RCE |

## Ce qu'on retient du TUCTF 2026

- **Les fausses pistes font partie du jeu** : faux flag dans un commentaire HTML, backup dans `robots.txt`, SVG suspect. Il faut savoir lâcher une piste.
- **Le flag n'est pas toujours là où on le lit** : il fallait *visualiser* un fichier d'impression et *voir* un fichier audio.
- **Les petits détails trahissent tout** : `1337` écoutes, un `7d` (= `}`) en fin de sous-domaine, un code écrit sur un logo.
- **Penser comme un attaquant**, c'est tester ce que le développeur n'a pas prévu : s'envoyer quelque chose à soi-même, viser une version jamais mise à jour.

## Environnement

- Kali Linux (Wireshark, tshark, ffmpeg, exiftool, netcat, wpscan…)
- Un navigateur avec les outils de dev (F12)
- CyberChef et un visualiseur de G-code en ligne

> Les flags sont laissés dans les write-ups puisque le CTF est terminé.
