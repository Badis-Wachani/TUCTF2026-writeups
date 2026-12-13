# DNS Exfiltration

**Résolu par :** mouillekhiya

**Catégorie :** Forensic / Network
**Fichier fourni :** `dns_stuff.pcap`

## Énoncé

> I found these weird dns packets going out of my ordering website. Are they trying to hide a message?

## Ma démarche

On me donne une capture réseau et on me parle de paquets DNS bizarres qui sortent d'un site. Ça sent l'**exfiltration de données par DNS** : quand quelqu'un cache des infos dans les requêtes DNS pour les faire sortir discrètement d'un réseau.

J'ouvre le `.pcap` dans Wireshark. Il n'y a que 5 paquets DNS, tous envoyés de `192.168.1.50` vers `8.8.8.8`, et à chaque fois une requête vers un sous-domaine de `ordering.com` :

![Les paquets DNS dans Wireshark](images/01-wireshark-packets.png)

Les noms demandés sont bizarres :

```
54554354467b776f.ordering.com
775f64306e315f79.ordering.com
773152337340726b.ordering.com
7d.ordering.com
6f335f6c3056335f.ordering.com
```

Le sous-domaine ne contient que des caractères `0-9` et `a-f` → c'est de l'**hexadécimal**. Et un détail me met la puce à l'oreille : `7d`, c'est `}` en ASCII, donc la fin d'un flag. Donc chaque requête cache un morceau du flag encodé en hex.

### Le piège : l'ordre des paquets

En regardant la colonne **Time**, je vois que les paquets ne sont **pas dans l'ordre d'arrivée** par rapport à leur numéro. Le paquet n°5 (`0.001000`) arrive avant le n°3 (`0.001345`). Il faut donc trier par le temps, pas par le numéro de trame.

Dans l'ordre chronologique :

| Time | Hex | ASCII |
|------|-----|-------|
| 0.000000 | `54554354467b776f` | `TUCTF{wo` |
| 0.000593 | `775f64306e315f79` | `w_d0n1_y` |
| 0.001000 | `6f335f6c3056335f` | `o3_l0V3_` |
| 0.001345 | `773152337340726b` | `w1R3s@rk` |
| 0.001743 | `7d` | `}` |

### Extraction automatique (tshark)

Au lieu de le faire à la main, on peut tout sortir avec tshark en triant par le temps :

```bash
tshark -r dns_stuff.pcap -Y "dns.flags.response == 0" \
  -T fields -e frame.time_relative -e dns.qry.name \
  | sort -n | awk -F. '{print $1}' | cut -d' ' -f2 \
  | tr -d '\n' | xxd -r -p
```

(Le plus simple reste de recoller les 5 blocs hex dans l'ordre et de les passer dans **CyberChef → From Hex**.)

## Flag

```
TUCTF{wow_d0n1_yo3_l0V3_w1R3s@rk}
```

Ça se lit en leet : "wow don't you love wireshark".

## Ce que je retiens

- Des sous-domaines aléatoires dans des requêtes DNS = souvent de l'exfiltration.
- Que des caractères `0-9 a-f` = hexadécimal. `7b` = `{` et `7d` = `}` sont des repères pratiques pour un flag.
- Toujours se fier au **temps** des paquets et pas à leur numéro de trame.
