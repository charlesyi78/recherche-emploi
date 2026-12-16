# Recherche d'emploi : tableau de bord des candidatures

Application web en une seule page (HTML + JavaScript, sans serveur ni compilation) pour organiser une recherche d'emploi : centraliser les offres repérées, mesurer leur adéquation avec son profil, adapter son CV et sa lettre de motivation à chaque offre, puis suivre ses candidatures et ses relances.

> **Développé avec Claude (Anthropic).** Le code de cette application a été écrit avec l'aide de [Claude](https://www.anthropic.com/claude), l'assistant IA d'Anthropic, et l'application elle‑même utilise Claude pour le scoring, l'adaptation du CV et la rédaction des lettres (voir [Utilisation de Claude](#utilisation-de-claude)). Tout le contenu généré est une proposition : l'utilisateur relit, accepte ou refuse chaque modification, et postule lui‑même. Rien n'est envoyé automatiquement à un recruteur.

![Liste des offres avec leur score](docs/captures/offres.png)

*Toutes les captures utilisent des données fictives.*

## Objectif

Une recherche d'emploi, c'est des dizaines d'annonces sur plusieurs sites, un CV à retoucher pour chacune, des relances à ne pas oublier. Cette page regroupe tout au même endroit, avec une règle stricte : **ne jamais inventer d'expérience, de compétence ni de salaire**. Les propositions de Claude ne reformulent et ne mettent en avant que ce qui figure déjà dans le CV ; les exigences de l'annonce absentes du CV sont signalées comme « écarts », jamais ajoutées.

## Fonctionnalités

