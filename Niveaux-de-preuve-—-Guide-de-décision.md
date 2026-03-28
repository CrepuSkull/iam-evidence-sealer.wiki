<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Niveaux de preuve — Guide de décision</h1>
<h2>Vue d'ensemble</h2>
<p><code>iam-evidence-sealer</code> propose trois niveaux de preuve cumulatifs. Chaque niveau ajoute une couche de garantie supplémentaire sur le précédent.</p>
<pre><code>L1 (Hash SHA-256)
  └─ L2 (+ Signature X.509)
       └─ L3 (+ Horodatage RFC 3161)
</code></pre>
<hr>
<h2>Niveau L1 — Hash SHA-256</h2>
<p><strong>Activé par défaut — toujours présent.</strong></p>
<h3>Ce que ça apporte</h3>
<ul>
<li><strong>Intégrité</strong> : si un seul octet du rapport est modifié après scellage, le hash ne correspond plus</li>
<li><strong>Détection immédiate</strong> : la modification est détectable par n'importe qui avec une commande PowerShell native</li>
<li><strong>Traçabilité</strong> : chaque rapport a une empreinte unique irréfutable</li>
</ul>
<h3>Ce que ça n'apporte pas</h3>
<ul>
<li>Pas d'information sur l'auteur du fichier</li>
<li>Pas de preuve de la date de génération certifiée par un tiers</li>
</ul>
<h3>Quand l'utiliser</h3>
<p>✅ Tous les livrables sans exception<br>
✅ Démos techniques, tests, GitHub<br>
✅ Audits internes sans exigence réglementaire externe</p>
<h3>Commande</h3>
<pre><code class="language-powershell">.\Invoke-SecureAudit.ps1 -ScriptPath .\mon-script.ps1 -Client "Client"
# Le hash est toujours calculé, même sans -Sign ni -Timestamp
</code></pre>
<hr>
<h2>Niveau L2 — Signature Authenticode X.509</h2>
<p><strong>Activé avec <code>-Sign</code></strong></p>
<h3>Ce que ça apporte</h3>
<ul>
<li><strong>Authenticité</strong> : identifie cryptographiquement qui a signé le fichier</li>
<li><strong>Non-répudiation</strong> : le signataire ne peut pas nier avoir produit ce livrable</li>
<li><strong>Détection de modification post-signature</strong> : <code>Get-AuthenticodeSignature</code> retourne <code>HashMismatch</code> si le fichier est altéré</li>
</ul>
<h3>Distinction critique — certificat auto-signé vs certificat CA</h3>

  | Auto-signé | CA Commerciale
-- | -- | --
Coût | Gratuit | 150–300€/an
Valeur technique | ✅ Intégrité garantie | ✅ Intégrité garantie
Identité vérifiable par un tiers | ❌ Non | ✅ Oui
Valeur juridique | ❌ Aucune | ✅ Reconnue
Usage FINMA/CSSF | ❌ Insuffisant | ✅ Accepté
Recommandé pour | Tests, démos, GitHub | Missions clients, régulateurs


<hr>
<p><em>Page suivante : <a href="https://claude.ai/chat/Regulatory-Coverage">Regulatory-Coverage</a></em></p></body></html><!--EndFragment-->
</body>
</html># Niveaux de preuve — Guide de décision

## Vue d'ensemble

`iam-evidence-sealer` propose trois niveaux de preuve cumulatifs. Chaque niveau ajoute une couche de garantie supplémentaire sur le précédent.

```
L1 (Hash SHA-256)
  └─ L2 (+ Signature X.509)
       └─ L3 (+ Horodatage RFC 3161)
```

---

## Niveau L1 — Hash SHA-256

**Activé par défaut — toujours présent.**

### Ce que ça apporte
- **Intégrité** : si un seul octet du rapport est modifié après scellage, le hash ne correspond plus
- **Détection immédiate** : la modification est détectable par n'importe qui avec une commande PowerShell native
- **Traçabilité** : chaque rapport a une empreinte unique irréfutable

### Ce que ça n'apporte pas
- Pas d'information sur l'auteur du fichier
- Pas de preuve de la date de génération certifiée par un tiers

### Quand l'utiliser
✅ Tous les livrables sans exception  
✅ Démos techniques, tests, GitHub  
✅ Audits internes sans exigence réglementaire externe  

### Commande
```powershell
.\Invoke-SecureAudit.ps1 -ScriptPath .\mon-script.ps1 -Client "Client"
# Le hash est toujours calculé, même sans -Sign ni -Timestamp
```

---

## Niveau L2 — Signature Authenticode X.509

**Activé avec `-Sign`**

