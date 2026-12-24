# Nox-Codes
A mobile apps for coding learning
# Nox Codes

Application Flutter de Nox Orbis pour apprendre à programmer.

## Fonctionnalités actuelles

- Écran de lancement, icône et identité visuelle Nox Codes.
- Accueil, cours, progression et éditeur Python.
- Menu en haut à droite pour le profil, les paramètres, les langages et les informations légales.
- **8 chapitres et 24 leçons Python**, trois leçons courtes par chapitre; tous les chapitres sont ouverts pour apprendre à son rythme.
- Missions quotidiennes réglables (leçons et minutes d’étude), progression du jour conservée localement et synchronisée avec Supabase une fois connecté.
- Missions quotidiennes variables : 1 à 3 leçons parfaites et 5, 10 ou 15 minutes; les objectifs restent identiques durant la journée.
- Rappels automatiques programmés aléatoirement entre midi et 22 h, en plus du rappel facultatif choisi dans les paramètres (l’autorisation du système reste nécessaire).
- Thème clair par défaut avec option sombre, et choix d’interface parmi six langues (seul le français est traduit pour l’instant).
- Rappel quotidien facultatif, à l’heure choisie dans les paramètres de l’appareil.
- Série avec calendrier Python, deux gels offerts au départ et portefeuille de diamants (20 par nouvelle leçon, 50 par mission quotidienne terminée; 200 pour un gel).
- Leçons Python avec explication, deux exemples, défi dans l’éditeur intégré et exercices de compréhension/prédiction.
- Éditeur Python intégré avec Pyodide; une connexion est requise pour télécharger le moteur lors du premier lancement.
- JavaScript et C++ sont affichés comme parcours à venir.

## Supabase

Le guide pas à pas est dans [`docs/SUPABASE_SETUP.md`](docs/SUPABASE_SETUP.md). Il couvre la création du projet, l’exécution des cinq migrations SQL, l’URL de confirmation e-mail et les commandes Flutter avec l’URL du projet et la clé Publishable.

## Dépendances et lancement

```sh
flutter pub get
flutter run
```

Pour construire un APK, configure d’abord les deux `--dart-define` indiqués dans le guide Supabase :

```sh
flutter build apk --release --dart-define=SUPABASE_URL=https://TON-PROJET.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=sb_publishable_TA_CLE
```

## Publication

La politique de confidentialité et les textes de droits dans l’app sont des brouillons. Voir [`docs/PRIVACY_POLICY_DRAFT.md`](docs/PRIVACY_POLICY_DRAFT.md) et [`docs/PUBLICATION_CHECKLIST.md`](docs/PUBLICATION_CHECKLIST.md). La création de comptes n’a pas encore de consentement parental vérifiable ni de suppression du compte intégrée; une validation par l’adulte responsable et une préparation aux règles des pays de diffusion restent nécessaires avant le lancement public.
