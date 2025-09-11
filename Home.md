# SAP vývoj pro více zákazníků — Rozhodovací mapa & průvodce

*Poslední aktualizace: 2025‑09‑11*

**Východisko:** *Clean‑Core & ABAP Cloud First*

Tento dokument mapuje hlavní větve pro budování a sdílení SAP vývoje napříč **více zákazníky** (externí/partnerský tým nebo centrální tým jedné firmy), porovnává **GitHub vs GitLab** pro dodávky a popisuje **metodiku** spolupráce a znovupoužitelnosti.

---

## Obsah
- [Rozhodovací mapa (Mermaid)](#rozhodovaci-mapa-mermaid)
- [Platformy: GitHub vs GitLab](#platformy-github-vs-gitlab)
- [Větve & možnosti (Pro / Proti / Best Practices)](#vetve--moznosti-pro--proti--best-practices)
  - [Side‑by‑Side: SAP BTP ABAP env (Steampunk) — Multi‑Tenant SaaS](#side-by-side-sap-btp-abap-env-steampunk--multi-tenant-saas)
  - [Side‑by‑Side: SAP BTP CAP (Node/Java) — Multi‑Tenant SaaS](#side-by-side-sap-btp-cap-nodejava--multi-tenant-saas)
  - [In‑System: S/4HANA Add‑On (AAK) s rezervovaným jmenným prostorem](#in-system-s4hana-add-on-aak-s-rezervovanym-jmennym-prostorem)
  - [In‑System: Developer Extensibility (ABAP Cloud) v S/4HANA](#in-system-developer-extensibility-abap-cloud-v-s4hana)
  - [Lifecycle: gCTS (Git‑enabled Change & Transport System)](#lifecycle-gcts-git-enabled-change--transport-system)
  - [Lifecycle: CTS+ / TMS](#lifecycle-cts--tms)
  - [Lifecycle: abapGit (vývojářský přenos / utility)](#lifecycle-abapgit-vyvojarsky-prenos--utility)
  - [Quality Gates: ATC, AUnit, Code Coverage](#quality-gates-atc-aunit-code-coverage)
  - [Change & Deployment: SAP Cloud ALM](#change--deployment-sap-cloud-alm)
- [**In‑System v S/4HANA s GitHubem — nastavení od nuly (krok za krokem)**](#in-system-v-s4hana-s-githubem--nastaveni-od-nuly-krok-za-krokem)
- [Side‑by‑Side vs In‑System — rychlé srovnání](#side-by-side-vs-in-system--rychle-srovnani)
- [Metodika: Sdílení kódu uvnitř jedné firmy pro více zákazníků](#metodika-sdileni-kodu-uvnitr-jedne-firmy-pro-vice-zakazniku)
- [Doporučené východisko (SAP Best Practice)](#doporučene-vychodisko-sap-best-practice)

---

## Rozhodovací mapa (Mermaid)

> Na GitHubu klikněte na **Raw**, nebo zobrazte Markdown pro vykreslení diagramu Mermaid.

```mermaid
flowchart TD
  root["Kde bude kód běžet?"]
  btp["Side-by-Side na SAP BTP"]
  s4["V systému S/4HANA"]
  pipeline["Lifecycle & Delivery"]

  root --> btp
  root --> s4
  root --> pipeline

  btp --> btp_abap["ABAP env (Steampunk) — Multi-Tenant SaaS"]
  btp --> btp_cap["CAP (Node/Java) — Multi-Tenant SaaS"]

  s4 --> s4_addon["Add-On (AAK) s jmenným prostorem"]
  s4 --> s4_devext["Developer Extensibility (ABAP Cloud)"]

  pipeline --> platforms["Platformy: GitHub vs GitLab"]
  pipeline --> gcts["gCTS (Git + Transports)"]
  pipeline --> cts["CTS+ / TMS"]
  pipeline --> abapgit["abapGit (Dev transfer)"]
  pipeline --> quality["Quality Gates (ATC, AUnit)"]
  pipeline --> calm["Change & Deployment (Cloud ALM)"]
  pipeline --> methodology["Metodika: Multi-Customer Delivery"]
```

---

## Platformy: GitHub vs GitLab

| Vlastnost | GitHub (Enterprise) | GitLab (Ultimate / SaaS / Self‑Managed) |
|---|---|---|
| **Identita & SSO** | SAML SSO; **Enterprise Managed Users (EMU)** pro firemní účty | SAML/LDAP/SCIM; SSO na úrovni skupin; **Self‑Managed** varianta |
| **Oprávnění** | Organizace / Týmy / Repozitáře; **CODEOWNERS**; ochrana větví; **Rulesets** | Skupiny / Podskupiny / Projekty; jemné role; schvalování MRs |
| **CI/CD** | **GitHub Actions**; hosted & self‑hosted běžci; OIDC do cloudů | **GitLab CI**; sdílení & self‑managed běžci; Auto DevOps šablony |
| **Registry** | GitHub Packages + Container Registry | Integrovaný Container & Package Registry |
| **Security** | **CodeQL**, Secret Scanning, Dependabot, Advanced Security | SAST/DAST/Dependency/Secret scanning; security přehledy |
| **Plánování** | Projects, Issues, Discussions | Epics, Issues, Roadmaps (více ALM vestavěně) |
| **Remote dev** | **Codespaces** | Remote Development / Workspaces (podle tarifu) |
| **Hosting** | SaaS (**Enterprise Cloud**) + **Enterprise Server** (on‑prem) | SaaS (GitLab.com) + **Self‑Managed** |
| **Integrace pro SAP** | **Piper** Actions, gCTS webhooks, PR checks, OIDC do BTP/cloudů | Piper šablony, gCTS integrace, protected variables, OIDC |

> **Shrnutí:** Obě platformy jsou špičkové. **GitHub** zvolte pro EMU, CodeQL, Codespaces a široký ekosystém; **GitLab** pro hlubší ALM a self‑managed‑first. Obě se dobře napojují na **SAP Project Piper**, **gCTS** a OIDC pro BTP/cloudy.

---

## Větve & možnosti (Pro / Proti / Best Practices)

### Side‑by‑Side: SAP BTP ABAP env (Steampunk) — Multi‑Tenant SaaS
**SAP Best Practice**  
**Co to je**  
Jednou vyvinout, provoz pro více zákazníků jako multi‑tenant SaaS na BTP. **ABAP Cloud + RAP**, jen **released APIs**.

**Použít když**
- Jedna codebase pro více zákazníků (tenants)
- Clean‑core, upgrade‑bezpečné
- Potřeba centrálního provozu a rolloutů

**Pro**
- Multi‑tenant by design; izolace tenantů & centrální updaty
- Žádné modifikace v jádru zákazníka
- RAP + ABAP Cloud tooling; předvídatelný lifecycle

**Proti**
- Jen released APIs (někdy obálky)
- Náklady/ops na BTP

**Poznámky & tipy**
- Spojte s **Project Piper** ABAP Environment Pipeline
- Používejte released remote/local APIs; vyhněte se přístupu na tabulky

---

### Side‑by‑Side: SAP BTP CAP (Node/Java) — Multi‑Tenant SaaS
**SAP Best Practice**  
**Co to je**  
Cloud Application Programming Model s multitenancy. Skvělé pro služby, integrace a UI napříč zákazníky.

**Použít když**
- Preferujete stack Node/Java
- Potřebujete elasticitu hyperscalerů
- Integrujete více SAP i non‑SAP backendů

**Pro**
- Bohaté SaaS vzory (tenants, subscriptions)
- Rychlá iterace, polyglotní tooling

**Proti**
- Ne‑ABAP dovednosti nutné
- Jen vzdálené API rozhraní

**Poznámky & tipy**
- Použijte **CAP multitenancy (mtxs)**
- Transport přes **Cloud Transport Management**; CI/CD **Piper General Purpose**

---

### In‑System: S/4HANA Add‑On (AAK) s rezervovaným jmenným prostorem
**SAP Best Practice**  
**Co to je**  
Instalovatelný add‑on (software component) pro každého zákazníka. Silná izolace pomocí **namespace**; lifecycle přes **AAK & transporty**.

**Použít když**
- Vyžadován běh přímo v systému (latence, data residency, offline)
- Private Cloud / On‑Prem prostředí

**Pro**
- Namespace brání kolizím objektů
- Standardizované balení & updaty
- Funguje s klasikou i ABAP Cloud API (dle release)

**Proti**
- Instalace/upgrade u každého zákazníka
- Větší variabilita mezi prostředími

**Poznámky & tipy**
- Držte clean‑core: preferujte **ABAP Cloud** API i on‑prem
- Automatizujte importy přes **gCTS + Piper**

---

### In‑System: Developer Extensibility (ABAP Cloud) v S/4HANA
**SAP Best Practice**  
**Co to je**  
**ABAP Cloud** kód běží *uvnitř* S/4, používá **released lokální API** a cloud BAdIs. Upgrade‑stabilní, clean‑core.

**Použít když**
- S/4 Public/Private Edition s dodávkou per tenant
- Potřeba těsného napojení a lokálních extension bodů

**Pro**
- Clean‑core, uvolněná lokální API
- Předvídatelné updaty

**Proti**
- Dodávka per zákazník; omezenější přístup než klasika
- Žádné klasické modifikace

**Poznámky & tipy**
- Navrhujte **konfigurací místo forků**
- Publikujte API/služby pro side‑by‑side doplňky

---

### Lifecycle: gCTS (Git‑enabled Change & Transport System)
**SAP Best Practice**  
**Co to je**  
ABAP objekty & customizing **verzované v Gitu**; automatizované importy do systémů (Dev→QA→Prod). Hodí se pro DevOps a distribuované týmy.

**Použít když**
- Chcete Git workflow pro ABAP
- Dodáváte do mnoha landscape a potřebujete dohledatelnost

**Pro**
- Historie větví/commitů, PR/MR review
- Funguje s Piper kroky (**gctsDeploy**)

**Proti**
- Vyžaduje nastavení & governance
- Nutné splnit verze/požadavky ABAP platformy

**Poznámky & tipy**
- Definujte vlastnictví repo přes **gCTS registry**
- Chraňte `main` přes **ATC** brány

---

### Lifecycle: CTS+ / TMS
**Co to je**  
Klasická správa transportů; stabilní a široce používaná. Pro add‑ony i zákaznické dodávky.

**Použít když**
- Legacy nebo jednodušší landscape
- Není vyžadováno Git řízení

**Pro**
- Vyzkoušené, známé
- Těsná integrace se S/4

**Proti**
- Omezené Git/PR workflow
- Obtížnější moderní CI/CD

**Poznámky & tipy**
- Kombinujte s **Cloud ALM** pro orchestrace
- Automatizujte **ToC** kde lze

---

### Lifecycle: abapGit (vývojářský přenos / utility)
**Co to je**  
Open‑source Git klient pro ABAP; hodí se k přesunu zdrojáků mezi systémy nebo na BTP ABAP. **Není náhradou** transportů v regulované produkci.

**Použít když**
- Prototypy, utility, učení
- Přesun kódu směrem k BTP ABAP

**Pro**
- Rychlé nasazení
- Funguje lokálně ve vývoji

**Proti**
- Community support
- Pokrytí objektů má limity; použijte SAP variantu kde je

**Poznámky & tipy**
- Pro enterprise CI/CD raději **gCTS**
- Zapněte write‑protect a governance

---

### Quality Gates: ATC, AUnit, Code Coverage
**SAP Best Practice**  
**Co to je**  
Centrální **ATC (remote checks)** a **unit testy** prosazují clean‑core a použití **released API** napříč zákazníky.

**Použít když**
- Více produktů/zákazníků
- Potřeba jednotné kvality

**Pro**
- Jedna politika napříč repozitáři/systémy
- Včasné selhání v CI

**Proti**
- Úvodní zřízení centrálního check systému

**Poznámky & tipy**
- Udělejte **ATC** povinným v CI
- Sledujte coverage a kritické nálezy

---

### Change & Deployment: SAP Cloud ALM
**SAP Best Practice**  
**Co to je**  
Plánujte, sledujte a orchestrujte releasy & transporty napříč landscape; integrace s pipeline.

**Použít když**
- Koordinujete více zákazníků/prostředí
- Potřebujete auditovatelnost

**Pro**
- Cloud SaaS, nízké nároky
- Dohledatelnost a governance

**Proti**
- Omezení Public Cloud pro ToC

**Poznámky & tipy**
- Modelujte features → propojte transporty
- Sladění cadence releasů s tenanty

---

## In‑System v S/4HANA s GitHubem — nastavení od nuly (krok za krokem)

Tato kapitola rozvíjí větev **In‑System** s **GitHub‑centrickým** toolchainem pro týmy, které obsluhují **více zákazníků**. Pokrývá architekturu, předpoklady a konkrétní kroky nastavení.

### Architektura (Mermaid)

```mermaid
flowchart LR
  DEV[S/4 DEV] -- gCTS push --> GH[GitHub repo(zitáře)]
  GH --> PR[Pull Requesty + review]
  PR --> GA[GitHub Actions CI]
  GA --> ATC[ATC Remote Checks + AUnit]
  GA --> QA[Import do QA přes gCTS]
  QA --> PROD[Transport do PROD přes gCTS]
  CALM[SAP Cloud ALM] --- GH
  CALM --- QA
  CALM --- PROD
```

### Předpoklady
- **S/4HANA** (Private Cloud nebo On‑Prem) s **gCTS** na vaší verzi ABAP platformy.
- **GitHub Enterprise** organizace (nebo Team) se zapnutým SAML SSO; **PAT** nebo GitHub App pro gCTS.
- **Transportní landscape** (DEV → QA → PROD) s definovanými **TMS** trasami.
- Volitelné: **Centrální ATC** pro vzdálené kontroly, **SAP Cloud ALM** pro orchestraci změn.

### Kroky (od nuly k prvnímu release)

1. **Governance & identita**
   - Založte **GitHub organizaci**, zapněte **SAML SSO**, definujte **týmy** a **CODEOWNERS**.
   - Chraňte `main` přes **branch protection** a **rulesets** (povinné status checks).
   - Rozhodněte **monorepo vs polyrepo**. Pro více balíčků zvažte core monorepo + zákaznické overlay repozitáře.

2. **Bootstrap repozitářů**
   - Vytvořte repozitáře pro **software components** (např. `/sc/ZNAMESPACE_CORE`).
   - Přidejte **LICENSE**, **README**, **CONTRIBUTING**, **SECURITY**, šablony PR/MR a složku **ADR**.
   - Definujte **branch model** (trunk‑based s krátkými feature větvemi).

3. **gCTS konfigurace (DEV)**
   - Zapněte a nastavte **gCTS** v DEV.
   - Vytvořte **gCTS repozitáře** namapované na GitHub; propojte pomocí PAT nebo GitHub App.
   - Nastavte **namespace** a **software components** pro prevenci kolizí.
   - Oprávnění pro gCTS service user; definujte **gCTS registry** a vlastnictví.
   - (Volit.) **Webhooky** z GitHubu pro importy/buildy.

4. **Transportní trasy**
   - Ověřte **TMS** trasy DEV→QA→PROD.
   - Rozhodněte politiku propagace: automaticky po merge do `main` vs ruční schválení v pipeline.

5. **Quality gates**
   - Zprovozněte **centrální ATC** s pravidly ABAP Cloud a **remote ATC**.
   - Povinné **AUnit** testy; nastavte prahy pokrytí (např. řádkové ≥ 60 %, kritické třídy ≥ 80 %).

6. **GitHub Actions CI/CD**
   - Vytvořte workflow `.github/workflows/ci.yml` pro PR a `main`:
     ```yaml
     name: ABAP CI/CD
     on:
       pull_request:
       push:
         branches: [ main ]
     jobs:
       build-test-deploy:
         runs-on: ubuntu-latest
         steps:
           - name: Checkout
             uses: actions/checkout@v4

           # ATC vzdáleně (příklad – zavolejte své ATC API/skript)
           - name: ATC Remote Checks
             run: |
               echo "Spusť ATC remote run proti DEV/kontrolnímu systému"
               # curl/script pro spuštění a stažení výsledků; fail na kritických nálezech

           # AUnit (příklad)
           - name: AUnit Tests
             run: |
               echo "Spusť AUnit přes ADT nebo pipeline skript"
               # fail při pádu testů nebo nízkém coverage

           # gCTS deploy do QA (jen na push do main)
           - name: gCTS Deploy to QA
             if: github.ref == 'refs/heads/main'
             run: |
               echo "Spusť gCTS import do QA"
               # piper gctsDeploy nebo wrapper; případně manuální approval
     ```
   - Uložte tajemství (PAT, endpointy) do **GitHub Actions Secrets**; pro cloud auth preferujte **OIDC**.

7. **Počáteční obsah & cutover**
   - Naimportujte existující ABAP objekty do nových gCTS repozitářů z DEV.
   - Ověřte **pull/push** cyklus a transport do QA přes pipeline.
   - Zastavte legacy CTS pro tyto komponenty, aby nevznikala divergence.

8. **Release strategie**
   - Zaveďte **release trains** (např. každé 2–4 týdny).
   - Tagujte releasy, udržujte **CHANGELOG** a linkujte na transportní dokumenty.
   - V **Cloud ALM** mapujte features → transporty → nasazení.

9. **Dodávka ve škále pro více zákazníků**
   - Pro **partnerské dodávky** mnoha zákazníkům zvažte balení jako **AAK Add‑On** s vaším **namespace** a verzovanými SP.
   - Alternativně spolupracujte s landscape zákazníků přes **gCTS**, pokud akceptují Git‑based importy.

10. **Security & compliance**
    - Zapněte **secret scanning** a **Dependabot** (nebo ekvivalent) pro ne‑ABAP části.
    - Prosazujte **podepsané commity** nebo DCO; auditní stopa přes **audit logy**.

> **Výsledek:** Máte clean‑core, GitHub‑centrické in‑system řešení s gCTS, CI branami (ATC/AUnit) a automatizovanou propagací do QA/PROD — připravené pro onboarding dalších zákazníků bez forků core kódu.

---

## Side‑by‑Side vs In‑System — rychlé srovnání

| Model | Kde běží | Multi‑tenant | API rozhraní | Transport/Dodání | CI/CD |
|---|---|---|---|---|---|
| **BTP ABAP (Steampunk)** | BTP side‑by‑side | Ano (MT SaaS) | Jen released API (ABAP Cloud) | Piper CI/CD; Cloud TMS (dle potřeby) | Piper ABAP Env pipeline |
| **BTP CAP (Node/Java)** | BTP side‑by‑side | Ano (CAP mtxs) | Remote APIs | Cloud TMS | Piper General Purpose |
| **S/4 Add‑On (AAK)** | V S/4 (PCE/On‑Prem) | Per zákazník | Released + klasika (dle release) | CTS+/gCTS | Piper + gCTS |
| **S/4 Dev Ext (ABAP Cloud)** | V S/4 (Public/Private) | Per zákazník | Released lokální API | App mgmt / Cloud ALM | ATC + pipelines |
| **Lifecycle: gCTS** | ABAP systémy | n/a | n/a | Git + transporty | Piper `gctsDeploy` |

---

## Metodika: Sdílení kódu uvnitř jedné firmy pro více zákazníků

### Strategie repozitářů
- **Core vs. zákaznická vrstva:** jeden **core produkt** (repo/knihovny) + tenká **zákaznická vrstva** per tenant jen s konfigurací. Vyhněte se forkům; preferujte **feature flags** a **customizing tabulky**.
- **Monorepo vs. polyrepo:** monorepo zjednodušuje sdílení a atomické změny; polyrepo přináší jasnější vlastnictví a lehčí CI. Zvolte a pak **automatizujte aktualizace závislostí** (package registry).
- **Znovupoužitelné balíčky:** publikujte ABAP a CAP/Node/Java knihovny do **interních registrů** (GitHub Packages / GitLab Package Registry) a **verzujte SemVerem**.
- **Vyhněte se submodule:** raději balíčky nebo subtree vendoring.

### Větvení & releasy
- **Trunk‑based** s krátkými feature větvemi; PR/MR checks a **CODEOWNERS**.
- **Release trains** (např. každé 2–4 týdny). `release/x.y`; hotfix přes `hotfix/x.y.z`.
- **Zákaznické varianty** přes **konfiguraci** (DB tabulky, feature flags). Pouze výjimečně `customer/<name>` overlay repo s core jako **verzovanou závislostí**.
- **Verzování:** **Semantic Versioning**; **CHANGELOG** a release notes; mapovat na **AAK SP** nebo **BTP MT SaaS**.

### CI/CD & kvalita
- Povinné **ATC** (ABAP Cloud rules) + **AUnit** s prahy pokrytí.
- **Matrix pipelines** pro podporované S/4 releasy nebo BTP regiony; **smoke testy** per konfigurace.
- **Security skeny** (SAST/DAST/Secrets/SCA) a **licenční** kontroly brání mergím.
- **Automatický transport/nasazení:** **gCTS** (on‑prem/PCE) nebo **Cloud TMS**; **podepsané artefakty**.

### Prostředí & tajemství
- Prostředí/tenant‑scoped proměnné a **secret stores**; žádná tajemství v repo.
- **Efemérní review prostředí** pro UI/služby k ověření zákaznické konfigurace.

### Governance & spolupráce
- **CODEOWNERS**, protected branches, **povinné review** a **conventional commits** pro dohledatelnost.
- **CONTRIBUTING** guidelines, **ADRs** a šablony Issues/MR/PR.
- Měřte **DORA metriky**: lead time, change failure rate, MTTR.

---

## Doporučené východisko (SAP Best Practice)

1. **Preferujte Side‑by‑Side na BTP** pro multi‑customer produkty (ABAP env nebo CAP) → clean‑core & centrální updaty.  
2. Když musí být in‑system, **dodejte Add‑On s rezervovaným namespace** a **vyvíjejte v ABAP Cloud** (released API) kde to jde.  
3. Přijměte **gCTS** pro Git‑based verzování a nasazení; použijte **Project Piper** pipelines pro CI/CD.  
4. Vynucujte **ATC (central checks)**, **AUnit** a **coverage** jako povinné brány.  
5. Koordinujte releasy & transporty pomocí **SAP Cloud ALM**.

---

> **Licence:** Publikujte pod MIT nebo jinou vhodnou licencí pro dokumentaci.
