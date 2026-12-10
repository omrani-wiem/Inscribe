# Documentation technique — InkScribe AI

## 1. Présentation

InkScribe AI est une application web de collecte, de transcription et d'analyse d'avis clients. Elle cible les responsables d'établissements qui souhaitent transformer des commentaires manuscrits ou saisis par leurs clients en données consultables et exploitables.

L'application combine une interface React, une API Java/Spring Boot, une base PostgreSQL et des services externes d'OCR et d'intelligence artificielle. Elle propose également un formulaire public accessible par QR code, la gestion sécurisée des comptes, un tableau de bord analytique et l'envoi de rapports hebdomadaires.

## 2. Fonctionnalités côté utilisateur

### Collecte des avis

- Import d'images, sélection ou glisser-déposer de fichiers et capture par caméra depuis l'interface d'analyse.
- Import de PDF multipages : chaque page est rendue en image avant son analyse.
- Formulaire public associé à un établissement et accessible à partir d'une URL/QR code. Le client peut transmettre un texte, une note et éventuellement son nom.
- Import d'avis existants depuis un CSV. La table accepte une colonne `transcription` et, facultativement, une colonne `rating`.
- Génération, téléchargement, copie et impression du QR code de collecte.

### Analyse et gestion

- Transcription OCR et analyse du texte : sentiment positif/neutre/négatif, thèmes, résumé, justification, niveau de confiance, mots-clés et note lorsqu'elle est explicitement présente.
- Marquage des avis nécessitant une vérification, édition manuelle, tags, suppression, réanalyse et brouillon de réponse client généré par IA.
- Repérage des doublons par similarité de Jaccard sur les mots des transcriptions (seuil de 0,75). Il s'agit d'une comparaison lexicale côté frontend, et non d'une recherche vectorielle ou d'embeddings.
- Tableau de bord avec indicateurs, visualisations, filtres par période/sentiment/thème/confiance, recherche et vues analytiques.
- Export des avis en CSV et sauvegarde/restauration JSON depuis les réglages.
- Rapport récapitulatif hebdomadaire configurable, envoyable à la demande ou automatiquement le lundi à 8 h, heure de Tunis.

### Comptes

- Inscription liée à un établissement, vérification de l'adresse e-mail, connexion et réinitialisation du mot de passe.
- Authentification à deux facteurs TOTP activable par l'utilisateur.
- Les données d'avis et les réglages sont associés au compte. Le formulaire public rattache les nouveaux avis à l'établissement visé.

## 3. Architecture

```mermaid
flowchart LR
  Client[Client du formulaire QR] --> Browser[Navigateur React]
  Manager[Responsable] --> Browser
  Browser -->|requêtes /api| Nginx[nginx]
  Nginx --> Backend[API Spring Boot]
  Backend --> DB[(PostgreSQL)]
  Backend --> OCR[OCR.space / Mistral OCR]
  Backend --> LLM[Gemini / Mistral / Groq]
  Backend --> SMTP[Serveur SMTP]
```

En production, nginx sert les fichiers du frontend et transmet les chemins `/api` au backend. Le frontend utilise la même origine pour l'API en production. En mode Vite développement, il appelle le backend sur le port `8080`. Docker Compose expose le site sur le port `8081`.

### Responsabilités principales

| Composant | Responsabilité | Technologies |
|---|---|---|
| `frontend/` | Interface, navigation, analyses et graphiques, file d'analyse, formulaires, appels REST | React 19, TypeScript, Vite 6, Material Web |
| `backend/` | Authentification, règles métier, appels OCR/LLM, persistance, e-mail | Java 21, Spring Boot 4.1.1, Spring MVC, Spring Security, Spring Data JPA |
| Base de données | Comptes, avis, paramètres par compte | PostgreSQL 16, Hibernate/JPA, colonnes JSONB |
| Serveur web | Livraison de l'application et proxy `/api` | nginx |
| Déploiement | Conteneurisation et orchestration locale | Docker, Docker Compose |

## 4. Technologies et dépendances

### Frontend

