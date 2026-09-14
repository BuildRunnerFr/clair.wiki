# Clair

Clair relie ses comptes bancaires en lecture seule, classe les dépenses tout seul et répond aux questions qu'on lui pose en français. L'application est en production sur [clairfinances.com](https://clairfinances.com).

Ce wiki est le **journal de conception** du projet. Le [README](https://github.com/BuildRunnerFr/clair#readme) explique comment le lancer ; ces pages expliquent pourquoi il est construit ainsi — et, souvent, ce qui a été essayé avant, mesuré, puis abandonné.

## Les pages

| Page | Ce qu'on y trouve |
|---|---|
| [Architecture](Architecture) | La pile, le trajet d'une opération bancaire jusqu'à l'écran, les tâches planifiées |
| [Open banking](Open-banking) | TrueLayer, la fenêtre d'authentification forte, et l'erreur qui condamnait des connexions valides |
| [L'assistant](Assistant) | Un modèle de langage qui ne calcule jamais rien lui-même, et ce qu'il a fallu pour y arriver |
| [Analyses](Analyses) | Catégorisation, mois typique, abonnements, prévision de solde |
| [Sécurité et données](Sécurité-et-données) | Cloisonnement par ligne, jetons chiffrés, ce qui sort vers l'IA et ce qui n'en sort pas |
| [Choix produit](Choix-produit) | Pas de fausse preuve sociale, des contrastes vérifiés par des tests, des graphiques sans bibliothèque |

## Repères

- **Next.js 16** (App Router, Server Components, Server Actions) et **Supabase** (PostgreSQL, Auth, sécurité par ligne), déployés sur Vercel.
- **33 migrations SQL**, **550 tests** Vitest répartis sur 64 fichiers.
- **7 dépendances d'exécution** en tout : ni bibliothèque de graphiques, ni kit d'interface.
- **15 outils** à la disposition de l'assistant, tous adossés à des requêtes SQL.
- Écrit du 1er au 14 septembre 2026.

## Le principe qui revient partout

> Un chiffre faux sur de l'argent est pire qu'un chiffre absent.

Il explique la plupart des décisions décrites ici. Une prévision de dépenses a été retirée parce qu'elle se trompait de 89 % ([Analyses](Analyses#prévision-de-solde)). L'écart d'un mois à la médiane est toujours affiché avec l'étendue observée, sans quoi du bruit passerait pour une tendance. Et l'assistant n'a pas le droit d'avancer un montant qu'une requête ne lui a pas donné ([L'assistant](Assistant)).
