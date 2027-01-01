# 🏛️ Kristiansand Kommune — Microsoft Teams & Power BI RLS Rapportdistribusjonsmatrise
## Master Governance & Architectural Guide: Budsjettnivåhierarki, Sikkerhet og Teams-distribusjon

> **Dokumenteier:** Frank Ellingsen (Senior Financial Controller, Project Controller & BI Specialist)  
> **Organisasjon:** Kristiansand Kommune — Økonomi og Virksomhetsstyring  
> **Gjelder løsning:** Power BI Semantic Model (`pbi_reporting_project.SemanticModel`), FAST Excel-modeller og Microsoft Teams  
> **Dato:** 17. oktober 2026 | Versjon: 2.0 (Full RLS & Teams Integration)  
> **Revisjonsstatus:** Stage-Gate Port 4 (PII-sikring) & Port 9 (Kryptografisk godkjenning)

---

## 1. Strategisk Formål & Arkitektur

Denne spesifikasjonen definerer den formelle arkitekturen for **Row-Level Security (RLS)** og automatisert rapportdistribusjon i **Microsoft Teams** for Kristiansand kommune (årsbudsjett 7,24 milliarder NOK, 6 virksomhetsområder og 81 rapporteringsenheter).

### 🎯 Hovedmål
1. **Full innsyn for Senior Controller (Frank Ellingsen):**
   * Frank Ellingsen har universell administrator- og controllertilgang (`Controller_Admin` / full bypass) for å kunne demonstrere, analysere, stressteste og kvalitetssikre samtlige sektorer, enheter, konti og prosjekter i én helhetlig showcase.
2. **Rollebasert tilgangskontroll (RLS) iht. Budsjettnivåhierarkiet:**
   * **Nivå 0 (Controller & Toppledelse):** Fullt konserninnsyn (Bystyret, Formannskapet, Kommunedirektør).
   * **Nivå 1 (Kommunalsjefer):** Filtrert tilgang til samtlige enheter og ansvarssteder i eget sektorområde (Oppvekst, Helse, Byutvikling, Kultur, Org/Tek, Økonomi).
   * **Nivå 2 (Områdeledere):** Tilgang til underliggende fagseksjoner (f.eks. Grunnskole, Sykehjem, VAR).
   * **Nivå 3 (Enhetsledere / Budsjettansvarlige):** Strengt avgrenset til eget ansvarssted (f.eks. Lovisenlev Skole 2020, Kommunal Boenhet 2540).
   * **Nivå 4 (Avdelings- og seksjonsledere):** Driftsrapportering på avdelingsnivå.
3. **Microsoft Teams som Hovedkanal for Rapportdistribusjon:**
   * Sømløs integrasjon via Power BI Tabs i Microsoft Teams-kanaler med Single Sign-On (SSO) via Microsoft Entra ID.
   * Direktekobling til automatiserte månedlige EPM-varsler og 1-klikks avviksskjemaer.

```mermaid
flowchart TD
    subgraph EntraID["🔐 Microsoft Entra ID (Azure AD SSO)"]
        User["Bruker logger inn via Teams / M365"]
        UPN["USERPRINCIPALNAME() sendes til Power BI"]
    end

    subgraph RLS["🛡️ Power BI Semantic Model (TMDL RLS Engine)"]
        SecTable["Dim_Sikkerhet_RLS<br/>(41 Fiktive Budsjettansvarlige)"]
        CheckAdmin{"Er bruker Frank Ellingsen<br/>eller Toppleder?<br/>har_full_tilgang == 1"}
        CheckNiva1{"Er bruker<br/>Kommunalsjef?<br/>NIVA1"}
        CheckUnit{"Er bruker<br/>Enhetsleder?<br/>NIVA3 / NIVA4"}
        
        Bypass["TRUE()<br/>Viser ALLE 81 enheter & 6 sektorer<br/>(Frank Ellingsen Showcase)"]
        FilterSektor["Dim_Ansvar[kommunalsjefomrade] == BrukerSektor<br/>Viser alle enheter i sektoren"]
        FilterUnit["Dim_Ansvar[ansvar_kode] == BrukerAnsvar<br/>Viser kun tildelt enhet"]
    end

    subgraph DataModel["📊 Star Schema Datamodell"]
        DimAnsvar["Dim_Ansvar (44 Ansvarssteder)"]
        FactRegnskap["Fact_Regnskap (Visma ERP)"]
        FactBudsjett["Fact_Budsjett (Framsikt EPM)"]
    end

    subgraph TeamsOut["💬 Microsoft Teams Distribusjon"]
        TabDirect["Teams Kanal Fane: Power BI Månedsrapport"]
        TeamsBot["Power Automate Månedlig Varsel (M+6 virkedag)"]
    end

    User --> UPN --> CheckAdmin
    CheckAdmin -- JA --> Bypass --> DimAnsvar
    CheckAdmin -- NEI --> CheckNiva1
    CheckNiva1 -- JA --> FilterSektor --> DimAnsvar
    CheckNiva1 -- NEI --> CheckUnit --> FilterUnit --> DimAnsvar

    DimAnsvar --> FactRegnskap
    DimAnsvar --> FactBudsjett
    DimAnsvar --> TabDirect
    DimAnsvar --> TeamsBot
```

