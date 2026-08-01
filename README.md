# OS Agentic — binaires publiés

Ce dépôt ne contient **aucun code source** : uniquement les paquets
d'installation d'OS Agentic et les fichiers de métadonnées que l'application lit
pour se mettre à jour.

Le code vit dans un dépôt **privé**. Celui-ci est public pour une seule raison :
une application installée doit pouvoir lire son flux de mises à jour **sans
porter d'identifiant**. Un dépôt privé l'obligerait à embarquer un jeton GitHub
dans le paquet — c'est-à-dire un secret dans chaque copie distribuée.

## Télécharger

Tout est dans **[Releases](../../releases)**.

| Fichier | Pour |
|---|---|
| `OSAgentic-<version>-mac-arm64.dmg` | macOS, Apple Silicon |
| `OSAgentic-<version>-win-x64.exe` | Windows 64 bits |

Les `.zip`, `.blockmap` et `.yml` servent aux **mises à jour automatiques** :
ils ne s'installent pas à la main.

## Deux flux, jamais mélangés

| Flux | Construit depuis | Pour |
|---|---|---|
| `latest` | `master` | la version stable |
| `beta` | `staging` | les préversions |

Une application ne suit que le flux de son propre build : une préversion ne se
proposera jamais à quelqu'un en stable. Les préversions sont d'abord publiées en
**brouillon** — donc invisibles pour le mécanisme de mise à jour — le temps
d'être relues.

## Signature

- **macOS** : signé, mais **non notarisé**. Au premier lancement, macOS refuse
  le double-clic : clic droit sur l'application → *Ouvrir*, puis confirmer.
- **Windows** : non signé à ce jour. SmartScreen affiche un avertissement
  (*Informations complémentaires* → *Exécuter quand même*).

C'est un outil personnel, pas un logiciel distribué largement — la signature
complète viendra si cela change.
