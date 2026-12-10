[README.md](https://github.com/user-attachments/files/36167292/README.md)
# 5LOUPS – Site vitrine

Site vitrine de **5LOUPS**, une équipe de volleyball loisir compétition de Saint-Cloud (92), engagée dans la poule Loisir Bronze B des Hauts-de-Seine.

Projet réalisé dans le cadre du TP « Création d'un site vitrine » du M2 STAPS (Communication digitale), avec l'aide d'un LLM (Claude, Anthropic). Le journal des prompts se trouve dans `prompts.md`.

## Objectif du site

Faire venir du public aux matchs à domicile du gymnase de la Fouilleuse, vendre les maillots de l'équipe et collecter des leads (réservations, précommandes, inscriptions à la newsletter) grâce à un Google Forms.

La stratégie complète (persona, leads, pipeline, KPI, acquisition, RGPD) est détaillée sur la page `informations.html`.

## Ouvrir le site

- **En local :** dézipper l'archive, puis double-cliquer sur `index.html`. Aucune installation ni connexion n'est nécessaire (sauf pour le Google Forms et les liens Instagram).
- **En ligne :** voir la section « Mise en ligne sur GitHub Pages » ci-dessous.

## Pages

| Fichier | Page | Contenu |
|---|---|---|
| `index.html` | Accueil | Nom du site, description, image principale, offres, appels à l'action |
| `a-propos.html` | À propos | Présentation de l'équipe, valeurs, gymnases, adversaires de la poule |
| `effectif.html` | Effectif | Carrousel des 12 joueurs et du coach, tableau des numéros et postes |
| `matchs.html` | Matchs | Prochain match à la une, onglets « Championnat 2026/2027 » (classement) et « Événements » |
| `offres.html` | Offres | Billetterie, maillot officiel, buvette et tarifs |
| `informations.html` | Informations | Fiche marketing : les 8 rubriques imposées par le TP |
| `formulaire.html` | Formulaire | Lien vers le Google Forms, rappel RGPD |
| `faq-contact.html` | FAQ / Contact | Questions fréquentes, e-mail, téléphone, Instagram, adresse |
| `credits.html` | Crédits | Sources des images, mentions légales, protection des données |

## Arborescence

```
5loups-site/
├── index.html
├── a-propos.html
├── effectif.html
├── matchs.html
├── offres.html
├── informations.html
├── formulaire.html
├── faq-contact.html
├── credits.html
├── css/
│   └── style.css              ← feuille de style unique, partagée par toutes les pages
├── images/
│   ├── logo-5loups.jpg        ← logo de l'équipe
│   ├── favicon.png            ← icône de l'onglet du navigateur
│   ├── icone-homme.svg        ← silhouette provisoire (effectif)
│   ├── icone-femme.svg        ← silhouette provisoire (effectif)
│   ├── hero.jpg               ← photo à remplacer
│   ├── equipe.jpg             ← photo à remplacer
│   ├── gymnase.jpg            ← photo à remplacer
│   ├── maillot.jpg            ← photo à remplacer
│   └── buvette.jpg            ← photo à remplacer
├── prompts.md                 ← journal des prompts (traçabilité LLM)
├── questions-google-forms.md  ← questions et réglages du Google Forms
└── README.md
```

## Choix techniques

- **HTML5 et CSS3 uniquement**, sans framework.
- **Une seule feuille de style externe** : `css/style.css`.
- **Design adaptatif** : balise `viewport` et media queries à 1100 px, 900 px et 480 px. Sur mobile, le menu devient un bouton « burger » en CSS pur (case à cocher).
- **JavaScript facultatif** : un seul petit script, sur `effectif.html`, fait fonctionner les flèches du carrousel. Sans lui, le carrousel défile quand même au doigt ou à la souris.
- **Onglets de la page Matchs** en HTML et CSS (boutons radio), sans JavaScript.
- **Accessibilité** : texte alternatif (`alt`) sur toutes les images, attribut `lang="fr"`, contrastes lisibles (pas de texte rose sur fond blanc).
- **SEO** : une balise `<title>` et une `meta description` propres à chaque page.

### Identité visuelle

| Rôle | Couleur |
|---|---|
| Gris principal | `#1e1e1e` |
| Rose d'accent | `#fe93bb` |
| Fond | `#ffffff` |

Les couleurs sont regroupées en variables au début de `style.css` (`--gris`, `--rose`, `--blanc`) : il suffit de les modifier à cet endroit pour changer tout le site.

## Avant le rendu : à compléter

- [ ] **Photos** : remplacer `hero.jpg`, `equipe.jpg`, `gymnase.jpg`, `maillot.jpg` et `buvette.jpg` par de vraies photos, en gardant **exactement les mêmes noms de fichiers**. Une largeur de 1 600 px maximum suffit, pour un poids inférieur à 300 Ko si possible.
- [ ] **Crédits** : renseigner la source et la licence de chaque photo dans `credits.html`.
- [ ] **Google Forms** : créer le formulaire à partir de `questions-google-forms.md`, puis remplacer `https://forms.gle/LIEN-A-REMPLACER` dans `formulaire.html`.
- [ ] **Test du formulaire** : ouvrir le lien du Google Forms dans une fenêtre de navigation privée, sans être connecté.
- [ ] **Tarifs** : valider ou corriger les prix proposés dans `offres.html` (billetterie, maillot, buvette) et le budget dans `informations.html`.
- [ ] **Matchs** : ajouter le lieu et l'horaire du match contre Clamart 4 et de l'assemblée générale dans `matchs.html`.
- [ ] **Effectif** : remplacer les silhouettes par les photos des joueurs, si vous en avez.
- [ ] **Journal des prompts** : rédiger les analyses personnelles dans `prompts.md`.

## Mise en ligne sur GitHub Pages

1. Déposer tout le contenu du dossier à la racine du dépôt GitHub (`index.html` doit être à la racine).
2. Dans le dépôt, aller dans **Settings > Pages**.
3. Sous **Source**, choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, et cliquer sur **Save**.
4. Après une ou deux minutes, le site est en ligne à l'adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

> Les noms de fichiers sont sensibles à la casse sur GitHub Pages : `Hero.JPG` ne remplace pas `hero.jpg`.

## Contact

- E-mail : contact@5loups.com
- Téléphone : +33 6 66 66 66 67
- Instagram : [@5loups_](https://www.instagram.com/5loups_/)
- Matchs à domicile : Gymnase de la Fouilleuse, 2 avenue Francis Chaveton, 92210 Saint-Cloud
- Responsable des données personnelles : Guilhem Thebault