---

## 2. DAX RLS Implementasjonsstandard

### A. Dynamisk Master-Rolle (`Dynamisk_Budsjettansvarlig_RLS`)
Plassert på `Dim_Ansvar` i `powerbi/pbi_reporting_project.SemanticModel/definition/roles/Dynamisk_Budsjettansvarlig_RLS.tmdl`:

```dax
role Dynamisk_Budsjettansvarlig_RLS
    modelPermission: read

    tablePermission Dim_Ansvar = 
        VAR CurrentUser = USERPRINCIPALNAME()
        
        -- 1. Controller & Toppledelse Bypass (Frank Ellingsen ser ALT)
        VAR IsControllerAdmin = 
            CurrentUser IN { 
                "controller@example.com", 
                "admin@example.com",
                "kommunedirektor@example.com",
                "6000-dir-okonomi@example.com"
            }
            ||
            CALCULATE(
                COUNTROWS(Dim_Sikkerhet_RLS),
                Dim_Sikkerhet_RLS[bruker_upn] == CurrentUser && Dim_Sikkerhet_RLS[har_full_tilgang] == 1
            ) > 0

        -- 2. Enhetstilgang for Enhetsledere (Nivå 3 / 4)
        VAR UserUnits = 
            CALCULATETABLE(
                VALUES(Dim_Sikkerhet_RLS[ansvar_kode]),
                Dim_Sikkerhet_RLS[bruker_upn] == CurrentUser
            )

        -- 3. Sektortilgang for Kommunalsjefer (Nivå 1)
        VAR UserSectors = 
            CALCULATETABLE(
                VALUES(Dim_Sikkerhet_RLS[kommunalsjefomrade]),
                Dim_Sikkerhet_RLS[bruker_upn] == CurrentUser,
                Dim_Sikkerhet_RLS[niva] IN { "NIVA1", "NIVA1_KOMMUNALSJEF" }
            )

        RETURN
            IF(
                IsControllerAdmin,
                TRUE(), -- Frank Ellingsen ser 100 % av konsernets data
                Dim_Ansvar[ansvar_kode] IN UserUnits
                ||
                Dim_Ansvar[kommunalsjefomrade] IN UserSectors
            )
```

### B. Statiske Evalueringsroller (Power BI Desktop "View As" & Service RLS)
For testing, revisjon og showcase er modellen utstyrt med 9 dedikerte statiske roller:

