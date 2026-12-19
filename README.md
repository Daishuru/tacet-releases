# Tacet — téléchargements

**La musique se tait quand DaVinci Resolve joue.**

Tacet met Spotify, Apple Music, YouTube et les autres lecteurs en pause (ou baisse leur volume)
dès que la timeline de DaVinci Resolve part en lecture, et les relance à l'arrêt. Les appels
(Discord, Teams, Zoom…) ne sont jamais touchés.

Ce dépôt ne contient que les versions publiées. Les applications installées y lisent aussi le
fichier `latest.json` pour se mettre à jour toutes seules.

## Télécharger

Dernière version : **[Releases › Latest](https://github.com/Daishuru/tacet-releases/releases/latest)**

| Système | Fichier |
|---|---|
| macOS Apple Silicon (M1 et suivants) | `Tacet_x.y.z_aarch64.dmg` |
| macOS Intel | `Tacet_x.y.z_x64.dmg` |
| Windows 10 / 11 | `Tacet_x.y.z_x64-setup.exe` |

## Prérequis

- **DaVinci Resolve Studio** (le scripting externe n'existe pas dans la version gratuite).
- Dans Resolve : *Préférences › Système › Général › External scripting using* → **Local**.

## Installer sur macOS

1. Ouvrez le `.dmg` et glissez Tacet dans **Applications**.
2. À la première ouverture, macOS affiche un avertissement : l'application n'est pas encore
   notarisée par Apple. Allez dans *Réglages Système › Confidentialité et sécurité*, tout en bas,
   et cliquez sur **Ouvrir quand même** (ou faites clic droit sur Tacet › Ouvrir › Ouvrir).
3. Tacet apparaît dans la **barre des menus** (pas dans le Dock). Sa fenêtre « Premiers pas »
   guide pour les deux autorisations à accorder :
   - **Automatisation › Spotify** : demandée à la première lecture avec Spotify ouvert.
   - **Accessibilité** : pour YouTube et tout ce qui n'est pas Spotify / Apple Music.

## Installer sur Windows

1. Lancez `Tacet_x.y.z_x64-setup.exe`. Si SmartScreen s'affiche : *Informations complémentaires*
   › *Exécuter quand même*.
2. Tacet apparaît dans la zone de notification (à côté de l'horloge). Aucune autorisation n'est
   nécessaire : Windows expose directement les lecteurs en cours.

## Mises à jour

Tacet vérifie les nouvelles versions au lancement puis toutes les 6 heures, et propose de les
installer en un clic. Vous pouvez aussi cliquer sur « Rechercher des mises à jour » en bas de sa
fenêtre.

## Problème ?

Le journal se trouve dans `~/Library/Application Support/Tacet/tacet.log` (macOS) ou
`%APPDATA%\Tacet\tacet.log` (Windows), un lien « Journal » en bas de la fenêtre l'ouvre.

---

# Tacet — downloads (English)

**Music goes quiet while DaVinci Resolve plays.**

Tacet pauses Spotify, Apple Music, YouTube and other players (or lowers their volume) as soon as
the DaVinci Resolve timeline starts playing, and resumes them when it stops. Calls (Discord,
Teams, Zoom…) are never touched.

This repository only holds published versions. Installed apps also read `latest.json` here to
update themselves.

## Download

Latest version: **[Releases › Latest](https://github.com/Daishuru/tacet-releases/releases/latest)**

| System | File |
|---|---|
| macOS Apple Silicon (M1 and later) | `Tacet_x.y.z_aarch64.dmg` |
| macOS Intel | `Tacet_x.y.z_x64.dmg` |
| Windows 10 / 11 | `Tacet_x.y.z_x64-setup.exe` |

## Requirements

- **DaVinci Resolve Studio** (external scripting is not available in the free edition).
- In Resolve: *Preferences › System › General › External scripting using* → **Local**.

## Install on macOS

1. Open the `.dmg` and drag Tacet into **Applications**.
2. On first launch macOS shows a warning: the app is not yet notarized by Apple. Go to
   *System Settings › Privacy & Security*, scroll to the bottom and click **Open Anyway**
   (or right-click Tacet › Open › Open).
3. Tacet lives in the **menu bar** (not in the Dock). Its “Getting started” card walks you
   through the two permissions:
   - **Automation › Spotify**: asked the first time playback starts with Spotify open.
   - **Accessibility**: for YouTube and everything that is not Spotify / Apple Music.

## Install on Windows

1. Run `Tacet_x.y.z_x64-setup.exe`. If SmartScreen appears: *More info* › *Run anyway*.
2. Tacet appears in the notification area (next to the clock). No permission is needed:
   Windows exposes media players directly.

## Updates

Tacet checks for new versions at launch and every 6 hours, and offers to install them in one
click. You can also click “Updates” at the bottom of its window.

## Trouble?

The log lives in `~/Library/Application Support/Tacet/tacet.log` (macOS) or
`%APPDATA%\Tacet\tacet.log` (Windows); the “Log” link at the bottom of the window opens it.
