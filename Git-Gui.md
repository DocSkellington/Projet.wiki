Quand tu lances Git GUI, tu choisis "Clone existing Repository".
Pour la source, tu mets https://github.com/DocSkellington/Projet.git et "Target" le dossier sur ton disque dur.
Une fois que Git a fini de se synchroniser/cloner, tu es sur la branche "master".
Pour changer de branche, tu fais Branch->Create... Tu remplis Name (visiblement, le nom doit être le même que celui du repository). Tu choisis "Tracking Branch" dans "Starting Revision", puis tu choisis quel branche tu veux. Create. (Attention, apparemment, ça supprime les documents stockés dans le répertoire ;) )
Et tu devrais avoir les documents dans ton dossier.

Pour "push":
Tu fais "Rescan", tu ajoutes les fichiers en cliquant sur l'icône à gauche des noms des fichiers (ou en cliquant sur "Stage Changed").
Tu remplis le "Commit message" et puis "Commit".
Puis "Push" et tu choisis la branche.
Et normalement, c'est bon (après nom d'utilisateur et mot de passe).

Pour "rafraîchir" Git GUI:
Faire Remote -> Fetch from -> origin

Pour fusionner deux branches:
Puis faire Merge -> Local Merge. Choisir un branch local ou sur le repository.
Donc, pour mettre à jour localement un branch : rafraîchir Git GUI puis fusionner avec le branch du serveur.

Pour changer de branch déjà créé sur le disque dur:
Branch -> Check out
Choisir branch (et laisser le reste tel quel si on veut automatiquement mettre à jour les données locales).

Pour rouvrir le répertoire Git, ça se fait au démarrage de Git GUI (si tu recharges le répertoire créé en copiant la source, il a conservé le lien avec le serveur ;) )

Moralité : Le répertoire Git sur ton disque dur n'est peut-être pas le bon endroit pour travailler directement... Il est préférable de copier les fichiers téléchargés dans un autre dossier pour les modifier (ça évite les bourdes et fait une copie de sécurité :p). Puis, tu les re-collent dans le dossier Git, et tu recommences pour "Push" ;)

Voilà, voilà