| RLS Rolle Navn | Målgruppe / Eksempelbruker | DAX Uttrykk på `Dim_Ansvar` | Synlighetsomfang |
| :--- | :--- | :--- | :--- |
| **`Controller_Admin`** | **Frank Ellingsen** (Senior Controller) | `TRUE()` | **100 % Konsernomfattende (Alle 6 sektorer)** |
| **`Konsern_Okonomi`** | Kommunedirektør / Økonomidirektør | *(Ingen filter)* | **100 % Konsernomfattende** |
| **`Kommunalsjef_Oppvekst`** | Kommunalsjef Oppvekst og utdanning | `[kommunalsjefomrade] = "Oppvekst"` | Alle skoler, barnehager og PP-tjenester |
| **`Kommunalsjef_Helse`** | Kommunalsjef Helse og mestring | `[kommunalsjefomrade] = "Helse og mestring"` | Alle sykehjem, hjemmetjenester og botilbud |
| **`Kommunalsjef_Byutvikling`** | Kommunalsjef By- og stedsutvikling | `[kommunalsjefomrade] = "By- og stedsutvikling"` | VAR, byplan, byggesak, samferdsel |
| **`Kommunalsjef_Kultur`** | Kommunalsjef Kultur og innbyggerdialog | `[kommunalsjefomrade] = "Kultur og innbyggerdialog"` | Bibliotek, idrett, kulturhus, dialog |
| **`Kommunalsjef_OrgTek`** | Kommunalsjef Organisasjon og teknologi | `[kommunalsjefomrade] = "Organisasjon og teknologi"` | Digitalisering, IKT-drift, HR, felles |
| **`Enhetsleder_Skole`** | Rektor / Enhetsleder Lovisenlev Skole (Rektor) | `[ansvar_kode] = "2020"` | Kommunal Skole (Enhet 2020) |
| **`Enhetsleder_Boenhet`** | Enhetsleder Bo & Miljø (Enhetsleder) | `[ansvar_kode] = "2540"` | Kommunal Boenhet (Enhet 2540) |

---

## 3. Komplett Register: 41 Fiktive Budsjettansvarlige & Microsoft Teams Kanaler

Dette registeret er implementert som `Dim_Sikkerhet_RLS` i SQLite (`erp_data/kommune_golden_record.db`), eksportert til `erp_data/Dim_Sikkerhet_RLS.csv` og integrert i samtlige Power BI Semantic Models.

