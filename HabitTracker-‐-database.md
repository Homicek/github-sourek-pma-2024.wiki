# Entita Habit.kt

Entita představuje tabulku v databázi, která uchovává informace o návycích.

```
@Entity(tableName = "habits")
data class Habit(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0, //jedinečný identifikátor každého návyku
    val name: String, //název návyku
    val category: String, //kategorie návyku
    val priority: String, //priorita návyku
    val dateTime: String?, //datum a čas spojený s návykem, volitelný
    val isCompleted: Boolean = false //indikace, zda je návyk dokončen
)
```

## HabitDao.kt

```
@Dao
interface HabitDao {

    @Insert //vloží nový návyk do databáze
    suspend fun insertHabit(habit: Habit)

    @Update //aktualizuje existující návyk
    suspend fun updateHabit(habit: Habit)

    @Delete //odstraní návyk z databáze
    suspend fun deleteHabit(habit: Habit)

    @Query("SELECT * FROM habits") //načte všechny návyky z db
    fun getAllHabits(): LiveData<List<Habit>>

    @Query("SELECT * FROM habits WHERE isCompleted = 0") //načte nedokončené návyky
    fun getIncompleteHabits(): LiveData<List<Habit>>

    @Query("SELECT * FROM habits WHERE category = :category") //načte návyky dle kategorie
    fun getHabitsByCategory(category: String): LiveData<List<Habit>>

    @Query("SELECT * FROM habits WHERE id = :id") //načte návyky dle ID
    suspend fun getHabitById(id: Int): Habit?
}
```

***

# HabitDatabase.kt
Tato třída je hlavním vstupním bodem databázové logiky. Vytváří databázi a poskytuje přístup k DAO.
```
@Database(entities = [Habit::class], version = 1, exportSchema = false)
abstract class HabitDatabase : RoomDatabase() {

    abstract fun habitDao(): HabitDao //Poskytuje instanci DAO pro přístup k databázi

    companion object {
        @Volatile
        private var INSTANCE: HabitDatabase? = null

        fun getDatabase(context: Context): HabitDatabase { //Singleton metoda pro inicializaci databáze
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    HabitDatabase::class.java,
                    "habit_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

***
# Životní cyklus databáze

1. Inicializace databáze:

Volání`HabitDatabase.getDatabase(context)` inicializuje instanci databáze


2. Přístup k DAO:

Použití `habitDao()` pro volání metod definovaných v DAO.


3. Manipulace s daty: 

CRUD operace (Create, Read, Update, Delete) jsou prováděny přes DAO metody.
