# Entita Habit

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