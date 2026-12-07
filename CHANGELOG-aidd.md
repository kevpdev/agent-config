# Changelog du framework AIDD

Ce que change chaque montée de version du marketplace [`ai-driven-dev/framework`](https://github.com/ai-driven-dev/framework), et ce que ça impose aux skills de ce repo.

**Ce fichier décrit des transitions, pas un état.** Il est vrai sur toutes les machines et pour toujours : « la 1.x nommait `implementer`, la 2.x nomme `executor` » ne périme jamais. Ce qui varie d'une machine à l'autre, c'est où elle en est dans la transition.

> **État installé sur *cette* machine** : `claude plugin list`. Ne jamais le recopier ici — une version écrite dans un fichier est fausse dès la mise à jour suivante, et personne ne la corrige.

**Le « pourquoi » des choix de nos skills n'est pas ici.** Il vit inline dans le skill qu'il justifie (`skills/aidd-pilot/actions/02-pipeline.md`, `03-validate.md`, `references/governor.md`). Ce fichier ne porte que le delta upstream.

Montée de version, sur une machine en retard :

```
claude plugin marketplace update aidd-framework
claude plugin update <plugin>@aidd-framework   # pour chacun
# puis redémarrer la session : les skills et agents ne sont pas rechargés à chaud
```

Ne pas lancer ces commandes à l'aveugle : `/aidd-updates` lit d'abord les changelogs des versions
sautées, en déduit les patchs à faire dans ce repo, et propose l'entrée à ajouter ici. La mécanique
est décrite dans [`README.md`](README.md#la-veille-des-plugins-aidd).

---

## `10-learn` réécrit, réponse aux commentaires de revue ajoutée

*Constaté le 2026-12-07, en montant jusqu'au marketplace v5.15.0 (30/11).*

Transitions de version : `aidd-context` 2.11.0 → 2.13.0 · `aidd-dev` 2.8.0 → 2.10.0 · `aidd-orchestrator` 2.5.0 → 2.5.1 · `aidd-pm` 2.6.1 → 2.8.0 · `aidd-refine` 3.2.0 → 3.4.0 · `aidd-vcs` 2.5.1 → 2.6.0.

- **Cassant, non déclaré** : `10-learn` passe au format générateur. `references/assessment.md` disparaît avec ses quatre poids et son vocabulaire de réconciliation (`covered`, `supersedes`, `retracts`), et le skill ne prend plus de scope ni de verdicts : il propose un tableau, puis attend la réponse de l'utilisateur ligne par ligne. Patché dans `skills/doc-sync/` : la délégation de `deliver-memory` tombe au profit de l'édition directe, et `frame-memory` comme `memory-criteria.md` ne citent plus `assessment.md`.
- **Nouveau** : `aidd-vcs:06-answer-comments` répond aux commentaires de revue d'une PR ou MR. Rien ici ne le cite, et `mr-review` garde son périmètre, relire la MR d'un autre.
- **Un jeu de règles de skill qui passe de 19 à 20** : `aidd-context/skills/04-skill-generate/references/skill-authoring.md` renumérote tout. `skills/skill-craft/references/skill-authoring-fr.md` se déclarait fork des 19 règles ; sa numérotation est la sienne, R1 à R13, et sa phrase de lignée ne promet plus le jeu gardé. Le fork n'est pas re-forké.
- Les quatre plugins qui livrent un hook d'artefacts jugé en fin de tour ne visent que des chemins de projet (`aidd_docs/**`, `.claude/skills/*`, `.agents/skills/*`, `.claude/agents/*.md`). Ce repo n'en porte aucun.
- **Cassant, plus ancien que cette montée** : `rules/reasoning.md` citait `03-assert/02-assert-architecture`, action supprimée depuis aidd-dev 2.8.0, et `skills/doc-sync/actions/05-check-memory.md` citait `02-project-memory/assets/report.md`, que le plugin ne livre pas. Les deux sont corrigés : les actions de conformance d'AIDD sont deux, `04-audit/02-architecture` et `07-refactor/04-architecture`.

---

## Contrats d'artefacts vérifiés en fin de tour

*Constaté le 2026-11-27, en montant jusqu'aux tags de plugins du 2026-11-26, postérieurs à la release marketplace v5.14.0.*

Transitions de version : `aidd-context` 2.11.0 → 2.12.0 · `aidd-dev` 2.8.0 → 2.9.0 · `aidd-pm` 2.6.1 → 2.7.0 · `aidd-qa` 1.1.0 → 1.2.0 · `aidd-refine` 3.2.0 → 3.3.0 · `aidd-vcs` 2.5.1 → 2.6.0.

- **Rien de cassant ici** : aucune section `BREAKING CHANGES`, et chaque plugin garde au tag cible la liste de skills de sa version précédente.
- `aidd-context`, `aidd-dev`, `aidd-pm` et `aidd-refine` livrent un hook `artifacts.cjs` : `PostToolUse` sur `Write|Edit|Bash` note les fichiers écrits, `Stop` les juge contre les contrats du plugin. Les contrats ne visent que des chemins de projet (`aidd_docs/**`, `.claude/skills/*`, `.agents/skills/*`, `.claude/agents/*.md`…). `agent-config` n'en porte aucun. Le vault porte `.agents/skills/` au format routeur francisé, donc un edit de skill y est jugé par le contrat de `aidd-context:04-skill-generate`.
- `aidd-vcs` ajoute `06-answer-comments`, la réponse aux commentaires de revue d'une PR ou MR.

---

## Agents sortis d'aidd-dev, checker coupé en reviewer et validator

*Constaté le 2026-11-20, en montant jusqu'au marketplace v5.14.0 (13/11).*

Transitions de version : `aidd-context` 2.10.0 → 2.11.0 · `aidd-dev` 2.7.1 → 2.8.0 · `aidd-orchestrator` 2.4.0 → 2.5.0 · `aidd-pm` 2.6.0 → 2.6.1 · `aidd-qa` 1.0.0 → 1.1.0 · `aidd-refine` 3.1.2 → 3.2.0 · `aidd-vcs` 2.5.0 → 2.5.1.

- **Cassant, non déclaré** : `aidd-dev` ne livre plus d'agents. `aidd-dev:executor` devient `aidd-orchestrator:executor`. `aidd-dev:checker` se coupe en `aidd-orchestrator:validator` (la demande et ses critères) et `aidd-orchestrator:reviewer` (qualité, via `/aidd-dev:05-review`). Le changelog le range en « Features » (« ship generic sub-agents across six hosts »). Patché ici : `rules/aidd.md` et `skills/doc-sync/actions/05-check-memory.md`, puis le mot générique « checker » dans `rules/`, `skills/doc-sync/` et `rules/references/ref-aidd.md`, le checker devenant `reviewer`.
- **Non déclaré cassant** : `aidd-refine:05-improve` devient `05-review-conversation` (#1068). `aidd-vcs:resolve-conflict` devient `05-resolve-conflict`. Aucun des deux n'est cité par ce repo hors traces datées.
- La zone Check d'`aidd-orchestrator:01-sdlc` lance `validator` puis `reviewer`, ce dernier seulement si la validation passe (`references/03-check.md`).

---

## Télémétrie retirée, todo renommé en batch

*Constaté le 2026-10-27, en montant jusqu'au marketplace v5.13.0 (26/10).*

Transitions de version : `aidd-context` 2.8.1 → 2.10.0 · `aidd-dev` 2.6.0 → 2.7.1 · `aidd-orchestrator` 2.3.1 → 2.4.0 · `aidd-pm` 2.5.0 → 2.6.0 · `aidd-refine` 3.1.0 → 3.1.2 · `aidd-vcs` 2.4.0 → 2.5.0.

- **Cassant, déclaré** : les commandes `aidd telemetry`, les hooks et skills `aidd-telemetry`, `backlog-link.json`, le trailer de commit `AIDD-Session-Id` et le dossier `aidd_docs/runs/` sont supprimés. Le changelog annonce un retour de la mesure, pour Claude Code d'abord.
- **Non déclaré cassant** : `aidd-dev:10-todo` devient `batch`, et rend un compte rendu par agent. Le changelog le range en « Features » (#984).
- Aucun nom cité par ce repo n'est touché.

---

## aidd-refine 2.x → 3.x, et browser-qa sorti d'aidd-dev

*Constaté le 2026-10-06, en montant jusqu'au marketplace v5.11.0 (`6e30640`, 24/09).*

Transitions de version : `aidd-refine` 2.2.3 → 3.1.0 · `aidd-dev` 2.4.0 → 2.6.0 · `aidd-context` 2.6.0 → 2.8.1 · `aidd-orchestrator` 2.2.0 → 2.3.1 · `aidd-pm` 2.4.0 → 2.5.0 · `aidd-vcs` 2.3.0 → 2.4.0. Nouveau plugin `aidd-qa` 1.0.0.

### Renommages — cassants

| Avant | Après |
| --- | --- |
| `aidd-refine:03-condense` | **supprimé** avec son hook, le plugin ne livre plus de dossier `hooks/` |
| `aidd-refine:04-shadow-areas` | `aidd-refine:03-shadow-areas` |
| `aidd-refine:05-fact-check` | `aidd-refine:04-fact-check` |
| `aidd-dev:11-browser-qa` | sorti d'aidd-dev, remplacé par `aidd-qa:01-acceptance-qa` dans un plugin à installer à part |

**Le second cas n'est pas déclaré cassant.** Le changelog d'aidd-dev 2.6.0 le range en « Features » (#917). Il ne se voit qu'en comparant la liste des skills upstream à celle du cache installé. `claude plugin update` n'installe pas `aidd-qa`, il faut `claude plugin install aidd-qa@aidd-framework`.

### Nouveautés

`aidd-refine:05-improve` (amélioration d'une conversation, rapport interactif). `aidd-context:10-learn` gagne une lentille rétrospective, et `02-project-memory` montre ce qu'il changerait avant d'écrire. `aidd-vcs:01-commit` se rattrape après l'échec d'un hook de commit scopé. aidd-dev refuse un edit IA qui casse une règle d'architecture nommée. Les skills et orchestrations signalent leur fin pour la télémétrie.

### Impact sur les skills de ce repo

Aucun. Les anciens noms ne sont cités nulle part dans le repo, grep à l'appui. La seule ligne trouvée est l'exemple de `skills/aidd-updates/assets/gabarit-plan.md`, qui porte déjà le nouveau nom en cible.

---

## 1.x → 2.x

*Constaté le 2026-07-29, en montant de `3f63ae2` (16/06) à `be83f25` (marketplace v5.5.6) — 131 commits.*

Transitions de version : `aidd-context` 1.1.2 → 2.4.1 · `aidd-dev` 1.2.1 → 2.3.1 · `aidd-vcs` 1.0.2 → 2.2.1 · `aidd-pm` 1.0.2 → 2.2.1 · `aidd-refine` 1.1.2 → 2.2.1.

### Renommages — cassants

| 1.x | 2.x |
| --- | --- |
| agents `implementer` / `reviewer` | `executor` (sonnet) / `checker` (opus) |
| agent `planner` | **supprimé**, sans équivalent — la planification revient à l'appelant |
| `aidd-context:02-project-init` | `aidd-context:02-project-memory` |
| `aidd-context:11-discovery` | `aidd-context:11-explore` |
| `aidd-pm:02-user-stories-create` | `aidd-pm:02-user-stories` |

### Layout des artefacts — fichiers plats → dossier de feature

```
1.x : aidd_docs/tasks/<yyyy_mm>/<yyyy_mm_dd>-<slug>.md          (+ -master, -part-N, -spec)
2.x : aidd_docs/tasks/<yyyy_mm>/<yyyy_mm_dd>_<slug>/
        plan.md  phase-1.md  phase-2.md  spec.md  review.md
```

Le séparateur après la date passe de `-` à `_`. La notion **master-plan / part-N disparaît** (`master-plan-template.md` et `tech-choice-template.md` supprimés, `phase-template.md` ajouté) : un plan = `plan.md` + N `phase-<n>.md` frères. Les plans plats hérités restent lisibles, mais hors convention.

**Le squelette de ces fichiers est apparié à l'identique** — frontmatter, valeurs de `status`, titres de section — par les templates (*« never add, rename, or reorder one »*) et par `05-review/assets/review-validator.yml` (*« Any other is invalid »*). Traduire un titre ou un statut casse l'appariement.

### Changements de comportement

**Boucle de dérive.** L'`executor` s'arrête sur tout écart avec le plan et remonte `replan needed: <raison>` sans jamais réécrire le plan. La soupape 1.x était l'inverse (*« amend the plan directly »*, marqué 🤖), qui rapiéçait la phase courante en laissant les suivantes périmées en silence. **Aucun skill ne consomme ce signal** : `00-sdlc/actions/03-implement.md` ne connaît que `implemented` et `blocked`. C'est à l'appelant de le traiter.

**`01-plan` n'a aucune action d'amendement** (ses 4 actions : `gather`, `explore`, `wireframe`, `plan`). Amender un plan en cours d'exécution est hors framework — une régénération écraserait les phases déjà `done`.

**`05-review` gagne un 3ᵉ axe** `review-relevancy` (`fit` / `conform` / `rot`), et lance **les trois par défaut**. Sortie disque obligatoire : un `review.md` unique par dossier de feature, **écrasé** à chaque run (pas d'historique). Sections fermées par un validator. Verdict = le plus strict des axes lancés, et un simple 🟡 warning suffit à interdire l'`approve`.

**`03-assert` répare, il ne mesure pas.** Sa facette `03-assert-frontend` applique des correctifs candidats en boucle (*« fix and re-run until they pass »*). Le thermomètre pur est `06-test:02-test-journey`, qui *« never silently fix or skip »* et rend un screenshot par étape. Il n'existe **aucune fonction d'enregistrement vidéo** dans le framework, seulement des captures.

**`00-sdlc` n'a aucune étape de test** (`spec | plan | implement | review | ship`) et le framework suppose l'app **déjà démarrée** : `03-assert-frontend` dit *« Never start or restart a server »*, `06-test:02-test-journey` dit *« Assume every server is already running »*. Personne n'y démarre l'app.

**`00-sdlc` garde le plan inline** — *« You own the plan: it is the contract the executor may not rewrite, so you write it, never a worker »* — et son mode par défaut s'inverse : `interactive` en 2.x, `auto` en 1.x.

**Hook `update_memory.js` (SessionStart)** : scanne désormais `aidd_docs/memory/` sur deux tiers — les `.md` racine en `@`-références auto-chargées, puis `internal/` et `external/` **récursivement**, listés en chemins nus « read on demand ». Les autres sous-dossiers ne sont pas scannés. Il fait un `git add` silencieux du fichier de contexte qu'il modifie.

**Supprimé en v5.0.0** : le système d'evals, l'auto-routing prompt→skill (les skills deviennent invoke-only), le `.mcp.json` livré.

### Nouveautés

Skills : `aidd-context:12-cook` (fiches recette, 4 actions `list`/`upsert`/`research`/`apply` + 5 recettes livrées) et `aidd-vcs:00-repo-init`. Tous deux absents de `aidd-context` 1.1.2 et `aidd-vcs` 1.0.2 — vérifié par `ls` du cache des deux versions. Plugins non installés par défaut : `aidd-orchestrator` (issues GitHub labellisées → PR), `aidd-ui` (embryon, un seul skill).

**`aidd-dev:10-todo` n'est pas une nouveauté** — il existait en 1.2.1, cette ligne le comptait à tort. Son delta 2.x est mineur : l'agent spawné passe de `implementer` à `executor`, et l'étape d'affinage se détend (la 1.x exigeait de découvrir un skill de refine, la 2.x accepte de reformuler inline, avec la consigne *« Never block on the user »*). Le principe est inchangé : un `executor` par todo en parallèle, aucune coordination entre eux, une table en sortie.

### Vérifié empiriquement

Trois simulations sur un dépôt jetable, avec un plan volontairement faux (une décision affirmant qu'un renommage vit dans le mauvais module) :

- **La détection de dérive est fiable** (2/2) : arrêt sur la phase fautive, plan jamais réécrit, phases aval jamais ouvertes, pas de confusion avec `blocked`. Diagnostic riche — les deux runs ont repéré que les critères de la phase étaient *déjà vrais*, donc la phase sans scope exécutable.
- **La reprise est sûre mais non spécifiée** : aucune règle n'ordonne de sauter les phases `status: done` ; un `executor` neuf les a pourtant re-vérifiées sans les refaire. C'est de l'inférence, pas du contrat.
- **La sortie de dérive laisse un état d'arbre indéfini** : un run a remis le marqueur de phase à `pending`, l'autre l'a laissé `in-progress` non committé — ce qui viole le propre test de `02-execute` (*« no dangling phase edits »*). L'étape Guard spécifie le nettoyage pour `blocked`, rien pour la dérive.
- **En `auto`, pas de boucle infinie** : l'orchestrateur improvise une arête retour `03 → 02`, amende le plan lui-même et termine. Mais il n'a pu replanifier que parce que le rapport de dérive **contenait déjà la constatation de code**. Un signal plus pauvre rendrait l'improvisation aveugle.
- **Le vrai risque de boucle est la review, pas la dérive** : `04 = iterate → 03` n'a aucun compteur d'itérations, et deux tours consécutifs ont fait *baisser* la qualité (72 → 68).
- **Un tunnel peut finir vert et faux** : plan `implemented`, 3/3 tests verts, arbre propre — alors qu'une mutation du code de prod (remettre l'ancien service en dur) laissait la suite verte. Un `runTests()` vert ne prouve rien sans signal indépendant du code testé.

### Impact sur les skills de ce repo

`skills/aidd-pilot/` patché sur 11 points : agents renommés, plan rédigé inline, layout en dossier de feature (y compris la reconnaissance d'un plan en `01-intake`), pilotage direct de `01-plan`/`02-implement`/`05-review` au lieu de composer `00-sdlc`, réception de `replan needed` avec filtre trivial/substantiel, matrice axes de review × cadence, sortie de boucle par sévérité, et rung 3 basculé de `03-assert` vers `06-test:02-test-journey`.

`skills/doc-sync/` inchangé : son garde-fou « `10-learn` écrit à plat dans `aidd_docs/memory/`, donc une memory centralisée passe en édition directe » reste valide en 2.4.1.
