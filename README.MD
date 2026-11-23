# Mode d'emploi: du CPU
## Écriture du code et génération du binaire
Tout d'abord, écrire dans un fichier `.asm` un code assembleur, tout en respectant la syntaxe exposée dans le rapport, et placer le fichier dans le dossier du projet.
Ensuite, ouvrir exécuter le fichier `assembleur.py` (Python prérequis), et votre fichier assembleur est traduit en binaire dans un fichier `.txt`
## Chargement du code
Ouvrez le fichier du processeur `projet_etu.circ` avec Logisim, passez en mode changement de valeurs (icône main). Remettez à 0 le CPU en passant successivement `Reset` à 1 puis 0. Ensuite, clic droit sur le composant RAM, et sélectionnez `Load Image...`, et ouvrez le binaire précédemment généré.
Attention, il est important de faire le Reset avant d'importer le code dans la RAM, sinon votre code sera effacé.
## Exécution
Appuyez sur Ctrl + K (ou onglet Simulate > Ticks Enabled), et le code devrait s’exécuter.