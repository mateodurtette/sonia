# Page audio Sonia — déploiement Render

Ce dossier contient une page web minimaliste et le fichier audio `Sonia.mp3`.
La page tente de lancer la musique à l'ouverture. Si le navigateur bloque la lecture
automatique (ce qui est fréquent sur mobile), le lecteur audio permet de démarrer
la musique en un appui.

## Déployer sur Render

1. Décompresse ce dossier sur ton ordinateur.
2. Crée un dépôt GitHub et ajoute `index.html` et `Sonia.mp3` à la racine.
3. Sur Render, choisis **New +** puis **Static Site**.
4. Connecte le dépôt GitHub.
5. Laisse le champ **Build Command** vide.
6. Mets `.` dans **Publish Directory**.
7. Lance **Deploy**.

Render te donnera une adresse du type `https://nom-du-site.onrender.com`.
C'est cette adresse qu'il faudra encoder dans le QR code de la carte.

## Important
L'autoplay avec le son activé ne peut pas être garanti : Safari/Chrome peuvent
le bloquer tant que la personne n'a pas touché la page. Le lecteur est donc
présent en secours.
