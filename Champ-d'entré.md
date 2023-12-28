Le champ d'entré , donne quelque possibilité et restriction

* 1 - celui-ci ne prent pas en compte la casse et force même les caractère en être élever en majuscule dans ce but
* 2 - seul les caractère numérique et alphabétique sont autorisé , les caractère spéciaux ou composé sont refusé ( sauf 3 exceptions )
* 3 - 3 caractère spéciaux sont autorisé ( ';' , '*' , '!' )
* 4 - plusieurs materiel cible peut etre demandé en meme temps , il suffit de les séparé par ';' chaque commande
* 5 - la recherche partiel/recurcive est possible a l'aide du '*' en fin de commande
* 6 - il est possible d'imposé une exclusion e l'aide du caractere '!'

Exemple d'entré possible :

1. "MACHINE1"
2. "MACHINE1;MACHINE100;MACHINE10"
3. "MACHINE*"
4. "MACHINE*;!MACHINE10"
5. "MACHINE*;!MACHINE1*"
6. "*"

l’appui sur entrée validera la recherche et créera des groupe pour chaque fichier paramétré dans le fichier de paramètre , l'appui sur une autocompletion complétera automatiquement le champs

