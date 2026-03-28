<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quickstart — iam-evidence-sealer</h1>
<h2>Prérequis</h2>

Composant | Version | Requis pour
-- | -- | --
PowerShell | 5.1+ (Windows natif) ou 7+ | Tous les niveaux
OpenSSL | Toute version récente | Niveau L3 (RFC 3161) uniquement
Certificat CodeSigning | Auto-signé ou CA | Niveau L2 et L3


<hr>
<p><em>Page suivante : <a href="https://claude.ai/chat/Proof-Levels">Proof-Levels</a></em></p></body></html><!--EndFragment-->
</body>
</html># Quickstart — iam-evidence-sealer

## Prérequis

| Composant | Version | Requis pour |
|-----------|---------|-------------|
| PowerShell | 5.1+ (Windows natif) ou 7+ | Tous les niveaux |
| OpenSSL | Toute version récente | Niveau L3 (RFC 3161) uniquement |
| Certificat CodeSigning | Auto-signé ou CA | Niveau L2 et L3 |

---

## Installation en 3 étapes

### 1. Cloner le repo

```powershell
git clone https://github.com/CrepuSkull/iam-evidence-sealer.git
cd iam-evidence-sealer
```

### 2. Créer un certificat de test (première utilisation uniquement)

```powershell
.\New-SelfSignedCert.ps1
```

Le script crée automatiquement le certificat et l'ajoute au magasin de confiance local. Un message de confirmation indique l'empreinte et la date d'expiration.

> ⚠ Pour les missions réglementaires (FINMA/CSSF), un certificat CA commerciale est requis à la place. Voir [[Proof-Levels](https://claude.ai/chat/Proof-Levels)](Proof-Levels) pour les recommandations.

### 3. Tester en mode DryRun

```powershell
.\Invoke-SecureAudit.ps1 `
    -ScriptPath "..\iam-foundation-lab\scripts\audit-accounts.ps1" `
    -Client "Test" `
    -Sign -Timestamp `
    -DryRun
```

Le DryRun affiche le plan complet sans rien exécuter ni écrire. Il vérifie aussi que le certificat est disponible.

---

## Première exécution réelle

### Niveau L1 — Hash uniquement (défaut, toujours actif)

```powershell
.\Invoke-SecureAudit.ps1 `
    -ScriptPath "..\iam-governance-lab\scripts\run-audit.ps1" `
    -Client "Société ABC" `
    -Author "Arnaud Montcho"
```

**Livrables produits dans `Final_Audits/` :**
```
rapport_2026-03-26_143215.csv
rapport_2026-03-26_143215.csv.sha256
rapport_2026-03-26_143215.csv.manifest
Seal_2026-03-26_143215_A3F8C2D1.log
```

### Niveau L2 — Hash + Signature

```powershell
.\Invoke-SecureAudit.ps1 `
    -ScriptPath "..\IAM-Lab-Identity-Lifecycle\scripts\audit-orphaned.ps1" `
    -Client "Banque XYZ" `
    -Sign
```

### Niveau L3 — Hash + Signature + Horodatage RFC 3161

```powershell
.\Invoke-SecureAudit.ps1 `
    -ScriptPath "..\iam-foundation-lab\scripts\audit-admins.ps1" `
    -Client "Établissement FINMA" `
    -Sign `
    -Timestamp `
    -TsaUrl "http://timestamp.sectigo.com"
```

---

## Vérifier un rapport reçu

```powershell
# Vérification standard
.\Verify-SealedReport.ps1 -ReportPath ".\Final_Audits\rapport.csv"

# Vérification stricte (fichiers manquants = ÉCHEC)
.\Verify-SealedReport.ps1 -ReportPath ".\Final_Audits\rapport.csv" -Strict
```

**Codes de sortie :**
- `0` — Toutes les vérifications disponibles ont réussi
- `1` — Au moins une vérification a échoué (intégrité compromise)
- `2` — Fichiers de preuve partiels (vérification incomplète)

---

## Vérification manuelle du hash (sans le script)

Un client non-technicien peut vérifier l'intégrité en deux commandes PowerShell natives :

```powershell
# 1. Calculer le hash du fichier reçu
$calculated = (Get-FileHash "rapport.csv" -Algorithm SHA256).Hash

# 2. Lire le hash de référence
$reference = (Get-Content "rapport.csv.sha256" -Raw).Split()[0]

# 3. Comparer
if ($calculated -eq $reference) { "✅ INTÈGRE" } else { "❌ MODIFIÉ" }
```

---

## Paramètres complets de Invoke-SecureAudit.ps1

| Paramètre | Type | Obligatoire | Défaut | Description |
|-----------|------|-------------|--------|-------------|
| `-ScriptPath` | String | Oui | — | Script IAM à exécuter |
| `-ScriptArgs` | Hashtable | Non | `@{}` | Arguments à passer au script |
| `-OutputPath` | String | Non | `.\Final_Audits` | Dossier de sortie |
| `-Client` | String | Non | `[CLIENT]` | Nom client pour le manifeste |
| `-Author` | String | Non | `Arnaud Montcho` | Nom consultant pour le manifeste |
| `-Sign` | Switch | Non | — | Active la signature X.509 |
| `-Timestamp` | Switch | Non | — | Active l'horodatage RFC 3161 |
| `-TsaUrl` | String | Non | FreeTSA | URL de la TSA |
| `-DryRun` | Switch | Non | — | Simulation sans exécution |

---

*Page suivante : [[Proof-Levels](https://claude.ai/chat/Proof-Levels)](Proof-Levels)*