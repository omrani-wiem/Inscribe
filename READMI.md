# InkScribe AI

InkScribe AI est une application web de gestion et d'analyse des avis clients. Un responsable d'établissement peut importer des avis manuscrits, recueillir des avis via un formulaire public et un QR code, puis consulter les résultats dans un tableau de bord.

Ce fichier présente le fonctionnement global du projet. Les détails d'interface et du pipeline sont également décrits dans [frontend/README.md](frontend/README.md).

## À quoi sert l'application ?

Le parcours principal est le suivant :

1. Le responsable crée un compte associé à un établissement et vérifie son adresse e-mail.
2. Il importe des photos ou des PDF d'avis manuscrits, ou partage le QR code de son établissement avec ses clients.
3. Les avis sont transcrits et analysés : sentiment, thèmes, résumé, mots-clés, niveau de confiance et éventuelle demande de vérification.
4. Le responsable consulte, filtre, corrige, exporte et réanalyse les avis depuis le tableau de bord.
5. Il peut demander une proposition de réponse à un avis et activer un rapport récapitulatif hebdomadaire par e-mail.

## Fonctionnalités

- **Collecte** : import d'images, capture par caméra et import de PDF multipages ; formulaire public lié à un établissement et accessible par QR code.
- **OCR et analyse** : transcription d'écriture manuscrite avec Gemini, Mistral OCR ou OCR.space, puis analyse par IA quand une clé compatible est configurée. Groq est disponible pour l'analyse de texte, mais pas pour la vision.
- **Résultats** : sentiment positif/neutre/négatif, thèmes, note si elle est indiquée, résumé, justification, mots-clés positifs/négatifs et niveau de confiance. Les résultats peu fiables sont marqués pour vérification.
- **Tableau de bord** : indicateurs, tendances et graphiques, filtres et recherche dans les avis, tags, repérage de doublons et export/import de données.
- **Aide à la réponse** : génération d'un brouillon de réponse par IA.
- **Rapport hebdomadaire** : récapitulatif des avis, sentiments, thèmes et avis négatifs, envoyé le lundi à 8 h (heure de Tunis) lorsque l'option est activée et que l'e-mail est configuré.
- **Comptes** : chaque compte est rattaché à un établissement et ses avis et réglages sont isolés de ceux des autres comptes.

## Captures d'écran

Les captures de l'application sont conservées dans le dossier [`images/`](images/).

### Tableau de bord

