# Vánoční aplikace
Tato aplikace slouží k jednoduché správě vánočních dárků. Uživatel si může vytvářet seznam dárků, které plánuje zakoupit, a každý dárek si může označit jako „zakoupený“. Aplikace umožňuje také snadné odstranění položek, pokud už nejsou potřeba (dlouhým stisknutím položky). Data jsou uložena, takže se seznam zachová i po zavření aplikace. Jednoduché a intuitivní rozhraní zajišťuje přehlednou organizaci a usnadňuje plánování vánočních nákupů.

## activity_main.xml
```
<androidx.recyclerview.widget.RecyclerView
   android:id="@+id/recyclerView"
   ...formátování
/>
```
Definice layoutu seznamu dárků, do kterého budeme pomocí sharedPreferences přidávat jednotlivé položky.

## item_gift.xml
```
    <TextView
        android:id="@+id/giftName"
        android:text="Gift Name"
        ... formátování
    />
```
Definice layoutu a vzhledu jednotlivých položek na seznamu. 


```
    <CheckBox
        android:id="@+id/giftBought"
        android:text="Bought" />
```
Přidání checkboxu na zaškrtávání, zda je dárek již zakoupen.


## GiftAdapter.kt
Vytvoření nového souboru `GiftAdapter.kt` pro propojení seznamu definovaného v `main_activity.xml` a položek v `item_gift.xml`.

```
class GiftAdapter(
    private val gifts: MutableList<Gift>,
    private val onGiftLongClick: (Int) -> Unit // Callback pro dlouhé stisknutí
```
Definice proměnné `gifts` typu `MutableList`, což je seznam, který je možné měnit (přidávání a mazání položek).

Definice proměnné, která po dlouhém stisknutí vrátí index stisknuté položky.


````
) : RecyclerView.Adapter<GiftAdapter.GiftViewHolder>() {

    inner class GiftViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val giftName: TextView = itemView.findViewById(R.id.giftName)
        val giftBought: CheckBox = itemView.findViewById(R.id.giftBought)
    }
````
Definujeme, že adaptér bude využívat vlastní vnořenou třídu GiftCiewHolder k recyklaci-zobrazení položek v seznamu.

Definujeme vnitřní třídu `GiftViewHolder(itemView: View)` s parametrem, který odkazuje na konkrétní layout jednotlivé položky seznamu.

Následně definujeme proměnné giftName a giftBought a odkážeme je na položky z layoutu.



```
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): GiftViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_gift, parent, false)
        return GiftViewHolder(view)
    }
```
Metoda se volá, když RecyclerView potřebuje nové zobrazení položky. 

`val view = LayoutInflater.from(parent.context).inflate(R.layout.item_gift, parent, false)` slouží k zobrazení XML layoutu. a `inflate(R.layout.item_gift, parent, false):` okdazuje na layout definovaný pro jednu položku seznamu.
`return GiftViewHolder(view)` vytvořime instanci s novým zobrazením. 



```
    override fun onBindViewHolder(holder: GiftViewHolder, position: Int) {
        val gift = gifts[position]
        holder.giftName.text = gift.name
        holder.giftBought.isChecked = gift.isBought
```
Mmetoda zodpovědná za připojení dat z konkrétní položky seznamu, ke zobrazení celého seznamu. 

Načte data z konkrétní položky (gift) na pozici position.



```
        // Dlouhý stisk pro smazání
        holder.itemView.setOnLongClickListener {
            onGiftLongClick(position)
            true
        }
```
Přidává posluchače na dlouhý stisk `setOnLongClickListener` konkrétní položky seznamu a spustí předaný kód `onGiftLongClick(position)`.


```
        holder.giftBought.setOnCheckedChangeListener { _, isChecked ->
            gift.isBought = isChecked
        }
    }
```
`.setOnCheckedChangeListener` je metoda, která přidává posluchač na změny stavu CheckBoxu.

Dále se aktualizuje hodnota v datovém modelu.



```
    override fun getItemCount(): Int = gifts.size
}

```



## MainAcitivity.kt

```
class MainActivity : AppCompatActivity() {

    private val gifts = mutableListOf<Gift>()
    private lateinit var adapter: GiftAdapter
    private lateinit var recyclerView: RecyclerView
```
Tato část kódu deklaruje proměnné pro správu dat a zobrazení v aplikaci s využitím RecyclerView. Pojďme si jednotlivé části podrobně vysvětlit.


### Inicializace metod v MainActivity
```
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        recyclerView = findViewById(R.id.recyclerView)

```
Inicializace RecyclerView s LinearLayoutManager a propojeno s GiftAdapter.



