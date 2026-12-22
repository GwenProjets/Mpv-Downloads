# MPv · Visionneuse de plannings Microsoft Project

Ouvrez un fichier **.mpp**, consultez son diagramme de Gantt, comparez deux versions ou exportez un planning en PDF. MPv lit vos documents sur votre ordinateur, sans compte ni connexion Internet. Microsoft Project n’est pas nécessaire.

## Télécharger MPv 1.3.2

**Windows 10 et 11 x64** · Français et anglais · Java 21 inclus

| Téléchargement | Comment démarrer |
| --- | --- |
| [**Installer MPv** · MSI](https://github.com/GwenProjets/Mpv-Downloads/releases/download/v1.3.2/MPv-1.3.2-x64.msi) | Fermez MPv, ouvrez le MSI dans votre session Windows puis lancez MPv depuis le menu Démarrer. |
| [**Utiliser la version portable** · ZIP](https://github.com/GwenProjets/Mpv-Downloads/releases/download/v1.3.2/MPv-1.3.2-x64.zip) | Extrayez tout le ZIP dans un nouveau dossier puis ouvrez `MPv.exe`. |

Le MSI et le lanceur ne sont pas signés. Windows peut afficher un avertissement. Sur un poste professionnel, respectez les règles de votre service informatique.

## Premier essai

- Cliquez sur **Voir un exemple** pour explorer un planning de démonstration.
- Ouvrez votre fichier avec **Ctrl + O**. MPv le consulte en lecture seule.
- Comparez deux plannings avec **Ctrl + Maj + O** pour repérer les tâches ajoutées, retirées ou décalées.
- Appuyez sur **Ctrl + P** pour prévisualiser le planning, l’imprimer ou enregistrer un PDF.

## Vérification et mises à jour

Les mises à jour s’installent manuellement depuis la [dernière version](https://github.com/GwenProjets/Mpv-Downloads/releases/latest). Vous pouvez passer directement de la 1.3.1 à la 1.3.2 avec le MSI.

Pour vérifier l’installateur, ouvrez PowerShell dans le dossier du téléchargement et exécutez la commande suivante.

```powershell
Get-FileHash .\MPv-1.3.2-x64.msi -Algorithm SHA256
```

Comparez le résultat à la ligne du MSI dans les [empreintes SHA-256](https://github.com/GwenProjets/Mpv-Downloads/releases/download/v1.3.2/SHA256SUMS.txt). L’[inventaire des composants](https://github.com/GwenProjets/Mpv-Downloads/releases/download/v1.3.2/MPv-1.3.2-sbom.cdx.json) est disponible au format CycloneDX.

## Licences

MPv © 2026 Gwen ARS. Le code original de MPv est fourni sous licence MIT. Les licences et les notices des composants tiers figurent dans le dossier `licences` de la distribution. Les sources de MPXJ et de rtfparserkit sont incluses. Les [sources de Temurin et ses scripts de compilation](https://github.com/GwenProjets/Mpv-Downloads/releases/download/v1.3.2/Sources-Temurin-21.0.13.1-2.zip) sont disponibles séparément et doivent accompagner toute redistribution correspondante.

MPv est un projet indépendant de Microsoft. Microsoft Project est une marque de Microsoft.
