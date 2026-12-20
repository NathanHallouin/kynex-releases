# Kynex pour Windows et Android

Discutez directement entre un téléphone et un PC, ou entre deux PC. Sur Windows, vous pouvez aussi partager un service ou envoyer un dossier.

## Téléchargements

| Appareil | Téléchargement |
| --- | --- |
| Windows x64 · Préversion 4 | [Installer Kynex pour Windows (.msi)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.4/Kynex-Windows-x64.msi) |
| Android 8 ou ultérieur, ARM64 · Préversion 4 | [Installer Kynex pour Android (.apk)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.4/Kynex-Android-arm64.apk) |

[Notes et empreinte Windows](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.4) · [Notes et empreinte Android](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.4) · [Toutes les versions](https://github.com/NathanHallouin/kynex-releases/releases)

**Pour les essais uniquement.** Utilisez un réseau de confiance et des données sans caractère sensible. Windows ne reconnaît pas le certificat de test du MSI. L’APK Android est signé, mais le fonctionnement sur téléphone physique reste à confirmer.

## Installation

- **Windows** — Si une ancienne version est installée, quittez Kynex depuis son icône près de l’horloge et désinstallez-la dans les paramètres Windows avant de lancer le nouveau MSI. Ouvrez ensuite Kynex depuis le menu Démarrer.
- **Android** — Ouvrez l’APK sur un téléphone ARM64 de test. Une ancienne compilation de débogage utilise une autre signature. La désinstaller effacerait son identité locale. Utilisez un profil de test distinct si vous souhaitez la conserver.

## Première discussion avec un téléphone

**Mettez à jour les deux appareils.** Ouvrez Kynex et créez votre identité si nécessaire.

1. Connectez les deux appareils à la même box, hors Wi-Fi invité. Ouvrez Kynex et créez votre identité si nécessaire.
2. Sur Windows, choisissez **Accueil → Afficher le QR code**. Gardez ce code privé.
3. Sur Android, touchez **Scanner le QR du PC**, autorisez la caméra et scannez dans les deux minutes.
4. Si les six chiffres correspondent, cliquez sur **Oui, discuter** sur le PC dans les 45 secondes. Sinon, refusez.
5. Vérifiez que les deux appareils indiquent une connexion chiffrée, puis envoyez un message et répondez depuis l’autre appareil.

Gardez Kynex au premier plan sur Android. La discussion est temporaire, sans historique ni accès aux fichiers. Un nouveau scan permet de recommencer. Si le PC est introuvable, vérifiez le réseau local IPv4 et les autorisations de Kynex sur le réseau privé Windows.

## À propos du dépôt

Ce dépôt sert uniquement à distribuer Kynex. Les archives de code source générées par GitHub contiennent cette présentation. Le code de l’application reste privé. Les licences figurent dans `Notices.txt` sous Windows et dans `assets/Notices.txt` dans l’APK.
