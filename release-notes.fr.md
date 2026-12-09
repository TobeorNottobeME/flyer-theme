Cette mise à jour de FLYER ajoute trois langues, deux styles de thème, de
nouveaux blocs de fiche produit et deux réglages du thème pour les cartes
produit.

### Added
- **Important : deux nouveaux réglages du thème.**
  « Afficher plus d’images » et « Afficher la note » sont activés par
  défaut. Vous pouvez les désactiver dans Réglages du thème › Cartes produit.
- **Langues.** La boutique et l’éditeur de thème existent aussi en italien, en
  allemand et en espagnol.
- **Styles de thème.** « Ink » a des coins carrés et des titres en capitales.
  « Sand » a des coins arrondis et des couleurs chaudes.
- **Fiche produit.** Un fil d’Ariane, avec un lien de retour aux résultats. De
  nouveaux blocs pour la livraison et les retours, l’option cadeau et
  l’avertissement Proposition 65.
- **Fiche produit.** Les prix par quantité pour le B2B, la date d’expédition
  des précommandes et les fiches combinées. Les formules d’abonnement montrent
  leur économie et leur total prépayé.
- **Images produit.** Balayage sur les écrans tactiles. Le zoom a des boutons
  Précédent et Suivant et le zoom à deux doigts.
- **Panier.** « Marquer cette commande comme cadeau » dans le panier et le
  tiroir du panier. Le tiroir a un lien « Voir le panier ».
- **Shop Pay Installments.** Le bandeau s’affiche dans le panier, le tiroir du
  panier et l’aperçu rapide.
- **En-tête.** Sur les grands écrans, la recherche peut montrer un champ ouvert
  ou une icône.
- **Diaporama.** Chaque diapositive peut avoir sa propre image pour les
  téléphones.
- **Filtres.** Vous choisissez les groupes de filtres ouverts au départ. Les
  longues listes ont un bouton qui affiche les autres valeurs.
- **Recherche.** Un bouton « Afficher plus » ou des numéros de page.
- **Blog.** L’auteur et le nombre de commentaires.
- **Formulaires d’inscription.** Le nom, l’adresse et l’e-mail de la boutique
  sous le formulaire.
- **Comparaison.** Chaque colonne peut lire son prix sur un produit.

### Changed
- **Important : prix du tableau comparatif.** Un prix saisi dans une colonne ne
  s’affiche plus. Choisissez un produit pour chaque colonne, puis videz le prix
  saisi.
- **Afficher le sélecteur de langue.** Le réglage de l’en-tête est désormais
  activé par défaut. Le sélecteur ne s’affiche que si la boutique a plus d’une
  langue.
- **Produits par page.** La page de collection montre 50 produits par défaut.
- **Note des témoignages.** La note par défaut est 0, ce qui masque les
  étoiles. Choisissez de 1 à 5 pour les afficher.
- **Textes par défaut.** Plusieurs sections commencent de nouveau par de
  courtes consignes. Un texte que vous avez saisi est conservé.
- **Nom du style de thème.** Le premier style de thème s’appelle désormais
  « Flyer ».
- **Tailles de texte.** Elles suivent la taille de texte choisie dans le
  navigateur du visiteur.

### Removed
- **Important : le bouton d’actualisation du retrait en magasin.** Les classes
  `fl-pickup__error` et `fl-pickup__retry` n’existent plus. Le CSS que vous
  aviez ajouté pour elles ne s’applique plus.
- **Fichiers du thème.** Le script `facets-toolbar.js`, le script
  `quick-view.js` et le snippet `quick-add.liquid` n’existent plus. Leur code
  est livré avec les snippets qui l’utilisent.

### Other fixes and improvements
- **Panier.** Le panier modifie la bonne ligne quand deux lignes partagent une
  clé.
- **Grands produits.** Les produits de plus de 250 variantes fonctionnent
  partout.
- **Aperçu rapide.** Le bouton Ajouter suit la variante choisie.
- **Recherche.** « Tout effacer » garde une recherche avec des guillemets. Au-delà
  de 1 000 résultats, le nombre affiché est « 1 000+ ».
- **Lecteurs d’écran.** Les grilles de produits sont des listes, et le bouton
  de la vidéo dit ce qu’il fait.
- **Décalages de mise en page.** Les pages bougent moins pendant le chargement
  des polices et des blocs d’applications.
