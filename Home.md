<html>
<body>
<!--StartFragment--><html><head></head><body><h1>iam-evidence-sealer — Wiki</h1>
<h2>Bienvenue</h2>
<p>Ce wiki documente le module <code>iam-evidence-sealer</code>, le 4e pilier de l'écosystème <strong>IAM-Lab</strong> de Arnaud Montcho.</p>
<hr>
<h2>Navigation rapide</h2>

| Page | Contenu |
|------|---------|
| **Home** ← vous êtes ici | Vue d'ensemble, architecture, positionnement |
| [Quickstart](Quickstart) | Installation, premiers pas, commandes essentielles |
| [Proof-Levels](Proof-Levels) | Les 3 niveaux de preuve : L1 / L2 / L3 et quand les utiliser |
| [Regulatory-Coverage](Regulatory-Coverage) | Mapping DORA / FINMA / CSSF / ISO 27001 par contrôle |


<hr>
<h2>Qu'est-ce que iam-evidence-sealer ?</h2>
<p><code>iam-evidence-sealer</code> est un <strong>wrapper universel</strong> qui s'ajoute en couche par-dessus n'importe quel script PowerShell IAM existant. Il transforme tout rapport généré en preuve d'audit certifiable.</p>
<p><strong>Principe :</strong> Les scripts des 3 autres repos (audit, JML, gouvernance) produisent des fichiers CSV/JSON/MD. Sans scellage, ces fichiers sont modifiables après livraison. Avec <code>iam-evidence-sealer</code>, chaque livrable est accompagné d'une chaîne de preuve cryptographique vérifiable de façon indépendante.</p>
<hr>
<h2>Architecture de l'écosystème IAM-Lab</h2>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                    IAM-Lab — Vue d'ensemble                 │
│                                                             │
│  iam-foundation-lab          IAM-Lab-Identity-Lifecycle     │
│  ┌──────────────────┐        ┌────────────────────────┐     │
│  │ Audit AD         │        │ Joiner / Mover / Leaver│     │
│  │ Migration Entra  │        │ Audit comptes orphelins │     │
│  │ Fédération OIDC  │        │ Matrice RBAC            │     │
│  └────────┬─────────┘        └───────────┬────────────┘     │
│           │                              │                  │
│           ▼                              ▼                  │
│       iam-governance-lab                                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Recertification périodique · Désactivation inactifs  │   │
│  │ Campagnes d'audit · Escalade · Score de conformité   │   │
│  └──────────────────────────┬───────────────────────────┘   │
│                             │                               │
│                             ▼                               │
│                   iam-evidence-sealer                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Wrapper universel — scelle TOUS les rapports       │   │
│  │  L1 SHA-256 · L2 Signature X.509 · L3 RFC 3161      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Positionnement dans une mission type</h2>
<pre><code>Phase 1 — Diagnostic Flash (5 jours)
  ├── iam-foundation-lab : audit-accounts.ps1, audit-admins.ps1
  └── iam-evidence-sealer : scellage L1 des rapports de diagnostic

Phase 2 — Mise en conformité
  ├── IAM-Lab-Identity-Lifecycle : joiner/mover/leaver + audit-orphaned
  └── iam-evidence-sealer : scellage L2 (signature) des livrables de remédiation

Phase 3 — Pérennisation &amp; Clôture
  ├── iam-governance-lab : recertification, désactivation inactifs, audit
  └── iam-evidence-sealer : scellage L3 (RFC 3161) des rapports finaux de conformité
</code></pre>
<hr>
<h2>Bénéfice pour le client</h2>
<blockquote>
<p>"Vous ne recevez pas seulement un rapport. Vous recevez une preuve."</p>
</blockquote>
<p>Un rapport scellé L3 peut être présenté à un auditeur FINMA ou CSSF avec la certitude que personne — ni le consultant, ni le client, ni un tiers — n'a modifié le contenu entre la production et la présentation.</p>
<hr>
<p><em>Prochaine page : <a href="https://claude.ai/chat/Quickstart">Quickstart</a></em></p></body></html><!--EndFragment-->
</body>
</html># iam-evidence-sealer — Wiki

