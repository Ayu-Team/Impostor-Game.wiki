## Démarrer en local

Installez Git, Node.js **22.13 ou supérieur** et npm. Le projet est également testé avec Node.js 24.

```bash
git clone https://github.com/Ayu-Team/Impostor-Game.git
cd Impostor-Game
npm ci
npm run dev
```

Ouvrez [localhost sur le port 3000](http://localhost:3000). Pour tester le multijoueur, ouvrez trois fenêtres avec des profils de navigateur distincts. Créez un salon dans la première, puis rejoignez-le depuis les autres avec des pseudos différents.

## Trouver le bon fichier

| Vous souhaitez modifier… | Point de départ |
| --- | --- |
| Les écrans, les salons ou les options | [src](https://github.com/Ayu-Team/Impostor-Game/tree/main/src), notamment `main.tsx`, `Salon.tsx` et `GameOptions.tsx` |
| La distribution, les indices et les résultats | [Deal.tsx](https://github.com/Ayu-Team/Impostor-Game/blob/main/src/Deal.tsx), [Round.tsx](https://github.com/Ayu-Team/Impostor-Game/blob/main/src/Round.tsx) et [Results.tsx](https://github.com/Ayu-Team/Impostor-Game/blob/main/src/Results.tsx) |
| Les règles, les votes ou le barème | [shared/game.ts](https://github.com/Ayu-Team/Impostor-Game/blob/main/shared/game.ts) |
| La validation des mots et les variantes acceptées | [shared/words.ts](https://github.com/Ayu-Team/Impostor-Game/blob/main/shared/words.ts) |
| Les connexions, les départs ou la modération | [server/rooms.ts](https://github.com/Ayu-Team/Impostor-Game/blob/main/server/rooms.ts) et [src/useGame.ts](https://github.com/Ayu-Team/Impostor-Game/blob/main/src/useGame.ts) |
| Le dictionnaire | [public/data/mots.json](https://github.com/Ayu-Team/Impostor-Game/blob/main/public/data/mots.json) |
| Les tests de règles et de salons | [tests](https://github.com/Ayu-Team/Impostor-Game/tree/main/tests) |

Le client utilise React et TypeScript. En local, le navigateur exécute les règles partagées. En ligne, le serveur Node.js garde les secrets et les bulletins individuels. La fonction `project` prépare pour chaque joueur les informations que Socket.IO peut lui transmettre à cette étape de la manche.

## Proposer une nouvelle paire

1. Vérifiez que le duo n’existe pas déjà, même dans l’ordre inverse.
2. Ajoutez les deux chaînes dans le tableau `paires` de la catégorie correspondante. Le format d’une entrée est `["mot", "mot proche"]`.
3. Si le nombre de paires change, actualisez les décomptes dans les [tests du jeu](https://github.com/Ayu-Team/Impostor-Game/blob/main/tests/game.test.ts), le [README](https://github.com/Ayu-Team/Impostor-Game#readme) et la [page des catégories](https://github.com/Ayu-Team/Impostor-Game/wiki/Mots-et-cat%C3%A9gories).
4. Lancez les tests et la compilation avant d’ouvrir une pull request. Pour une suggestion sans modification de code, [ouvrez une issue](https://github.com/Ayu-Team/Impostor-Game/issues/new) avec le duo, sa catégorie et un indice commun.

## Vérifier une modification

```bash
npm test
npm run build
```

Après avoir arrêté le serveur de développement, lancez `npm start` pour essayer la version compilée. Express sert les fichiers de `dist/` et Socket.IO utilise le même port.

### Scénarios de test

- **Cartes**. Passez le téléphone au joueur suivant et vérifiez que le mot précédent a disparu.
- **Rôles**. Lancez une manche à quatre avec les deux intrus. Éliminez Mister White et donnez une mauvaise réponse. L’autre intrus doit rester en jeu.
- **Reconnexion**. Dans un salon de cinq, déconnectez un innocent. Vérifiez la reprise avant dix secondes, puis répétez en dépassant le délai pour tester l’attente.
- **Confidentialité**. Vérifiez qu’un joueur en attente ne reçoit ni les indices ni les cartes de la manche en cours.

## Hébergement

Par défaut, le serveur de développement écoute sur `127.0.0.1:3000` et la production sur `0.0.0.0:3000`. Les variables `HOST` et `PORT` permettent de changer ces valeurs. Pour un essai sur le même Wi-Fi, utilisez l’adresse réseau de l’ordinateur qui exécute `npm start` sur tous les appareils.

Sur ce dépôt, [GitHub Actions](https://github.com/Ayu-Team/Impostor-Game/actions/workflows/render.yml) vérifie les changements de `main`, puis demande à Render de déployer le commit testé. Le serveur conserve les salons et les scores en mémoire. Gardez une seule instance et prévoyez qu’un redémarrage interrompra les parties en cours.

Les pages du wiki ont leur propre dépôt Git. Les publier ne redéploie pas le jeu.