- **React 19 / React DOM** : composants et rendu de l'interface.
- **TypeScript 5.6** : typage du frontend.
- **Vite 6** et plugin React : serveur de développement et compilation.
- **Material Web 2** : composants d'interface et design system Material.
- **pdfjs-dist** : rendu des pages PDF en images.
- **qrcode** : génération du QR code.
- **@huggingface/transformers** : modèle local de sentiment utilisé comme solution de secours pour une réanalyse texte quand l'API backend échoue.
- **@google/generative-ai** est présent dans les dépendances du frontend ; le flux d'analyse décrit par l'application actuelle passe néanmoins par les routes backend.

### Backend

- **Java 21** et **Maven** (Maven Wrapper disponible).
- **Spring Boot 4.1.1**, Spring MVC pour l'API REST, Spring Data JPA/Hibernate pour la persistance.
- **Spring Security** et OAuth2 Resource Server pour la validation des JWT.
- **PostgreSQL JDBC** pour la connexion à la base.
- **Spring Mail** pour l'envoi de codes et rapports par SMTP.
- API HTTP des fournisseurs OCR/LLM appelée depuis le service `AiService`.

### Infrastructure et CI

- **PostgreSQL 16**, conteneurs Docker, Docker Compose et nginx.
- **GitHub Actions** : job de tests backend avec service PostgreSQL, compilation du frontend et construction des images backend/frontend.
- Le workflow utilise Java 21 pour le backend et Node.js 22 pour le frontend.

## 5. Fonctionnement du pipeline OCR et IA

### Analyse d'une image

1. Le frontend charge le fichier, le compresse/réduit et, selon les réglages, peut appliquer un prétraitement d'image pour OCR.space.
2. Les PDF sont convertis en images page par page dans le navigateur.
3. Le frontend envoie l'image à `POST /api/ai/analyze-image`. Le backend sélectionne le moteur défini dans les réglages du compte :
   - **Gemini** : traitement image, transcription et analyse dans le même appel.
   - **Mistral OCR** : extraction du texte, puis analyse textuelle par un fournisseur LLM configuré.
   - **OCR.space** : OCR (moteur 2, langue `fre` dans la requête), puis analyse textuelle par un fournisseur LLM configuré.
   - **Groq** : pas de traitement d'image dans cette application ; disponible pour l'analyse de texte.
