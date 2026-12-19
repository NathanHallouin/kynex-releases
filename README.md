# Kynex pour Windows et Android

Discutez directement entre un téléphone et un PC, ou entre deux PC. Sur Windows, vous pouvez aussi partager un service ou envoyer un dossier.

## Téléchargements

| Appareil | Téléchargement |
| --- | --- |
| Windows x64 · Préversion 3 | [Installer Kynex pour Windows (.msi)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.3/Kynex-Windows-x64.msi) |
| Android 8 ou ultérieur, ARM64 · Préversion 2 | [Installer Kynex pour Android (.apk)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.2/Kynex-Android-arm64.apk) |

[Notes et empreinte Windows](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.3) · [Notes et empreinte Android](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.2) · [Toutes les versions](https://github.com/NathanHallouin/kynex-releases/releases)

**Pour les essais uniquement.** Utilisez un réseau de confiance et des données sans caractère sensible. Windows ne reconnaît pas le certificat de test du MSI. L’APK Android est signé, mais le fonctionnement sur téléphone physique reste à confirmer.

## Installation

- **Windows** — Si une ancienne version est installée, quittez Kynex depuis son icône près de l’horloge et désinstallez-la dans les paramètres Windows avant de lancer le nouveau MSI. Ouvrez ensuite Kynex depuis le menu Démarrer.
- **Android** — Ouvrez l’APK sur un téléphone ARM64 de test. Une ancienne compilation de débogage utilise une autre signature. La désinstaller effacerait son identité locale. Utilisez un profil de test distinct si vous souhaitez la conserver.

## Première discussion avec un téléphone

1. Placez les deux appareils sur le même réseau de test. Créez une identité sur chaque appareil et comparez les clés publiques par un autre canal.
2. Sur Windows, ouvrez les connexions dans **Accueil**, puis choisissez **Ajouter un ami**. Collez la clé publique du téléphone dans le premier champ. Le nom est facultatif. Vérifiez le nom proposé, enregistrez puis créez une invitation dans **Accès**.
3. Sur Android, choisissez **Relier un PC ou vérifier l’accès**. Saisissez la clé publique du PC, son adresse d’écoute et le code reçu en privé. Le code est valable dix minutes.
4. Sur Windows, sélectionnez **Discussion → Accueillir** sur un autre port. Sur Android, choisissez **Discuter avec ce PC** et indiquez cette nouvelle adresse. Gardez la discussion au premier plan sur le téléphone.

## À propos du dépôt

Ce dépôt sert uniquement à distribuer Kynex. Les archives de code source générées par GitHub contiennent cette présentation. Le code de l’application reste privé. Les licences figurent dans `Notices.txt` sous Windows et dans `assets/Notices.txt` dans l’APK.
