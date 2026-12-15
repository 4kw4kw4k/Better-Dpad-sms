# Better Dpad

Application de SMS/MMS pensée pour les téléphones à clavier physique et
D-pad, sans écran tactile : petit écran, navigation aux flèches et touche OK,
une seule main.

Dépôt : https://github.com/4kw4kw4k/Better-Dpad-sms

## Origine et crédit

Better Dpad est un **fork** de
[DPAD Messaging](https://github.com/jbriones95/DPAD-Messaging) de
**jbriones95**, auquel va tout le crédit de l'application d'origine.
Le code est publié sous licence **MIT** (voir [LICENSE](LICENSE)), conservée
telle quelle, ainsi que les mentions tierces de
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Le fork est né de l'usage quotidien sur un SHARP A207SH (Android 10, armv7,
1 Go de RAM, écran 540×960) et corrige les défauts rencontrés sur cet
appareil. Il garde le même identifiant de package (`com.dpadsms`) que le
build corrigé précédent, pour s'installer par-dessus sans perdre les
réglages ; en revanche sa signature diffère de celle de l'application
d'origine, donc le passage depuis DPAD Messaging officiel demande une
désinstallation préalable. Les SMS/MMS vivent dans le fournisseur système
Android et ne sont pas perdus.

## Corrections du fork

- **Messages longs entièrement lisibles** : le corps du message n'est plus
  plafonné à 45 % de la hauteur de l'écran. Il s'affiche en pleine hauteur,
  et une bulle plus haute que l'écran se défile par quarts d'écran aux
  flèches haut/bas avant que le focus ne la quitte.
- **Noms de contacts rapides** : les contacts sont préchargés en une seule
  requête du fournisseur Android, avec un cache tolérant aux formats de
  numéro (`+33…`, `0033…`, `06…`). La liste des conversations est enrichie
  progressivement par lots, les plus récentes d'abord, et le titre d'une
  conversation s'affiche immédiatement.
- **Liste lisible et dates françaises** : aperçu du dernier message non rogné
  (hauteur de ligne réelle, marges en sp), dates au format français par
  défaut (24 h, jj/mm/aa).
- **Bandeau supérieur bien visible** : hauteur libre avec minimum de 48 dp,
  titre « Message » en pleine hauteur sans marge verticale débordante,
  visibilité forcée au démarrage, même avec une grande police système.
- **Renommage** : l'application s'appelle Better Dpad (label, notifications,
  écran À propos, dossier des pièces jointes MMS), et le vérificateur de
  mises à jour pointe sur ce dépôt.

## Fonctionnalités héritées de DPAD Messaging

- Envoi et réception SMS/MMS, conversations de groupe
- Navigation optimisée D-pad, liens et numéros activables au clavier
- Thèmes clair/sombre, couleurs par contact
- Épingler, archiver, mettre en sourdine, corbeille
- Blocage par mot-clé ou numéro, rapports de livraison, messages programmés
- Sauvegarde chiffrée des données de l'application

## Prérequis

- Android 6.0+ (API 23+)
- Rôle d'application SMS par défaut

## Compiler

Prérequis : Java 17, Android SDK 34, Gradle 8.7 (wrapper fourni).

```bash
./gradlew assembleRelease
```

L'APK est généré dans `app/build/outputs/apk/release/app-release.apk`.
La variante publiée pour le SHARP A207SH ne contient que l'ABI
`armeabi-v7a`.

## Licence

MIT, voir [LICENSE](LICENSE). Copyright © 2025 DPAD Messaging (jbriones95)
pour le code d'origine ; les modifications du fork sont publiées sous la
même licence.
