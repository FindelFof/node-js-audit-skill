# Node.js Senior Auditor — Claude Code Skill

> Analyse ton projet Node.js comme un développeur senior 10x : sécurité, performance, architecture et qualité du code — avec du vrai code correctif.

---

## Ce que ce skill fait

Quand tu partages un projet Node.js dans Claude Code, ce skill lance une analyse en 5 phases et produit un **rapport d'audit complet** avec :

- Les failles de sécurité classées par criticité
- Les anti-patterns de performance à corriger
- Les problèmes d'architecture détectés
- Des corrections concrètes **avec code avant/après**
- Un score par catégorie sur 10
- Une roadmap technique sur 3 mois

---

## Installation

### Dans un projet spécifique
```bash
mkdir -p .claude/skills/nodejs-senior-auditor
curl -o .claude/skills/nodejs-senior-auditor/SKILL.md \
  https://raw.githubusercontent.com/findelfofana/node-js-audit-skill/main/SKILL.md
```

### En global (tous tes projets)
```bash
mkdir -p ~/.claude/skills/nodejs-senior-auditor
curl -o ~/.claude/skills/nodejs-senior-auditor/SKILL.md \
  https://raw.githubusercontent.com/findelfofana/node-js-audit-skill/main/SKILL.md
```

---

## Utilisation

Une fois installé dans Claude Code, déclenche le skill avec :

```
analyse mon projet Node.js
audite la sécurité de ce code
optimise les performances de ce fichier
fais une revue de code senior sur src/
code review
audit nodejs
```

---

## Ce que le skill couvre

### 🔒 Phase 2 — Sécurité
- Injection SQL / NoSQL (requêtes non paramétrées)
- Secrets et credentials hardcodés dans le code
- Authentification JWT (expiration, refresh tokens, HTTPS forcé)
- Dépendances vulnérables via `npm audit`
- CORS, Helmet, rate limiting

### ⚡ Phase 3 — Performance
- Anti-patterns : boucles séquentielles avec `await`, requêtes N+1
- Parallélisation avec `Promise.all`
- Stratégies de cache avec TTL
- Pagination manquante sur les endpoints
- Dépendances lourdes (lodash, moment → alternatives légères)
- Fuites mémoire (event listeners, streams non fermés)

### 🏗️ Phase 4 — Architecture & Qualité
- Séparation des concerns (controllers ≠ logique métier)
- God Objects et fichiers trop volumineux
- Structure feature-based vs layer-based recommandée selon la taille
- Gestion d'erreurs cohérente avec classe `AppError`
- Logging structuré (JSON + contexte)
- Tests et coverage
- ESLint / Prettier, graceful shutdown

---

## Format du rapport généré

```
🔍 RAPPORT D'AUDIT — [Nom du projet]
├── Score global : X/10
├── 🚨 CRITIQUE     → à corriger immédiatement
├── ⚠️  IMPORTANT    → dans les 2 semaines
├── 💡 AMÉLIORATION → roadmap
├── 📊 SCORES PAR CATÉGORIE (Sécurité / Perf / Archi / Qualité / Tests / DevOps)
├── 🛠️  CORRECTIONS avec code AVANT / APRÈS
├── 📦 DÉPENDANCES recommandées
├── 🚀 QUICK WINS (applicables en < 1h)
└── 🗺️  ROADMAP 3 mois
```

---

## Prérequis

- [Claude Code](https://claude.ai/code) installé
- Un projet Node.js / JavaScript / TypeScript à analyser

---

## Licence

MIT
