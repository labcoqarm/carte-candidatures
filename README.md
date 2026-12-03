# Carte des candidatures

Carte pour suivre ses candidatures d'emploi : chaque offre est un point sur le Plan IGN atténué, avec son statut (à faire, en cours, refus ou clos), ses dates et ses notes. Un seul fichier HTML, sans serveur ni compte.

Carte en ligne, avec des offres fictives : https://labcoqarm.github.io/carte-candidatures/

![Carte avec les offres de démonstration](img/apercu.png)

## Ce que fait la carte

- Filtres par statut. À l'ouverture, les refus et offres closes sont cachés.
- Ajout d'une offre depuis son lien : employeur, poste, date de publication, date limite, adresse et type de contrat sont lus dans la page, puis le point est placé tout seul.
- Ajout depuis le texte copié d'une annonce, quand le site refuse d'être lu.
- Géocodage par la Géoplateforme de l'IGN (adresses françaises), Nominatim sinon, ou placement à la main sur la carte.
- Recherche groupée des adresses précises pour les offres à faire et en cours.
- Changement de statut depuis la bulle d'une offre ; passer « En cours » note la date de candidature.
- Sauvegarde dans un fichier JSON, et rechargement de ce fichier.

## Utilisation

Ouvrir `carte-candidatures.html` dans un navigateur, en local ou sur la page en ligne. Au premier lancement, la carte montre dix offres fictives. « Charger » les remplace par un fichier de sauvegarde, par exemple `exemple.json`.

Les données restent dans le navigateur (stockage local) et dans les fichiers JSON que l'on sauvegarde. Rien n'est envoyé ailleurs, sauf :

- les adresses à géocoder, envoyées à la Géoplateforme de l'IGN et à Nominatim ;
- l'adresse d'une annonce, envoyée à r.jina.ai quand le site de l'annonce refuse d'être lu directement par le navigateur.

Penser à « Sauvegarder » de temps en temps : vider le cache du navigateur efface le stockage local.

## Lecture des annonces

La page de l'annonce est lue dans cet ordre : données structurées JobPosting (schema.org), balises meta, puis libellés du texte (« Publiée le », « Employeur », « Lieu de travail », « Date limite de candidature »), dates relatives (« il y a 3 jours ») et ligne d'adresse.

Testée sur Hellowork, Emploi territorial, Teamtailor, Akkodis, France Travail, LinkedIn et des sites carrière d'entreprises et d'universités. Les sites qui chargent l'annonce après coup (certains portails de recrutement) ou qui bloquent les robots (Indeed) ne livrent rien d'utile : le copier-coller du texte marche alors.

## Fonds de carte

Plan IGN atténué (par défaut, couleurs adoucies pour que les points ressortent), Plan IGN, OpenStreetMap France, OpenStreetMap HOT, Esri plan, OpenTopoMap et Esri satellite. Si un fond refuse de servir ses tuiles, la carte passe au suivant.

## Fichiers

| Fichier | Contenu |
|---|---|
| `carte-candidatures.html` | la carte (HTML, CSS et JavaScript dans un seul fichier, Leaflet 1.9.4) |
| `index.html` | renvoie vers la carte, pour GitHub Pages |
| `exemple.json` | les dix offres fictives, au format de sauvegarde |

## Licence

MIT, voir `LICENSE`. Leaflet est sous licence BSD 2, les données OpenStreetMap sous ODbL.
