# Résultats et analyse des erreurs

La [version Word](Aya_Resultats_B1.docx) permet de reprendre cette partie dans le rapport commun. Le [PDF](Aya_Resultats_B1.pdf) montre la mise en page. Les [figures](figures/) peuvent aussi servir pour la présentation.

Nous avons choisi les seuils sur les vidéos de calibration (19° pour la tête et 17° pour le regard). Pour le test, nous avons comparé les deux méthodes sur les mêmes 730 images parmi 1 880. La méthode basée sur la tête a donné 404 bonnes réponses (55,3 %) et L2CS-Net en a donné 565 (77,4 %).

Le [fichier de résultats](test_comparison.json) contient les scores et les matrices de confusion. La classe 1 signifie que la personne regarde la caméra. La classe 0 signifie qu’elle regarde ailleurs. Les chemins dans le champ `inputs` correspondent aux fichiers locaux utilisés pour le calcul.

Les images 64 et 193 viennent de la [vidéo de cottonbro studio sur Pexels](https://www.pexels.com/video/a-woman-looking-around-before-walking-away-4761732/). Nous les avons recadrées avant de calculer la direction de la tête. Elles servent uniquement à illustrer la méthode. Merci de garder la source dans la légende et de garder les vidéos des participantes privées.
