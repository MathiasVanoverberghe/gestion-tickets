# Gestion tickets

Application Windows qui rassemble tes tickets Redmine, Jira et Azure DevOps, et les confie à des agents IA. Ils proposent, tu décides.

**[Télécharger la dernière version](https://github.com/MathiasVanoverberghe/gestion-tickets/releases/latest/download/GestionTickets-Setup.exe)** (Windows 10 ou 11, 64 bits)

L'application demande une clé d'activation, transmise par son éditeur.

## Installer

1. Fais un clic droit sur le fichier téléchargé, puis « Propriétés ».
2. En bas de l'onglet « Général », coche « Débloquer », puis clique sur OK.
3. Double-clique sur `GestionTickets-Setup.exe` et suis les étapes. Aucun droit d'administrateur n'est nécessaire.

L'application n'est pas signée, c'est pourquoi Windows prévient. Télécharge-la seulement depuis cette page. Si « Windows a protégé votre ordinateur » s'affiche, clique sur « Informations complémentaires », puis « Exécuter quand même ».

Il faut aussi [Claude Code](https://code.claude.com/docs/en/setup) et un compte Claude payant. L'application affiche les commandes à copier : Paramètres, « Claude et Codex ».

## Mettre à jour

L'application te propose chaque nouvelle version à l'ouverture. Tu peux aussi vérifier dans Paramètres, Divers, « Mises à jour ». Tes tickets, tes réglages et ta clé sont gardés.

Pour contrôler un fichier téléchargé à la main, compare son empreinte à celle de `version.json`, joint à chaque version. Dans PowerShell : `Get-FileHash GestionTickets-Setup.exe`.
