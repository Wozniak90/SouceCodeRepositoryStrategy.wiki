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

## Rozhodovací mapa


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
  DEV["S/4 DEV"] -->|gCTS push| GH["GitHub Repos"]
  GH --> PR["Pull Requests & Reviews"]
  PR --> GA["GitHub Actions CI"]
  GA --> ATC["ATC Remote Checks + AUnit"]
  GA --> QA["Import to QA via gCTS"]
  QA --> PROD["Transport to PROD via gCTS"]
  CALM["SAP Cloud ALM"] --- GH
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

## Zdroje
### SAP: ABAP Cloud & S/4HANA

- ABAP Cloud – přehled a principy. [help.sap.com+2help.sap.com+2](https://help.sap.com/docs/abap-cloud/abap-cloud/abap-cloud-in-nutshell?utm_source=chatgpt.com)
    
- S/4HANA Cloud ABAP Environment (embedded/“Steampunk”). [help.sap.com](https://help.sap.com/doc/abapdocu_cp_index_htm/CLOUD/en-US/ABENS4_HANA_CLOUD_ABAP_ENV_GLOSRY.html?utm_source=chatgpt.com)
    
- ABAP Cloud – background PDF (3-tier model, clean core). [help.sap.com](https://help.sap.com/doc/112b8531132e43398ed50b2ad38ab14b/latest/en-US/ffa919727c624f25a95bd2f9443244f4.pdf?utm_source=chatgpt.com)
    

### SAP: gCTS / CTS / CTS+

- gCTS – koncept a použití Gitu v transportech. [help.sap.com+1](https://help.sap.com/docs/ABAP_PLATFORM_NEW/4a368c163b08418890a406d413933ba7/f319b168e87e42149e25e13c08d002b9.html?utm_source=chatgpt.com)
    
- Aktivace gCTS (průvodce). [help.sap.com](https://help.sap.com/docs/ABAP_PLATFORM_NEW/4a368c163b08418890a406d413933ba7/e7a002e42d8544ae975c53bd112eb2f8.html?utm_source=chatgpt.com)
    
- gCTS registry / novinky. [help.sap.com](https://help.sap.com/doc/34796706f38646f68d51a0fa0d4636e4/100/en-US/7976655f22f34a64b64c4526418db7ed.html?utm_source=chatgpt.com)
    
- CTS / CTS+ – obecný přehled a dokumentace. [SAP Support Portal+2SAP Support Portal+2](https://support.sap.com/en/tools/software-logistics-tools/change-and-transport-system.html?utm_source=chatgpt.com)
    

### SAP: Cloud ALM (Change & Deployment)

- Release & Deployment Management (best practices). [SAP Support Portal](https://support.sap.com/en/alm/sap-cloud-alm/implementation/sap-cloud-alm-implementation-expert-portal/change-deployment-management.html?utm_source=chatgpt.com)
    
- Learning Journey – Managing Change and Deployment. [SAP Learning](https://learning.sap.com/learning-journeys/transforming-for-success-solution-transformation-with-sap-cloud-alm/managing-change-and-deployment?utm_source=chatgpt.com)
    

### SAP: CI/CD – Project “Piper”

- Oficiální dokumentace Project “Piper” + guided tour. [Project Piper+1](https://www.project-piper.io/?utm_source=chatgpt.com)
    
- GitHub Action pro Piper. [GitHub](https://github.com/SAP/project-piper-action?utm_source=chatgpt.com)
    
- Jenkins shared library (piper/jenkins-library). [GitHub](https://github.com/SAP/jenkins-library?utm_source=chatgpt.com)
    

### SAP: abapGit

- SAP Help – práce s abapGit (včetně BTP/Steampunk). [help.sap.com](https://help.sap.com/docs/btp/sap-business-technology-platform/working-with-abapgit?utm_source=chatgpt.com)
    
- abapGit – oficiální repozitář a dokumentace. [GitHub+1](https://github.com/abapGit/abapGit?utm_source=chatgpt.com)
    

### SAP: CAP & Multitenancy (SaaS)

- CAP Multitenancy (capire) a MTXS reference. [cap.cloud.sap+1](https://cap.cloud.sap/docs/guides/multitenancy/?utm_source=chatgpt.com)
    
- CAP – „Get started“ a obecné info. [cap.cloud.sap+1](https://cap.cloud.sap/docs/get-started/?utm_source=chatgpt.com)
    
- Multitenancy v ABAP Environment (poměr/terminologie). [help.sap.com](https://help.sap.com/docs/btp/sap-business-technology-platform/multitenancy-in-abap-environment?utm_source=chatgpt.com)
    

### SAP: Kvalita kódu (ATC, AUnit)

- ATC – spouštění a vzdálené kontroly. [help.sap.com](https://help.sap.com/docs/btp/sap-business-technology-platform/executing-abap-test-cockpit-atc-check-runs?utm_source=chatgpt.com)
    
- ABAP Unit – přehled a použití (ADT). [help.sap.com+1](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/unit-testing-in-abap?utm_source=chatgpt.com)
    
- Piper krok: gctsExecuteABAPQualityChecks (ATC+AUnit v CI). [Project Piper](https://www.project-piper.io/steps/gctsExecuteABAPQualityChecks/?utm_source=chatgpt.com)
    

---

### GitHub (platforma, bezpečnost, governance)

- Actions – přehled a workflow syntaxe. [GitHub Docs+1](https://docs.github.com/actions?utm_source=chatgpt.com)
    
- Advanced Security & CodeQL. [GitHub Docs+2GitHub Docs+2](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security?utm_source=chatgpt.com)
    
- Enterprise Managed Users (EMU): přehled a „getting started“. [GitHub Docs+1](https://docs.github.com/en/enterprise-cloud%40latest/admin/managing-iam/understanding-iam-for-enterprises/about-enterprise-managed-users?utm_source=chatgpt.com)
    
- CODEOWNERS a branch protection / rulesets. [GitHub Docs+2GitHub Docs+2](https://docs.github.com/articles/about-code-owners?utm_source=chatgpt.com)
    
- Packages / Container Registry. [GitHub Docs+1](https://docs.github.com/packages?utm_source=chatgpt.com)
    
- Mermaid v Markdownu na GitHubu (rendering). [GitHub Docs+1](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com)
    

### GitLab (platforma, bezpečnost, řízení přístupu)

- GitLab CI/CD – start a reference. [docs.gitlab.com+1](https://docs.gitlab.com/ci/?utm_source=chatgpt.com)
    
- Aplik. bezpečnost: SAST / DAST / Dependency scanning. [docs.gitlab.com+2docs.gitlab.com+2](https://docs.gitlab.com/user/application_security/sast/?utm_source=chatgpt.com)
    
- Remote Development / Workspaces. [docs.gitlab.com+1](https://docs.gitlab.com/user/project/remote_development/?utm_source=chatgpt.com)
    
- Group SAML SSO & SCIM. [docs.gitlab.com+1](https://docs.gitlab.com/user/group/saml_sso/?utm_source=chatgpt.com)
    
- Package Registry (uživatelské i administrace). [docs.gitlab.com+1](https://docs.gitlab.com/user/packages/?utm_source=chatgpt.com)



Poznámky: UI5 ⚡️ vlastní NPM balíček (GitHub Packages) – vytvoření, publikace a použití v jiné appce

Cíl: mít sdílenou UI5 knihovnu (utils) v samostatném repu a používat ji v jiné UI5 aplikaci.
Stav: lokálně běží (se shimą / loader paths), deploy je potřeba dořešit tak, aby se knihovna dostala do buildu dist a fungovala i na ABAP backendu.

TL;DR (rychlý recept)

V repu knihovny udělej UI5 library: ui5.yaml (type: library), src/<namespace>/library.js, moduly (utils.js…), package.json s názvem @wozniak90/shared-utils (lowercase) + publishConfig.

Publikuj na GitHub Packages (npm): ideálně přes GitHub Actions s GITHUB_TOKEN (viz workflow níže).

V cílové appce přidej do package.json dependency "@wozniak90/shared-utils": "^x.y.z".

Ať se knihovna dostane do buildu:

Varianta A (čistá): project-shim v ui5.yaml appky (ne jen v ui5-local.yaml).

Varianta B (jistota): „vendor copy“ do webapp/ (skript prebuild/postinstall) + sap.ui.loader.config({paths:{...}}).

V kódu importuj moduly např. "com/wozniak/utils".

V manifest.json může (nemusí) být "com.wozniak": {} v sap.ui5.dependencies.libs (preload knihovny → vyžaduje library.js).

1) Repo knihovny – struktura a kód
SharedUtils/
├─ ui5.yaml                 # type: library, metadata.name = com.wozniak
├─ package.json             # name: @wozniak90/shared-utils, publishConfig, files
└─ src/
   └─ com/wozniak/
      ├─ library.js
      └─ utils.js


ui5.yaml (knihovna)

specVersion: "3.1"
type: library
metadata:
  name: com.wozniak


src/com/wozniak/library.js

sap.ui.define([], function () {
  "use strict";
  return sap.ui.getCore().initLibrary({
    name: "com.wozniak",
    version: "0.1.5",
    noLibraryCSS: true,
    types: [], interfaces: [], controls: [], elements: []
  });
});


src/com/wozniak/utils.js

sap.ui.define([], function () {
  "use strict";
  const Utils = {
    getHello(name = "Světe") { return `Ahoj, ${name}!`; }
  };
  return Utils;
});


package.json (knihovna)

{
  "name": "@wozniak90/shared-utils",
  "version": "0.1.5",
  "description": "Společné utility pro UI5",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Wozniak90/SharedUtils.git"
  },
  "publishConfig": { "registry": "https://npm.pkg.github.com" },
  "files": ["src", "ui5.yaml", "README.md"]
}


Důležité: lowercase scope i název (@wozniak90/shared-utils), metadata.name = com.wozniak, soubor library.js musí existovat.

2) Publikace na GitHub Packages (npm)
Workflow (GitHub Actions) – bez potřeby PAT

.github/workflows/publish.yml

name: Publish to GitHub Packages
on:
  release:
    types: [published]
  push:
    tags: ['v*']

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    env:
      NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      NPM_TOKEN: ${{ secrets.GITHUB_TOKEN }} # pokud v repo .npmrc používá ${NPM_TOKEN}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          registry-url: 'https://npm.pkg.github.com'
          scope: '@wozniak90'
      - run: node -e "JSON.parse(require('fs').readFileSync('package.json','utf8')); console.log('package.json OK')"
      - run: npm publish

Běžné chyby a rychlé opravy

EJSONPARSE – do package.json se dostal YAML (specVersion…) → oprav package.json na validní JSON.

E404 – název balíčku s velkými písmeny (SharedUtils) → musí být lowercase.

401 Unauthorized – v Actions se nepředal token → nastav NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }} a dej jobu packages: write.

403 permission_denied – používáš fine-grained token github_pat_… (npm registry ho nebere) nebo chybí scopes; pro lokální instalaci použij PAT (classic) ghp_… se scope read:packages (+ repo pro private). Nezapomeň SSO Authorize, je-li organizace se SAML.

.npmrc (obecně)

@wozniak90:registry=https://npm.pkg.github.com
always-auth=true
//npm.pkg.github.com/:_authToken=${NPM_TOKEN}
registry=https://registry.npmjs.org/


Lokálně v BAS:

export NPM_TOKEN=ghp_...   # PAT (classic)
npm whoami --registry=https://npm.pkg.github.com  # mělo by vrátit tvoje GH jméno

3) Použití v cílové UI5 aplikaci
A) Přidej závislost

package.json (app)

{
  "dependencies": {
    "@wozniak90/shared-utils": "^0.1.5"
  }
}


Pak npm install.

B) Zajisti, že se knihovna dostane do buildu (→ deploy na ABAP)
Varianta A – project-shim v ui5.yaml (doporučeno pro čistotu)

ui5.yaml (app) – 2 dokumenty v jednom souboru:

specVersion: "3.1"
type: application
metadata:
  name: net.atos.wozniak.frankenstein.billingdocuments.frankenstein

framework:
  name: SAPUI5
  version: "1.120.0"
  libraries:
    - name: sap.ui.core
    - name: sap.m
    - name: sap.ushell
    - name: sap.f
    - name: sap.ui.comp
    - name: sap.ui.generic.app
    - name: sap.suite.ui.generic.template
    - name: themelib_sap_horizon

# Pozor na proxy: neproxyuj /resources na ui5.sap.com, jinak přepíšeš lokální zdroje

---
specVersion: "3.1"
kind: extension
type: project-shim
metadata:
  name: shim-wozniak-shared-utils
shims:
  configurations:
    "@wozniak90/shared-utils":
      specVersion: "3.1"
      type: library
      metadata:
        name: com.wozniak
      resources:
        configuration:
          paths:
            src: "src"

Varianta B – vendor copy (jistota hned)

package.json (app)

{
  "scripts": {
    "prebuild": "rm -rf webapp/resources/com/wozniak && mkdir -p webapp/resources/com/wozniak && cp -r node_modules/@wozniak90/shared-utils/src/com/wozniak/* webapp/resources/com/wozniak/",
    "build": "ui5 build --all"
  }
}


Soubory se přibalí do dist/resources/com/wozniak/**.

Loader paths (volitelné, ale praktické)

Do Component.js před prvním použitím knihovny:

sap.ui.loader.config({
  paths: {
    "com/wozniak": "/resources/com/wozniak/" // nebo sap.ui.require.toUrl("thirdparty/com/wozniak")
  }
});

C) Manifest (preload knihovny – volitelné)

manifest.json (app) – pokud chceš preload:

"sap.ui5": {
  "dependencies": {
    "libs": {
      "com.wozniak": {}
    }
  }
}


Když je v libs, UI5 při startu načte /resources/com/wozniak/library.js. Pokud libs neuděláš, stačí přímý import modulů knihovny v kódu.

D) Import a použití v kódu
sap.ui.define([
  "com/wozniak/utils",
  "sap/m/MessageToast"
], function (Utils, MessageToast) {
  "use strict";
  MessageToast.show(Utils.getHello("Světe"));
});

4) Debug checklist

URL testy v prohlížeči:
/resources/com/wozniak/library.js, /resources/com/wozniak/utils.js → musí vrátit 200 + JS.
(Pokud 404, dev server je neservíruje → zkontroluj shim / vendor copy / proxy.)

Proxy v ui5.yaml: neproxyuj /resources na ui5.sap.com, jinak přepíšeš vlastní lib.

npm whoami na https://npm.pkg.github.com → ověř token.

npm ls @wozniak90/shared-utils → musí být nainstalované v té appce (ne jinde).

Case-sensitive cesty: src/com/wozniak/library.js (vše lowercase).

Start vs start-local: start-local čte ui5-local.yaml; build/deploy čte ui5.yaml.

5) Deploy na ABAP – jak mít jistotu

V dist/ neuvidíš SAP knihovny (sap/*) – to je normální, ty dodává runtime.

V **dist/resources/com/wozniak/** musí být tvoje soubory – zajistí to project-shim v ui5.yaml (A) nebo vendor copy (B).

Enterprise varianta: knihovnu nasadit jako samostatnou BSP / HTML5 app a mapovat resourceroots na její URL (registerModulePath).

6) Dva užitečné zdroje

Using npm packages in UI5 without shims (resourceroots / loader paths):
https://community.sap.com/t5/technology-blog-posts-by-sap/using-npm-packages-in-ui5-without-shims/ba-p/13498798

Project shims – using npm modules with UI5:
https://community.sap.com/t5/technology-blog-posts-by-members/project-shims-using-npm-modules-with-ui5/ba-p/13474992

7) Typické průšvihy & rychlé opravy (z našeho sezení)

package.json obsahoval YAML (specVersion) → EJSONPARSE → oddělit ui5.yaml a opravit JSON.

Názvy s velkými písmeny (@wozniak90/SharedUtils) → E404 → vše lowercase.

401/403 při publish/install → token & scopes: používej GITHUB_TOKEN v Actions; lokálně PAT (classic) ghp_… s read:packages (+ repo pro private) & SSO authorize.

Preload knihovny v manifestu bez library.js → script load error → doplnit library.js nebo dočasně vypnout preload.

/resources proxy na CDN → vlastní lib „neexistuje“ → vypnout /resources proxy nebo dát shim/vendor copy.

Appendix: minimální snippet pro appku (varianta B – vendor copy + loader paths)

package.json

{
  "dependencies": { "@wozniak90/shared-utils": "^0.1.5" },
  "scripts": {
    "prebuild": "rm -rf webapp/thirdparty/com/wozniak && mkdir -p webapp/thirdparty/com/wozniak && cp -r node_modules/@wozniak90/shared-utils/src/com/wozniak/* webapp/thirdparty/com/wozniak/",
    "build": "ui5 build --all"
  }
}


Component.js

sap.ui.loader.config({
  paths: {
    "com/wozniak": sap.ui.require.toUrl("thirdparty/com/wozniak")
  }
});


manifest.json (volitelně, pro preload)

"sap.ui5": { "dependencies": { "libs": { "com.wozniak": {} } } }


Použití

sap.ui.define(["com/wozniak/utils"], function (Utils) {
  "use strict";
  // ...
});


Tohle ti poběží lokálně, v preview i po deployi. Až bude čas, můžeš vendor copy nahradit čistým project-shim v ui5.yaml.