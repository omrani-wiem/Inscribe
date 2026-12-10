# InkScribe AI

InkScribe AI est une application web de gestion des avis clients destinée aux établissements. Elle transforme des avis manuscrits (photos ou PDF) et des avis envoyés par formulaire en données structurées : transcription, sentiment, thèmes, mots-clés et indicateurs consultables dans un tableau de bord.

Le projet réunit une interface React, une API Spring Boot, PostgreSQL et des fournisseurs externes d'OCR et d'IA. Les responsables peuvent aussi partager un QR code pour recueillir des avis publics et recevoir un digest hebdomadaire par e-mail.

Pour une description technique plus détaillée, consulter [DOCUMENTATION_PROJET.md](DOCUMENTATION_PROJET.md).

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Fonctionnement](#fonctionnement)
- [Captures d'écran](#captures-décran)
- [Architecture](#architecture)
- [Structure du projet](#structure-du-projet)
- [Démarrage rapide](#démarrage-rapide)
- [Configuration](#configuration)
- [Développement](#développement)
- [Déploiement en production](#déploiement-en-production)
- [Sécurité](#sécurité)
- [Tests et CI](#tests-et-ci)
- [Limites connues et pistes](#limites-connues-et-pistes)

## Fonctionnalités

- **Import et collecte** : photos, capture caméra, PDF multi-pages ou formulaire public associé à l'établissement et accessible par QR code.
- **OCR et analyse IA** : Gemini peut analyser l'image directement ; Mistral OCR et OCR.space transcrivent l'image avant l'analyse textuelle. Groq est disponible pour l'analyse de texte, pas pour la vision.
- **Résultats** : transcription, sentiment, thèmes, note éventuelle, résumé, confiance, mots-clés positifs/négatifs et brouillon de réponse.
- **Tableau de bord** : tendances, alertes sur le taux d'avis négatifs, détection de doublons, filtres.
- **Gestion des avis** : correction, réanalyse, tags, recherche et import/export CSV/JSON.
- **Comptes** : les avis et les réglages sont isolés par compte ; authentification à deux facteurs TOTP disponible.
- **Digest hebdomadaire** : rapport envoyé le lundi à 8 h, heure de Tunis, si l'option et le service e-mail sont configurés.

## Fonctionnement

1. Le responsable crée un compte lié à son établissement et vérifie son adresse e-mail.
2. Il importe une photo/PDF ou partage le QR code de son formulaire public.
3. Le navigateur envoie la demande à l'API Spring Boot. Le backend choisit le fournisseur configuré, extrait le texte si nécessaire, puis structure l'analyse.
4. Les avis et réglages sont enregistrés dans PostgreSQL et affichés dans les vues de gestion et d'analyse.
5. Le responsable peut corriger ou réanalyser un avis, exporter ses données et configurer le digest hebdomadaire.

Les appels aux fournisseurs OCR/IA partent du backend. Leurs clés se configurent dans l'application et sont stockées chiffrées.

## Captures d'écran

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

## Architecture

```mermaid
flowchart LR
  Manager[Responsable] --> Browser[Navigateur React]
  Customer[Client via QR] --> Browser
  Browser -->|Production : /api| Nginx[nginx]
  Nginx -->|Proxy| API[API Spring Boot]
  Browser -->|Développement : port 8080| API
  API --> DB[(PostgreSQL)]
  API --> OCR[Gemini Vision / Mistral OCR / OCR.space]
  API --> LLM[Gemini / Mistral / Groq]
  API --> Mail[Serveur SMTP]
  Browser --> Local[Transformers.js : secours pour réanalyse texte]
```

En production, nginx sert le frontend compilé et relaie `/api` vers le backend. En développement, Vite sert le frontend sur le port `3000` et le navigateur appelle le backend sur le port `8080`. PostgreSQL conserve les comptes, les avis et les réglages.

| Couche | Technologies |
|---|---|
| Frontend | React 19, TypeScript 5.6, Vite 6, Material Web 2, PDF.js, Transformers.js |
| Backend | Java 21, Spring Boot 4.1, Spring MVC, Spring Security, Spring Data JPA, Spring Mail |
| Données | PostgreSQL 16, Hibernate/JPA, JSONB |
| OCR et IA | Google Gemini, Mistral, OCR.space, Groq (texte uniquement) |
| Déploiement et CI | Docker Compose, nginx, GitHub Actions ; reverse proxy HTTPS externe facultatif (ex. Caddy) |

## Structure du projet

```
.
├── backend/                  API Spring Boot
│   └── src/main/java/com/inkscribe/backend/
│       ├── AuthController        inscription, connexion, 2FA, reset mot de passe
│       ├── ApiController         avis, établissements, formulaire public
│       ├── AiController / AiService   OCR et analyse IA
│       ├── DigestService         digest hebdomadaire
│       ├── SecurityConfig, RateLimitFilter
│       └── CryptoService, Totp, KeyStore
├── frontend/                 SPA React (Vite)
│   ├── src/pages/            Analyzer, Overview, Analytics, FeedbackTable, Settings, …
│   └── src/utils/            OCR/PDF, prétraitement, import/export, QR code
├── DOCUMENTATION_PROJET.md   documentation technique détaillée
├── docker-compose.yml        stack locale (db + backend + web)
├── docker-compose.prod.yml   stack de production
└── .github/workflows/ci.yml  tests backend, build frontend, build Docker
```

## Démarrage rapide

Prérequis : Docker et Docker Compose.

```powershell
git clone https://github.com/omrani-wiem/Inscribe.git
cd Inscribe
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
# Ouvrir .env et définir DB_PASSWORD, JWT_SECRET et ENC_KEY
docker compose up --build
```

Sous macOS/Linux ou Git Bash, utilisez `cp .env.example .env` à la place de `Copy-Item`. Remplacez les valeurs d'exemple dans `.env` par des secrets locaux avant le démarrage.

Ouvrir <http://localhost:8081>. Docker Compose démarre PostgreSQL, l'API et nginx qui sert le frontend.

Sans SMTP configuré, les codes envoyés par e-mail (vérification, réinitialisation) s'affichent dans les logs :

```bash
docker compose logs backend
```

## Configuration

Les variables se définissent dans `.env` à la racine :

| Variable | Rôle |
|---|---|
| `DB_PASSWORD` | Mot de passe PostgreSQL |
| `JWT_SECRET` | Secret de signature des jetons JWT (HS256), long et aléatoire |
| `ENC_KEY` | Secret de chiffrement des secrets stockés (32 caractères minimum) |
| `MAIL_USER`, `MAIL_PASSWORD` | Identifiants SMTP |
| `MAIL_ENABLED`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM` | Options SMTP ; avec Compose, l'envoi est désactivé par défaut |
| `DOMAIN` | Nom de domaine (utilisé en production pour CORS) |

Générer des secrets robustes :

```bash
openssl rand -base64 48   # JWT_SECRET
openssl rand -base64 32   # ENC_KEY
```

Les clés des services IA se configurent dans **Settings** : OCR.space, Mistral, Gemini et Groq. Groq sert uniquement à l'analyse de texte. Les clés sont stockées chiffrées et ne sont pas renvoyées au navigateur.

> Ne commitez jamais votre fichier `.env`. Changez `ENC_KEY` et `JWT_SECRET` avant tout déploiement : la valeur de développement par défaut n'est pas sûre.

## Développement

Le mode développement nécessite PostgreSQL accessible sur `localhost:5432`, avec une base `inkscribe` et un utilisateur `postgres`. Le backend attend également les variables `JWT_SECRET` et `ENC_KEY` ; `DB_PASSWORD` est le mot de passe de cet utilisateur. Ne remplacez pas `application.properties` par le fichier d'exemple, qui ne contient pas toute la configuration de la base.

Dans PowerShell, définir les variables puis démarrer le backend :

```powershell
$env:DB_PASSWORD = "<mot-de-passe-postgres>"
$env:JWT_SECRET = "<secret-aleatoire>"
$env:ENC_KEY = "<secret-aleatoire-de-32-caracteres-ou-plus>"
cd backend
.\mvnw.cmd spring-boot:run
```

Dans un second terminal, démarrer le frontend (Node.js 22 recommandé) :

```powershell
cd frontend
npm ci
npm run dev
```

Vite s'ouvre sur <http://localhost:3000> et appelle l'API sur le port `8080`. Pour compiler le frontend : `npm run build`.

## Déploiement en production

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

Cette configuration restreint CORS à `https://${DOMAIN}`. Prévoir un reverse proxy HTTPS (par exemple Caddy) devant le conteneur `web`, exposé sur le port 8081.

## Sécurité

- Mots de passe hachés avec BCrypt, jetons JWT signés (HS256), API stateless.
- Vérification d'e-mail, réinitialisation de mot de passe par code à usage unique.
- 2FA TOTP (RFC 6238), secret chiffré en base, code non rejouable.
- Blocage du compte après 5 échecs, limitation de débit par IP.
- Clés API des services IA chiffrées (AES-256-GCM), jamais renvoyées au navigateur.
- Isolation stricte des données entre comptes, vérifiée par des tests.

## Tests et CI

```bash
cd backend && ./mvnw test
```

- Sous Windows PowerShell, utiliser `cd backend` puis `.\mvnw.cmd test`.
- **Unitaires** : TOTP contre les vecteurs officiels de la RFC 6238, chiffrement, limitation de débit.
- **Intégration** sur un vrai PostgreSQL : inscription, vérification d'e-mail, blocage, isolation des comptes, 2FA, formulaire public, chiffrement des clés.

GitHub Actions exécute à chaque push sur `main` et chaque pull request : les tests backend (avec PostgreSQL 16), le build du frontend (Node 22) et le build des images Docker.

## Limites connues et pistes

- Schéma géré par Hibernate (`ddl-auto=update`) : passer à Flyway.
- Images stockées en base64 dans la table : à déplacer vers un stockage objet.
- Pas de pagination de la liste d'avis ; limitation de débit en mémoire (non partagée entre instances).
- Pas de codes de secours 2FA.
- Prévu : évaluation chiffrée de la qualité des OCR.
