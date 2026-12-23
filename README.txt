MOUCHA GEO AI — Version 0.2 PWA

Cette version ajoute les éléments nécessaires à une application web installable :
- manifeste d'application ;
- icônes 192 px et 512 px ;
- service worker pour mettre en cache l'application et permettre son ouverture hors connexion après le premier chargement.

IMPORTANT :
1. Pour proposer l'installation sur l'écran d'accueil, le dossier doit être publié sur un hébergement HTTPS.
2. Ouvrir simplement index.html depuis le stockage du téléphone ne suffit pas pour activer l'installation PWA ni le service worker.
3. Une fois publié et ouvert dans Chrome sur Android, utiliser le menu ⋮ puis « Installer l'application » ou « Ajouter à l'écran d'accueil ».
4. Ouvrir l'application une première fois avec Internet afin que ses fichiers soient mis en cache. Ensuite, l'interface et les calculs intégrés pourront fonctionner hors connexion.
5. Les calculs sont locaux ; aucune connexion GNSS/RTK ou station totale n'est intégrée. Vérifier les conventions, unités et résultats avant tout usage professionnel.

Modules actuels : rayonnement, distance/gisement, superficie, tableau de points et export CSV.
