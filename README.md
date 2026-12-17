# Fixation Solaire

Application Android pour faire le devis de fixation de panneaux solaires, en FCFA.

## Fonctionnalités

- On dessine l'endroit (1 carré = 1 m) et on tape les mètres de chaque côté :
  l'appli montre les panneaux qui rentrent.
- On choisit chaque pièce sur une image : panneau, rail, clamps, pattes de toit
  ou cornière, sur tôle, au sol ou sur dalle.
- Le devis se calcule tout seul ; les prix modifiés sont gardés.
- Devis numérotés et enregistrés, envoi en PDF ou sur WhatsApp.
- Mise à jour intégrée depuis **Releases**.
- L'ancien calculateur (soudure, peinture, plan de coupe, anciens tickets)
  reste accessible par un lien en bas de page.

## Construire l'application

Chaque envoi sur la branche `main` lance GitHub Actions (onglet **Actions**) :
tests, construction de l'APK, vérification de la clé de signature, puis
publication dans **Releases**.

L'APK est toujours signé avec **la même clé** (`.ci/signing-key.b64`, ou le
secret `ANDROID_KEYSTORE_B64` s'il existe) : chaque nouvelle version s'installe
par-dessus l'ancienne sans désinstaller.

## Installer sur Android

Ouvrir la page **Releases** depuis le téléphone, télécharger le fichier `.apk`
et l'installer (autoriser l'installation depuis le navigateur si demandé).

## Structure

```
assets/app/index.html   devis (dessin, pièces en images, calculs)
assets/app/ancien.html  ancien calculateur
lib/main.dart           application Android (affiche le calculateur)
lib/updater.dart        mises à jour depuis GitHub Releases
tool/prepare_android.sh prépare le dossier android/
```
