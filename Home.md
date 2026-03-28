# iam-evidence-sealer — Wiki

## Bienvenue

Ce wiki documente le module `iam-evidence-sealer`, le 4e pilier de l'écosystème IAM-Lab de Arnaud Montcho.

---

## Navigation rapide

| Page | Contenu |
|------|---------|
| **Home** ← vous êtes ici | Vue d'ensemble, architecture, positionnement |
| [Quickstart](Quickstart) | Installation, premiers pas, commandes essentielles |
| [Proof-Levels](Proof-Levels) | Les 3 niveaux de preuve : L1 / L2 / L3 et quand les utiliser |
| [Regulatory-Coverage](Regulatory-Coverage) | Mapping DORA / FINMA / CSSF / ISO 27001 par contrôle |

---

## Qu'est-ce que iam-evidence-sealer ?

`iam-evidence-sealer` est un wrapper universel qui s'ajoute en couche par-dessus n'importe quel script PowerShell IAM existant. Il transforme tout rapport généré en preuve d'audit certifiable.

**Principe** : Les scripts des 3 autres repos (`iam-foundation-lab`, `IAM-Lab-Identity-Lifecycle`, `iam-governance-lab`) produisent des fichiers CSV/JSON/MD. Sans scellage, ces fichiers sont modifiables après livraison. Avec `iam-evidence-sealer`, chaque livrable est accompagné d'une chaîne de preuve cryptographique vérifiable de façon indépendante.

---

## Architecture de l'écosystème IAM-Lab