```
        adapter = GiftAdapter(gifts) { position -> // Callback pro dlouhý stisk
            showDeleteConfirmationDialog(position)
        }
        recyclerView.adapter = adapter
        recyclerView.layoutManager = LinearLayoutManager(this)
```
Tato část kódu inicializuje a propojuje komponentu RecyclerView s adaptérem (GiftAdapter) a správou rozložení (LinearLayoutManager). 



```
        val addButton: FloatingActionButton = findViewById(R.id.addButton)
        addButton.setOnClickListener {
            showAddGiftDialog()
        }

        loadGifts()
    }
```
Tato část kódu inicializuje plovoucí tlačítko (FloatingActionButton) a přiřazuje mu posluchač kliknutí. Také zajišťuje načtení uložených dat při spuštění aplikace.




### Zobrazení dialogového okna pro přidání položky na seznam
```
    private fun showAddGiftDialog() {
        val dialogView = layoutInflater.inflate(R.layout.dialog_add_gift, null)
        val editGiftName = dialogView.findViewById<EditText>(R.id.editGiftName)
```
načte vlastní layout pro dialogové okno z `dialog_add_gift.xml` a najde tam vstupní pole pro vložení textu od uživatele dle id.



### Zobrazení dialogového okna pro přidání položky
```
        AlertDialog.Builder(this)
            .setTitle("Add Gift")
            .setView(dialogView)
            .setPositiveButton("Add") { _, _ ->
                val name = editGiftName.text.toString()
                if (name.isNotEmpty()) {
                    gifts.add(Gift(name, false))
                    adapter.notifyDataSetChanged()
                    saveGifts()
                } else {
                    Toast.makeText(this, "Name cannot be empty", Toast.LENGTH_SHORT).show()
                }
            }
            .setNegativeButton("Cancel", null)
            .show()
    }
```
Metoda pro vytvoření dialogového okna s parametry pro vzhled a text. 

Do proměnné `name` načte text zadaným uživatelem a zkontroluje, zda není okno pro název prázdné. Pokud je prázdné, tak se pomocí `Toast` zobrazí upozornění. Pokud uživatel správně zadal název položky, tak se přidá nový objekt `Gift` do seznamu `gifts` s proměnnou jména a defaultně nastaveným false pro parametr `isBought`. Nakonec se upozorní adaptér o změně v seznamu, aby se aktualizovalo zobrazení.



### Zobrazení dialogového okna pro odstranění položky
```
    private fun showDeleteConfirmationDialog(position: Int) {
        AlertDialog.Builder(this)
            .setTitle("Delete Gift")
            .setMessage("Are you sure you want to delete this gift?")
            .setPositiveButton("Yes") { _, _ ->
                gifts.removeAt(position)
                adapter.notifyDataSetChanged()
                saveGifts()
                Toast.makeText(this, "Gift deleted", Toast.LENGTH_SHORT).show()
            }
            .setNegativeButton("No", null)
            .show()
    }
```
Opět se jedná o metodu pro dialogové okno, s parametry pro vzhled a text okna. V tomto případě budou k dispozici pouze dvě tlačítka `Yes` a `No` pro ověření, zda chce uživatel opravdu odstranit položku. Pokud Yes: pomocí `gifts.removeAt(position)` se na určité pozici v seznamu `gifts` odstraní položka. Opět se zobrazí text o úspěšnosti smazání a upozorní se adaptér o změnách v seznamu a požadavkem pro aktualizaci vykreslení. 



### Metoda pro uložení seznamu dárků
```
    private fun saveGifts() {
        val sharedPreferences = getSharedPreferences("GiftApp", Context.MODE_PRIVATE)
        val editor = sharedPreferences.edit()
        val giftJson = Gson().toJson(gifts)
        editor.putString("gifts", giftJson)
        editor.apply()
    }
```
Metoda, která ukládá aktuální seznam dárků (gifts) do `SharedPreferences` ve formátu JSON => díky tomu je možné uchovat data i po ukončení aplikace.



### Metoda pro načtení seznamu dárků
```
    private fun loadGifts() {
        val sharedPreferences = getSharedPreferences("GiftApp", Context.MODE_PRIVATE)
        val giftJson = sharedPreferences.getString("gifts", null)
        if (giftJson != null) {
            val type = object : TypeToken<List<Gift>>() {}.type
            gifts.addAll(Gson().fromJson(giftJson, type))
            adapter.notifyDataSetChanged()
        }
    }
}
```
Tato metoda loadGifts načítá seznam dárků (gifts) uložený v SharedPreferences při spuštění aplikace. Používá knihovnu Gson k deserializaci dat uložených ve formátu JSON zpět do seznamu objektů typu Gift.
