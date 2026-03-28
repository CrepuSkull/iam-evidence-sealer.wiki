<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Couverture réglementaire — iam-evidence-sealer</h1>
<h2>Synthèse</h2>
<p>Ce module répond aux exigences de traçabilité, d'intégrité et de non-répudiation des référentiels réglementaires applicables aux missions IAM dans les secteurs financiers français, suisse et luxembourgeois.</p>
<hr>
<h2>DORA (Digital Operational Resilience Act — UE 2022/2554)</h2>
<p><strong>Applicable depuis :</strong> 17 janvier 2025<br>
<strong>Périmètre :</strong> Entités financières UE + prestataires TIC critiques</p>

Article | Titre | Contrôle couvert | Preuve produite
-- | -- | -- | --
Art. 9 §4(b) | Intégrité des données contre manipulation | Hash SHA-256 systématique | .sha256
Art. 9 §4(c) | Détection des activités anormales | Journalisation en temps réel | .log
Art. 12 §1 | Journalisation des systèmes | Log complet par Run ID unique | .log
Art. 12 §3 | Conservation des journaux | Archivage horodaté Final_Audits/ | Dossier
Art. 15 | Tests de résilience | Mode -DryRun documenté | Log -DryRun


<hr>
<h2>Questions d'un auditeur externe — Réponses prêtes</h2>
<p><strong>Q : Comment puis-je vérifier qu'un rapport n'a pas été modifié ?</strong></p>
<pre><code class="language-powershell">.\Verify-SealedReport.ps1 -ReportPath "rapport.csv"
# Sortie : ✅ INTÉGRITÉ CONFIRMÉE ou ❌ INTÉGRITÉ COMPROMISE
</code></pre>
<p>Ou manuellement :</p>
<pre><code class="language-powershell">$h = (Get-FileHash "rapport.csv" -Algorithm SHA256).Hash
$r = (Get-Content "rapport.csv.sha256").Split()[0]
if ($h -eq $r) { "INTACT" } else { "MODIFIÉ" }
</code></pre>
<p><strong>Q : Comment puis-je vérifier qui a signé le rapport ?</strong></p>
<pre><code class="language-powershell">Get-AuthenticodeSignature "rapport.csv" | Select-Object Status, SignerCertificate
</code></pre>
<p><strong>Q : Comment puis-je vérifier la date de production ?</strong></p>
<p>Sans RFC 3161 : lire le manifeste <code>.manifest</code> (date déclarée par le consultant).<br>
Avec RFC 3161 : vérifier le token <code>.tsr</code> avec OpenSSL — la date est certifiée par un tiers indépendant.</p>
<pre><code class="language-bash">openssl ts -verify -data rapport.csv -in rapport.csv.tsr
# Verification: OK
</code></pre>
<p><strong>Q : Ces preuves sont-elles suffisantes pour un contrôle FINMA ?</strong></p>
<p>Pour un contrôle FINMA complet : le niveau L3 avec certificat CA commerciale reconnue (pas auto-signé) ET horodatage RFC 3161 via TSA commerciale (Sectigo recommandé) est le standard attendu.</p>
<p><strong>Q : Le code source est-il public ?</strong></p>
<p>Oui. L'intégralité du code est disponible sur <a href="https://github.com/CrepuSkull/iam-evidence-sealer">github.com/CrepuSkull/iam-evidence-sealer</a>. Un auditeur peut examiner le mécanisme de scellage ligne par ligne.</p>
<hr>
<h2>Intégration dans un rapport de conformité</h2>
<p>Bloc à inclure dans la section "Méthodologie" d'un rapport de mission :</p>
<pre><code class="language-markdown">## Intégrité des livrables

Tous les rapports d'audit produits dans le cadre de cette mission ont été
scellés selon le protocole iam-evidence-sealer v1.0 (niveau [L1/L2/L3]).