**Offres**
- Ajout manuel d'une offre (lien, entreprise, poste, lieu, salaire tel qu'indiqué, contrat, texte de l'annonce) ou import en JSON.
- Score rapide local (mots‑clés et critères retrouvés dans l'annonce, sans IA) et score détaillé par Claude (compétences, critères, points forts, écarts, mots‑clés manquants).
- Recherche, filtres par statut, tri par score, date ou entreprise.
- Détection des doublons publiés sur plusieurs sites, fusion des fiches, alerte « déjà postulé ailleurs ».
- « Pas intéressé » : l'offre est retirée et ne sera plus reproposée.

![Détail d'une offre : correspondance, suivi et outils](docs/captures/detail-offre.png)

**CV et lettre adaptés**
- Claude propose 5 à 12 modifications ponctuelles du CV pour une offre ; chaque proposition s'affiche en différence (texte barré / ajouté) et s'accepte ou se refuse une par une.
- Rédaction d'une lettre de motivation à partir du CV, de la lettre de base (pour le ton) et de l'annonce, avec des passages `[à compléter]` là où une information personnelle manque.
- Mise en page sur une page A4 : trois modèles de CV (Classique, Moderne, Compact) et deux de lettre, retouchables directement dans l'aperçu.
- Export en PDF texte (lisible par les logiciels de tri des recruteurs), Word (.docx), PDF visuel, .txt ou copie.

![CV mis en page, modèle Classique](docs/captures/cv-mis-en-page.png)

**Suivi des candidatures**
- Statuts (à postuler, postulée, entretien, offre reçue, refusée), date de candidature, canal, relance prévue à J+10, journal des échanges.
- Tableau de bord : candidatures de la semaine, taux de réponse, entretiens obtenus, série de jours actifs, graphique sur 8 semaines. Les relances dépassées remontent en rouge.

![Suivi des candidatures](docs/captures/suivi.png)

**Profil et données**
- Import du CV et de la lettre depuis un PDF, un .docx ou un .txt (extraction du texte dans le navigateur).
- Critères de recherche : postes, mots‑clés, lieux, télétravail, salaire minimum, expérience, secteurs, exclusions, contrats.
- Export des offres en cours en Excel (.xlsx) avec des colonnes fixes (ID, lien, entreprise, poste, lieu, salaire, contrat, source, date de publication, profil recherché, pertinence, statut, suivi, notes, annonce) et un onglet « Mode d'emploi » ; export complet en CSV ou JSON.
- Import Excel avec les mêmes colonnes : une offre déjà présente (même ID, même lien, ou même entreprise et même poste) est mise à jour au lieu d'être dupliquée, et les cellules vides ne remplacent rien. Les offres ajoutées ou incomplètes sont marquées « à compléter » : la veille quotidienne de Claude (mode artifact) recherche l'annonce en ligne, vérifie le lien et complète uniquement les champs vides, sans inventer d'offre ni de salaire. Le fichier .xlsx est lu et écrit dans le navigateur, sans bibliothèque externe.

## Comment l'utiliser

### 1. En local, sans installation (mode autonome)

1. Télécharger le dépôt (bouton **Code → Download ZIP**) ou le cloner.
2. Ouvrir `index.html` dans un navigateur récent (Chrome, Firefox, Edge, Safari).
3. Dans **Profil et critères**, déposer son CV et renseigner ses critères, puis enregistrer.
4. Ajouter des offres avec **+ Ajouter une offre**, ou importer le fichier d'exemple [`exemples/offres-exemple.json`](exemples/offres-exemple.json) depuis l'onglet **Export / import** pour essayer.

Dans ce mode, **les données restent dans le navigateur** (`localStorage`) : rien n'est envoyé sur un serveur. Le score rapide, le suivi, la mise en page et les exports fonctionnent. Les fonctions Claude (score détaillé, adaptation du CV, lettre, structuration du CV) sont désactivées, car elles ont besoin de l'environnement décrit ci‑dessous. Effacer les données du site dans le navigateur efface aussi les offres : pensez à exporter en JSON régulièrement.

### 2. Comme artifact Claude (mode complet)

L'application a été conçue pour tourner comme **artifact** sur [claude.ai](https://claude.ai). Elle y détecte l'objet `window.claude` fourni par la plateforme et utilise trois capacités :

| Capacité | Usage | Sans elle |
|---|---|---|
| `db` | Stockage en ligne privé du profil et des offres, synchronisé en temps réel | Repli sur le `localStorage` du navigateur |
| `sample` | Appels à Claude depuis le compte de l'utilisateur (score, CV, lettre) | Fonctions Claude masquées |
| `downloads` | Téléchargement des fichiers exportés | Téléchargement classique du navigateur |

Pour l'utiliser ainsi, publier le contenu de `index.html` comme artifact depuis Claude. Les appels à Claude sont alors faits avec le compte de la personne qui utilise la page, sans aucune clé d'API dans le code.

## Utilisation de Claude

- **Pour le développement** : l'interface, la logique et les consignes envoyées au modèle ont été écrites avec Claude (Anthropic), puis relues et testées.
- **Dans l'application** : quatre fonctions envoient à Claude le texte du CV, les critères et le texte de l'annonce concernée :
  - « Scorer avec Claude » (modèle rapide),
  - « Proposer des modifications » du CV,
  - « Rédiger la lettre »,
  - « Mettre en page » (transformation du CV en données structurées).
- Les consignes (visibles dans `index.html`, constante `RULES`) interdisent d'inventer une expérience, un diplôme, une compétence, un chiffre ou un employeur, et imposent un style sobre.
- Ces fonctions ne s'exécutent que sur clic de l'utilisateur. Aucun envoi automatique, aucune candidature déposée à sa place.

## Sécurité et confidentialité

Ce dépôt est public. Il ne contient **aucune donnée personnelle** (ni CV, ni lettre, ni offre réelle, ni nom, ni e‑mail) et **aucun secret** (clé d'API, jeton, mot de passe). Les seules données présentes sont fictives (`exemples/`, captures d'écran).

Mesures appliquées dans le code :
- Échappement systématique de tout texte affiché (protection contre l'injection HTML / XSS) ; seuls les liens `https://` sont rendus cliquables, avec `rel="noopener"`.
- Bibliothèques tierces chargées à la demande, en version figée, avec **empreinte d'intégrité SRI** : le navigateur refuse un fichier modifié sur le CDN.
- PDF.js utilisé avec `isEvalSupported: false` (protection contre la faille CVE‑2024‑4367).
- Aucune clé ni identifiant dans le code ; aucune télémétrie.

Le détail, les dépendances et la marche à suivre pour signaler une faille sont dans [SECURITY.md](SECURITY.md). **Ne jamais ouvrir d'issue ni de pull request contenant un vrai CV ou des données personnelles.**

## Structure du dépôt

```
index.html                  l'application complète (HTML, CSS, JavaScript)
exemples/offres-exemple.json  offres fictives pour essayer l'import
docs/captures/              captures d'écran (données fictives)
SECURITY.md                 politique de sécurité et dépendances
LICENSE                     licence MIT
```

## Dépendances

Aucune installation : les bibliothèques sont chargées depuis [jsDelivr](https://www.jsdelivr.com/) uniquement au moment où la fonction correspondante est utilisée.

| Bibliothèque | Version | Licence | Usage |
|---|---|---|---|
| [PDF.js](https://github.com/mozilla/pdf.js) (`pdfjs-dist`) | 3.11.174 | Apache‑2.0 | Lire le texte d'un CV en PDF |
| [mammoth](https://github.com/mwilliamson/mammoth.js) | 1.12.3 | BSD‑2‑Clause | Lire le texte d'un CV en .docx |
| [docx](https://github.com/dolanmiu/docx) | 8.5.0 | MIT | Exporter en Word |
| [jsPDF](https://github.com/parallax/jsPDF) | 4.2.1 | MIT | Exporter en PDF |
| [html2canvas](https://github.com/niklasvh/html2canvas) | 1.4.1 | MIT | PDF visuel |

Les polices (Archivo, Inter, Source Serif 4) viennent de Google Fonts ; sans connexion, la page utilise les polices du système.

## Licence

Distribué sous licence [MIT](LICENSE).
