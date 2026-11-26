# Mon Setup Twitch

Script PowerShell qui détecte le matériel d'un PC de stream (processeur, carte graphique, carte mère, RAM, disques, écrans, périphériques USB, VoiceMeeter) et prépare la liste « Ma configuration PC / Mes périphériques & streaming » à coller dans le panneau Twitch et sur la page **Mon setup** des sites de liens rooky.

Ce dépôt public est la **référence** du script : chaque site sert exactement ce fichier, octet pour octet, et chacun peut vérifier qu'il n'a pas été modifié.

## Ce que fait le script

1. Il affiche sa version et le résultat de la **vérification de son empreinte** auprès de ce dépôt.
2. Il explique ce qu'il va faire et **demande de valider l'opération** (taper `O`). Toute autre réponse annule sans rien faire.
3. Il lit les informations du matériel (Windows CIM/WMI, périphériques Plug and Play, API VoiceMeeter si elle est installée).
4. Il crée la page `Mon-Setup-Twitch.html` sur le Bureau et l'ouvre : on y décoche ce qui ne sert pas, on choisit la boutique pour tous (Amazon, LDLC ou sans lien) puis on affine chaque ligne, et on copie le résultat.

Il **n'envoie rien** sur Internet (seule l'empreinte de ce dépôt est lue), **n'installe rien** et **ne modifie aucun réglage** du PC. Le code est lisible ici : [`Mon-Setup-Twitch.ps1`](Mon-Setup-Twitch.ps1).

## Empreinte SHA-256

L'empreinte de la version actuelle est dans [`Mon-Setup-Twitch.ps1.sha256`](Mon-Setup-Twitch.ps1.sha256).
À chaque modification, la vérification [GitHub Actions](../../actions/workflows/verify.yml) contrôle que ce fichier correspond bien au script (et que le script reste lisible par Windows PowerShell 5.1). Une coche verte ✅ sur le dernier commit = empreinte vérifiée.

## Vérifier soi-même

Après avoir téléchargé le script depuis un site, dans PowerShell :

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Mon-Setup-Twitch.ps1" -Algorithm SHA256
```

La valeur **Hash** doit être identique (majuscules ou minuscules, peu importe) à celle de [`Mon-Setup-Twitch.ps1.sha256`](Mon-Setup-Twitch.ps1.sha256).

Le script fait aussi cette comparaison tout seul au lancement, et la ligne PowerShell donnée sur les sites (page `/setup/verification`) lit l'empreinte **dans ce dépôt**, pas sur le site, avant de lancer quoi que ce soit : si elles diffèrent, le script n'est pas exécuté.

## Traçabilité

- Chaque version du script est un commit de ce dépôt, avec un tag `vX.Y.Z` (la version est aussi écrite dans le script, `$SetupVersion`).
- L'historique complet est dans [les commits](../../commits/main) ; chaque ligne ci-dessous peut être recalculée à partir du fichier du tag.

| Version | Date | SHA-256 |
|---|---|---|
| 1.0.0 | 2026-11-26 | `492a653767e117e26be112131a37d5e96c8096fd08203a0a39d5d87218154915` |
| 1.1.0 | 2026-11-26 | `1e1f93058b7e3df35f41d602533b767525a6f204f3785d26ef10d40e977e235d` |
