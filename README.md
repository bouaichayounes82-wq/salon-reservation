# Salon Réservation

Plateforme de prise de rendez-vous en ligne pour les barbiers et les salons de coiffure en Tunisie, vendue par abonnement, salon par salon.

- **Les clients** réservent seuls, à toute heure : prestation, coiffeur, jour et heure.
- **Chaque patron** a son tableau de bord : planning du jour, équipe, prix, horaires, jours fermés, notifications sur téléphone.
- **L'administrateur** (le vendeur de la plateforme) crée les salons, gère leurs abonnements et coupe l'accès des salons qui ne paient pas.

> Ce dépôt présente le projet et son architecture. Le code source est privé, car l'application est commercialisée auprès des salons. Démo et visite du code sur demande.

<p>
  <img src="docs/captures/salon.jpg" width="250" alt="Page publique d'un salon avec l'enseigne de barbier en 3D">
  <img src="docs/captures/reservation.jpg" width="250" alt="Choix du jour et de l'heure par le client">
  <img src="docs/captures/tableau-de-bord.jpg" width="250" alt="Tableau de bord du patron : chiffres du jour et planning">
</p>

---

## Sommaire

1. [Fonctionnalités](#1-fonctionnalités)
2. [Stack technique](#2-stack-technique)
3. [Architecture](#3-architecture)
4. [Modèle de données](#4-modèle-de-données)
5. [Sécurité et séparation des salons](#5-sécurité-et-séparation-des-salons)
6. [Parcours d'une réservation](#6-parcours-dune-réservation)
7. [Notifications](#7-notifications)
8. [Abonnements](#8-abonnements)
9. [Interface](#9-interface)
10. [Tests](#10-tests)
11. [Déploiement](#11-déploiement)
12. [Choix techniques et compromis](#12-choix-techniques-et-compromis)
13. [Organisation du code](#13-organisation-du-code)
14. [Limites et suite](#14-limites-et-suite)

---

## 1. Fonctionnalités

### Client — `index.html?salon=<lien>`

- Page du salon : adresse, horaires, « Ouvert aujourd'hui » ou « Fermé », tarifs, boutons Appeler et Instagram.
- Réservation en 4 étapes : prestation, coiffeur (ou « Peu importe, le premier libre »), jour et heure, coordonnées.
- Connexion par **code à 6 chiffres reçu par email** (sans mot de passe), ou par mot de passe.
- Ticket de confirmation, ajout à l'agenda (fichier `.ics`), liste « Mes rendez-vous » avec annulation.
- Limite de 3 rendez-vous à venir par client et par salon, contre les réservations abusives.

### Patron — `dashboard.html`

- **Aujourd'hui** : nombre de rendez-vous, chiffre du jour estimé, demandes à confirmer, planning par coiffeur. Boutons Confirmer, Absent, Annuler, Appeler, WhatsApp.
- **Réservations** : vues jour, semaine et mois, filtre par coiffeur, recherche, et ajout manuel d'un rendez-vous pris par téléphone ou sur place.
- **Équipe** : coiffeurs (nom, couleur, actif ou non, ordre d'affichage).
- **Services et prix**, **Horaires** (jour par jour), **Jours fermés** (tout le salon ou un seul coiffeur, sur une période).
- **Mon salon** : infos publiques, mot de passe, confirmation automatique ou manuelle, pause entre deux clients.
- **Partager** : lien de réservation et QR code à imprimer.
- **Notifications** push sur le téléphone, et mise à jour en direct du planning avec un son à chaque nouvelle réservation.
- S'installe sur l'écran d'accueil comme une application (PWA).

### Administrateur — `admin.html`

- Liste des salons avec recherche, statut (Ouvert, Expire bientôt à 7 jours de la fin, Expiré, Suspendu) et chiffres (rendez-vous du mois, fin d'abonnement).
- **Créer un salon** : le compte du patron est créé avec un mot de passe provisoire, ainsi que des horaires par défaut et un premier coiffeur. Le message d'accès part par WhatsApp en un clic.
- **Prolonger** de 1, 3 ou 12 mois, **Suspendre**, **Réactiver**, **Nouveau mot de passe**, **Supprimer** (avec confirmation par le nom du salon).

---

## 2. Stack technique

| Couche | Choix |
| --- | --- |
| Interface | HTML, CSS et JavaScript (modules ES) **sans étape de compilation** |
| 3D | three.js, chargé à la demande |
| Base de données | PostgreSQL (Supabase), avec **Row Level Security**, triggers, fonctions SQL et contrainte d'exclusion |
| API | PostgREST (généré par Supabase) et fonctions SQL appelées en RPC |
| Connexion | Supabase Auth : code email (OTP) pour les clients, email et mot de passe pour les patrons et l'admin |
| Temps réel | Supabase Realtime (changements Postgres) |
| Serveur | 2 fonctions Edge Deno / TypeScript : `admin` et `notify` |
| Notifications | Web Push (VAPID) avec `web-push`, emails avec Resend (facultatif) |
| Appels sortants depuis la base | extension `pg_net` |
| Hébergement | Vercel (site statique), Supabase (base et fonctions) |
| Tests | SQL (Postgres jetable), `node:test`, `deno test`, Playwright (Chromium) |

Les bibliothèques navigateur (supabase-js, three.js, qrcode-generator) sont livrées dans `js/vendor/` : le site ne dépend d'aucun CDN.

---

## 3. Architecture

```mermaid
flowchart LR
  V["Vercel<br/>fichiers statiques"] --> NAV

  subgraph NAV["Navigateur"]
    direction TB
    C["index.html<br/>page client"]
    D["dashboard.html<br/>patron (PWA)"]
    A["admin.html<br/>administrateur"]
    SW["sw.js<br/>cache + push"]
  end

  subgraph SB["Supabase"]
    direction TB
    AUTH["Auth<br/>OTP email, mot de passe"]
    REST["PostgREST<br/>tables + RPC"]
    RT["Realtime"]
    PG[("PostgreSQL<br/>RLS, triggers,<br/>fonctions SQL")]
    FA["Edge Function<br/>admin"]
    FN["Edge Function<br/>notify"]
  end

  NAV -->|"supabase-js<br/>clé publique"| AUTH
  NAV -->|supabase-js| REST
  D -.->|temps réel| RT
  A -->|"jeton de l'admin"| FA
  REST --> PG
  RT --- PG
  FA -->|service role| AUTH
  FA --> PG
  PG -->|"trigger + pg_net"| FN
  FN --> PUSH["Services push<br/>Apple, Google, Mozilla"]
  FN --> MAIL["Resend<br/>emails"]
  PUSH --> SW
```

**Principes :**

- **Le navigateur parle directement à Supabase** avec la clé publique (`anon`). Il n'y a pas de serveur d'application : la sécurité est dans la base (RLS et fonctions SQL), pas dans le JavaScript.
- **Les actions qui demandent des droits élevés** (créer le compte d'un patron, changer son mot de passe, le supprimer) passent par la fonction Edge `admin`. Elle vérifie que l'appelant est administrateur, puis utilise la clé `service_role`, qui ne quitte jamais le serveur.
- **Les notifications partent de la base elle-même** : un trigger sur `reservations` appelle la fonction `notify`. Aucune réservation ne peut donc passer sans notification, quel que soit le chemin qui l'a créée.
- **Multi-salons dans une seule base** (multi-tenant) : chaque ligne porte un `salon_id`, et les règles d'accès filtrent sur ce champ.

---

## 4. Modèle de données

```mermaid
erDiagram
  salons ||--o{ barbiers : emploie
  salons ||--o{ services : propose
  salons ||--o{ horaires : "ouvre selon"
  salons ||--o{ jours_fermes : "ferme"
  salons ||--o{ reservations : reçoit
  salons ||--o{ push_subscriptions : notifie
  barbiers ||--o{ reservations : "assure"
  barbiers |o--o{ jours_fermes : "absent"
  services ||--o{ reservations : concerne
  clients ||--o{ reservations : prend
  auth_users ||--o| salons : "owner_id (patron)"
  auth_users ||--o| clients : "user_id"
  auth_users ||--o| admins : "user_id"

  salons {
    uuid id
    text slug "lien public"
    text nom
    uuid owner_id
    bool actif
    date abonnement_fin
    int pause_minutes
    bool confirmation_auto
  }
  reservations {
    uuid id
    uuid salon_id
    uuid barbier_id
    uuid service_id
    uuid client_id
    date date_reservation
    time heure_debut
    time heure_fin
    text statut "pending, confirmee, annulee, absent"
  }
```

- `horaires` : une ligne par jour de la semaine (ouvert, ouverture, fermeture).
- `jours_fermes` : une date, une raison, et `barbier_id` vide pour tout le salon.
- `admins` : qui est administrateur. `push_subscriptions` : les téléphones abonnés aux notifications d'un salon.
- Schéma `private` (non exposé par l'API) : `app_config`, qui garde l'adresse de la fonction `notify` et son secret.

**Migration unique et idempotente** (`supabase/migrations/20261217120000_plateforme.sql`). Elle a été écrite pour une base déjà en production, dont le schéma n'était pas connu à l'avance : `create table if not exists`, `add column if not exists`, contraintes vérifiées avant création. Elle reprend les données existantes : chaque ancien salon reçoit un coiffeur « Principal », ses réservations lui sont rattachées, et le patron est retrouvé par son email. Les tests la lancent deux fois de suite pour vérifier qu'elle ne casse rien.

---

## 5. Sécurité et séparation des salons

| Mécanisme | Rôle |
| --- | --- |
| **Row Level Security** sur toutes les tables | Un patron ne lit et n'écrit que les lignes de son salon (`salon_id = mon_salon_id()`). L'admin voit tout (`is_admin()`). Un client ne voit que ses propres rendez-vous. |
| **Fonctions `security definer`** pour le public | Un visiteur anonyme n'a accès à aucune table. Il passe par des fonctions qui ne renvoient que le nécessaire : `salon_public`, `creneaux_occupes` (horaires pris, sans nom de client), `jours_fermes_public`. |
| **`creer_reservation`** côté serveur | Toutes les règles sont revérifiées dans la base : salon ouvert, prestation et coiffeur du bon salon, date future et à moins de 92 jours, jour non fermé, dans les horaires, créneau libre, limite de 3 rendez-vous. Erreurs renvoyées sous forme de codes (`CRENEAU_PRIS`, `SALON_FERME`…) traduits par l'interface. |
| **Trigger `salons_garde_champs`** | Un patron peut modifier les infos de son salon, mais pas `actif`, `abonnement_fin`, `owner_id` ni le lien : seul l'admin le peut. |
| **Trigger `reservations_verifier`** | Refuse une réservation qui pointe vers le coiffeur ou la prestation d'un autre salon, et empêche de s'attribuer la réservation d'un autre client. |
| **Contrainte d'exclusion (GiST)** | Deux réservations non annulées d'un même coiffeur ne peuvent pas se chevaucher, même en cas de bug applicatif. |
| **Verrou `pg_advisory_xact_lock`** par salon et par jour | Deux clients qui réservent le même créneau à la même seconde : le second reçoit « créneau pris », proprement. |
| **Clés** | La clé `anon` est publique par conception. La clé `service_role`, la clé privée VAPID et le secret de `notify` restent dans les secrets des fonctions Edge. |

---

## 6. Parcours d'une réservation

```mermaid
sequenceDiagram
  actor Client
  participant Page as index.html
  participant DB as PostgreSQL (RPC)
  participant Notif as Edge Function notify
  participant Patron as Téléphone du patron

  Client->>Page: ouvre le lien du salon
  Page->>DB: salon_public(lien)
  Client->>Page: prestation, coiffeur, jour
  Page->>DB: creneaux_occupes(lien, jour)
  Note over Page: calcul des créneaux libres<br/>(js/lib/creneaux.js, même règle que la base)
  Client->>Page: heure, puis email
  Page->>DB: Auth : envoi du code, vérification
  Page->>DB: creer_reservation(...)
  Note over DB: vérifications, verrou,<br/>choix du coiffeur si « peu importe »
  DB-->>Page: ticket (statut pending ou confirmee)
  DB->>Notif: trigger + pg_net (secret partagé)
  Notif->>Patron: notification push
  DB-->>Patron: Realtime : le planning se met à jour et sonne
```

Les créneaux sont calculés dans le navigateur pour un affichage instantané, mais la décision finale appartient à la base : si deux personnes visent la même heure, la seconde reçoit un message clair et choisit une autre heure.

**Fuseau horaire.** Tout est calculé à l'heure de Tunis (`today_tunis()` côté SQL, mêmes calculs côté navigateur), quel que soit le fuseau du téléphone du client. La Tunisie est à UTC+1 toute l'année, ce qui simplifie aussi le fichier `.ics`.

---

## 7. Notifications

1. Le patron touche **Activer** : le navigateur crée un abonnement push avec la clé publique VAPID, enregistré dans `push_subscriptions`.
2. À chaque nouvelle réservation (ou changement de statut), le trigger `reservations_notifier` appelle la fonction `notify` par `pg_net`, avec un secret partagé dans un en-tête.
3. `notify` relit la réservation avec la clé `service_role`, construit le message, et l'envoie à tous les téléphones du salon (`web-push`). Un abonnement mort (réponse 404 ou 410) est supprimé.
4. Le service worker (`sw.js`) affiche la notification. Chaque notification porte l'identifiant de la réservation (`tag`), ce qui évite les doublons.
5. Si un domaine email est configuré (Resend), le patron reçoit aussi un email.

---

## 8. Abonnements

Un salon est **ouvert** si `actif = true` et si `abonnement_fin` est vide ou pas encore passée (heure de Tunis). Sinon :

- la page client affiche que le salon ne prend pas de réservations en ligne, avec son téléphone ;
- le tableau de bord du patron se verrouille sur « Abonnement expiré », avec un bouton WhatsApp vers l'administrateur ;
- `creer_reservation` refuse côté serveur.

Rien n'est effacé : **Prolonger** ou **Réactiver** rouvre tout immédiatement. La prolongation s'ajoute à la date de fin actuelle, ou à aujourd'hui si l'abonnement est déjà terminé.

---

## 9. Interface

- **Identité** « barbier haut de gamme » : fond cuir sombre, laiton, ivoire, titres en Playfair Display, texte en Jost.
- **Enseigne de barbier en 3D** (three.js) : cylindre à spirale sous verre, chapeaux en laiton, poussière dorée. Elle n'est chargée qu'après le premier affichage. Si WebGL manque ou si l'utilisateur a demandé moins d'animations (`prefers-reduced-motion`), une enseigne en CSS la remplace.
- **Mobile d'abord** : barre de navigation en bas du tableau de bord, cibles tactiles larges, zones sûres de l'iPhone.
- **PWA** : deux manifestes (client et patron), service worker qui garde une copie de secours des fichiers et reçoit les notifications.
- **Accessibilité** : vraie structure de titres, boutons et liens réels, focus visible, `aria` sur la progression et les fenêtres.
- **Aucune donnée personnelle affichée** au public : les créneaux pris sont visibles, pas les noms.

---

## 10. Tests

```bash
bash tests/tout.sh
```

| Niveau | Outil | Ce qui est vérifié |
| --- | --- | --- |
| SQL | Postgres jetable + Supabase simulé | migration sur l'ancien schéma, lancée deux fois ; RLS entre salons ; règles de réservation ; chevauchements ; cohérence salon / coiffeur / prestation ; suppression ; trigger de notification |
| Unitaires | `node:test` | calcul des créneaux et des pauses, dates à l'heure de Tunis, fichier `.ics`, clés push, outils d'interface |
| Fonctions Edge | `deno test` | création de salon et mot de passe provisoire, messages, chiffrement push ; les versions « un fichier » de `supabase/a-coller/` sont à jour |
| Navigateur | Playwright (Chromium) | parcours complet client, patron et administrateur, contre une pile locale remise à zéro avant chaque fichier ; assistant d'installation ; rendu de la scène 3D |

La pile locale (`tests/stack/`) remplace Supabase pendant les tests : vrai PostgreSQL, serveur compatible PostgREST, connexion simulée (les codes email se lisent sur une route de test) et les deux fonctions lancées avec Deno.

---

## 11. Déploiement

- **Site** : Vercel publie le dépôt GitHub à chaque commit. `.vercelignore` garde `tests/`, `docs/`, `outils/` et `supabase/` hors du site public.
- **Base** : la migration se colle dans l'éditeur SQL de Supabase.
- **Fonctions** : déployées depuis l'éditeur de Supabase avec les fichiers de `supabase/a-coller/`, ou avec la CLI.
- **Assistant d'installation** (`outils/assistant-installation.html`) : une page autonome qui génère dans le navigateur la paire de clés VAPID et le secret de `notify` (WebCrypto), puis prépare tous les textes à coller. Rien n'est envoyé sur Internet.

Un guide d'installation pas à pas accompagne le code, pour mettre la plateforme en ligne sans terminal.

---

## 12. Choix techniques et compromis

| Choix | Pourquoi | Ce qu'il coûte |
| --- | --- | --- |
| Pas de framework ni de build | Le code existant était en HTML/JS ; il reste modifiable à la main et se déploie tel quel | Moins de structure : compensée par des modules ES (une section du tableau de bord par fichier) et une petite bibliothèque d'outils (`js/lib/`) |
| Supabase plutôt qu'un serveur Node | Base, connexion, temps réel et fonctions dans un seul service, offre gratuite pour démarrer | Une partie de la logique est en SQL ; elle est couverte par des tests SQL dédiés |
| Règles métier dans la base (RLS, RPC, triggers) | Le navigateur n'est pas fiable : la base est la seule source de vérité | Messages d'erreur à traduire côté interface (codes d'erreur) |
| Une seule base pour tous les salons | Simple à gérer et à faire évoluer | Tout repose sur la justesse des règles RLS, d'où les tests de séparation entre salons |
| Notifications par trigger + `pg_net` | Aucune réservation n'y échappe | Dépend de l'extension `pg_net` |
| Contrainte d'exclusion **et** verrou | La contrainte garantit l'absence de chevauchement ; le verrou rend la course entre deux clients propre | Un peu plus de SQL |
| Bibliothèques incluses dans le dépôt | Pas de panne de CDN, versions figées | À mettre à jour à la main (script fourni) |

---

## 13. Organisation du code

Dans le dépôt privé :

```
index.html, dashboard.html, admin.html   les trois pages
css/          base.css (commun), client.css, dashboard.css, admin.css
js/           client.js, admin.js, scene3d.js
js/dashboard/ une section par fichier (aujourdhui, reservations, equipe, services, horaires, fermetures, salon, partager, notifications)
js/lib/       outils : sb (client Supabase), temps, creneaux, ics, push, ui
js/vendor/    supabase-js, three.js, qrcode-generator
js/config.js  adresse Supabase, clé publique, WhatsApp de l'administrateur, clé publique VAPID
sw.js         service worker : cache de secours et notifications push
supabase/     migrations/ (SQL), functions/ (sources TypeScript et tests), a-coller/ (un fichier par fonction)
outils/       assistant d'installation
tests/        sql/, unit/, e2e/, stack/ (pile locale), tout.sh
docs/         conception, décisions, captures
```

---

## 14. Limites et suite

- Les codes de connexion des clients partent par email : un rappel par SMS ou WhatsApp serait plus naturel pour une partie de la clientèle.
- Pas de paiement en ligne : l'abonnement est encaissé hors de l'application, puis prolongé dans l'administration.
- Interface en français uniquement ; une version arabe est une suite logique.
- Statistiques simples (jour et mois) : un historique par coiffeur et par prestation aiderait les patrons.
- Avec beaucoup de salons, il faudrait passer à l'offre payante de Supabase et à un envoi d'emails sur un domaine dédié.

---

Captures d'écran : données de démonstration. Tous droits réservés.
