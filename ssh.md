SSH avec MOBAXTERM

voir les log :

cd /var/log

cd apache2

ls

tail -f error.log (remplacer f par un 6)


ll : affiche contenu d’un dossier

ls affiche pareil ms ac plus de details

ls-al = idem + caché

nano = editer

less = editer fichier

copier/coller = PAR CLIQUE DROIT PASTE

cd .. ->remonter d’un dossier


rechercher une chaine de caractère :


grep -ri 'machaine' ./blog | grep -i 'facebook'

-r : réculsif

-i : insensible à la casse

| grep -i 'facebook' -> recherche dans les résultats

copier d'un répertoire :

cp -rv blog nouveaublog

-v : voir la copie


editer le fichiers host windows :

vi /etc/hosts

CONNEXION SHH : ssh p4680@p4680.phpnet.org -p24680 -> LE LOGIN@HOST -leport


ERREUR NOTICE trouver l’erreur :

une fois connecté en ssh nano + copier la ligne home/phpnet-nosite/telates_c/7caef27e07724f.file.navigtion-comade.tpl.php

connaitre le numéro de la ligne crtl + c