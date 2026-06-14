<div align="center">

# 🛡️ SentinElle

**Plateforme de signalement et d'intervention pour la sécurité en milieu scolaire**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![Status](https://img.shields.io/badge/status-en%20développement-orange)]()

</div>

---

## 📌 Présentation

**SentinElle** est une plateforme open-source (web & mobile) permettant aux établissements scolaires — collèges et lycées — de **signaler des comportements malveillants ou perturbateurs**, qu'ils impliquent des élèves ou des membres du personnel.

L'objectif est double :
1. **Centraliser les signalements** de manière sécurisée et anonymisée.
2. **Déclencher des interventions terrain** par des équipes spécialisées là où la situation devient ingérable.

### Cas d'usage couverts

- 🔴 Harcèlement physique ou moral entre élèves
- 💬 Cyberharcèlement (réseaux sociaux, messageries)
- ⚠️ Menaces et comportements violents
- 🧠 Détresse psychologique, taux de dépression ou idéations suicidaires élevés
- 👁️ Comportements problématiques de personnels encadrants
- 📊 Suivi longitudinal du climat scolaire par établissement

---

## 🏗️ Stack technique

Le projet favorise des technologies **modernes, accessibles et bien documentées** pour faciliter les contributions.

### Frontend Web
| Technologie | Rôle |
|---|---|
| [Next.js 14](https://nextjs.org/) (App Router) | Framework React SSR/SSG |
| [TypeScript](https://www.typescriptlang.org/) | Typage statique |
| [Tailwind CSS](https://tailwindcss.com/) | Styling utilitaire |
| [shadcn/ui](https://ui.shadcn.com/) | Composants UI accessibles |

### Application Mobile
| Technologie | Rôle |
|---|---|
| [React Native](https://reactnative.dev/) + [Expo](https://expo.dev/) | iOS & Android unifiés |
| [TypeScript](https://www.typescriptlang.org/) | Typage statique |
| [NativeWind](https://www.nativewind.dev/) | Tailwind pour mobile |

### Backend & API
| Technologie | Rôle |
|---|---|
| [Node.js](https://nodejs.org/) + [Fastify](https://fastify.dev/) | API REST performante |
| [PostgreSQL](https://www.postgresql.org/) | Base de données relationnelle |
| [Prisma](https://www.prisma.io/) | ORM type-safe |
| [Redis](https://redis.io/) | Cache & sessions |
| [JWT](https://jwt.io/) + [bcrypt](https://github.com/kelektiv/node.bcrypt.js) | Authentification sécurisée |

### Infrastructure & DevOps
| Technologie | Rôle |
|---|---|
| [Docker](https://www.docker.com/) + Docker Compose | Containerisation |
| [GitHub Actions](https://github.com/features/actions) | CI/CD |
| [Zod](https://zod.dev/) | Validation des schémas |

---

## 📁 Structure du projet

```
sentinelle/
├── apps/
│   ├── web/          # Application Next.js
│   └── mobile/       # Application React Native / Expo
├── packages/
│   ├── api/          # Backend Fastify
│   ├── database/     # Schémas Prisma & migrations
│   └── shared/       # Types et utilitaires communs
├── docker/           # Fichiers Docker
├── docs/             # Documentation technique
├── .github/
│   └── workflows/    # Pipelines CI/CD
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

---

## 🚀 Démarrage rapide

### Prérequis

- [Node.js](https://nodejs.org/) >= 20
- [pnpm](https://pnpm.io/) >= 9
- [Docker](https://www.docker.com/) & Docker Compose

### Installation

```bash
# Cloner le dépôt
git clone https://github.com/votre-org/sentinelle.git
cd sentinelle

# Installer les dépendances (monorepo)
pnpm install

# Copier les variables d'environnement
cp .env.example .env

# Lancer l'environnement de développement (DB + Redis + API)
docker compose up -d

# Appliquer les migrations
pnpm --filter @sentinelle/database db:migrate

# Démarrer les applications
pnpm dev
```

L'interface web sera disponible sur `http://localhost:3000`  
L'API sur `http://localhost:4000`

---

## 🔐 Sécurité & Confidentialité

La nature sensible des données traitées (mineurs, situations de détresse) impose des exigences strictes :

- **Anonymisation** des signalements selon le choix du déclarant
- **Chiffrement des données** au repos et en transit (TLS 1.3)
- **Contrôle d'accès basé sur les rôles** (RBAC) : élève, personnel, référent, équipe d'intervention, administrateur
- **Journalisation des accès** aux données sensibles
- **Conformité RGPD** : droit à l'effacement, portabilité, minimisation des données
- Aucune donnée nominative d'un mineur exposée sans consentement explicite

> ⚠️ Si vous découvrez une faille de sécurité, **ne créez pas d'issue publique**. Contactez-nous à : `security@sentinelle.app`

---

## 🤝 Contribuer

SentinElle est un projet **entièrement ouvert** aux contributions. Toute aide est la bienvenue, quelle que soit votre expérience : développement, design, documentation, traduction, retours utilisateurs.

### Comment contribuer

1. **Forkez** le dépôt
2. Créez une branche : `git checkout -b feat/ma-fonctionnalite`
3. Committez vos changements : `git commit -m 'feat: ajout de la fonctionnalité X'`
4. Poussez la branche : `git push origin feat/ma-fonctionnalite`
5. Ouvrez une **Pull Request**

Consultez le fichier [`CONTRIBUTING.md`](./CONTRIBUTING.md) pour les conventions de code, les conventions de commits ([Conventional Commits](https://www.conventionalcommits.org/)) et les règles de review.

### Trouver où aider

- Issues taguées [`good first issue`](../../issues?q=is%3Aopen+label%3A%22good+first+issue%22) → idéales pour débuter
- Issues taguées [`help wanted`](../../issues?q=is%3Aopen+label%3A%22help+wanted%22) → besoin de renfort

---

## 🗺️ Feuille de route

- [ ] MVP — signalement basique web & mobile
- [ ] Tableau de bord établissement
- [ ] Système de notifications en temps réel
- [ ] Module de suivi des interventions terrain
- [ ] Cartographie des signalements par zone géographique
- [ ] Rapports statistiques exportables (PDF/CSV)
- [ ] Intégration avec les outils institutionnels (ENT, PRONOTE…)
- [ ] Support multilingue

---

## 📄 Licence

Ce projet est distribué sous licence **MIT**. Voir le fichier [`LICENSE`](./LICENSE) pour plus de détails.

---

## 💜 À propos

SentinElle est né d'un constat simple : les établissements scolaires manquent souvent d'outils structurés pour signaler, tracer et traiter les situations de mal-être avant qu'elles ne dégénèrent. Ce projet vise à combler ce vide, en open source, au bénéfice de toutes les communautés éducatives.

> *"On ne peut pas aider ce qu'on ne voit pas."*

---

<div align="center">
  Fait avec 💜 par la communauté SentinElle
</div>
