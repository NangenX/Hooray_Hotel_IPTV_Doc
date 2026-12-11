# Paramètres de licence

> Introduction

![Licence](_images/license/license_1.png ':size=80%')

Dans `Licence`, les administrateurs gèrent la licence du système IPTV. La licence contrôle le nombre de décodeurs pouvant se connecter au système et la période de validité. Lorsque la licence est invalide ou expirée, les nouveaux terminaux ne peuvent pas s'enregistrer sur le système.

## État de la licence

![État de la licence](_images/license/license_2.png ':size=50%')

La page de licence affiche les informations actuelles de la licence :

<font color="red">**État**</font> : L'état actuel de la licence (valide / invalide / expirée / non activée).

<font color="red">**Nom du client**</font> : Le nom du client lié à la licence.

<font color="red">**Connexions max.**</font> : Le nombre maximum de décodeurs autorisés à se connecter au système.

<font color="red">**Date d'expiration**</font> : La date d'expiration de la licence.

<font color="red">**Raison de l'échec**</font> : Si la licence est invalide, la raison de l'échec est affichée ici.

## Empreinte

![Empreinte](_images/license/license_3.png ':size=50%')

Appuyez sur le bouton `Download Machine Fingerprint JSON` pour générer l'empreinte du serveur actuel et l'enregistrer dans un fichier JSON. L'empreinte est un identifiant unique du matériel du serveur ; envoyez le fichier à l'émetteur de la licence afin qu'il génère une licence liée à ce serveur.

## Télécharger la licence

![Télécharger la licence](_images/license/license_4.png ':size=50%')

Après avoir obtenu le fichier de licence auprès de l'émetteur :

1. Choisissez le fichier de licence via `Browse` dans le champ `Select License File`.
2. Appuyez sur le bouton `Upload`.
3. Le système vérifie le fichier de licence (signature, liaison client, date d'expiration et défense contre le recul de l'horloge). Si la vérification réussit, la licence prend effet immédiatement ; sinon, la raison de l'échec est affichée sur la page.
