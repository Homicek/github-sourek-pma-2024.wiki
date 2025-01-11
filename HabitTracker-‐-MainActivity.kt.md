# Proces vytvoření návyku

## Inicializace uživatelského prostředí a databáze
```
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Inicializace databáze
        database = HabitDatabase.getDatabase(this)
```
Parametr R.layout.activity_main: Odkazuje na soubor XML (v tomto případě activity_main.xml) definující uživatelské rozhraní aktivity.


## Seznam návyků na hlavní stránce
```
        // Inicializace RecyclerView
        val recyclerView = findViewById<RecyclerView>(R.id.recyclerView)
```
Tento kód se používá k inicializaci RecyclerView, což je komponenta Androidu určená pro efektivní zobrazení seznamů nebo velkého množství dat. 

Metoda slouží k nalezení UI prvku podle jeho ID definovaného v XML layoutu.


## HabitAdapter
```
        habitAdapter = HabitAdapter(
            onCompletedChange = { habit, isCompleted ->
                CoroutineScope(Dispatchers.IO).launch {
                    database.habitDao().updateHabit(habit.copy(isCompleted = isCompleted))
                }
            },

            onDeleteClick = { habit ->
                CoroutineScope(Dispatchers.IO).launch {
                    database.habitDao().deleteHabit(habit)
                    withContext(Dispatchers.Main) {
                        Toast.makeText(this@MainActivity, "Habit deleted", Toast.LENGTH_SHORT).show()
                    }
                }
            }
        )
        recyclerView.adapter = habitAdapter
        recyclerView.layoutManager = LinearLayoutManager(this)
```
Tento kód nastavuje HabitAdapter pro RecyclerView a definuje jeho chování při interakcích uživatele s jednotlivými položkami v seznamu. 

Vytváří instanci adaptéru `HabitAdapter` a předává mu dvě funkce `(onCompletedChange a onDeleteClick)`, které určují, jak aplikace reaguje na interakce s návyky.

### onCompletedChange
Zajišťuje aktualizaci stavu dokončení (isCompleted) konkrétního návyku.
1. Když uživatel změní stav zaškrtávacího políčka (např. označí návyk jako dokončený), funkce se spustí.
2. Pomocí CoroutineScope na vláknech IO (vstup/výstup) se volá metoda updateHabit() v DAO, která aktualizuje návyk v databázi.
3. Hodnota isCompleted je aktualizována pomocí metody copy, která vytvoří novou instanci s aktualizovanými daty.

### onDeleteClick
Odstraňuje konkrétní návyk, když uživatel klikne na tlačítko pro odstranění.
1. Když uživatel klikne na tlačítko pro odstranění, funkce se spustí.
2. Pomocí CoroutineScope na IO vlákně se volá metoda deleteHabit() v DAO, která odstraní návyk z databáze.
3. Po úspěšném odstranění se na hlavním vlákně zobrazí zpráva (Toast) potvrzující odstranění:

`recyclerView.adapter = habitAdapter` přiřazuje instanci HabitAdapter k RecyclerView.
`recyclerView.layoutManager = LinearLayoutManager(this)` určuje, že položky aktuální aktivity budou uspořádány lineárně. 


## Spinner pro filtrování mezi návyky na hlavní stránce
```
        // Inicializace Spinneru pro filtrování
        val spFilter = findViewById<Spinner>(R.id.sp_filter)
        spFilter.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
            override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long) {
                when (position) {
                    0 -> loadAllHabits() // "All Habits"
                    1 -> loadIncompleteHabits() // "Incomplete Habits"
                    2 -> loadHabitsByCategory("Home") // "Home"
                    3 -> loadHabitsByCategory("Work") // "Work"
                    4 -> loadHabitsByCategory("Other") // "Other"
                }
            }

            override fun onNothingSelected(parent: AdapterView<*>?) {
                // Pokud není nic vybráno, nemusíte dělat nic
            }
        }
```
Tento kód nastavuje Spinner (komponentu pro výběr z možností) pro filtrování seznamu návyků. Umožňuje uživateli vybrat konkrétní kategorii nebo stav návyků, které se mají zobrazit.

`val spFilter = findViewById<Spinner>(R.id.sp_filter)` vyhledává v layoutu komponentu s ID sp_filter a přiřadí jí do proměnné spFilter. To umožní uživateli vybírat z předdefinovaných možností v rozevíracím seznamu.

`spFilter.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {}` reaguje na změnu ve spinneru (aktivuje se vybráním jiné kategorie)

`override fun onItemSelected(parent: AdapterView<*>?, view: View?, position: Int, id: Long)` spouští různé metody pro filtrování návyků na základně vybrané možnosti:
* `parent` poskytuje přístup k AdapterView (spinner)
* `view` pohled aktuálně vybrané poližky
* `position` index vybrané položky
* `id` ID vybrané položky (stejné s indexem)


## Tlačítko pro přidání nového návyku
```
        val btnAddHabit = findViewById<Button>(R.id.btn_open_add_habit)
        btnAddHabit.setOnClickListener {
            val intent = Intent(this, AddHabitActivity::class.java)
            startActivity(intent)
        }

```
` val btnAddHabit = findViewById<Button>(R.id.btn_open_add_habit)` vyhledá v layoutu tlačítko s id `btn_open_add_habit` a `.setOnClickListener` nastaví na tlačítko posluchač, aby zachytil kliknutí na tlačítko. 

