# Planche-contact vidéo

`tools/planche-contact-video.html` est un outil autonome qui tient en un seul fichier HTML. Il crée une planche contact imprimable (PDF) à partir d'une ou plusieurs vidéos.

Tout se passe dans le navigateur : les vidéos ne sont envoyées à aucun serveur. Une connexion internet est nécessaire au premier chargement de la page, pour la bibliothèque [jsPDF](https://github.com/parallax/jsPDF).

### Utilisation

1. Ouvrir `tools/planche-contact-video.html` dans un navigateur récent (double-clic sur le fichier).
2. Ajouter une vidéo avec le bouton « Ajouter une vidéo… » ou par glisser-déposer. Les images sont extraites automatiquement.
3. Ajouter d'autres vidéos si besoin : leurs images viennent s'ajouter à la suite des précédentes.
4. Ajuster les réglages ; l'aperçu se met à jour en direct.
5. Cliquer sur « Exporter le PDF ».

### Réglages

- **Extraction** : nombre d'images réparties régulièrement, ou une image toutes les N secondes. On peut ignorer le début et la fin de la vidéo (générique, écran noir).
- **Image** : gamma, luminosité et contraste, appliqués à toutes les images. Pour une vidéo sombre, commencer avec un gamma entre 1,6 et 2,2.
- **Mise en page** :
  - formats A0 à A5, Letter, Legal, Tabloid ou taille personnalisée, en portrait ou paysage ;
  - marges et espacement en mm ;
  - nombre de colonnes : 0 = automatique, tout tient sur une page ; sinon, autant de pages que nécessaire ;
  - timecode sous chaque image et en-tête, en option.
- **Export** : DPI (72 à 600) et qualité JPEG. Le DPI effectif s'affiche. Si la vidéo n'a pas une résolution suffisante, les images sont exportées à leur résolution native, sans agrandissement.

### Gestion des images

- Chaque vidéo apparaît dans la liste (V1, V2…). Cliquer sur une vidéo la rend **active** : « Extraire » ne remplace alors que les images de cette vidéo.
- **×** retire une vidéo et ses images ; « Tout effacer » vide la planche.
- Au survol d'une image dans l'aperçu, une icône corbeille permet de la supprimer.
- Le navigateur demande une confirmation avant de fermer ou recharger la page si elle contient des images.

### Limites

- Seuls les formats que le navigateur sait lire sont pris en charge. Le MP4 (H.264) fonctionne partout ; HEVC, MKV et AVI dépendent du navigateur.
- 500 images au maximum par extraction.
- La grille prend le ratio de la première vidéo. Les images d'un autre ratio sont centrées dans leur cellule, sans recadrage.
- Le travail n'est pas sauvegardé : recharger la page efface tout.
