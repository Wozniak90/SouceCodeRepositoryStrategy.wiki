# SAP vývoj pro více zákazníků — Rozhodovací mapa & průvodce

*Poslední aktualizace: 2025‑09‑13*

**Východisko:** *Clean‑Core & ABAP Cloud First*

Tento dokument mapuje hlavní větve pro budování a sdílení SAP vývoje napříč **více zákazníky**, porovnává **GitHub vs GitLab** pro dodávky a popisuje **metodiku** spolupráce a znovupoužitelnosti. Obsahuje i rozšířenou kapitolu pro **In‑System v S/4HANA s GitHubem** včetně kroků „od nuly“ a práce s **tokeny** v GitHubu a **proměnnými v BAS**.

---

## Obsah
- [Rozhodovací mapa (Mermaid)](#rozhodovací-mapa-mermaid)
- [Platformy: GitHub vs GitLab](#platformy-github-vs-gitlab)
- [Větve & možnosti (Pro / Proti / Best Practices)](#větve--možnosti-pro--proti--best-practices)
  - [Side‑by‑Side: SAP BTP ABAP env (Steampunk) — Multi‑Tenant SaaS](#side-by-side-sap-btp-abap-env-steampunk--multi-tenant-saas)
  - [Side‑by‑Side: SAP BTP CAP (Node/Java) — Multi‑Tenant SaaS](#side-by-side-sap-btp-cap-nodejava--multi-tenant-saas)
  - [In‑System: S/4HANA Add‑On (AAK) s rezervovaným jmenným prostorem](#in-system-s4hana-add-on-aak-s-rezervovaným-jmenným-prostorem)
  - [In‑System: Developer Extensibility (ABAP Cloud) v S/4HANA](#in-system-developer-extensibility-abap-cloud-v-s4hana)
  - [Lifecycle: gCTS (Git‑enabled Change & Transport System)](#lifecycle-gcts-git-enabled-change--transport-system)
  - [Lifecycle: CTS+ / TMS](#lifecycle-cts--tms)
  - [Lifecycle: abapGit (vývojářský přenos / utility)](#lifecycle-abapgit-vývojářský-přenos--utility)
  - [Quality Gates: ATC, AUnit, Code Coverage](#quality-gates-atc-aunit-code-coverage)
  - [Change & Deployment: SAP Cloud ALM](#change--deployment-sap-cloud-alm)
- [**In‑System v S/4HANA s GitHubem — nastavení od nuly (krok za krokem)**](#in-system-v-s4hana-s-githubem--nastavení-od-nuly-krok-za-krokem)
  - [Tokeny a proměnné (GitHub & BAS) — prakticky](#tokeny-a-proměnné-github--bas--prakticky)
- [Side‑by‑Side vs In‑System — rychlé srovnání](#side-by-side-vs-in-system--rychlé-srovnání)
- [Metodika: Sdílení kódu uvnitř jedné firmy pro více zákazníků](#metodika-sdílení-kódu-uvnitř-jedné-firmy-pro-více-zákazníků)
- [Doporučené východisko (SAP Best Practice)](#doporučené-východisko-sap-best-practice)
- [Zdroje](#zdroje)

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
- Používejte released remote/local APIs; vyhněte se přímému přístupu na tabulky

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
  DEV["S/4 DEV"] -->|gCTS push| GH["GitHub repozitáře"]
  GH --> PR["Pull Requesty & review"]
  PR --> GA["GitHub Actions CI"]
  GA --> ATC["ATC Remote Checks + AUnit"]
  GA --> QA["Import do QA přes gCTS"]
  QA --> PROD["Transport do PROD přes gCTS"]
  CALM["SAP Cloud ALM"] --- GH
  CALM --- QA
  CALM --- PROD
```

### Předpoklady
- **S/4HANA** (Private Cloud nebo On‑Prem) s **gCTS** na vaší verzi ABAP platformy.
- **GitHub Enterprise** organizace (nebo Team) se zapnutým SAML SSO; **PAT** nebo GitHub App pro gCTS.
- **Transportní landscape** (DEV → QA → PROD) s definovanými **TMS** trasami.
- Volitelné: **Centrální ATC** pro vzdálené kontroly, **SAP Cloud ALM** pro orchestraci změn.

### Tokeny a proměnné (GitHub & BAS) — prakticky

**Cíl:** mít bezpečně uložený přístup do GitHubu (pro gCTS/CI) a pohodlné proměnné v BAS při oživování.

#### 1) Vytvoření GitHub PAT (doporučeno: jemně omezený „fine‑grained“)
- GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine‑grained tokens**.
- **Repository access:** vyberte jen konkrétní repo/repa.
- **Permissions:** *Contents: Read and write*, *Metadata: Read*, případně *Pull requests: Read and write* (pro CI).  
  > Pro klasický PAT zvolte scope **repo** (minimum pro push/pull).

#### 2) Uložení tajemství v GitHubu (Actions → Secrets & Variables)
Repo → **Settings** → **Secrets and variables** → **Actions**:
- **Secrets (tajemství):**
  - `GCTS_TOKEN` = váš PAT (pro push/pull z gCTS/skriptů)
  - *(volitelně)* `GITHUB_APP_ID`, `GITHUB_APP_PRIVATE_KEY` – pokud používáte GitHub App místo PAT
- **Variables (proměnné):**
  - `GCTS_REPO_URL` = `https://github.com/<org>/<repo>.git`
  - `GCTS_DEV_HOST` = `https://<abap-dev-host>:443`
  - `GCTS_DEV_CLIENT` = např. `100`
  - *(volitelně)* `GCTS_QA_HOST`, `GCTS_QA_CLIENT`, apod.

> **Pozn.:** Citlivá hesla k ABAP uživatelům (pokud je v CI potřebujete) dávejte vždy do **Secrets**, nikoli do Variables.

##### Alternativa: GitHub CLI (pokud je v BAS k dispozici `gh`)
```bash
# Přihlášení do GitHubu (postupujte podle průvodce):
gh auth login

# Repo secrets
gh secret set GCTS_TOKEN --repo <org>/<repo> --body "ghp_xxx..."

# Repo variables
gh variable set GCTS_REPO_URL --repo <org>/<repo> --body "https://github.com/<org>/<repo>.git"
gh variable set GCTS_DEV_HOST  --repo <org>/<repo> --body "https://<abap-dev-host>:443"
gh variable set GCTS_DEV_CLIENT --repo <org>/<repo> --body "100"
```

#### 3) Proměnné v BAS (rychlé exporty a trvalé .env)
**Dočasně v aktuálním terminálu:**
```bash
export GITHUB_USER="tech-user"
export GITHUB_TOKEN="ghp_xxx..."           # nepřepisovat do historie terminálu
export GCTS_REPO_URL="https://github.com/<org>/<repo>.git"
export GCTS_DEV_HOST="https://<abap-dev-host>:443"
export GCTS_DEV_CLIENT="100"

# ověření
printenv | grep -E "GCTS_|GITHUB_"
```

**Trvale v pracovním prostoru (nesmí se commitnout):**
```bash
# ignorujte privátní .env soubory v gitu
printf "\n.env*\n" >> .gitignore

# vytvořte lokální .env
cat > .env.local <<'EOF'
GITHUB_USER=tech-user
GITHUB_TOKEN=ghp_xxx...
GCTS_REPO_URL=https://github.com/<org>/<repo>.git
GCTS_DEV_HOST=https://<abap-dev-host>:443
GCTS_DEV_CLIENT=100
EOF
```

#### 4) GitHub Actions (příklad použití)
```yaml
env:
  GCTS_REPO_URL: ${{ vars.GCTS_REPO_URL }}
  GCTS_DEV_HOST: ${{ vars.GCTS_DEV_HOST }}
  GCTS_DEV_CLIENT: ${{ vars.GCTS_DEV_CLIENT }}
  # tajemství vždy přes secrets:
  GCTS_TOKEN: ${{ secrets.GCTS_TOKEN }}

steps:
  - name: Checkout
    uses: actions/checkout@v4

  - name: ATC Remote Checks
    run: ./scripts/run_atc.sh
    env:
      GCTS_TOKEN: ${{ secrets.GCTS_TOKEN }}

  - name: gCTS deploy to QA
    if: github.ref == 'refs/heads/main'
    run: ./scripts/gcts_deploy.sh
    env:
      GCTS_TOKEN: ${{ secrets.GCTS_TOKEN }}
      GCTS_REPO_URL: ${{ vars.GCTS_REPO_URL }}
      GCTS_DEV_HOST: ${{ vars.GCTS_DEV_HOST }}
      GCTS_DEV_CLIENT: ${{ vars.GCTS_DEV_CLIENT }}
```

#### 5) gCTS přístup z ABAP systému
- V **gCTS** (UI nebo customizing) nastavte přihlašovací údaje ke vzdálenému Git repozitáři: technický GitHub účet + **PAT jako heslo**.
- Ověřte **push** z DEV → GitHub a následný **pull/import** do QA přes gCTS/pipeline.

### Kroky (od nuly k prvnímu release)
1. Governance & identita (org, SSO, teams, CODEOWNERS, branch protection).  
2. Bootstrap repozitářů (LICENSE/README/CONTRIBUTING/SECURITY/ADR, branch model).  
3. gCTS konfigurace v DEV, mapování na GitHub repa, oprávnění a registry.  
4. TMS trasy DEV→QA→PROD, politika propagace.  
5. Quality gates: centrální ATC (ABAP Cloud rules), AUnit & coverage.  
6. GitHub Actions CI/CD (ATC + AUnit + gCTS deploy), tajemství/variables.  
7. Počáteční import objektů, ověření push/pull a transportů.  
8. Release trains, tagování, CHANGELOG, Cloud ALM pro mapování.  
9. Dodávka ve škále (AAK Add‑On s namespace nebo gCTS spolupráce).  
10. Security & compliance (secret scanning, Dependabot, signed commits).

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
- **Core vs. zákaznická vrstva:** jeden **core produkt** + tenká **zákaznická vrstva** per tenant jen s konfigurací. Vyhněte se forkům; preferujte **feature flags** a **customizing tabulky**.
- **Monorepo vs. polyrepo:** monorepo zjednodušuje sdílení a atomické změny; polyrepo přináší jasnější vlastnictví a lehčí CI. Volbu doplňte **automatickými aktualizacemi závislostí**.
- **Znovupoužitelné balíčky:** publikujte knihovny do **interních registrů** (GitHub/GitLab Packages) a **verzujte SemVerem**.
- **Submodules** raději ne; pokud musíte vendorovat, zvažte **subtree** nebo balíčky.

### Větvení & releasy
- **Trunk‑based** s krátkými feature větvemi; PR/MR checks a **CODEOWNERS**.
- **Release trains** (např. každé 2–4 týdny). `release/x.y`; hotfix přes `hotfix/x.y.z`.
- **Zákaznické varianty** přes **konfiguraci**; jen výjimečně `customer/<name>` overlay repo s core jako **verzovanou závislostí**.
- **Verzování:** **Semantic Versioning**; **CHANGELOG** a release notes; mapování na **AAK SP** nebo **BTP MT SaaS**.

### CI/CD & kvalita
- Povinné **ATC** (ABAP Cloud rules) + **AUnit** s prahy pokrytí.
- **Matrix pipelines** pro podporované S/4 releasy nebo BTP regiony; **smoke testy** per konfigurace.
- **Security** (SAST/DAST/Secrets/SCA) a **licenční** kontroly brání mergím.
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

1. **Preferujte Side‑by‑Side na BTP** pro multi‑customer produkty (ABAP env nebo CAP).  
2. Když musí být in‑system, **dodejte Add‑On s rezervovaným namespace** a **vyvíjejte v ABAP Cloud** (released API).  
3. Přijměte **gCTS** pro Git‑based verzování a nasazení; použijte **Project Piper** pipelines.  
4. Vynucujte **ATC**, **AUnit** a **coverage** jako povinné brány.  
5. Koordinujte releasy & transporty pomocí **SAP Cloud ALM**.

---

## Zdroje

### SAP – ABAP Cloud, S/4HANA & rozšíření
- [ABAP Cloud – dokumentace (SAP Help)](https://help.sap.com/docs/abap-cloud)
- [ABAP RESTful Application Programming Model (RAP)](https://help.sap.com/docs/abap-cloud/abap-restful-application-programming-model)
- [S/4HANA rozšíření (Developer Extensibility – ABAP Cloud)](https://help.sap.com)

### SAP – gCTS / CTS / ALM
- [gCTS – Git-enabled Change and Transport System](https://help.sap.com)
- [CTS / CTS+ – transportní systém](https://help.sap.com)
- [SAP Cloud ALM – Change & Deployment Management](https://support.sap.com/en/alm/sap-cloud-alm.html)

### SAP – CI/CD & kvalita kódu
- [Project “Piper” – oficiální stránky](https://www.project-piper.io/)
- [Project “Piper” – jenkins-library (GitHub)](https://github.com/SAP/jenkins-library)
- [ABAP Test Cockpit (ATC)](https://help.sap.com)
- [ABAP Unit – unit testy](https://help.sap.com)

### SAP – CAP & multitenancy
- [CAP – Cloud Application Programming Model (capire)](https://cap.cloud.sap/docs/)

### Komunita / nástroje
- [abapGit – projekt a dokumentace](https://github.com/abapGit/abapGit)

### GitHub – platforma & governance
- [GitHub Actions – dokumentace](https://docs.github.com/actions)
- [GitHub CodeQL / Advanced Security](https://docs.github.com/code-security/codeql)
- [Diagramy v Markdownu (Mermaid) na GitHubu](https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Wiki na GitHubu (About Wikis)](https://docs.github.com/communities/documenting-your-project-with-wikis/about-wikis)
- [Wiki na GitHubu (Adding or editing pages)](https://docs.github.com/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)

### GitLab – platforma & bezpečnost
- [GitLab CI/CD – přehled](https://docs.gitlab.com/ee/ci/)
- [Aplikační bezpečnost (SAST/DAST/Dependency/Secrets)](https://docs.gitlab.com/ee/user/application_security/)
- [Package Registry](https://docs.gitlab.com/ee/user/packages/package_registry/)

### Publikace dokumentace
- [MkDocs Material – dokumentace](https://squidfunk.github.io/mkdocs-material/)
- [Mermaid pro MkDocs (plugin)](https://github.com/fralau/mkdocs-mermaid2)

---

> **Licence:** MIT (nebo přizpůsobte vlastní firemní licenci pro dokumentaci).