`val intent = Intent(this, AddHabitActivity::class.java)` nastaví kontext, ve kterém se akce spustí - přepne se do `AddHabitActivity.ktl`. `startActivity` tento kontext následně spustí. 


## Export do .ics
```

        // Tlačítko pro export do .ics
        val btnExport = findViewById<Button>(R.id.btn_export)
        btnExport.setOnClickListener {
            CoroutineScope(Dispatchers.IO).launch {
                val habits = database.habitDao().getAllHabitsList()
                withContext(Dispatchers.Main) {
                    if (habits.isEmpty()) {
                        Toast.makeText(this@MainActivity, "No habits to export", Toast.LENGTH_SHORT).show()
                    } else {
                        exportToICS(habits)
                    }
                }
            }
        }

        // Načtení všech habitů při spuštění
        loadAllHabits()
    }
```
Na tlačítku je opět nastavený posluchač, po kliknutí na tlačítko se stane:
1. `CoroutineScope(Dispatchers.IO).launch` spustí asynchronní úlohu na I/O vlákně pro práci s DB
2. `val habits = database.habitDao().getAllHabitsList()` načte do proměnné `habits` všechny návyky z databáze ve formě <Listu>
3. `withContext(Dispatchers.Main)` přepne zpět na hlavní vlákno, aby bylo možné provádět akce související s UI
4. PODMÍNKA: v pokud se vrátí prázný list, ukáže se upozornění pomocí `Toast.makeText`
5. PODMÍNKA: pokud list obsahuje údaje, tak se spustí metoda `exportToICS(habits)`, kde parametr `habits` obsahuje list návyků
***
 

## Definování metod

```
// Načtení všech habitů
    private fun loadAllHabits() {
        database.habitDao().getAllHabits().observe(this, Observer { habits ->
            habitAdapter.setHabits(habits)
        })
    }
```
Volá metodu `getAllHabits()` z `HabitDao()` a vrací návyky jako <LiveData>, což zajišťuje, že aplikace automaticky aktualizuje zobrazení, pokud se data v databázi změní. 



```
    // Načtení neukončených habitů
    private fun loadIncompleteHabits() {
        database.habitDao().getIncompleteHabits().observe(this, Observer { habits ->
            habitAdapter.setHabits(habits)
        })
    }
```
```
    // Načtení habitů podle kategorie
    private fun loadHabitsByCategory(category: String) {
        database.habitDao().getHabitsByCategory(category).observe(this, Observer { habits ->
            habitAdapter.setHabits(habits)
        })
    }
```
```
    // Export do .ics
    private fun exportToICS(habits: List<Habit>) {
        val habitsWithDateTime = habits.filter { it.dateTime != null && it.dateTime.isNotEmpty() }
        if (habitsWithDateTime.isEmpty()) {
            Toast.makeText(this, "No valid habits to export", Toast.LENGTH_SHORT).show()
            return
        }

        try {
            val fileName = "habits_export.ics"
            val file = File(getExternalFilesDir(null), fileName)
            val writer = FileWriter(file)

            // Hlavička .ics souboru
            writer.write("BEGIN:VCALENDAR\n")
            writer.write("VERSION:2.0\n")
            writer.write("CALSCALE:GREGORIAN\n")

            val formatter = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())
            val icsFormatter = SimpleDateFormat("yyyyMMdd'T'HHmmss'Z'", Locale.getDefault())

            // Zápis jednotlivých událostí
            habitsWithDateTime.forEach { habit ->
                try {
                    val startDate = formatter.parse(habit.dateTime!!)
                    val startDateFormatted = icsFormatter.format(startDate!!)
                    val endDateFormatted = icsFormatter.format(Date(startDate.time + 3600000)) // Přidá 1 hodinu

                    writer.write("BEGIN:VEVENT\n")
                    writer.write("SUMMARY:${habit.name}\n")
                    writer.write("DTSTART:$startDateFormatted\n")
                    writer.write("DTEND:$endDateFormatted\n")
                    writer.write("DESCRIPTION:Category: ${habit.category}, Priority: ${habit.priority}\n")
                    writer.write("END:VEVENT\n")
                } catch (e: Exception) {
                    e.printStackTrace()
                    Log.e("ExportDebug", "Failed to process habit: ${habit.name}, Error: ${e.message}")
                }
            }

            // Ukončení souboru
            writer.write("END:VCALENDAR\n")
            writer.close()

            // Sdílení souboru
            shareICSFile(file)
        } catch (e: Exception) {
            e.printStackTrace()
            Toast.makeText(this, "Export failed: ${e.message}", Toast.LENGTH_SHORT).show()
        }
    }
```
```
    // Sdílení .ics souboru
    private fun shareICSFile(file: File) {
        val uri = androidx.core.content.FileProvider.getUriForFile(this, "$packageName.fileprovider", file)
        val intent = Intent(Intent.ACTION_SEND).apply {
            type = "text/calendar"
            putExtra(Intent.EXTRA_STREAM, uri)
        }
        startActivity(Intent.createChooser(intent, "Share Calendar File"))
    }
}

```