| Nivå | Ansvar ID | Navn (Fiktiv Leder) | Offisiell Stilling | E-post (`@example.com`) | Sektor | Fullmakt (NOK) | Tilordnet Controller | Microsoft Teams Team | Microsoft Teams Kanal | RLS Rolle |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **NIVA0** | `6001-CTRL-KONSERN` | **Frank Ellingsen** | Senior Financial Controller & Project Controller | `controller@example.com` | KONSERN | 1 000 000 | Økonomidirektør | Teams - Konsernledelse & Bystyret | `Controller Hub & EPM Monitor` | `Controller_Admin` *(Full)* |
| **NIVA1** | `0000-KOMMDIR` | Kommunedirektør | Kommunedirektør | `kommunedirektor@example.com` | KONSERN | 100 000 000 | Frank Ellingsen | Teams - Konsernledelse & Bystyret | `Ledergruppe & Sektorstyring` | `Controller_Admin` *(Full)* |
| **NIVA1** | `6000-DIR-OKONOMI` | Økonomidirektør | Økonomidirektør | `6000-dir-okonomi@example.com` | OKONOMI | 50 000 000 | Frank Ellingsen | Teams - Økonomistab & Finans | `Ledergruppe & Sektorstyring` | `Controller_Admin` *(Full)* |
| **NIVA1** | `4000-SJEF-OPPV` | Kommunalsjef Oppvekst og utdanning | Kommunalsjef Oppvekst og utdanning | `4000-sjef-oppv@example.com` | OPPVEKST | 25 000 000 | Sektorcontroller Oppvekst og utdanning | Teams - Oppvekst og Utdanning | `Ledergruppe & Sektorstyring` | `Kommunalsjef_Oppvekst` |
| **NIVA1** | `5000-SJEF-HELSE` | Kommunalsjef Helse og mestring | Kommunalsjef Helse og mestring | `5000-sjef-helse@example.com` | HELSE | 25 000 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Ledergruppe & Sektorstyring` | `Kommunalsjef_Helse` |
| **NIVA1** | `3000-SJEF-BYUTV` | Kommunalsjef By- og stedsutvikling | Kommunalsjef By- og stedsutvikling | `3000-sjef-byutv@example.com` | BYUTVIKLING | 20 000 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `Ledergruppe & Sektorstyring` | `Kommunalsjef_Byutvikling` |
| **NIVA1** | `2000-SJEF-KULTUR` | Kommunalsjef Kultur og innbyggerdialog | Kommunalsjef Kultur og innbyggerdialog | `2000-sjef-kultur@example.com` | KULTUR | 15 000 000 | Sektorcontroller Kultur | Teams - Kultur og Dialog | `Ledergruppe & Sektorstyring` | `Kommunalsjef_Kultur` |
| **NIVA1** | `1000-SJEF-ORGTEK` | Kommunalsjef Organisasjon og teknologi | Kommunalsjef Organisasjon og teknologi | `1000-sjef-orgtek@example.com` | ORG_TEK | 15 000 000 | Sektorcontroller Kultur | Teams - Organisasjon og Teknologi | `Ledergruppe & Sektorstyring` | `Kommunalsjef_OrgTek` |
| **NIVA2** | `4100-OMR-SKOLE` | Skolesjef Grunnskole | Skolesjef Grunnskole | `4100-omr-skole@example.com` | OPPVEKST | 10 000 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Skole- og Barnehageledelse` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `4200-OMR-BHG` | Barnehagesjef | Barnehagesjef | `4200-omr-bhg@example.com` | OPPVEKST | 8 000 000 | Sektorcontroller Oppvekst og utdanning | Teams - Oppvekst og Utdanning | `Skole- og Barnehageledelse` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `5100-OMR-SYKEHJEM` | Områdeleder Institusjon & Døgnpleie | Områdeleder Institusjon & Døgnpleie | `5100-omr-sykehjem@example.com` | HELSE | 10 000 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Institusjons- og Omsorgsledelse` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `5200-OMR-HJEMME` | Områdeleder Hjemmetjenester | Områdeleder Hjemmebaserte Tjenester | `5200-omr-hjemme@example.com` | HELSE | 8 000 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Institusjons- og Omsorgsledelse` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `3100-DIR-VAR` | VA-sjef & Kommunalteknisk Direktør | VA-sjef & Kommunalteknisk Direktør | `3100-dir-var@example.com` | BYUTVIKLING | 10 000 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `VAR & Byplan Seksjon` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `3200-DIR-PLAN` | Områdeleder Byplan & Byggesak | Områdeleder Byplan & Byggesak | `3200-dir-plan@example.com` | BYUTVIKLING | 6 000 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `VAR & Byplan Seksjon` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `1100-DIR-IKT` | IKT- og Digitaliseringsdirektør | IKT- og Digitaliseringsdirektør | `1100-dir-ikt@example.com` | ORG_TEK | 8 000 000 | Sektorcontroller Kultur | Teams - Organisasjon og Teknologi | `Digitalisering & Fellestjenester` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA2** | `6100-DIR-REGNSKAP` | Konsernregnskapssjef | Konsernregnskapssjef | `6100-dir-regnskap@example.com` | OKONOMI | 10 000 000 | Frank Ellingsen | Teams - Økonomistab & Finans | `Områdeledelse & Fagstyring` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `2020` | **Rektor / Enhetsleder Lovisenlev Skole** | Rektor / Enhetsleder Kommunal Skole 2020 | `4100-enh-202@example.com` | OPPVEKST | 2 000 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Enhetsledere Skole` | `Enhetsleder_Skole` |
| **NIVA3** | `2540` | **Enhetsleder Bo & Miljø** | Enhetsleder Kommunal Boenhet 2540 | `5220-enh-403@example.com` | HELSE | 2 000 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Virksomhetsledere Omsorg` | `Enhetsleder_Boenhet` |
| **NIVA3** | `4100-ENH-202` | Rektor / Enhetsleder Lovisenlev Skole | Rektor / Enhetsleder Lovisenlev Skole | `4100-enh-202@example.com` | OPPVEKST | 2 000 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Enhetsledere Skole` | `Enhetsleder_Skole` |
| **NIVA3** | `4101-ENH-203` | Rektor Vågsbygd Skole | Rektor Vågsbygd Skole | `4101-enh-203@example.com` | OPPVEKST | 1 800 000 | Sektorcontroller Oppvekst og utdanning | Teams - Oppvekst og Utdanning | `Enhetsledere Skole` | `Enhetsleder_Skole` |
| **NIVA3** | `4102-ENH-204` | Rektor Grim Ungdomsskole | Rektor Grim Ungdomsskole | `4102-enh-204@example.com` | OPPVEKST | 1 800 000 | Sektorcontroller Oppvekst og utdanning | Teams - Oppvekst og Utdanning | `Enhetsledere Skole` | `Enhetsleder_Skole` |
| **NIVA3** | `4210-ENH-211` | Styrer Lund Barnehage | Styrer Lund Kommunale Barnehage | `4210-enh-211@example.com` | OPPVEKST | 1 200 000 | Sektorcontroller Oppvekst og utdanning | Teams - Oppvekst og Utdanning | `Enhetsledere Skole` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `5200-ENH-401` | Enhetsleder Strai Sykehjem | Enhetsleder Strai Sykehjem & Omsorgsboliger | `5200-enh-401@example.com` | HELSE | 2 000 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Virksomhetsledere Omsorg` | `Enhetsleder_Boenhet` |
| **NIVA3** | `5210-ENH-402` | Enhetsleder Hjemmetjeneste Vågsbygd | Enhetsleder Hjemmetjeneste Vågsbygd | `5210-enh-402@example.com` | HELSE | 1 500 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Virksomhetsledere Omsorg` | `Enhetsleder_Boenhet` |
| **NIVA3** | `5220-ENH-403` | Enhetsleder Bo & Miljø | Enhetsleder Sørlandsparken Bo- og Miljø | `5220-enh-403@example.com` | HELSE | 1 800 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Virksomhetsledere Omsorg` | `Enhetsleder_Boenhet` |
| **NIVA3** | `5230-ENH-404` | Enhetsleder Presteheia Omsorgssenter | Enhetsleder Presteheia Omsorgssenter | `5230-enh-404@example.com` | HELSE | 1 500 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Virksomhetsledere Omsorg` | `Enhetsleder_Boenhet` |
| **NIVA3** | `3300-ENH-301` | Enhetsleder Byggesak & Tilsyn | Enhetsleder Byggesak & Tilsyn | `3300-enh-301@example.com` | BYUTVIKLING | 1 500 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `Enhetsledere Teknisk` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `3100-ENH-302` | Morten Fossum | Enhetsleder Vann, Avløp og Renovasjon | `morten.fossum@example.com` | BYUTVIKLING | 2 500 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `Enhetsledere Teknisk` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `2200-ENH-101` | Nina Stenbro | Biblioteksjef Kristiansand Folkebibliotek | `nina.stenbro@example.com` | KULTUR | 1 200 000 | Sektorcontroller Kultur | Teams - Kultur og Dialog | `Enhetsledere Kultur & Bibliotek` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `1110-ENH-501` | IKT Driftssjef Brukerstøtte | IKT Driftssjef | `1110-enh-501@example.com` | ORG_TEK | 1 500 000 | Sektorcontroller Kultur | Teams - Organisasjon og Teknologi | `Drift & IKT-ledere` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA3** | `6200-ENH-601` | Lars Henrik Bøe | Finans- og Gjeldsforvalter | `lars.henrik.boe@example.com` | OKONOMI | 5 000 000 | Frank Ellingsen | Teams - Økonomistab & Finans | `Enhetsledere & Driftsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `5201-SEK-DEMENS` | Anne Lise Dale | Avdelingsleder Demensavdelingen (Strai) | `anne.lise.dale@example.com` | HELSE | 300 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `5202-SEK-KORTTID`| Hildegunn Moen | Avdelingsleder Somatikk & Korttid | `hildegunn.moen@example.com` | HELSE | 300 000 | Sektorcontroller Helse og mestring | Teams - Helse og Mestring | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `4103-SEK-SFO` | Kjetil Olsen | Avdelingsleder SFO Lovisenlev | `kjetil.olsen@example.com` | OPPVEKST | 250 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `4104-SEK-INSP` | Inspektør 1.–4. trinn | Inspektør 1.–4. trinn | `inspektor@example.com` | OPPVEKST | 200 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `3101-SEK-AVLOP` | Seksjonsleder Avløp | Seksjonsleder Lund Renseanlegg | `seksjonsleder.avlop@example.com` | BYUTVIKLING | 350 000 | Sektorcontroller Byutvikling | Teams - By- og Stedsutvikling | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **NIVA4** | `1111-SEK-FINOPS` | Seksjonsleder FinOps | Seksjonsleder Skyløsninger & FinOps | `seksjonsleder.finops@example.com` | ORG_TEK | 300 000 | Sektorcontroller Kultur | Teams - Organisasjon og Teknologi | `Avdelingsrapportering` | `Dynamisk_Budsjettansvarlig_RLS` |
| **CTRL** | `6002-CTRL-HELSE`| Sektorcontroller Helse og mestring | Sektorcontroller Helse og Mestring | `controller.helse@example.com` | HELSE | 500 000 | Frank Ellingsen | Teams - Helse og Mestring | `Controller Hub & EPM Monitor` | `Kommunalsjef_Helse` |
| **CTRL** | `6003-CTRL-OPPV` | Sektorcontroller Oppvekst og utdanning | Sektorcontroller Oppvekst og Utdanning | `controller.oppvekst@example.com` | OPPVEKST | 500 000 | Frank Ellingsen | Teams - Oppvekst og Utdanning | `Controller Hub & EPM Monitor` | `Kommunalsjef_Oppvekst` |
| **CTRL** | `6004-CTRL-BYUTV` | Sektorcontroller Byutvikling | Sektorcontroller Byutvikling & Selvkost | `controller.byutvikling@example.com` | BYUTVIKLING | 500 000 | Frank Ellingsen | Teams - By- og Stedsutvikling | `Controller Hub & EPM Monitor` | `Kommunalsjef_Byutvikling` |
| **CTRL** | `6005-CTRL-KULTUR` | Sektorcontroller Kultur | Sektorcontroller Kultur, Dialog & Felles | `controller.kultur@example.com` | KULTUR | 500 000 | Frank Ellingsen | Teams - Kultur og Dialog | `Controller Hub & EPM Monitor` | `Kommunalsjef_Kultur` |

