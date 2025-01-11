# Entita Habit

Entita představuje tabulku v databázi, která uchovává informace o návycích.

```
@Entity(tableName = "habits")
data class Habit(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val name: String,
    val category: String,
    val priority: String,
    val dateTime: String?,
    val isCompleted: Boolean = false
)
```