## Bienvenue

Ce wiki documente le module `iam-evidence-sealer`, le 4e pilier de l'écosystème **IAM-Lab** de Arnaud Montcho.

---

## Navigation rapide

| Page | Contenu |
|------|---------|
| **[[Home](https://claude.ai/chat/Home)](Home)** ← vous êtes ici | Vue d'ensemble, architecture, positionnement |
| **[[Quickstart](https://claude.ai/chat/Quickstart)](Quickstart)** | Installation, premiers pas, commandes essentielles |
| **[[Proof-Levels](https://claude.ai/chat/Proof-Levels)](Proof-Levels)** | Les 3 niveaux de preuve : L1 / L2 / L3 et quand les utiliser |
| **[[Regulatory-Coverage](https://claude.ai/chat/Regulatory-Coverage)](Regulatory-Coverage)** | Mapping DORA / FINMA / CSSF / ISO 27001 par contrôle |

---

## Qu'est-ce que iam-evidence-sealer ?

`iam-evidence-sealer` est un **wrapper universel** qui s'ajoute en couche par-dessus n'importe quel script PowerShell IAM existant. Il transforme tout rapport généré en preuve d'audit certifiable.

**Principe :** Les scripts des 3 autres repos (audit, JML, gouvernance) produisent des fichiers CSV/JSON/MD. Sans scellage, ces fichiers sont modifiables après livraison. Avec `iam-evidence-sealer`, chaque livrable est accompagné d'une chaîne de preuve cryptographique vérifiable de façon indépendante.

---

## Architecture de l'écosystème IAM-Lab

```
┌─────────────────────────────────────────────────────────────┐
│                    IAM-Lab — Vue d'ensemble                 │
│                                                             │
│  iam-foundation-lab          IAM-Lab-Identity-Lifecycle     │
│  ┌──────────────────┐        ┌────────────────────────┐     │
│  │ Audit AD         │        │ Joiner / Mover / Leaver│     │
│  │ Migration Entra  │        │ Audit comptes orphelins │     │
│  │ Fédération OIDC  │        │ Matrice RBAC            │     │
│  └────────┬─────────┘        └───────────┬────────────┘     │
│           │                              │                  │
│           ▼                              ▼                  │
│       iam-governance-lab                                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Recertification périodique · Désactivation inactifs  │   │
│  │ Campagnes d'audit · Escalade · Score de conformité   │   │
│  └──────────────────────────┬───────────────────────────┘   │
│                             │                               │
│                             ▼                               │
│                   iam-evidence-sealer                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Wrapper universel — scelle TOUS les rapports       │   │
│  │  L1 SHA-256 · L2 Signature X.509 · L3 RFC 3161      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Positionnement dans une mission type

```
Phase 1 — Diagnostic Flash (5 jours)
  ├── iam-foundation-lab : audit-accounts.ps1, audit-admins.ps1
  └── iam-evidence-sealer : scellage L1 des rapports de diagnostic

Phase 2 — Mise en conformité
  ├── IAM-Lab-Identity-Lifecycle : joiner/mover/leaver + audit-orphaned
  └── iam-evidence-sealer : scellage L2 (signature) des livrables de remédiation

Phase 3 — Pérennisation & Clôture
  ├── iam-governance-lab : recertification, désactivation inactifs, audit
  └── iam-evidence-sealer : scellage L3 (RFC 3161) des rapports finaux de conformité
```

---

## Bénéfice pour le client

> "Vous ne recevez pas seulement un rapport. Vous recevez une preuve."

Un rapport scellé L3 peut être présenté à un auditeur FINMA ou CSSF avec la certitude que personne — ni le consultant, ni le client, ni un tiers — n'a modifié le contenu entre la production et la présentation.

---

*➡️ [Quickstart — Installation et premiers pas](Quickstart)*