---

## 4. Microsoft Teams Integrasjon & Distribusjonsmetoder

### Metode 1: Direkte Faneintegrasjon i Teams-kanaler (Anbefalt standard)
Hver enhetsleder og kommunalsjef har Power BI-rapporten lagt til som en dedikert fane i sin respektive Teams-kanal:
1. I Microsoft Teams-kanalen (f.eks. `Teams - Oppvekst og Utdanning` ➜ `Enhetsledere Skole`):
   * Klikk **+** (Legg til en fane) ➜ Velg **Power BI**.
   * Velg rapporten `Kristiansand Kommune — AI Project Controller Hub` (`pbi_reporting_project`).
   * Huk av for *«Legg ut i kanalen om denne fanen»*.
2. **Automatisk SSO & RLS:**
   * Teams sender automatisk den innloggede brukerens UPN (f.eks. `4100-enh-202@example.com`) via Microsoft Entra ID.
   * Power BI Service evaluerer `USERPRINCIPALNAME()`.
   * Enhetslederen ser umiddelbart kun sin egen skole (Enhet 2020), mens Frank Ellingsen ser alle 81 enheter dersom han åpner fanen!

### Metode 2: Power BI Personal App i Teams (Venstremeny)
1. Fest Power BI-appen i Microsoft Teams venstremeny.
2. Under fanen *«Organisasjonsapper»*, åpne **Kristiansand Økonomiportalen**.
3. Rapporten åpnes i fullskjermvisning med rollestatus i toppen:
   * Måling `[RLS Aktiv Sikkerhetskontekst]`: Viser hvem som er innlogget og hvilket nivå de har tilgang til.
   * Måling `[Teams Distribusjonskanal Visning]`: Viser hvilken Teams-kanal som er tilknyttet enheten.

