# SolidWood

**Add-in SolidWorks qui prépare un assemblage de meuble « classique » pour SWOOD.**

SolidWood repère les panneaux de votre meuble, leur donne un rôle (côté, dessus, étagère, fond…), signale ce qui empêchera un modèle paramétrable, puis écrit dans chaque pièce les propriétés et le matériau que SWOOD attend.

<p align="center"><img src="docs/img/2_pane_result.png" alt="Panneau SolidWood dans SolidWorks après l'analyse d'un meuble" width="300"></p>

## Télécharger

➡️ **[Dernière version : SolidWoodSetup.exe](../../releases/latest)**

Configuration : Windows 64 bits et SolidWorks (testé avec SolidWorks 2026 et SWOOD 2025). SWOOD est conseillé pour finir la conversion, mais il n'est pas nécessaire pour l'analyse.

## Installation

1. Fermez SolidWorks.
2. Lancez **`SolidWoodSetup.exe`** et acceptez la demande d'autorisation de Windows.
3. Lisez et acceptez le contrat de licence, puis cliquez sur **Installer**.
4. Rouvrez SolidWorks : l'onglet **SolidWood** apparaît dans les assemblages, et le panneau SolidWood dans le volet des tâches à droite.

Pour mettre à jour, relancez simplement le nouvel installateur. Pour désinstaller, passez par **Paramètres › Applications installées**, ou relancez l'installateur.

> Windows SmartScreen peut afficher « Windows a protégé votre ordinateur », car l'installateur n'est pas signé. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

## Ce que fait SolidWood

| Étape | Ce qui se passe |
|---|---|
| **Analyser** | Mesure chaque pièce et la classe en panneau, panneau usiné ou autre. Propose un rôle selon la position et l'orientation (axe vertical Z ou Y, détecté automatiquement). Signale les contraintes à valeur fixe, les pièces importées et les panneaux sans matériau. Ne modifie rien. |
| **Vérifier** | La fenêtre **Détail** permet de corriger les rôles et les matériaux, de décocher des pièces et d'exporter en CSV. |
| **Préparer** | Écrit `LONGUEUR`, `LARGEUR` et `EPAISSEUR` liées aux cotes de la pièce (format SWOOD `"D1@Esquisse1@piece.SLDPRT"`) et la `Description`. Pose un matériau de la base « SWood » selon l'épaisseur. Peut aussi ranger l'arbre en dossiers par rôle. Option **Créer les cotes pilotes manquantes** : pour les panneaux faits « en contexte » (esquisse rectangulaire sans cote), pose deux cotes d'esquisse et une profondeur d'extrusion borgne ; ces panneaux ne suivent alors plus les autres pièces. |
| **Retirer** | **Retirer les propriétés** enlève uniquement ce que SolidWood a écrit. |

Les attributs propres à SWOOD (matériau `EFI_MA`, chants `EFI_CH`) restent à poser dans SWOOD. Les pièces déjà SWOOD ne sont jamais modifiées.

Le panneau a un thème clair ou sombre et existe en français et en anglais (bouton ⚙).

<p align="center">
  <img src="docs/img/3_detail.png" alt="Fenêtre Détail : tableau des pièces, rôles et matériaux" width="720">
</p>

## Tutoriel

- 📄 [Tutoriel en PDF](docs/Tutoriel_SolidWood.pdf) (10 pages, avec captures d'écran)
- 🌐 [Version page web](docs/tutoriel.html) (à télécharger puis ouvrir dans un navigateur)

## Licence

SolidWood est un logiciel propriétaire : son utilisation est soumise au [contrat de licence](LICENCE.txt), que l'installateur vous demande d'accepter. Le code source n'est pas publié.

© 2026 LENDOMER Gabriel. SWOOD est une marque d'EFICAD, et SOLIDWORKS une marque de Dassault Systèmes. SolidWood n'est affilié ni à EFICAD ni à Dassault Systèmes.