### Ce que ça apporte
- **Authenticité** : identifie cryptographiquement qui a signé le fichier
- **Non-répudiation** : le signataire ne peut pas nier avoir produit ce livrable
- **Détection de modification post-signature** : `Get-AuthenticodeSignature` retourne `HashMismatch` si le fichier est altéré

### Distinction critique — certificat auto-signé vs certificat CA

| | Auto-signé | CA Commerciale |
|---|---|---|
| Coût | Gratuit | 150–300€/an |
| Valeur technique | ✅ Intégrité garantie | ✅ Intégrité garantie |
| Identité vérifiable par un tiers | ❌ Non | ✅ Oui |
| Valeur juridique | ❌ Aucune | ✅ Reconnue |
| Usage FINMA/CSSF | ❌ Insuffisant | ✅ Accepté |
| Recommandé pour | Tests, démos, GitHub | Missions clients, régulateurs |

### CA commerciales recommandées
- **Sectigo** (ex-Comodo) — leader UE, certificat CodeSigning ~150€/an
- **DigiCert** — référence internationale, ~200€/an
- **GlobalSign** — recommandé pour missions Suisse

### Quand l'utiliser
✅ Clôture de mission  
✅ Rapports remis à un client  
✅ Livrables qui pourraient être contestés  
✅ Missions France avec exigences contractuelles  

### Commande
```powershell
.\Invoke-SecureAudit.ps1 -ScriptPath .\mon-script.ps1 -Client "Client" -Sign
```

---

## Niveau L3 — Horodatage RFC 3161

**Activé avec `-Timestamp`** (peut être combiné ou utilisé seul avec -Sign)

### Ce que ça apporte
- **Antériorité certifiée** : un tiers indépendant (TSA) certifie que le rapport existait avant une date/heure précise
- **Protection contre l'antidatage** : impossible de prétendre qu'un rapport a été produit à une date antérieure
- **Reconnaissance légale** : conforme à l'eIDAS (Règlement UE 910/2014, Art. 41)

### Pourquoi c'est différent d'une simple date dans le manifeste
La date dans un manifeste JSON est une affirmation du consultant lui-même. Un horodatage RFC 3161 est certifié par un tiers de confiance externe que ni le consultant ni le client ne contrôlent — exactement comme un cachet de La Poste sur une lettre recommandée.

### TSA recommandées
| TSA | Coût | Usage | URL |
|-----|------|-------|-----|
| FreeTSA | Gratuit | Tests, démos, GitHub | `https://freetsa.org/tsr` |
| Sectigo TSA | Inclus avec certificat | Missions clients | `http://timestamp.sectigo.com` |
| DigiCert TSA | Inclus avec certificat | Missions premium | `http://timestamp.digicert.com` |

> ⚠ Pour des missions réglementaires critiques (FINMA, CSSF), préférer une TSA commerciale reconnue plutôt que FreeTSA (service public non garanti contractuellement).

### Quand l'utiliser
✅ Rapports destinés à la FINMA  
✅ Rapports destinés à la CSSF  
✅ Livrables de conformité DORA  
✅ Tout rapport avec valeur juridique souhaitée  

### Commande
```powershell
.\Invoke-SecureAudit.ps1 `
    -ScriptPath .\mon-script.ps1 `
    -Client "Banque FINMA" `
    -Sign `
    -Timestamp `
    -TsaUrl "http://timestamp.sectigo.com"
```

---

## Arbre de décision

```
Rapport pour quel contexte ?
│
├─ Démo / Test / GitHub
│   └─ L1 (Hash) — auto-signé OK
│
├─ Audit interne / Mission France sans exigence spécifique
│   └─ L1 ou L2 selon préférence client
│
├─ Clôture de mission / Rapport client final
│   └─ L2 (Signature CA commerciale)
│
├─ Rapport FINMA (Suisse)
│   └─ L3 obligatoire (Signature CA + RFC 3161 TSA commerciale)
│
└─ Rapport CSSF / DORA (Luxembourg / UE)
    └─ L3 recommandé (Signature CA + RFC 3161 TSA commerciale)
```

---

## Ce que chaque niveau couvre réglementairement

| Réglementation | L1 Hash | L2 Signature | L3 RFC 3161 |
|----------------|---------|--------------|-------------|
| DORA Art. 9 | ✅ | ✅ | ✅ |
| FINMA §38 | ⚠ Partiel | ✅ | ✅ |
| CSSF Ctrl 7 | ⬜ | ✅ | ✅ |
| ISO 27001 A.8.16 | ✅ | ✅ | ✅ |
| eIDAS Art. 41 | ⬜ | ⬜ | ✅ |

---

*Page suivante : [[Regulatory-Coverage](https://claude.ai/chat/Regulatory-Coverage)](Regulatory-Coverage)*