Chaque livrable est accompagné de :
- Une empreinte SHA-256 garantissant l'intégrité (DORA Art. 9)
- [Un manifeste JSON documentant le contexte d'exécution (FINMA §38)]
- [Une signature X.509 certifiant l'authenticité (CSSF Ctrl 7)]
- [Un token RFC 3161 certifiant la date de production (eIDAS Art. 41)]

Vérification : .\Verify-SealedReport.ps1 -ReportPath &lt;rapport.csv&gt;
Code source : https://github.com/CrepuSkull/iam-evidence-sealer
</code></pre>
<hr>
<p><em>Retour à : <a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Quickstart">Quickstart</a> | <a href="https://claude.ai/chat/Proof-Levels">Proof-Levels</a></em></p></body></html><!--EndFragment-->
</body>
</html># Couverture réglementaire — iam-evidence-sealer

## Synthèse

Ce module répond aux exigences de traçabilité, d'intégrité et de non-répudiation des référentiels réglementaires applicables aux missions IAM dans les secteurs financiers français, suisse et luxembourgeois.

---

## DORA (Digital Operational Resilience Act — UE 2022/2554)

**Applicable depuis :** 17 janvier 2025  
**Périmètre :** Entités financières UE + prestataires TIC critiques

| Article | Titre | Contrôle couvert | Preuve produite |
|---------|-------|-----------------|-----------------|
| Art. 9 §4(b) | Intégrité des données contre manipulation | Hash SHA-256 systématique | `.sha256` |
| Art. 9 §4(c) | Détection des activités anormales | Journalisation en temps réel | `.log` |
| Art. 12 §1 | Journalisation des systèmes | Log complet par Run ID unique | `.log` |
| Art. 12 §3 | Conservation des journaux | Archivage horodaté `Final_Audits/` | Dossier |
| Art. 15 | Tests de résilience | Mode `-DryRun` documenté | Log `-DryRun` |

**Niveau minimum pour conformité DORA complète :** L2 (Hash + Signature CA commerciale)

---

## FINMA Circ. 2023/1 (Gestion des risques opérationnels — Suisse)

**Applicable à :** Établissements bancaires soumis à la FINMA  
**Remplace :** FINMA Circ. 2008/21

| Paragraphe | Thème | Contrôle couvert | Preuve produite |
|-----------|-------|-----------------|-----------------|
| §32 | Documentation des risques | Manifeste JSON contextualisé | `.manifest` |
| §38 | Traçabilité des opérations TI | Log + manifeste horodatés | `.log`, `.manifest` |
| §42 | Intégrité des données de référence | Hash SHA-256 + Signature X.509 | `.sha256`, signature |
| §51 | Conservation des preuves | Archivage structuré `Final_Audits/` | Dossier |

**Niveau minimum pour conformité FINMA :** L3 (Hash + Signature CA reconnue CH + RFC 3161 TSA commerciale)

**Note :** La FINMA est particulièrement attentive à la chaîne de preuve complète. Un rapport L1 seul sera considéré insuffisant. Pour les missions bancaires suisses, le niveau L3 est la norme attendue.

---

## CSSF Circ. 22/806 (Risques TIC — Luxembourg)

**Applicable à :** Établissements de crédit et entreprises d'investissement (CSSF)  
**Base :** Transposition des orientations EBA/GL/2019/04

| Contrôle | Domaine | Couverture | Preuve |
|---------|---------|------------|--------|
| Ctrl 7 | Gestion des identités et accès — Non-répudiation | Signature X.509 Authenticode | Signature in-place |
| Ctrl 8 | Journalisation et surveillance | Logs horodatés par Run ID | `.log` |
| Ctrl 12 | Traçabilité des remédiations | Manifeste JSON + log par exécution | `.manifest`, `.log` |
| Ctrl 15 | Tests et audit — Documentation | Mode `-DryRun` + log de simulation | Log DryRun |

**Niveau minimum pour conformité CSSF :** L2 minimum, L3 recommandé pour livrables de clôture

---

## ISO 27001:2022

| Contrôle Annexe A | Domaine | Couverture |
|-------------------|---------|------------|
| A.5.33 | Protection des enregistrements | Archivage systématique et horodaté |
| A.5.34 | Confidentialité des enregistrements | Clé privée jamais exposée, jamais commitée |
| A.8.16 | Surveillance des activités | Log complet de chaque exécution |
| A.8.17 | Synchronisation des horloges | Horodatage système + RFC 3161 |

---

## Questions d'un auditeur externe — Réponses prêtes

**Q : Comment puis-je vérifier qu'un rapport n'a pas été modifié ?**

```powershell
.\Verify-SealedReport.ps1 -ReportPath "rapport.csv"
# Sortie : ✅ INTÉGRITÉ CONFIRMÉE ou ❌ INTÉGRITÉ COMPROMISE
```

Ou manuellement :
```powershell
$h = (Get-FileHash "rapport.csv" -Algorithm SHA256).Hash
$r = (Get-Content "rapport.csv.sha256").Split()[0]
if ($h -eq $r) { "INTACT" } else { "MODIFIÉ" }
```

**Q : Comment puis-je vérifier qui a signé le rapport ?**

```powershell
Get-AuthenticodeSignature "rapport.csv" | Select-Object Status, SignerCertificate
```

**Q : Comment puis-je vérifier la date de production ?**

Sans RFC 3161 : lire le manifeste `.manifest` (date déclarée par le consultant).  
Avec RFC 3161 : vérifier le token `.tsr` avec OpenSSL — la date est certifiée par un tiers indépendant.

```bash
openssl ts -verify -data rapport.csv -in rapport.csv.tsr
# Verification: OK
```

**Q : Ces preuves sont-elles suffisantes pour un contrôle FINMA ?**

Pour un contrôle FINMA complet : le niveau L3 avec certificat CA commerciale reconnue (pas auto-signé) ET horodatage RFC 3161 via TSA commerciale (Sectigo recommandé) est le standard attendu.

**Q : Le code source est-il public ?**

Oui. L'intégralité du code est disponible sur [[github.com/CrepuSkull/iam-evidence-sealer](https://github.com/CrepuSkull/iam-evidence-sealer)](https://github.com/CrepuSkull/iam-evidence-sealer). Un auditeur peut examiner le mécanisme de scellage ligne par ligne.

---

## Intégration dans un rapport de conformité

Bloc à inclure dans la section "Méthodologie" d'un rapport de mission :

```markdown
## Intégrité des livrables

Tous les rapports d'audit produits dans le cadre de cette mission ont été
scellés selon le protocole iam-evidence-sealer v1.0 (niveau [L1/L2/L3]).

Chaque livrable est accompagné de :
- Une empreinte SHA-256 garantissant l'intégrité (DORA Art. 9)
- [Un manifeste JSON documentant le contexte d'exécution (FINMA §38)]
- [Une signature X.509 certifiant l'authenticité (CSSF Ctrl 7)]
- [Un token RFC 3161 certifiant la date de production (eIDAS Art. 41)]

Vérification : .\Verify-SealedReport.ps1 -ReportPath <rapport.csv>
Code source : https://github.com/CrepuSkull/iam-evidence-sealer
```

---

*Retour à : [[Home](https://claude.ai/chat/Home)](Home) | [[Quickstart](https://claude.ai/chat/Quickstart)](Quickstart) | [[Proof-Levels](https://claude.ai/chat/Proof-Levels)](Proof-Levels)*