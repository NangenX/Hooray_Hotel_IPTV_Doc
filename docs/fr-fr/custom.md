# Paramètres personnalisés

> Introduction

![Custom Setting](_images/custom/custom_1.png)

Dans le menu `Custom`, l'administrateur configure les messages de bienvenue, la commande de repas en ligne et les informations sur les points d'intérêt.

## Welcome Words

> Introduction

![Welcome Word](_images/custom/custom_2.png)

`Welcome Words` est le message de bienvenue affiché sur la TV après le check-in du client, par exemple `Dear Mr. Smith, welcome to Ocean View Hotel`. Le message est rédigé une fois sous forme de modèle, puis copié dans la chambre au moment du check-in. Ce n'est pas un réglage permanent : le check-out l'efface automatiquement.

> **Remarque**
> `Welcome Words` est le texte de l'écran d'accueil. `Welcome Background`, dans `System`, est l'image de fond de ce texte. Ils se configurent sur deux pages différentes et sont indépendants.

### Quand le message s'affiche

Le message n'apparaît sur la TV que si les trois conditions suivantes sont réunies :

1. Un modèle existe et la chambre y est sélectionnée.
2. Le modèle TV est activé et contient un composant `Welcome Words` sur la page d'accueil.
3. La chambre est enregistrée en check-in.

### Étape 1 - Créer le modèle

Cliquez sur `Add`.

![Welcome Word - Add](_images/custom/custom_3.png)

<font color="red">**ID**</font> : numéro d'ordre du modèle. Il **n'est pas** généré par le système et doit être saisi manuellement : `1`, `2`, `3`, etc. La liste est triée selon ce numéro et le check-in automatique du PMS utilise toujours le modèle dont l'ID est le plus petit. Si le champ est laissé vide, l'enregistrement est sauvegardé avec un ordre invalide (`-1`) et passe en première position : il risque alors d'être appliqué à tous les check-in automatiques.

<font color="red">**Clients**</font> : les chambres autorisées à utiliser ce message. Une chambre non sélectionnée ici ne trouvera pas ce modèle dans sa liste de check-in.

<font color="red">**Welcome Words**</font> : le texte du message. Utilisez `%s%` une seule fois, à l'endroit où doit apparaître le nom du client : par exemple `Dear %s%, welcome to our hotel`. La page de check-in ne remplace que la première occurrence. Le champ anglais est rempli automatiquement avec le même texte ; il n'y a pas de version anglaise distincte à maintenir.

### Étape 2 - Placer le composant dans le modèle TV

> **Remarque : modèles activés uniquement**
> Cette étape ne concerne que les modèles activés. Dans `Template List`, le modèle activé est celui sur lequel vous avez cliqué sur `Apply`, et le serveur n'envoie que ce modèle à la TV. Si aucun modèle n'est activé, la TV utilise son écran de bienvenue intégré et affiche le message automatiquement : cette étape peut être ignorée.

Pour un modèle activé, ouvrez `Template Setting`, éditez-le et glissez le composant `Welcome Words` à l'emplacement souhaité.

<!-- 📷 Capture à ajouter : composant Welcome Words dans l'éditeur de modèle -->

Sur un modèle activé, sans ce composant le message ne s'affiche pas sur la TV, même si le modèle et la chambre sont correctement configurés.

### Étape 3 - Effectuer le check-in

Ouvrez `Room Status`, cliquez sur `Check in` pour la chambre, saisissez le nom du client puis choisissez un message dans la liste déroulante. La liste ne contient que les modèles dont le champ `Clients` inclut cette chambre.

Le nom du client est inséré dans `%s%` dès la saisie, et modifier le nom réapplique le modèle sélectionné (les modifications manuelles du texte sont écrasées).

Si aucun modèle n'est sélectionné pour la chambre, la liste est vide ; l'administrateur peut alors saisir le message directement dans la zone de texte.

### Étape 4 - Effectuer le check-out

Le check-out efface le message de la chambre. Le modèle reste dans la liste et peut servir au client suivant.

### Check-in automatique depuis le PMS

Lorsque le check-in provient du PMS ou de l'interface middleware et non du panneau d'administration, la sélection `Clients` est ignorée : le système applique toujours le modèle dont l'`ID` est le plus petit, quelle que soit la chambre associée. Conservez au moins un message correct pour toutes les chambres (par exemple `Dear %s%, welcome to our hotel`) et donnez-lui le plus petit ID.

### Autorisations

Le menu est contrôlé par quatre étiquettes d'autorisation : `welcome_word` (consultation), `welcome_word_add`, `welcome_word_edit` et `welcome_word_delete`. Voir `Authority Setting` pour les attribuer aux rôles.


## Food Type

> Introduction

![Food Type](_images/custom/custom_4.png)

Créer des catégories d'aliments pour distinguer les menus.

Cliquez sur `Add` pour ajouter une catégorie.

![Food Type - Add](_images/custom/custom_5.png)

<font color="red">**ID**</font> : généré par le système.

<font color="red">**Name**</font> : nom de la catégorie.

## Food

> Introduction

![Food](_images/custom/custom_6.png)

Liste des plats réservables (image, nom, prix, catégorie, description, nombre de réservations). Ajout, édition, suppression possibles.

Cliquez sur `Add` pour ajouter un plat.

![Food - Add](_images/custom/custom_7.png)

<font color="red">**Image**</font> : téléverser l'image (PNG/JPG) du plat.

<font color="red">**Name**</font> : nom affiché.

<font color="red">**Price($)**</font> : prix du plat.

<font color="red">**Food Type**</font> : catégorie du plat.

<font color="red">**Description**</font> : description visible côté client.

## Scenery

> Introduction

![Scenery](_images/custom/custom_8.png)

Ajouter des images et descriptions pour présenter les installations, services ou attractions proches.

Cliquez sur `Add` pour créer une fiche.

![Scenery - Add](_images/custom/custom_9.png)

Téléversez l'image d'aperçu et le titre, puis soumettez. Ajoutez ensuite des images détaillées et du texte via l'icône plus.

![Scenery - Add2](_images/custom/custom_10.png ':size=40%') ![Scenery - Add3](_images/custom/custom_11.png ':size=40%')

## Arrière-plan vidéo

> Introduction

![Video Background](_images/custom/custom_12.png ':size=80%')

Dans `Video Background`, activez la fonction puis importez un fichier MP4 (vidéo H.264, audio AAC). Les terminaux téléchargent et lisent automatiquement la vidéo en fond.

Cliquez sur `Add` pour créer un nouvel arrière-plan vidéo.

![Video Background - Add](_images/custom/custom_13.png ':size=80%')

<font color="red">**Video**</font> : choisir le fichier MP4 conforme (H.264/AAC).
<font color="red">**Clients**</font> : sélectionner le groupe ou le terminal concerné.

<font color="red">**Description**</font> : décrire l'opération ou le média.