4. Le résultat du modèle est converti en objet métier : transcription, sentiment, thèmes (jusqu'à cinq), note valide éventuelle, résumé, confiance, justification, mots-clés, indicateur de vérification et source.
5. L'avis est sauvegardé par le backend et réapparaît dans les vues du tableau de bord.

Les appels HTTP aux fournisseurs IA retentent jusqu'à trois fois après l'essai initial pour les erreurs réseau, HTTP 429 et HTTP 5xx, avec un délai progressif. Les analyses de texte peuvent basculer vers un autre fournisseur si plusieurs clés sont enregistrées. Cela ne constitue pas un fallback automatique entre moteurs OCR.

### Analyse des avis publics

Le formulaire public enregistre un avis lié à l'identifiant de l'établissement. Le backend déclenche ensuite l'analyse en tâche asynchrone. L'interface interroge périodiquement la liste des avis pour refléter l'arrivée et la fin de cette analyse.

### Solution de secours locale

Pour la réanalyse d'un texte déjà transcrit, le frontend tente l'API du backend puis peut recourir au classifieur de sentiment Transformers exécuté dans le navigateur si l'appel échoue. Cette solution fournit un sentiment et une confiance estimée, mais pas tous les champs d'une analyse backend complète.

## 6. API REST

Toutes les routes sont sous `/api`. Les routes protégées requièrent un JWT dans l'en-tête `Authorization: Bearer ...`. Les opérations publiques sont limitées aux routes listées ci-dessous.

| Routes | Utilité |
|---|---|
| `/auth/register`, `/auth/verify-email`, `/auth/resend-code` | Création de compte et vérification e-mail |
| `/auth/login`, `/auth/login/2fa`, `/auth/me` | Connexion, seconde étape TOTP et profil de session |
| `/auth/forgot`, `/auth/reset` | Demande et exécution de la réinitialisation du mot de passe |
| `/auth/2fa/setup`, `/auth/2fa/enable`, `/auth/2fa/disable` | Configuration et gestion de la double authentification |
| `GET/POST /feedback`, `PUT/DELETE /feedback/{id}` | Lister, créer, modifier et supprimer les avis du compte connecté |
| `GET /public/shop/{shopId}` | Obtenir le nom public d'un établissement |
| `POST /public/feedback/{shopId}` | Soumettre un avis sans connexion |
| `GET/PUT /settings` | Lire et enregistrer les réglages du compte et les clés IA |
| `POST /ai/analyze-text` | Analyser un texte |
| `POST /ai/analyze-image` | Transcrire et analyser une image |
| `POST /ai/reply` | Générer une proposition de réponse |
| `GET/PUT /digest`, `POST /digest/send` | Consulter/configurer ou envoyer un rapport |

## 7. Modèle de données

Le schéma est actuellement géré par Hibernate avec `ddl-auto=update`; aucune migration Flyway n'est configurée.

### `app_user`

Contient l'adresse e-mail, le hachage du mot de passe, le nom et l'identifiant public de l'établissement, l'état de vérification, les compteurs/blocages de connexion, les informations temporaires des codes e-mail, l'état et le secret TOTP, ainsi que les préférences et la date du dernier digest.

### `feedback`

Contient notamment l'identifiant et la date, la transcription, le sentiment, les thèmes, la note, le résumé, la confiance, la justification, le statut de vérification, la source, les informations éventuelles sur le répondant, les tags, le lien de doublon, le brouillon de réponse, l'image scannée, les mots-clés et l'identifiant du compte propriétaire. Les listes et objets structurés sont stockés en JSONB ; l'image scannée peut être stockée en texte/base64.

### `app_settings`

Une entrée par compte contient les réglages fonctionnels en JSONB et les clés de services IA dans un champ chiffré séparé.

## 8. Sécurité

- API stateless, JWT signés en HS256 et expirant après sept jours ; le jeton temporaire de l'étape MFA n'autorise pas l'accès aux routes protégées.
- Mots de passe et codes e-mail hachés via BCrypt.
- Vérification e-mail et réinitialisation par codes temporaires, avec durée de validité et nombre d'essais limités.
- Blocage du compte après cinq échecs de connexion pendant quinze minutes.
- TOTP à six chiffres (RFC 6238) ; secret chiffré et numéro d'étape enregistré pour empêcher la réutilisation d'un code.
- Clés API des fournisseurs et secret TOTP chiffrés côté serveur en AES-GCM ; les valeurs des clés ne sont pas renvoyées au frontend.
- Contrôle d'accès par compte sur les opérations liées aux avis et réglages.
- Filtre de limitation de débit en mémoire par adresse IP pour routes d'authentification, IA, digest et soumission publique. Les limites et fenêtres sont définies dans `RateLimitFilter`; cette limitation ne se partage pas entre plusieurs instances du backend.

Les secrets de signature JWT et de chiffrement doivent être fournis via l'environnement et ne doivent pas être committés. Les valeurs présentes dans `.env.example` sont des exemples et doivent être remplacées.

## 9. E-mails et rapports

Les e-mails de vérification, de récupération et de rapport sont envoyés par le backend via SMTP lorsque l'envoi est activé et configuré. Sans configuration valide, `MailService` journalise le contenu en mode développement au lieu de l'envoyer. Il faut donc éviter d'exposer les logs de développement, car ils peuvent inclure des codes temporaires.

Le rapport hebdomadaire est construit côté backend à partir des sept derniers jours : volumes par sentiment, proportion d'avis négatifs, éléments à vérifier, thèmes fréquents et quelques avis négatifs récents. L'envoi automatique est planifié le lundi à 8 h, fuseau `Africa/Tunis`.

## 10. Démarrage et configuration

### Docker Compose (Windows PowerShell)

À la racine du dépôt, initialiser `.env` uniquement s'il n'existe pas, remplacer les valeurs d'exemple par des secrets forts, puis démarrer les services :

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
docker compose up --build
```

Le site est servi sur `http://localhost:8081`. Le Compose local démarre PostgreSQL, attend son healthcheck, puis lance le backend et nginx. Le volume `pgdata` conserve les données PostgreSQL.

Variables principales :

| Variable | Rôle |
|---|---|
| `DB_PASSWORD` | Mot de passe de la base |
| `JWT_SECRET` | Secret de signature des JWT |
| `ENC_KEY` | Clé de chiffrement des secrets stockés |
| `MAIL_USER`, `MAIL_PASSWORD` | Identifiants SMTP |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM`, `MAIL_ENABLED` | Paramètres d'envoi d'e-mails |
| `DOMAIN` | Domaine utilisé par la configuration CORS de production |

### Développement séparé

Le backend requiert Java 21, PostgreSQL local et les variables `JWT_SECRET` et `ENC_KEY` (SMTP facultatif). Dans deux terminaux :

```powershell
# Terminal 1
Set-Location backend
.\mvnw.cmd spring-boot:run

# Terminal 2
Set-Location frontend
npm install
npm run dev
```

Le frontend Vite est configuré pour joindre le backend sur le port `8080`. Les paramètres de connexion locale à PostgreSQL sont dans `backend/src/main/resources/application.properties`.

## 11. Tests et validation continue

Les tests backend présents couvrent les parcours d'authentification, le TOTP, le chiffrement et la limitation de débit. Les rapports Surefire actuellement présents indiquent 25 tests au total : 9 tests d'authentification, 9 tests TOTP, 6 tests de chiffrement et 1 test de limitation de débit. La CI lance Maven avec PostgreSQL 16.

```powershell
Set-Location backend
.\mvnw.cmd test

Set-Location ..\frontend
npm ci
npm run build
```

Le workflow GitHub Actions compile/teste le backend, construit le frontend avec `npm run build`, puis construit les deux images Docker. Il s'agit de ce que la CI est configurée pour faire ; l'existence du workflow ne signifie pas que chaque exécution distante a réussi.

## 12. Organisation du dépôt

```text
backend/
  src/main/java/com/inkscribe/backend/
    *Controller.java       endpoints REST (auth, avis, IA, rapport)
    AiService.java         OCR, LLM, validation/normalisation des réponses
    *Service.java          chiffrement, e-mail et rapport
    *Repository.java       accès aux entités JPA
    *Entity.java           utilisateurs, avis et réglages
    SecurityConfig.java    règles Spring Security et JWT
    RateLimitFilter.java   contrôle de débit HTTP
  src/main/resources/      configuration Spring
  src/test/java/           tests unitaires et d'intégration
frontend/
  src/App.tsx              navigation, filtres globaux, orchestration des pages
  src/store.ts             état frontend, queue, appels API et persistance distante
  src/api.ts               client HTTP et routes API
  src/pages/               Overview, Analytics, Analyzer, FeedbackTable, Settings, Integrations, SubmitPage
  src/components/          navigation, graphiques et composants partagés
  src/utils/               PDF, image, sentiment local, CSV, QR code
  docs/original-spec.md    spécification initiale de l'interface
docker-compose.yml         environnement local
docker-compose.prod.yml    configuration Compose de production
```

## 13. Limites et évolutions envisageables

- Le schéma est mis à jour par Hibernate ; des migrations versionnées Flyway seraient plus sûres pour les évolutions de production.
- La limitation de débit en mémoire n'est pas distribuée ; plusieurs instances exigeraient un stockage partagé.
- Le stockage base64 des images peut faire grossir PostgreSQL ; un stockage objet et une politique de rétention seraient adaptés à grande échelle.
- Le traitement OCR dépend de fournisseurs externes, de leurs quotas et de leur disponibilité ; il n'y a pas de bascule automatique vers un autre moteur OCR.
- La qualité de l'analyse dépend du modèle et du texte transcrit ; les avis à faible confiance nécessitent une vérification humaine.
- Il n'y a pas de codes de récupération pour la 2FA, ni de pagination serveur des avis.
- Le fallback local de sentiment ne remplace pas l'analyse complète du backend.
- `frontend/src/utils/emailDigest.ts` contient un ancien helper EmailJS ; le parcours actuel de rapport utilisé par l'interface passe par l'API `/digest` du backend.
