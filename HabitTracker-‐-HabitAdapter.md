HabitAdapter je třía zodpovědná za propojení datových objektů typu Habit s vizuálním zobrazením v RecyclerView. Tento adaptér spravuje zobrazení jednotlivých návyků, umožňuje jejich odstranění a označení jako dokončené.

## Deklarace 
```class HabitAdapter(
    private val onCompletedChange: (Habit, Boolean) -> Unit,
    private val onDeleteClick: (Habit) -> Unit // Přidán parametr pro mazání
```
Vytvoření konstruktoru `HabitAdapter()`, který má dva parametry: `onCompletedChange` a `onDeteleClick`, které jsou lambda funkce.


## Propojení zobrazení dat a seznamu dat
```
) : RecyclerView.Adapter<HabitAdapter.HabitViewHolder>() {

    private var habits: List<Habit> = listOf()
```
`HabitAdapter.kt` dědí `RecyclerView.Adapter`, což je základní třída poskytující funkce potřebné k zobrazení seznamu dat v `RecyclerView`.

Deklarace proměnné, která ukládá seznam dat, které mají být zobrazené v RecyclerView. Inicializuje se prázdným seznamem `lsitOf()`


## Deklarace třídy a proměnných + přiřazení dat
```
    inner class HabitViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val tvName: TextView = itemView.findViewById(R.id.tv_habit_name)
        val tvCategory: TextView = itemView.findViewById(R.id.tv_habit_category)
        val tvPriority: TextView = itemView.findViewById(R.id.tv_habit_priority)
        val tvDateTime: TextView = itemView.findViewById(R.id.tv_habit_date_time)
        val cbCompleted: CheckBox = itemView.findViewById(R.id.cb_habit_completed)
        val btnDelete: Button = itemView.findViewById(R.id.btn_delete) // Tlačítko pro odstranění
```
Vnitřní třída `HabitViewHolder` dědí od základní třídy ViewHolder.

Deklarace přoměnných s přiřazením dat zadaných uživatelem z layoutu item_habit.xml.


## Vytvoření nového zobrazení položek
```
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): HabitViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_habit, parent, false)
        return HabitViewHolder(view)
    }
```
* Metoda onCreateViewHolder je volána, když RecyclerView potřebuje vytvořit nové zobrazení pro položku seznamu.
* Načte XML layout jedné položky (item_habit.xml), přetvoří jej na objekt View a zabalí jej do instance HabitViewHolder.
* Vrácený HabitViewHolder obsahuje odkazy na všechny vizuální komponenty položky a může být později propojen s daty.


## Určení dat k zobrazení
```
    override fun onBindViewHolder(holder: HabitViewHolder, position: Int) {
        val habit = habits[position]
        holder.tvName.text = habit.name
        holder.tvCategory.text = "Category: ${habit.category}"
        holder.tvPriority.text = "Priority: ${habit.priority}"
        holder.tvDateTime.text = habit.dateTime ?: "No Date/Time"
        holder.cbCompleted.isChecked = habit.isCompleted

        holder.cbCompleted.setOnCheckedChangeListener { _, isChecked ->
            onCompletedChange(habit, isChecked)
        }
```
`val habit = habits[position]` získává konkrétní návyk z datového seznamu habits na pozici position.

`holder.tnName/tvCategory/tvPriority/tvDateTIme/.text/cbCompleted.isChecked nastavují textové hodnoty do jednotlivých TextView komponent a zda je zaškrtávací tlačítko zaškrtuné, či nikoliv. 

`holder.cbCompleted.setOnCheckedChangeListener` nastaví na zaškrtávací tlačítko posluchač a při změně `{ _, isChecked ->
onCompletedChange(habit, isChecked) }` volá lambda funkci onCompletedChange a aktualizuje data v databázi. 


## Nastavení Delete tlačítka
```
        holder.btnDelete.setOnClickListener {
            onDeleteClick(habit)
        }
    }
```
Nastaví listener na tlačítko pro odstranění a určuje co se v tom případě má stát. 


## Počet zobrazených položek
```
    override fun getItemCount(): Int = habits.size
```


## Aktualizace seznam dat v habits
```
    fun setHabits(habits: List<Habit>) {
        this.habits = habits
        notifyDataSetChanged()
    }
```
Definice metody setHabits s parametrem habits <List>. 

`this.habits = habits` přepisuje stávající seznam návyků novým seznamem, předaným jako parametr metody. 

`notifyDataSetChanged()` informuje RecyclerView o tom, že data byla změněna. RecylerView následně znovu vykreslí všechny položky do nového seznamu dat. 