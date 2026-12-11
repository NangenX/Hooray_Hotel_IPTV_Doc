# Gestion des clients

> Introduction

![Client Menu](_images/client/client_1.png ':size=40%')

Dans le `Client Menu`, l'administrateur configure les informations d'équipement via `Room Category`, `Room Information` et `Room Status`, puis gère les arrivées/départs des clients.

## Room Category

> Introduction

![Room Category](_images/client/client_2.png ':size=80%')

Créer des catégories logiques (par étage ou usage). Exemple : équipements du 1er étage → catégorie `L1`.

Cliquez sur `Add` pour créer une catégorie.

![Room Category - Add](_images/client/client_3.png ':size=80%')

1. <font color="red">**Group Name**</font> : nom de la catégorie.

## Room Information

> Introduction

![Room Information](_images/client/client_4.png ':size=80%')

Page listant tous les terminaux en ligne/hors ligne. On peut gérer le nom du terminal et voir sa catégorie, le numéro de chambre et autres infos.

Cliquez sur `Add` pour créer une fiche terminal.

![Room Information - Add](_images/client/client_5.png ':size=40%') ![Room Information - Edit](_images/client/client_6.png ':size=40%')

<font color="red">**MAC Address**</font> : ajouter manuellement le MAC si le terminal n'est pas découvert automatiquement. Sinon, il est en lecture seule.

<font color="red">**IP**</font> : dernière IP vue en ligne.

<font color="red">**Room Name**</font> : nom de la chambre associée.

<font color="red">**Room Category**</font> : catégorie de chambre associée.

<font color="red">**WiFi**</font> : activation du hotspot et configuration SSID/mot de passe (fonction désormais indisponible sur Android).

## Room Status

> Introduction

![Room Status](_images/client/client_7.png ':size=80%')

Permet d'enregistrer les arrivées/départs. Pour un appareil non check-in, on voit l'historique client/consommation. Pour un appareil check-in, on peut gérer commandes en ligne, consommations, infos invité, historiques et check-out.

![Room Status Check-In Status](_images/client/client_8.png ':size=50%')

<font color="red">**Request**</font> : ouvre la page de réservation en cours pour valider ou supprimer la commande (retour d'état dans l'app hôtel).

<font color="red">**Consume**</font> : affiche les consommations déjà passées depuis l'app.

<font color="red">**Edit**</font> : modifier le nom de l'invité et le message de bienvenue.

<font color="red">**Records**</font> : voir l'historique check-in/out et les consommations.

<font color="red">**Check-Out**</font> : met l'appareil en état départ (services indisponibles).

![Room Status Check-In Status](_images/client/client_9.png ':size=80%')

<font color="red">**Check-In**</font> : enregistrer l'invité (nom et message de bienvenue affiché sur l'écran). La liste des messages disponibles se configure dans `Custom Setting` → `Welcome Words`.

## Gestion des appareils

> Introduction

![Gestion des appareils](_images/client/client_10.png ':size=80%')

Dans `Informations client`, la liste des appareils est enrichie de capacités de gestion à distance. Lorsqu'un décodeur signale son état, l'administrateur peut opérer l'appareil à distance sans entrer dans la chambre, ce qui réduit considérablement le coût de maintenance informatique.

### Télémétrie de l'appareil

La liste des appareils affiche la télémétrie en temps réel signalée par chaque décodeur, notamment l'**utilisation du CPU** et l'**utilisation de la mémoire**, ce qui permet à l'administrateur de repérer rapidement les appareils présentant des problèmes de performance (ex. blocages ou forte utilisation de la mémoire).

### Détail de l'appareil

![Détail de l'appareil](_images/client/client_11.png ':size=80%')

Cliquez sur le bouton `Detail` d'un appareil pour ouvrir la fenêtre de détail. Les informations sont regroupées pour une lecture rapide :

- **Informations de l'appareil** : nom de chambre, adresse MAC, adresse IP, version de l'APK et modèle.
- **État** : appareil en ligne ou non, dernière connexion et dernière commande.
- **Historique des commandes** : les 10 dernières commandes avec leur état et leur heure. Une commande ayant renvoyé un journal affiche le bouton `View Log`.
- **View Log** : ouvre le journal dans une fenêtre séparée, sans agrandir la fenêtre de détail.
- **CPU / mémoire** : jauges avec l'utilisation remontée par l'appareil.

### Commandes de l'appareil

Le bouton de commande de chaque ligne permet de piloter l'appareil sans entrer dans la chambre :

| Commande | Description |
|---|---|
| **reboot** | Redémarre l'appareil à distance. |
| **clear_guest_data** | Efface les données client des applications tierces (session et cache Netflix/YouTube, etc.). Les paquets nettoyés sont définis par la liste blanche de nettoyage au départ dans `Room Information`. |
| **get_telemetry** | Demande à l'appareil de remonter immédiatement son état (CPU/mémoire). |
| **get_logs** | Demande le journal de l'appareil (jusqu'à 100 Ko). Le contenu se consulte avec `View Log` dans l'historique. |

**État des commandes** : `Pending` (en file, pas encore prise) -> `Sent` (envoyée) -> `Success` ou `Failed`. Une commande jamais prise passe en `Expired`.

> **Remarque** : les boutons des fonctions non déclarées par l'appareil sont désactivés ; `reboot` reste toujours disponible. Les fonctions sont déclarées par l'appareil lui-même : un appareil qui ne les a jamais remontées ne permet que `reboot`.

> **Remarque** : le check-in d'une chambre annule ses commandes en attente, afin qu'une opération préparée pour le client précédent ne s'exécute pas sur le nouveau.

### Nettoyage manuel groupé

![Nettoyage manuel groupé](_images/client/client_12.png ':size=80%')

Sur la liste des appareils, l'administrateur peut sélectionner plusieurs appareils et effectuer un **nettoyage manuel groupé** (`clear_guest_data`), généralement utilisé avant l'arrivée d'un nouveau client pour protéger la confidentialité du client précédent. Une fois la commande envoyée, le résultat de chaque appareil s'affiche dans une fenêtre séparée.

### Liste blanche de nettoyage au départ

![Liste blanche de nettoyage au départ](_images/client/client_13.png ':size=80%')

La liste blanche de nettoyage au départ est configurée dans la page `Informations client` : appuyez sur le bouton `Liste blanche` pour ouvrir le dialogue et saisissez les noms de paquets des applications tierces à nettoyer (séparés par des virgules, ex. `com.netflix.ninja,com.google.android.youtube`). Lorsqu'un client part (ou qu'une commande de nettoyage est déclenchée), le terminal efface localement les données de ces paquets. Laissez vide pour désactiver le nettoyage automatique au départ.
