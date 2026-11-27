---
name: biglaci-core-changes
description: Vlastné úpravy jadra iDempiere vo forku biglaci (vetva biglaci) – kedy patria do jadra a kedy do pluginu, povinné značenie blokov // BIGLACI > … // BIGLACI < a // MZI > … // MZI <, commit správy a rebase na upstream. Použi vždy, keď meníš alebo prenášaš kód v jadre (org.adempiere.*, org.idempiere.*) v tomto repozitári, aj pri prenose úprav z iD12.
---

# Úpravy jadra vo forku biglaci

Repozitár `~/Sources/idempiere14`: `master` = čistá kópia upstream `idempiere/idempiere`. Všetky vlastné úpravy jadra sú **iba na vetve `biglaci`**, ktorá sa rebasuje na `master`.

## Jadro alebo plugin

1. Najprv skús plugin v `~/Sources/plugins14` (napr. `sk.bigware.ui` pre UI: CSS a JS cez `metainfo/zk/lang-addon.xml`, Java pluginy cez OSGi služby a factory).
2. Do jadra ide len to, čo sa v plugine spoľahlivo spraviť nedá (napr. stav komponentu, ktorý server nastavuje a klient ho nevie zmeniť).
3. Úpravu jadra drž čo najmenšiu: pár riadkov v existujúcich metódach, žiadne preformátovanie, žiadne presuny kódu. Každý zmenený riadok je potenciálny konflikt pri rebase.

## Povinné značenie

Každá úprava jadra je **blok so začiatkom aj koncom**, aj keď ide o jeden riadok:

```java
// BIGLACI > čo a prečo (was: pôvodný upstream kód, ak sa niečo nahrádza)
...upravený kód...
// BIGLACI <
```

- Text za `>` je krátky popis po anglicky. Ak sa upstream kód nahrádza alebo odstraňuje, uveď ho v `(was: …)`, aby sa dal pri rebase porovnať a v prípade potreby vrátiť.
- Bloky nevnáraj. Jedna logická úprava môže mať viac blokov v rôznych miestach súboru; všetky majú rovnaký popis.
- V súboroch, ktoré nie sú Java, použi komentár daného jazyka s rovnakými značkami: `<!-- BIGLACI > … -->` / `<!-- BIGLACI < -->` (XML, ZUL), `/* BIGLACI > … */` (CSS, JS), `-- BIGLACI >` (SQL).

### Úpravy od Miša (MZI)

Úpravy, ktorých autorom je Mišo (MZI, ZITEC), sa prenášajú z iD12 ako **samostatné bloky so značkou MZI**:

```java
// MZI > čo a prečo (was: …)
...
// MZI <
```

- Značku MZI nemeň na BIGLACI ani pri prenose do novej verzie, aby bolo vidno pôvod.
- Ak Mišovu úpravu meníme my, pôvodný blok ostane `MZI` a naša zmena v ňom alebo vedľa neho je samostatný blok `BIGLACI`.
- Zoznam úprav z iD12 (čo je MZI, čo LACI): `~/Sources/idempiere/_analyza_upravy/01_zoznam_MZI_LACI.md`. Zdrojový repozitár iD12 (`~/Sources/idempiere`) je len na čítanie.

### Kontrola

Pred commitom over, že každá značka `>` má svoju `<`:

```bash
git diff master...biglaci -U0 | grep -E '^\+.*(BIGLACI|MZI) [<>]'
```

## Commit

- Pracuj priamo na vetve `biglaci` (nie na `master`).
- Správa: `BIGLACI <oblasť>: <čo>` pre naše úpravy, `MZI <oblasť>: <čo>` pre prenesené Mišove úpravy. Telo vysvetlí prečo a čo by sa stalo bez úpravy.
- Jeden commit = jedna logická úprava, aby sa dala pri rebase ľahko vyriešiť alebo vyhodiť.
- Do upstreamu sa tieto úpravy neposielajú (žiadne Jira tickety ani PR, pokiaľ to vývojár výslovne nechce).

## Rebase na upstream

```bash
git checkout master && git pull upstream master
git checkout biglaci && git rebase master
```

Pri konflikte hľadaj bloky `BIGLACI` / `MZI`: popis a `(was: …)` hovoria, čo sa menilo. Ak upstream medzičasom spravil to isté, blok odstráň.
