# SLK_3D_SPATIALIZER - tutoriel

De rien à une première source qui bouge, en une dizaine de minutes. Il te faut Windows 64 bits,
REAPER 7 et un casque.

## 1. Télécharger

Télécharge le zip : <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases/latest/download/SLK_3D_SPATIALIZER-win64.zip>
(ou la dernière version sur <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases>).
Windows uniquement pour le moment : pas encore de version macOS ni Linux.

## 2. Installer

1. Dézippe-le. Copie le dossier **`SLK_3D_SPATIALIZER.vst3`** dans
   `C:\Program Files\Common Files\VST3`, le dossier habituel des plugins VST3 (Windows demande
   une autorisation d'administrateur à cet endroit).
2. Dans REAPER : **Options > Preferences > Plug-ins > VST**, clique **Re-scan**, puis **OK**.

Ce dossier fait partie des chemins VST de REAPER par défaut. Si tu ranges tes plugins ailleurs,
copie-le là : REAPER ne charge que les plugins des dossiers listés dans *VST plug-in paths*.

Les trois jeux HRTF sont dans le dossier du plugin (`Contents\Resources\SOFA`).

## 3. Une première scène

1. Crée une piste nommée **Scene** et insère **VST3: SLK_3D_SPATIALIZER (Sailok Audio)** dessus.
   Mets ton casque : le plugin démarre en mode **Binaural**.
2. La fenêtre s'ouvre sur une carte vide, avec trois cartes de bienvenue qui partent à ton premier
   geste (*Skip* les ferme ; *Don't show at startup* ne les remontre plus, et **SETTINGS > SHOW
   WELCOME CARDS** les fait revenir). **Clic droit sur la carte > Add source** et choisis une
   piste de ton projet (ou sélectionne plusieurs pistes dans REAPER et choisis *Add selected
   tracks*). La source apparaît devant toi ; cette piste ne s'entend plus que par la scène.
3. Lance la lecture. **Glisse la source** autour de l'auditeur (la tête au milieu, qui regarde vers
   le haut de la carte) : elle passe à gauche, à droite, derrière toi. **Ctrl + glisser** règle sa
   hauteur. La molette zoome la carte.
4. Dans la colonne de droite, **SOURCE** montre la source sélectionnée : sa position, son canal
   (Stereo, Mono, Left, Right), son niveau et son mouvement.

## 4. La faire bouger

1. Dans **MOTION**, allume le mouvement : un **Circle** du mode **Shapes** tourne autour de la
   place de la source.
2. Choisis une autre tuile (une étoile, un huit, un survol au-dessus de ta tête...) et tourne ses
   boutons : Width, Depth, Height, Rotate, Tilt, puis Rate (en cycles par seconde) ou **Sync** avec
   une division du tempo.
3. Pour ton propre mouvement : **Custom**, puis un LFO par axe, ou **Path** et **Draw** pour le
   dessiner sur la carte.
4. Chaque bouton est un paramètre REAPER : touche-le et crée son enveloppe (*Last touched
   parameter*) pour l'automatiser.

## 5. Aller plus loin

- **Top / 3D** au-dessus de la carte montre la scène en perspective, chaque source à sa hauteur.
  Vu de dessus, un **glisser avec le bouton droit** descend la caméra à hauteur des oreilles.
- **ROOM** met la scène dans une pièce (des préréglages, ou les tiens) ; chaque source a son envoi
  vers la pièce. Son **EQ** façonne le son de la pièce : tire les points de la courbe, la molette
  sur une coupure change sa pente.
- **SETTINGS > LOAD SOFA...** ouvre le dossier SOFA du plugin : essaie les trois jeux sur un son
  brillant qui monte et descend, garde celui où la hauteur s'entend le mieux. *DEFAULT* revient au
  jeu intégré.
- **Speakers**, dans la barre au-dessus de la carte, rend la même scène pour des enceintes ; **Bypass** permet de
  comparer.
- **?** au-dessus de la carte montre tous ses gestes.
- **Ctrl + Z** défait un geste à la fois, par l'annulation de REAPER.

## Le retirer

Sélectionne toutes les sources (**Ctrl + A** sur la carte) et retire-les (**Suppr**) : les pistes
retrouvent leur routage. Supprime ensuite le plugin de la piste. Pour le désinstaller, ferme REAPER
et supprime le dossier `SLK_3D_SPATIALIZER.vst3`.

## Mettre à jour

Ferme REAPER, télécharge le nouveau zip et remplace le dossier `SLK_3D_SPATIALIZER.vst3` par le
nouveau. Tes projets gardent leurs scènes.

## Quelque chose ne marche pas ?

- **Le plugin n'est pas dans la liste des FX** : vérifie que le dossier `SLK_3D_SPATIALIZER.vst3`
  est bien dans `C:\Program Files\Common Files\VST3` (le dossier entier, pas seulement son
  contenu), puis *Re-scan* dans *Preferences > Plug-ins > VST*.
- **Un message « REAPER API » dans la barre du plugin** : il faut REAPER 7.
- **Pas de son d'une source** : la piste Scene joue-t-elle, la source n'est-elle pas en mute ou
  rendue muette par le solo d'une autre (son disque est atténué) ?
- Signaler un problème : <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/issues>.
