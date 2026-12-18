NINA CARDUCCI

                           AVANT    APRÈS

Performance 75
Accessibilité 68
Bonnes pratiques 96
SEO 73

BUG (NINA)
Problème : le filtre cliqué ne devient pas doré
Cause : la classe "active n'était pas ajoutée
Correction : ajout de "active" dans addClass
Fichier : assets/maugallery.js, ligne 243
Testé : oui

LIGHTHOUSE (Accessibilité)
Problème : le texte blanc sur fond doré n'est pas assez contrasté
Cause : blanc sur doré, c'est trop pâle pour être bien lu
Correction : texte en noir
Fichier : assets/style.css, ligne 204
Testé : oui / non
