# 🔐 Milestone Certificate Wizard

**Ett användarvänligt verktyg för att skapa TLS/SSL-certifikat till Milestone XProtect VMS — utan tekniska förkunskaper.**

---

## Vad gör verktyget?

Milestone XProtect VMS kräver certifikat för att kryptera kommunikationen mellan servrar och klienter. Att skapa och installera dessa certifikat manuellt via PowerShell är en komplex process som kräver kunskap om certifikathantering, kryptografi och Windows Certificate Store.

Certificate Wizard förenklar hela processen till ett steg-för-steg-formulär:

1. **Välj servertyper** — Management, Recording, Mobile, Event eller Failover
2. **Fyll i serveruppgifter** — datornamn, DNS-namn och valfri IP-adress
3. **Välj giltighetstid** — 1 till 10 år
4. **Ladda ner ett färdigt PowerShell-skript** — kör det, och alla certifikat skapas automatiskt
5. **Följ den personliga installationsguiden** — steg-för-steg-instruktioner anpassade efter just dina servrar

---

## Snabbstart

### HTML-versionen (rekommenderad)

1. Öppna `milestone-certificate-wizard.html` i en webbläsare
2. Fyll i formuläret
3. Ladda ner och kör det genererade PowerShell-skriptet
4. Följ installationsguiden

> Ingen installation, server eller internetuppkoppling krävs. Fungerar helt lokalt i webbläsaren.

### React-versionen

Filen `milestone-certificate-wizard.jsx` är en fristående React-komponent som kan bäddas in i en befintlig React-applikation eller köras via Claude.ai:s artifact-rendering.

---

## Vad skapas?

När PowerShell-skriptet körs genereras följande filer:

| Fil | Beskrivning |
|-----|-------------|
| `smartclient-authority-public.cer` | Publikt CA-certifikat — installeras på alla klientdatorer |
| `MgmtServer_[datornamn].pfx` | Servercertifikat för Management Server |
| `RecServer_[datornamn].pfx` | Servercertifikat för Recording Server |
| `MobileServer_[datornamn].pfx` | Servercertifikat för Mobile Server |
| `EventServer_[datornamn].pfx` | Servercertifikat för Event Server |
| `FailoverServer_[datornamn].pfx` | Servercertifikat för Failover Server |

Filnamnen gör det enkelt att se vilken server varje certifikat tillhör.

---

## Systemkrav

### För att köra wizarden
- Valfri modern webbläsare (Chrome, Edge, Firefox)

### För att köra det genererade PowerShell-skriptet
- Windows 10 eller Windows Server 2016 eller nyare
- PowerShell (förinstallerat på Windows)
- Administratörsbehörighet

---

## Funktioner

- **Steg-för-steg-wizard** — guidar användaren genom hela processen
- **Nedladdningsbar .ps1-fil** — inget manuellt kopierande behövs
- **Valfri IP-adress** — bara DNS-namn krävs
- **Stöd för flera DNS-namn** — t.ex. internt och externt FQDN
- **Valbar giltighetstid** — 1–10 år med automatisk beräkning av utgångsdatum
- **Beskrivande filnamn** — certifikaten namnges med servertyp och datornamn
- **Personlig installationsguide** — anpassad efter de servrar som konfigurerats
- **Utskriftsvänlig** — installationsguiden kan skrivas ut
- **Helt lokal** — ingen data skickas någonstans

---

## Säkerhet

- Verktyget körs helt i webbläsaren. Ingen data lämnar datorn.
- Det genererade skriptet skapar self-signed-certifikat via PowerShell:s `New-SelfSignedCertificate`.
- CA-certifikatets privata nyckel finns bara i certifikatarkivet på den dator där skriptet körs. Skydda denna dator.
- Certifikat har ett utgångsdatum. **Ingen automatisk varning ges.** Planera in förnyelse i god tid.

> ⚠️ Self-signed-certifikat är avsedda för Workgroup-miljöer. I en domänmiljö rekommenderas Active Directory Certificate Services (AD CS) för certifikatdistribution.

---

## Baserat på

Verktyget genererar PowerShell-skript enligt de procedurer som beskrivs i:

**Milestone Systems — XProtect® VMS 2025 R1 Certificates Guide**

Specifikt Appendix A (CA-certifikat) och Appendix B (servercertifikat).

---

## Filer

```
milestone-certificate-wizard.html   ← Fristående HTML5-version (öppna i webbläsare)
README.md                           ← Denna fil
```

---

## Licens

Internt verktyg. Milestone och XProtect är registrerade varumärken tillhörande Milestone Systems A/S.
