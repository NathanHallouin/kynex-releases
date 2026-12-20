# Kynex pour Windows et Android

Discutez directement entre un téléphone et un PC, ou entre deux PC. Sur Windows, vous pouvez aussi partager un service ou envoyer un dossier.

## Téléchargements

| Appareil | Téléchargement |
| --- | --- |
| Windows x64 · Préversion 5 | [Installer Kynex pour Windows (.msi)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.5/Kynex-Windows-x64.msi) |
| Android 8 ou ultérieur, ARM64 · Préversion 5 | [Installer Kynex pour Android (.apk)](https://github.com/NathanHallouin/kynex-releases/releases/download/v0.1.0-preview.5/Kynex-Android-arm64.apk) |

[Notes et empreinte Windows](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.5) · [Notes et empreinte Android](https://github.com/NathanHallouin/kynex-releases/releases/tag/v0.1.0-preview.5) · [Toutes les versions](https://github.com/NathanHallouin/kynex-releases/releases)

**Pour les essais uniquement.** Utilisez un réseau de confiance et des données sans caractère sensible. Windows ne reconnaît pas le certificat de test du MSI. L’APK Android est signé, mais les essais sur téléphone physique et entre deux réseaux réels restent à faire.

## Installation

- **Windows** — Si une ancienne version est installée, quittez Kynex depuis son icône près de l’horloge et désinstallez-la dans les paramètres Windows avant de lancer le nouveau MSI. Ouvrez ensuite Kynex depuis le menu Démarrer.
- **Android** — Ouvrez l’APK sur un téléphone ARM64 de test. Une ancienne compilation de débogage utilise une autre signature. La désinstaller effacerait son identité locale. Utilisez un profil de test distinct si vous souhaitez la conserver.

## Discuter à distance sans serveur central

**Installez la préversion 5 sur les deux appareils.** Ouvrez Kynex et créez votre identité si nécessaire.

1. Sur le PC Windows qui invite, choisissez **Accueil → Inviter sur Internet**. Sur un réseau de confiance que vous administrez, cliquez sur **Autoriser et créer le lien** pour demander une ouverture UDP temporaire à votre box.
2. Cliquez sur **Copier le lien privé** et envoyez-le uniquement à votre ami. Il contient votre adresse IP et un secret à usage unique valable deux minutes.
3. Votre ami copie le lien. Sur Windows, il choisit **Coller et rejoindre**. Sur Android, il touche **Rejoindre par invitation Internet**, colle le lien et touche **Rejoindre en direct**. Gardez Kynex au premier plan sur le téléphone.
4. Comparez les six chiffres de vive voix. S’ils correspondent, l’hôte clique sur **Oui, discuter** dans les 45 secondes. Sinon, refusez.
5. Envoyez un message puis répondez depuis l’autre appareil pour vérifier la connexion.

Cette invitation ouvre uniquement une discussion temporaire. Elle ne donne aucun accès aux fichiers, jeux ou services.

**Si la connexion échoue**, la box de l’hôte doit prendre en charge PCP ou NAT-PMP et disposer d’une IPv4 publique joignable. Un pare-feu, un double routeur ou une adresse partagée par l’opérateur peuvent bloquer la connexion. Entre deux PC, essayez d’inverser les rôles. Kynex n’utilise aucun relais. La box peut conserver le port jusqu’à l’expiration du bail.

## Discussion locale par QR

1. Connectez les deux appareils à la même box, hors Wi-Fi invité. Ouvrez Kynex et créez votre identité si nécessaire.
2. Sur Windows, choisissez **Accueil → Afficher le QR code**. Gardez ce code privé.
3. Sur Android, touchez **Scanner le QR du PC**, autorisez la caméra et scannez dans les deux minutes.
4. Si les six chiffres correspondent, cliquez sur **Oui, discuter** sur le PC dans les 45 secondes. Sinon, refusez.
5. Vérifiez que les deux appareils indiquent une connexion chiffrée, puis envoyez un message et répondez depuis l’autre appareil.

Gardez Kynex au premier plan sur Android. La discussion est temporaire, sans historique ni accès aux fichiers. Un nouveau scan permet de recommencer. Si le PC est introuvable, vérifiez le réseau local IPv4 et les autorisations de Kynex sur le réseau privé Windows.

## À propos du dépôt

Ce dépôt sert uniquement à distribuer Kynex. Les archives de code source générées par GitHub contiennent cette présentation. Le code de l’application reste privé. Les licences figurent dans `Notices.txt` sous Windows et dans `assets/Notices.txt` dans l’APK.
