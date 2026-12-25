## Qui choisit les mots ?

| Mode | Source du tirage |
| --- | --- |
| En ligne sans maître du jeu | L’hôte choisit les catégories du dictionnaire dans **Options de partie → Catégories**. |
| En ligne avec maître du jeu | Le serveur tire exclusivement dans la liste privée du MJ. |
| En local | Vous pouvez utiliser le dictionnaire, vos paires ou les deux. |

## Préparer une partie avec un maître du jeu

Dès que **quatre personnes** sont connectées, l’hôte peut ouvrir **Options de partie**, cocher **Maître du jeu**, choisir un invité ou se désigner lui-même, puis valider avec **Appliquer**. Avec un imposteur et un Mister White, il faut cinq personnes au total.

Le MJ est le seul à pouvoir saisir les mots du salon. Il voit les cartes de chaque joueur et suit les indices, sans donner d’indice, voter ni gagner de points.

1. Dans le salon, ouvrez **Préparer mes mots**. Vous pouvez aussi attendre que l’hôte lance la partie.
2. En **Mot proche**, saisissez le mot du groupe à gauche et celui de l’imposteur à droite. Choisissez **Ajouter la paire** pour chaque duo. Les deux mots gardent leur rôle au tirage.
3. En **Sans mot**, utilisez **Ajouter le mot** pour chaque proposition destinée au groupe. Mister White ne reçoit aucun mot.
4. Après le lancement, vérifiez la liste et appuyez sur **Tirer au sort et distribuer**. Le serveur doit recevoir au moins une entrée valide avant de distribuer les cartes.

| Préparation de la liste par le MJ | Cartes visibles par le MJ pendant la manche |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Ayu-Team/Impostor-Game/images/mj-liste.png" width="230" alt="Deux paires dans la liste du MJ"> | <img src="https://raw.githubusercontent.com/wiki/Ayu-Team/Impostor-Game/images/mj-cartes.png" width="230" alt="Le MJ voit le mot reçu par chaque joueur et repère l’imposteur"> |

Chaque variante garde sa propre liste dans l’onglet du MJ pour les revanches. Elle accepte **1 à 50 entrées de 2 à 30 caractères par mot**. Les autres personnes du salon ne reçoivent jamais cette liste. Le serveur évite de répéter le mot précédent du groupe quand il le peut.

## Ajouter une paire en local

1. Ouvrez **Options de partie → Mots et catégories**.
2. Sous **Mes paires**, écrivez par exemple « Lune » dans **Mot** et « Soleil » dans **Mot proche**.
3. Touchez **Ajouter la paire**. Le duo apparaît dans la liste et les deux champs redeviennent disponibles.
4. Ajoutez les autres duos, vérifiez le nombre de paires en jeu et choisissez **Appliquer** pour enregistrer la liste dans votre navigateur.

La liste locale accepte jusqu’à **50 paires de 40 caractères par mot**. Les noms composés sont permis. Les deux mots doivent être différents. Une paire déjà présente dans votre liste ou dans le dictionnaire est refusée, même inversée et même si vous avez désélectionné sa catégorie.

| Votre objectif en local | Réglage |
| --- | --- |
| Utiliser les catégories du jeu | Décochez **Inclure mes paires dans le tirage** si cette option est visible. |
| Mélanger les deux sources | Cochez cette option et gardez les catégories souhaitées. |
| Jouer uniquement avec vos mots | Ajoutez au moins une paire, cochez cette option et choisissez **Tout décocher** dans les catégories. |

En local, les deux mots d’un duo peuvent échanger leurs rôles au tirage. **Mister White** ne reçoit jamais de mot.

## Explorer les 679 paires du dictionnaire

| Catégorie | Paires | Exemple |
| --- | ---: | --- |
| Lieux | 29 | plage et piscine |
| Animaux | 25 | chat et tigre |
| Cuisine | 25 | pizza et tarte |
| Objets | 25 | stylo et crayon |
| Loisirs | 25 | football et rugby |
| Métiers | 25 | médecin et infirmier |
| Jeux vidéo | 40 | Minecraft et Terraria |
| Animé | 60 | Kirua et Sasuke |
| Boissons | 25 | limonade et soda |
| Nature | 25 | neige et grêle |
| Pays et villes | 25 | Paris et Lyon |
| Maison | 25 | four et micro-ondes |
| Vêtements | 25 | jean et pantalon |
| École | 25 | cahier et classeur |
| Sports | 25 | football et futsal |
| Transports | 25 | bus et tramway |
| Technologie | 25 | souris et clavier |
| Films | 25 | Inception et Matrix |
| Séries | 25 | Friends et How I Met Your Mother |
| Dessins animés | 25 | Bob l’éponge et Le Monde de Gumball |
| Super-héros | 25 | Batman et Iron Man |
| Musique | 25 | guitare et basse |
| Célébrités | 25 | Messi et Ronaldo |
| Marques | 25 | Adidas et Nike |
| Fêtes | 25 | Noël et Nouvel An |

Pour tester un duo, cherchez **un indice commun et un indice qui distingue les deux mots**. « Ciel » convient à Lune et Soleil. « Croissant » peut trahir la personne qui a reçu Lune.

[Consulter le dictionnaire](https://github.com/Ayu-Team/Impostor-Game/blob/main/public/data/mots.json) · [Contribuer au jeu](https://github.com/Ayu-Team/Impostor-Game/wiki/D%C3%A9veloppement)