![Vue d'ensemble — partie 1](images/overview_partie1.png)

![Vue d'ensemble — partie 2](images/overview_partie2.png)

### Analyse OCR

![Analyseur OCR](images/Analyser.png)

### Gestion des avis

![Liste des avis](images/All_feedback.png)

### Analyses

![Analyses — partie 1](images/Analytics_partie1.png)

![Analyses — partie 2](images/Analytics_partie2.png)

![Analyses — partie 3](images/Analytics_partie3.png)

### Intégrations

![Intégrations — partie 1](images/Integration-partie1.png)

![Intégrations — partie 2](images/integration_partie2.png)

### Réglages

![Réglages — partie 1](images/settings.png)

![Réglages — partie 2](images/settings2.png)

## Architecture et responsabilités

```mermaid
flowchart LR
  C[Client : formulaire QR] --> W[Navigateur : React]
  U[Responsable : tableau de bord] --> W
  W -->|/api| N[nginx]
  N --> B[API Spring Boot]
  B --> DB[(PostgreSQL)]
  B --> AI[Gemini / Mistral / OCR.space / Groq]
  B --> SMTP[Serveur SMTP]
```

| Partie | Rôle | Technologies |
|---|---|---|
| `frontend/` | Pages du tableau de bord, formulaires, visualisations et appels API | React 19, TypeScript, Vite, Material Web |
| `backend/` | Authentification, gestion des avis et réglages, appels aux fournisseurs IA, rapports | Java 21, Spring Boot, Spring Security, Spring Data JPA |
| Base de données | Comptes, avis, réglages et données de rapport | PostgreSQL 16 |
| Déploiement | Conteneurs de l'application et routage des requêtes | Docker Compose, nginx |

En production, nginx sert l'application React et transmet les requêtes `/api` au backend. Le backend conserve les données dans PostgreSQL ; le navigateur n'est donc pas le stockage principal. Une migration existe pour reprendre d'anciens avis et réglages conservés dans le `localStorage`.

## Comment fonctionne le traitement d'un avis ?

### Avis manuscrit

1. Le frontend accepte des images et des PDF ; les pages d'un PDF sont rendues en images. Les images sont réduites avant envoi. Un prétraitement d'image est disponible pour OCR.space.
2. Le backend utilise le fournisseur choisi dans les réglages du compte :
   - **Gemini** peut transcrire l'image et analyser le texte dans le même traitement.
   - **Mistral OCR** et **OCR.space** extraient d'abord le texte ; le backend le fait ensuite analyser par un fournisseur de langage configuré.
   - **Groq** ne traite pas directement les images dans ce projet ; il peut servir à l'analyse de texte.
3. Les résultats sont normalisés et enregistrés dans PostgreSQL. Sans clé de fournisseur de langage, le texte extrait peut être conservé sans analyse complète et marqué comme nécessitant une vérification.

### Avis saisi ou reçu par QR code

- Les avis soumis par le formulaire public sont enregistrés pour l'établissement correspondant, puis une analyse asynchrone est lancée.
- La réanalyse d'un avis existant utilise d'abord l'API du backend. Le frontend dispose aussi d'un modèle local de sentiment en secours si l'API ne répond pas ; ce résultat local ne fournit pas les mêmes thèmes et détails qu'une analyse IA complète.

## API principale

Les routes sont préfixées par `/api`. Les routes d'avis, de réglages, d'IA et de rapport sont réservées aux utilisateurs authentifiés, sauf les routes publiques du formulaire.

| Groupe | Opérations principales |
|---|---|
| `/auth` | Inscription, vérification d'e-mail, connexion, réinitialisation de mot de passe, session et configuration 2FA |
| `/feedback` | Lister, créer, modifier et supprimer les avis du compte connecté |
| `/public/shop/{shopId}` et `/public/feedback/{shopId}` | Afficher un établissement et soumettre un avis sans compte |
| `/settings` | Lire et enregistrer les réglages et clés de fournisseurs du compte |
| `/ai` | Analyser du texte ou une image, générer une proposition de réponse |
| `/digest` | Consulter/configurer le rapport hebdomadaire ou l'envoyer immédiatement |

## Sécurité et données

- Les mots de passe sont hachés avec BCrypt ; les jetons de session JWT expirent après sept jours.
- La vérification d'adresse e-mail et la réinitialisation du mot de passe utilisent des codes temporaires. Le compte est bloqué pendant 15 minutes après cinq échecs de connexion.
- La double authentification TOTP (codes à six chiffres, RFC 6238) est disponible ; le secret TOTP est chiffré et un code déjà utilisé n'est pas accepté à nouveau.
- Les clés des fournisseurs IA et les secrets TOTP sont chiffrés côté serveur avec AES-GCM. Ils ne sont pas retournés à l'interface en clair.
- Les avis et réglages sont associés au compte propriétaire. Les données du formulaire public sont rattachées à l'identifiant de l'établissement.
- L'API est stateless. Les clés de signature JWT et de chiffrement doivent être définies par l'environnement et conservées secrètes.

## Configuration et démarrage

### Avec Docker Compose

À la racine du dépôt, créez `.env` à partir de `.env.example`, puis remplacez les valeurs d'exemple par des secrets forts et configurez le courrier si nécessaire.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
docker compose up --build
```

L'application est ensuite accessible sur [http://localhost:8081](http://localhost:8081). Compose démarre PostgreSQL, le backend et le frontend nginx. Sans SMTP configuré, les e-mails ne sont pas envoyés : en mode développement, leur contenu (y compris les codes de vérification) est écrit dans les logs du backend, consultables avec `docker compose logs backend`.

Variables principales :

| Variable | Utilisation |
|---|---|
| `DB_PASSWORD` | Mot de passe PostgreSQL |
| `JWT_SECRET` | Signature des jetons de session |
| `ENC_KEY` | Clé de chiffrement des secrets stockés |
| `MAIL_USER`, `MAIL_PASSWORD` | Identifiants SMTP |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM`, `MAIL_ENABLED` | Paramètres d'envoi d'e-mails |
| `DOMAIN` | Domaine utilisé par la configuration de production pour CORS |

L'envoi réel des e-mails est désactivé par défaut ; configurez l'expéditeur et les identifiants SMTP, puis définissez `MAIL_ENABLED=true` pour l'activer.

### En développement

Le backend a besoin d'une instance PostgreSQL locale et des variables `JWT_SECRET` et `ENC_KEY`. Configurez aussi les paramètres SMTP si vous voulez tester l'envoi réel des e-mails.

```powershell
# Terminal 1, dossier backend
.\mvnw.cmd spring-boot:run

# Terminal 2, dossier frontend
npm install
npm run dev
```

En développement, Vite utilise l'API sur le port `8080`. Dans la configuration Docker, l'interface est exposée sur le port `8081` et nginx relaie `/api` au backend.

## Tests

Les tests backend couvrent notamment les parcours d'authentification, le TOTP, le chiffrement, la limitation de débit et l'isolation des avis. Les tests d'intégration nécessitent PostgreSQL, selon la configuration de test du projet.

```powershell
cd backend
.\mvnw.cmd test
```

Le frontend peut être vérifié et compilé avec :

```powershell
cd frontend
npm install
npm run build
```

## Structure du dépôt

```text
backend/
  src/main/java/...       API REST, sécurité, services IA, e-mail et persistance
  src/main/resources/     configuration Spring
  src/test/               tests unitaires et d'intégration
frontend/
  src/pages/              pages Overview, Analyzer, Analytics, Feedback, Settings, Integrations
  src/components/         navigation, graphiques et composants partagés
  src/utils/              traitement d'image/PDF, import/export et QR code
  docs/original-spec.md   spécification initiale de l'interface
docker-compose.yml        environnement local conteneurisé
docker-compose.prod.yml   variante destinée au déploiement
```

## Limites et points d'attention

- Le schéma de base est actuellement mis à jour par Hibernate (`ddl-auto=update`) ; il n'y a pas encore de migrations Flyway.
- Les images de feedback sont transportées en base64 et peuvent augmenter la taille des données ; le stockage objet serait préférable à grande échelle.
- Le contrôle de débit est en mémoire et ne convient pas à plusieurs instances backend sans stockage partagé.
- Il n'y a pas de codes de secours pour la 2FA.
- Les résultats d'analyse automatique peuvent nécessiter une vérification humaine, particulièrement si l'écriture est difficile à lire.
