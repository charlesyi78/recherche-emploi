# Politique de sécurité

## Signaler une faille

Merci de **ne pas ouvrir d'issue publique** pour une faille de sécurité. Utilisez le signalement privé de GitHub : onglet **Security → Report a vulnerability** de ce dépôt. Décrivez le problème, comment le reproduire et son impact. Une réponse est donnée dès que possible.

N'incluez jamais de données personnelles réelles (CV, lettre, coordonnées) dans un signalement, une issue ou une pull request : utilisez des données fictives.

## Ce que le dépôt ne contient pas (et ne doit jamais contenir)

- Données personnelles : CV, lettres, offres suivies, notes, noms, e‑mails, numéros de téléphone.
- Secrets : clés d'API (Anthropic ou autres), jetons, mots de passe, fichiers `.env`.
- Exports de l'application (`offres-*.csv`, `offres-*.json`), CV ou lettres générés (`CV - *.pdf`, `Lettre - *.docx`…). Le fichier `.gitignore` les exclut par défaut.

L'application n'a besoin d'aucune clé : en mode artifact, les appels à Claude passent par le compte claude.ai de l'utilisateur ; en mode autonome, aucune fonction IA n'est appelée.

## Où vont les données

| Mode | Stockage | Envois vers l'extérieur |
|---|---|---|
| Autonome (`index.html` ouvert localement) | `localStorage` du navigateur | Aucun envoi de données. Seuls des fichiers statiques sont téléchargés : bibliothèques (jsDelivr) et polices (Google Fonts). |
| Artifact Claude | Stockage privé de l'artifact sur claude.ai | Texte du CV, critères et annonce envoyés à Claude, uniquement quand l'utilisateur clique sur une fonction Claude. |

## Mesures dans le code

- **XSS** : tout texte provenant de l'utilisateur, d'une annonce, d'un import JSON ou de Claude passe par une fonction d'échappement avant affichage. Les liens ne sont rendus cliquables que s'ils commencent par `https://` et s'ouvrent avec `rel="noopener"`.
- **Intégrité des dépendances (SRI)** : chaque bibliothèque est chargée depuis une URL à version figée avec un attribut `integrity` (SHA‑384) et `crossorigin="anonymous"`. Seules les URL listées dans la table `SRI` de `index.html` peuvent être chargées. Les empreintes ont été calculées sur les paquets officiels npm.
- **PDF.js** : `isEvalSupported: false` est passé à `getDocument`, ce qui neutralise la faille [CVE‑2024‑4367](https://github.com/advisories/GHSA-wgrm-67xf-hhpq) (exécution de JavaScript via un PDF piégé) présente dans les versions < 4.2.67.
- **Référent** : `no-referrer` pour ne pas transmettre l'adresse de la page aux CDN.
- Pas de `eval`, pas de télémétrie, pas de cookies.

## Revue des dépendances (décembre 2026)

| Bibliothèque | Version | Statut |
|---|---|---|
| pdfjs-dist | 3.11.174 | CVE‑2024‑4367 neutralisée par `isEvalSupported: false`. La migration vers la v4+ (modules ES uniquement) est une évolution possible. |
| mammoth | 1.12.3 | Mise à jour depuis 1.6.0 pour corriger [CVE‑2025‑11849](https://osv.dev/vulnerability/CVE-2025-11849) (traversée de répertoire, corrigée en 1.11.0). |
| jspdf | 4.2.1 | Mise à jour depuis 2.5.1, qui cumulait plusieurs avis de sécurité (dont [CVE‑2025‑68428](https://asec.ahnlab.com/en/91954/) et les avis de 2026 corrigés en 4.x). |
| docx | 8.5.0 | Aucun avis connu. |
| html2canvas | 1.4.1 | Aucun avis connu ; dernière version publiée. |

Pour mettre à jour une bibliothèque : changer la version dans l'URL, recalculer l'empreinte et remplacer la valeur dans la table `SRI` :

```sh
npm pack jspdf@4.2.1
tar xzf jspdf-4.2.1.tgz
echo "sha384-$(openssl dgst -sha384 -binary package/dist/jspdf.umd.min.js | openssl base64 -A)"
```

## Réglages GitHub recommandés

Dans **Settings → Code security** du dépôt, activer :
- **Secret scanning** et **Push protection** (bloque un push contenant une clé ou un jeton) ;
- **Private vulnerability reporting** (pour le signalement privé décrit plus haut).

Et dans **Settings → Branches**, protéger la branche `main` (pull request obligatoire avant fusion).
