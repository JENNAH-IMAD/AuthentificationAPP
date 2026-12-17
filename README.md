<div align="center">

# AuthentificationAPP

**Application full-stack d’authentification et de gestion des utilisateurs : API ASP.NET Core sécurisée par JWT et interface Next.js avec rôles**

![.NET](https://img.shields.io/badge/ASP.NET_Core-9-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT_%2B_BCrypt-000000?logo=jsonwebtokens&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-13-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Radix-000000)

<br>

<img src="docs/screenshots/utilisateurs.jpg" alt="Gestion des utilisateurs" width="100%">

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Installation et lancement](#installation-et-lancement)
- [API](#api)
- [Configuration](#configuration)
- [Structure du projet](#structure-du-projet)
- [Dépannage](#dépannage)
- [Auteur](#auteur)

---

## Présentation

Le projet réunit une **API ASP.NET Core 9** (`BackendAuth`) et une **interface Next.js 13** (`FrontendAuth`). L’administrateur gère les comptes et leurs rôles (Admin, Manager, Employé) depuis un tableau de bord. Les routes sont protégées côté serveur par JWT et côté client par un middleware Next.js.

---

## Aperçu

Captures prises sur une instance locale (API, PostgreSQL 16 et Next.js) avec le compte administrateur et quatre utilisateurs de démonstration.

| Connexion | Tableau de bord |
| :---: | :---: |
| <img src="docs/screenshots/connexion.jpg" alt="Page de connexion" width="100%"> | <img src="docs/screenshots/accueil.jpg" alt="Tableau de bord" width="100%"> |
| **Gestion des utilisateurs** | **Paramètres** |
| <img src="docs/screenshots/utilisateurs.jpg" alt="Liste des utilisateurs" width="100%"> | <img src="docs/screenshots/parametres.jpg" alt="Paramètres du compte" width="100%"> |

---

## Fonctionnalités

- **Connexion JWT** avec validation des formulaires (React Hook Form + Zod) et bouton de remplissage des identifiants de démonstration.
- **Rôles** : Admin (accès complet), Manager (accès limité), Employé (accès de base).
- **Gestion des utilisateurs** (Admin) : création, modification, activation ou désactivation, suppression et attribution des rôles.
- **Tableau de bord** : cartes de statistiques, activités récentes et résumé des rôles. Les chiffres affichés sont des valeurs d’exemple.
- **Paramètres** : profil de l’utilisateur connecté et préférences.
- **Thème** clair, sombre ou système.
- **Sécurité** : mots de passe hachés avec BCrypt, jetons signés avec expiration, autorisation côté API et côté interface.

---

## Stack technique

| Couche | Outils |
| --- | --- |
| Backend | ASP.NET Core 9, Entity Framework Core (Npgsql), JWT Bearer, BCrypt, Swagger |
| Base de données | PostgreSQL |
| Frontend | Next.js 13 (App Router), React 18, TypeScript, Tailwind CSS, shadcn/ui, Radix UI, Lucide, React Hook Form, Zod, next-themes |

```mermaid
flowchart LR
    U[Navigateur] --> F["FrontendAuth<br>Next.js · port 3000"]
    F -->|"REST + JWT"| B["BackendAuth<br>ASP.NET Core · port 5232"]
    B -->|EF Core| D[("PostgreSQL<br>base authAPP")]
```

---

## Installation et lancement

### Prérequis

- .NET 9 SDK
- Node.js 18 ou plus récent
- PostgreSQL 14 ou plus récent

### 1. Base de données

```sql
CREATE DATABASE "authAPP";
```

La chaîne de connexion par défaut (`postgres` / `admin` sur `localhost:5432`) se trouve dans `BackendAuth/BackendAuth/appsettings.json`.

### 2. Backend

```bash
git clone https://github.com/JENNAH-IMAD/AuthentificationAPP.git
cd AuthentificationAPP/BackendAuth/BackendAuth
dotnet restore
dotnet run --launch-profile http
```

En environnement **Development** (profils `http` et `https`), l’API applique les migrations, crée les rôles et le compte administrateur, puis ouvre Swagger.

| Profil | URL |
| --- | --- |
| `http` | http://localhost:5232 |
| `https` | https://localhost:7232 |

### 3. Frontend

```bash
cd ../../FrontendAuth
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:5232/api" > .env.local
npm run dev
```

L’interface est disponible sur **http://localhost:3000**.

### Compte de démonstration

| Email | Mot de passe | Rôle |
| --- | --- | --- |
| `admin@backend.com` | `Admin123*` | Admin |

---

## API

Après connexion, ajoutez l’en-tête `Authorization: Bearer <token>` (bouton **Authorize** dans Swagger).

| Méthode | Route | Rôle |
| --- | --- | --- |
| POST | `/api/auth/login` | Connexion (`email`, `password`) et récupération du jeton |
| POST | `/api/auth/validate` | Vérification d’un jeton |
| GET | `/api/users` | Liste des utilisateurs |
| GET | `/api/users/{id}` | Détail d’un utilisateur |
| POST | `/api/users` | Création (`username`, `email`, `password`, `firstName`, `lastName`, `roleIds`, `isActive`) |
| PUT | `/api/users/{id}` | Modification |
| DELETE | `/api/users/{id}` | Suppression |
| GET | `/api/users/roles` | Liste des rôles |

Exemple :

```bash
curl -X POST http://localhost:5232/api/auth/login -H "Content-Type: application/json" \
  -d '{"email":"admin@backend.com","password":"Admin123*"}'
```

Une collection Postman est fournie dans `BackendAuth/BackendAuth/BackendAuth_Postman_Collection.json` (guide dans `POSTMAN_GUIDE.md`).

---

## Configuration

`BackendAuth/BackendAuth/appsettings.json` :

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=authAPP;Username=postgres;Password=admin"
  },
  "JwtSettings": {
    "SecretKey": "une_clé_secrète_longue_et_complexe",
    "Issuer": "BackendAuthAPI",
    "Audience": "BackendAuthFrontend",
    "ExpiryInMinutes": 60
  }
}
```

Côté frontend, `NEXT_PUBLIC_API_URL` indique l’adresse de l’API (par défaut `http://localhost:5232/api`).

---

## Structure du projet

```text
AuthentificationAPP/
├── BackendAuth/BackendAuth/
│   ├── Controllers/       # AuthController, UsersController
│   ├── Data/              # ApplicationDbContext et rôles initiaux
│   ├── Dtos/              # Objets de connexion et de gestion des utilisateurs
│   ├── Models/            # User, Role, UserRole
│   ├── Security/          # Génération et validation des JWT
│   ├── Services/          # AuthService, UserService
│   ├── Extensions/        # Injection de dépendances, CORS, Swagger
│   └── Migrations/        # Migrations EF Core
└── FrontendAuth/
    ├── app/
    │   ├── login/         # Connexion
    │   ├── (protected)/   # home, users, settings
    │   └── middleware.ts  # Protection des routes
    ├── components/        # Sidebar, header, composants shadcn/ui
    ├── context/           # AuthContext
    ├── lib/               # Client API, cookies
    └── types/
```

---

## Dépannage

| Problème | Solution |
| --- | --- |
| « relation "Users" does not exist » | Lancez l’API en environnement Development (`--launch-profile http`) pour appliquer les migrations, ou exécutez `dotnet ef database update`. |
| Erreur de connexion à l’API | Vérifiez que le backend tourne et que `NEXT_PUBLIC_API_URL` est correct. |
| Jeton invalide | Videz le `localStorage` et les cookies du site. |

---

## Auteur

**Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
