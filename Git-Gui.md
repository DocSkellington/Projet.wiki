# Créer un dossier local
1. Lancer Git GUI et choisir "Clone existing Repository".
2. Pour la source, mettre https://github.com/DocSkellington/Projet.git et, pour "Target", le dossier sur le disque dur.
3. Une fois que Git a fini de se synchroniser/cloner, on est de base sur la branche "master".

# Changer de branches
* Si branch pas encore en local : faire Branch->Create... Remplir Name (visiblement, le nom doit être le même que celui du repository). Choisir "Tracking Branch" dans "Starting Revision", puis choisir la branche désirée. "Create". (Attention, faire ceci empêchera l'accès aux documents des autres branches... Autrement dit, seule la dernière branche activée peut être modifiée ;) ).
* Si branch déjà en local : Branch -> Check out. Choisir la branche désirée (et laisser le reste tel quel si on veut automatiquement mettre à jour les données locales).

# Push (mettre à jour les données du serveur):
1. Faire "Rescan", ajouter les fichiers en cliquant sur l'icône à gauche des noms des fichiers (ou en cliquant sur "Stage Changed").
2. Remplir le "Commit message" et puis cliquer sur "Commit".
3. Puis cliquer sur "Push" et choisir la branche à mettre à jour.
4. Rentrer nom d'utilisateur et mot de passe.

# Rafraîchir Git GUI:
Faire Remote -> Fetch from -> origin

# Fusionner deux branches:
Utile pour mettre à jour les données locales (ou reprendre la version uploadée).
Faire Merge -> Local Merge. Choisir un branch local ou sur le repository.

Donc, pour mettre à jour localement un branch : rafraîchir Git GUI puis fusionner avec le branch du serveur.

# Réouverture d'un répertoire Git:
Au démarrage de Git GUI, ouvrir le répertoire déjà créé (tous les paramètres sont conservés, donc le lien avec le serveur aussi).

# Notes de fin:
Le répertoire Git sur le disque dur n'est peut-être pas le bon endroit pour travailler directement... Il est préférable de copier les fichiers téléchargés dans un autre dossier pour les modifier (ça évite les bourdes et fait une copie de sécurité :p). Puis, en les re-collant dans le dossier Git, on peut mettre à jour les données du serveur (via Push).

Voilà, voilà