### Metode 3: Automatisert Månedsdistribusjon via Power Automate Flow (M+6 virkedag)
På M+6 virkedag kl. 08:00 (etter at månedsregnskapet er avstemt) trigges en automatisert Power Automate-flyt:
1. Henter ut listen fra `Dim_Sikkerhet_RLS.csv` via Graph API.
2. For hver budsjettansvarlig:
   * Eksporterer en personifisert PDF/PPTX av rapporten via Power BI Export API med brukerens UPN satt som identitet (*EffectiveIdentity*).
   * Poster et **Adaptive Card** i den tilhørende Teams-kanalen:
     > **📢 Månedsrapport M9 er klar for Enhet 2020 (Lovisenlev Skole)**  
     > **Regnskap YTD:** 18,4 MNOK | **Budsjett:** 18,9 MNOK | **Avvik:** +500 kNOK (🟢 Mindreforbruk)  
     > [👉 Åpne interaktiv rapport i Teams-fanen](https://app.powerbi.com/groups/me/reports/pbi_reporting_project?filter=Dim_Ansvar/ansvar_kode%20eq%20'2020')  
     > [📝 Fyll ut elektronisk avviksnotat (Frist: M+8 virkedag)](templates/MAL_AVVIKSNOTAT_OG_TILTAKSPLAN_ENHETSLEDER.docx)

---

## 5. Controller Showcase Manual (Frank Ellingsen)

For demonstrasjon overfor Kommunedirektøren, Bystyret eller eksterne interessenter:

### Steg 1: Fullt Konserninnsyn (Master View)
1. Åpne `powerbi/pbi_reporting_project.pbip` i **Power BI Desktop**.
2. Standardvisningen viser **alle virksomhetsområder**, samlet budsjettramme (7,24 mrd. kr) og samlet avvik.
3. Frank Ellingsen er innlogget med `controller@example.com` og har 100 % uhindret tilgang til alle rapportark:
   * *Økonomisk Status (Storytelling & RAG)*
   * *Oppvekst | Grunnskole*
   * *Helse & Mestring*
   * *Lønn & Vikarmonitor*
   * *Prognose & Scenario (Monte Carlo)*
   * *Investering & Capex (EVM)*
   * *Revisjon & Audit Trail (Stage-Gate Port 9)*

### Steg 2: Demonstrere RLS for Enhetsleder (Vis som rolle)
1. I Power BI Desktop, klikk fanen **Modellering (Modeling)** i båndet.
2. Klikk knappen **Vis som (View as)**.
3. Huk av for rollen **`Enhetsleder_Skole`** (eller velg `Annen bruker` og skriv `4100-enh-202@example.com`).
4. **Resultat:**
   * Rapportene filtreres øyeblikkelig til kun Enhet 2020.
   * Kortene for årsramme, regnskap og avvik viser nøyaktig rektors tall.
   * Lønns- og vikarmonitoren viser kun skolens lærervikarer.
   * Helse-, VAR- og konsernpostene er fullstendig skjermet.

### Steg 3: Demonstrere RLS for Kommunalsjef Helse
1. Klikk **Vis som (View as)** ➜ Huk av for **`Kommunalsjef_Helse`** (eller skriv `5000-sjef-helse@example.com`).
2. **Resultat:**
   * Rapporten viser samtlige 14 helseenheter (sykehjem, omsorgsboliger, hjemmetjeneste).
   * Lærernorm og skoleenheter forsvinner fra visningen.
   * Turnusavvik jf. HTA § 4 og ressurskrevende tjenester trer frem.

---

## 6. Verifikasjon & Kvalitetskontroll

Løsningen er verifisert mot Kristiansand kommunes testbatteri:
* **Pydantic v2 Canonical Contract Test:** 100 % passering på samtlige tabeller (`test_data_validation_canonical.py`).
* **Zero Orphan Foreign Keys:** Star Schema-integritet bekreftet mellom `Dim_Ansvar`, `Dim_Sikkerhet_RLS` og faktatabeller.
* **Edward Tufte Data-Ink Ratio:** Muted palette, ingen vertikale skillelinjer, trafikklys kun ved faktiske avvik.
