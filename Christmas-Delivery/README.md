# Christmas Delivery

**Résolu par :** KYLEX

**Catégorie :** Misc

## Énoncé

On contrôle un livreur dans un jeu sur le thème de Noël. Il doit amener un colis d'un point A à un point B… mais il n'a **pas assez de carburant** pour y arriver.

Le jeu propose quatre commandes :

- `Move` : se déplacer (consomme du carburant)
- `Stop` : arrêter le véhicule
- `Status` : voir l'état du joueur et des autres livreurs
- `Share fuel` : donner du carburant à un autre livreur

## Ma démarche

### 1. Comprendre le partage de carburant

`Share fuel` semblait être la seule façon d'avoir plus de carburant. Pour l'utiliser, il faut trois infos :

- le numéro du livreur destinataire
- la quantité de gallons à transférer
- le **Yard Code** du postier

La commande `Status` donne les numéros des livreurs, **y compris le mien**.

### 2. Trouver le Yard Code

Il manquait le Yard Code. En observant le décor du point de départ, j'ai vu un code **écrit sur le logo de la base**. J'ai supposé que c'était lui, et c'était le bon.

### 3. L'astuce : se partager du carburant à soi-même

Les autres livreurs étaient trop loin pour que je puisse les rejoindre. J'ai donc essayé quelque chose d'absurde : faire un partage **vers mon propre numéro**, avec le Yard Code et une quantité de carburant.

Le serveur a accepté… et **mon carburant a doublé** !

### 4. Le flag

Avec ce carburant en plus, j'ai pu aller jusqu'au point B, terminer la livraison et récupérer le flag.

## Pourquoi ça marche ?

Le serveur ne vérifie pas que **l'expéditeur et le destinataire sont différents**. Un transfert vers soi-même crée donc du carburant à partir de rien.

C'est une **faille de logique métier**. Imagine un virement bancaire vers ton propre compte qui doublerait ton solde.

**Correction :** côté serveur, refuser tout transfert où `expéditeur == destinataire`.

## Ce que je retiens

- Toujours tester les cas « absurdes » : s'envoyer quelque chose à soi-même, une quantité négative, zéro…
- Bien observer le décor : un code sur un logo peut être une vraie info.
- Côté développeur, les règles métier doivent être vérifiées **côté serveur**, jamais en supposant que l'utilisateur fera « comme prévu ».
