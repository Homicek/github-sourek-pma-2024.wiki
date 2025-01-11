AddHabitActivity je třída v aplikaci Habit Tracker, která slouží jako obrazovka pro přidání nového návyku nebo úpravu existujícího návyku. Tato aktivita umožňuje uživateli zadat informace o návyku (název, kategorie, priorita, datum a čas) a uložit je do databáze.

## Deklarace proměnných
```
private lateinit var database: HabitDatabase
    private var selectedDate: String? = null // Volitelné datum
    private var selectedTime: String? = null // Volitelný čas
```


## Inicializace uživatelského prostředí
```
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_add_habit)
```
Díky `setContetnView()` propojíme tento kontext s activity_add_habit.xml


## Inicializace databáze
```
        // Inicializace databáze
        database = HabitDatabase.getDatabase(this)
```


## Deklarace proměnných a získání hodnot
```
        // UI komponenty
        val etHabitName = findViewById<EditText>(R.id.et_habit_name)
        val spHabitCategory = findViewById<Spinner>(R.id.sp_habit_category)
        val spHabitPriority = findViewById<Spinner>(R.id.sp_habit_priority)
        val btnSetDate = findViewById<Button>(R.id.btn_set_date)
        val tvSelectedDate = findViewById<TextView>(R.id.tv_selected_date)
        val btnSetTime = findViewById<Button>(R.id.btn_set_time)
        val tvSelectedTime = findViewById<TextView>(R.id.tv_selected_time)
        val btnSaveHabit = findViewById<Button>(R.id.btn_save_habit)
```
Tato část kódu zajišťuje deklaraci potřebných proměnných a získání hodnot zadaných uživatelem na základě id komponent z activity_add_habit.xml.


## Input datumu
```
        // Nastavení data
        btnSetDate.setOnClickListener {
            val calendar = Calendar.getInstance()
            DatePickerDialog(this, { _, year, month, dayOfMonth ->
                selectedDate = String.format("%04d-%02d-%02d", year, month + 1, dayOfMonth)
                tvSelectedDate.text = "Selected date: $selectedDate"
            }, calendar.get(Calendar.YEAR), calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH)).show()
        }
```
`btnSetDate.setOnClickListener` nastavuje posluchač na tlačítko, který hlídá, zda na něj uživatel kliknul a udává co se v tomto případě má stát. 

`val calendar = Calendar.getInstance()` inicalizuje objekt Calendar se současným datem.

`DatePickerDialog(this, { _, year, month, dayOfMonth ->
                selectedDate = String.format("%04d-%02d-%02d", year, month + 1, dayOfMonth)
                tvSelectedDate.text = "Selected date: $selectedDate"}`
* `DatePickerDialog()` otevře dialogové okno, které uživateli umožní vybrat datum
* `this` udává kontext aktivity, která dialog zobrazuje
* `{ _, year, month, dayOfMonth ->` je LAMBDA funkce, která se spustí po výběru data:
* nastavení hodnoty `selectedDate` na formátovanou hodnotu pomocí `String.Format`, kde `"%04d%` stojí pro čtyřmístné číslo doplněné nulami, pokud má méně než čtyři cifry.. month + 1 protože v DatePickerDialog je měsíc indexovaný od nuly. 

* `calendar.get(Calendar.YEAR)` , calendar.get(Calendar.MONTH), calendar.get(Calendar.DAY_OF_MONTH)).show()`




```
        // Nastavení času
        btnSetTime.setOnClickListener {
            val calendar = Calendar.getInstance()
            TimePickerDialog(this, { _, hour, minute ->
                selectedTime = String.format("%02d:%02d", hour, minute)
                tvSelectedTime.text = "Selected time: $selectedTime"
            }, calendar.get(Calendar.HOUR_OF_DAY), calendar.get(Calendar.MINUTE), true).show()
        }
```
```
        // Uložení návyku
        btnSaveHabit.setOnClickListener {
            val name = etHabitName.text.toString()
            val category = spHabitCategory.selectedItem.toString()
            val priority = spHabitPriority.selectedItem.toString()
```
```
            // Validace názvu návyku
            if (name.isNotEmpty()) {
                // Kombinace data a času (pokud jsou nastaveny)
                val dateTime = when {
                    selectedDate != null && selectedTime != null -> "$selectedDate $selectedTime"
                    selectedDate != null -> selectedDate
                    else -> null
                }

                val habit = Habit(
                    name = name,
                    category = category,
                    priority = priority,
                    dateTime = dateTime,
                    isCompleted = false
                )

                CoroutineScope(Dispatchers.IO).launch {
                    database.habitDao().insertHabit(habit)
                    withContext(Dispatchers.Main) {
                        Toast.makeText(this@AddHabitActivity, "Habit saved!", Toast.LENGTH_SHORT).show()
                        finish()
                    }
                }
            } else {
                Toast.makeText(this, "Please enter a habit name", Toast.LENGTH_SHORT).show()
            }
        }
    }
```