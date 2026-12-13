# Recherche d'appartement à Bordeaux

Ce dépôt est piloté par une tâche planifiée Claude. A chaque exécution, Claude cherche de nouvelles annonces de location correspondant aux critères, les enregistre, puis publie un rapport.

## Règles de rédaction

- Rédiger en français.
- Ne jamais utiliser de tiret cadratin ni de tiret demi cadratin.
- Mise en forme sobre : titres, sous titres, listes classiques, pas de séparateurs graphiques.
- Toujours citer la source (lien vers l'annonce) et inclure un maximum de photos.

## Fichiers

- `config/criteres.json` : critères de recherche (source de vérité, les lire à chaque exécution).
- `config/zones.json` : temps de trajet estimés par commune ou quartier jusqu'au quai des Chartrons.
- `config/sites.json` : sites à couvrir, requêtes types, communes à balayer.
- `config/a_ajouter.md` : annonces signalées à la main par l'utilisateur, à traiter en priorité.
- `data/annonces.json` : toutes les annonces déjà vues (ne pas éditer à la main, passer par l'outil).
- `outils/annonces.py` : fusion, dédoublonnage, évaluation, rapport.
- `outils/photos.py` : complète les photos et repère les annonces retirées (avec `--toutes`, vérifie chaque annonce affichée).
- `rapports/DERNIER.md` et `rapports/AAAA-MM-JJ.md` : rapports générés.
- `site/index.html` et `site/donnees.json` : site web déployé sur Vercel à chaque push. `donnees.json` est regénéré par la commande `rapport`.
- `site/statut.json` et `outils/statut.py` : avancement de la recherche, affiché en direct sur le site.

## Suivi en direct sur le site

Le site affiche ce que fait la recherche pendant qu'elle tourne. Il faut donc publier l'avancement avec `outils/statut.py`, qui committe et pousse `site/statut.json` à chaque appel :

- tout au début : `python3 outils/statut.py debut` ;
- à chaque étape, et au moins toutes les 5 requêtes web : `python3 outils/statut.py etape "Recherche web 6 / 25 : T2 balcon parking à Talence" --detail "SeLoger, PAP"`. Le texte dit concrètement ce qui est cherché ou lu (site, commune, type de bien, annonce ouverte, trajet vérifié) ;
- à la fin, après le push des résultats : `python3 outils/statut.py fin --resume "N nouvelles annonces qui correspondent"` ;
- en cas d'échec bloquant : `python3 outils/statut.py erreur "raison courte"`.

Viser une dizaine d'étapes par exécution, pas davantage.

## Procédure d'une exécution

0. Lancer `python3 outils/statut.py debut`.
1. Lire `config/criteres.json`, `config/sites.json` et lancer `python3 outils/annonces.py stats`.
1 bis. Traiter d'abord chaque lien de la section « A traiter » de `config/a_ajouter.md` : ouvrir la page si le site le permet, sinon utiliser les infos écrites par l'utilisateur à côté du lien et une recherche web sur la référence de l'annonce, puis l'ajouter avec `annonces.py ajouter` avec `"signalee": true` (ville, code postal et champs inconnus à null si besoin, `"site"` d'après le domaine). Le site affiche ces annonces dans l'onglet principal. Déplacer ensuite la ligne dans « Déjà ajoutées ». Ces annonces ne sont jamais écartées faute d'informations : elles apparaissent au minimum comme incomplètes.
2. Collecte directe : `python3 outils/collecte_locservice.py /tmp/locservice.json` puis `python3 outils/annonces.py ajouter /tmp/locservice.json`. Relire les extraits `exterieur` et `parking` des annonces retenues et corriger si l'outil s'est trompé.
3. Recherche large avec WebSearch : pour chaque site de `config/sites.json` et chaque commune de la liste, combiner les requêtes types (au moins 25 requêtes au total, en variant T2 / T3, balcon / terrasse / jardin, parking / garage, et en ajoutant le mois en cours pour favoriser les annonces récentes). Ajouter quelques requêtes sans site imposé pour découvrir d'autres sources (agences locales, sites de particuliers, résidences).
4. Ecarter tout de suite les résultats manifestement hors critères (vente, colocation, loyer nettement trop élevé, studio, commune trop éloignée).
5. Pour chaque candidat restant non présent dans `data/annonces.json` : ouvrir la page avec WebFetch (ou `curl` si WebFetch échoue) et extraire loyer, charges, surface, pièces, adresse ou quartier, extérieur, parking, disponibilité, date de publication, toutes les URLs de photos, contact. Si la page est inaccessible (site protégé par un anti robot comme Leboncoin, SeLoger, PAP), utiliser uniquement les informations de l'extrait de recherche et laisser les champs inconnus à null. Ne jamais contourner une protection anti robot, un captcha ou une API non publique.
6. Trajet : une seule personne, qui travaille au 136 quai des Chartrons (tram B Chartrons, tram C Cours du Médoc). Le trajet doit faire 30 minutes maximum. Les estimations par secteur sont dans `config/zones.json`. Pour les annonces en zone `limite` ou hors table, établir le trajet réel (recherche web d'itinéraire TBM ou connaissance du réseau), renseigner `ville`, `quartier` et `code_postal` le plus précisément possible, puis noter `trajet_omnes_verifie_min` et `trajet_omnes_itineraire_verifie` (ex. "tram B direct, 6 min à pied").
7. Ecrire les annonces dans un fichier JSON temporaire (liste d'objets au format décrit en tête de `outils/annonces.py`) puis lancer `python3 outils/annonces.py ajouter <fichier>`.
8. Si une annonce déjà connue n'existe plus (page 404 ou mention louée), la marquer `"expiree": true` en la réajoutant avec ce champ.
8 bis. Lancer `python3 outils/photos.py --toutes` : il revisite chaque annonce affichée, complète les photos des sites lisibles (Foncia, LocService, og:image) et marque comme expirées les fiches retirées (erreur 404 ou 410, redirection vers une page de recherche, annonce Foncia supprimée). Ne jamais sauter cette étape : sans elle, le site garde des annonces qui n'existent plus.
9. Lancer `python3 outils/annonces.py rapport`.
10. Commit des fichiers `data/`, `rapports/`, `config/a_ajouter.md` et `site/donnees.json` avec un message du type `Recherche du AAAA-MM-JJ : N nouvelles annonces pertinentes`, puis push. Ensuite lancer `python3 outils/statut.py fin --resume "..."`.
11. Terminer par un résumé court : nombre d'annonces nouvelles qui correspondent, les 3 meilleures avec lien, loyer, surface, ville, trajet jusqu'aux Chartrons, et une photo chacune.
