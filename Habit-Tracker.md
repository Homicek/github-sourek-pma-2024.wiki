# Úvod

Aplikace Habit Tracker byla vyvinuta pro správu každodenních návyků. Umožňuje uživatelům plánovat, sledovat a organizovat jejich návyky, přičemž podporuje funkce jako přidávání, úpravy, odstraňování, filtrování a export do kalendáře. Tato stránka dokumentuje jednotlivé komponenty aplikace a popisuje jejich hlavní funkce a rozhodnutí, která byla při vývoji učiněna.

***

## Hlavní funkce aplikace

### 1. Zobrazení návyků

**Funkce**:

Zobrazení všech návyků v seznamu pomocí RecyclerView.
Možnost filtrování podle kategorií (Home, Work, Other) a stavu (všechny/neukončené).

**Implementace:**

MainActivity obsahuje Spinner pro filtrování a načítání návyků z databáze přes DAO metody.

### 2. Přidání nového návyku

**Funkce:**

Formulář umožňuje zadat název, kategorii, prioritu a volitelně datum a čas.
Návyky jsou ukládány do databáze přes HabitDao.

**Implementace:**

AddHabitActivity zajišťuje sběr dat a volání metody insertHabit().

### 3. Úprava existujícího návyku

**Funkce:**

Kliknutím na návyk v seznamu lze upravit jeho detaily.

**Implementace:**

ID návyku je předáno do AddHabitActivity pomocí Intent, kde jsou data načtena a upravena přes updateHabit().

### 4. Odstranění návyku

**Funkce:**

U každého návyku v seznamu je tlačítko pro odstranění.

**Implementace:**

Kliknutím na tlačítko se volá metoda deleteHabit() v HabitDao.

### 5. Označení návyku jako dokončeného

**Funkce:**

Zaškrtávací tlačítko umožňuje označit návyk jako dokončený.

**Implementace:**

Stav isCompleted je aktualizován v databázi přes updateHabit().

### 6. Export do kalendáře

**Funkce:**

Export návyků s nastaveným datem a časem do .ics formátu.

**Implementace:**

Data jsou načtena z databáze, zpracována do formátu .ics a nabídnuta k sdílení přes FileProvider.

***
## Závěr

Aplikace Habit Tracker poskytuje uživatelům jednoduché a efektivní prostředí pro správu jejich návyků. Tato stránka dokumentuje klíčové komponenty a rozhodnutí, která vedla k vytvoření aplikace. Pokud byste chtěli navrhnout další vylepšení, napište je do sekce "Nápady na rozšíření".