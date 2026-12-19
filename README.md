# UX Skills — UI/UX & Design Engineering

Bibliothèque publique de références pour designers, développeurs et agents IA. L'objectif : améliorer la qualité des interfaces web et applicatives avec des méthodes concrètes, reproductibles et vérifiables.

**Version initiale : 1.0 · 2 décembre 2026 · 27 skills (20 importés + 7 originaux).**

## Démarrer

1. Consulter le [catalogue](CATALOG.md).
2. Lire le [skill général Design Engineering](skills/design-engineering/SKILL.md) et choisir les spécialistes utiles à la tâche.
3. Copier les dossiers sélectionnés **avec leurs fichiers complémentaires** dans le répertoire de skills reconnu par l'agent utilisé. Certains agents acceptent les skills depuis un dépôt Git ; vérifier la documentation de l'agent et les dépendances avant installation.
4. Si nécessaire, copier le modèle [DESIGN.md](templates/DESIGN.md) dans le projet pour documenter ses règles propres.

Exemple pour un agent qui accepte des chemins de référence :

```text
Consulte skills/design-engineering/SKILL.md et skills/dashboard-ux/SKILL.md.
Audite l'interface existante, préserve les comportements métier et présente
les corrections prioritaires avec leurs critères de validation.
```

Le dépôt n'est pas une application, n'installe aucune dépendance et ne déploie rien. Les scripts d'audit tiers sont des ressources à examiner avant toute exécution. Ne jamais copier d'informations privées, secrets ou données métier dans ce dépôt public.

Pour une exploration créative, [antialgorithm](skills/antialgorithm/SKILL.md) s’utilise sur demande explicite. Le dossier contient aussi une consigne courte à copier dans ChatGPT, sans installation.

## Structure

- `skills/` — dossiers autonomes SKILL.md, recettes, standards et fichiers associés.
- `references/` — documentation externe de référence.
- `templates/` — modèles de travail et d'audit.
- `licenses/` — licences des ressources importées.
- [CATALOG.md](CATALOG.md) — index thématique.
- [SOURCES.json](SOURCES.json) — provenance et identifiants Git des fichiers importés.
- [AGENTS.md](AGENTS.md) — règles d'utilisation et de contribution.
- [CHANGELOG.md](CHANGELOG.md) — historique.

## Attribution

Les 20 skills de la collection [Emil Kowalski](https://github.com/emilkowalski/skills) sont reproduits avec leur licence MIT et leurs fichiers complémentaires identifiés. Les 7 référentiels originaux sont des méthodes de travail rédigées avec assistance IA, distinctes de la collection amont et non certifiées par Apple ou un autre organisme. Voir [LICENSE.md](LICENSE.md).
