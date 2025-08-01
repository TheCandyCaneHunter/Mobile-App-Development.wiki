Wiki Instructional Guide: Using SQLite in Android App Development

What is SQLite?
SQLite is a lightweight, built-in database used in many Android apps. It’s perfect for storing small to medium amounts of data—like saved recipes, shopping lists, or user preferences—right on the user’s device.

 Why use SQLite?
* No need to install anything—Android already supports it.
* Fast and doesn’t require an internet connection.
* Perfect for apps with structured data that users need offline.

 How to Set Up SQLite in Android

1. Create a Database Helper Class
Extend `SQLiteOpenHelper` to manage database creation and versioning.

```java
public class RecipeDatabaseHelper extends SQLiteOpenHelper {
    private static final String DB_NAME = "recipes";
    private static final int DB_VERSION = 1;

    public RecipeDatabaseHelper(Context context) {
        super(context, DB_NAME, null, DB_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE Recipes (_id INTEGER PRIMARY KEY AUTOINCREMENT, " +
                   "Title TEXT, Ingredients TEXT, Instructions TEXT);");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS Recipes");
        onCreate(db);
    }
}

2. Use the Helper to Read/Write Data

RecipeDatabaseHelper dbHelper = new RecipeDatabaseHelper(this);
SQLiteDatabase db = dbHelper.getWritableDatabase();

3. Insert a Recipe Example

ContentValues values = new ContentValues();
values.put("Title", "Chocolate Chip Cookies");
values.put("Ingredients", "Flour, Sugar, Chocolate Chips");
values.put("Instructions", "Mix and bake at 350°F");
db.insert("Recipes", null, values);

📐 Wireframe Integration

In your wireframe, show:
* A Home Screen that loads recipes from the SQLite database.
* A Form Screen to add new recipes.
* A Details Screen to display saved recipes.

Wireframes help plan where the database connects to your app visually.

Going Further with GCP Credits
Use free Google Cloud credits to:
* Try out Firebase or Google Cloud SQL.
* Add cloud syncing or remote backup.
* Explore advanced database features and hosting options.

Final Tip
Start simple with SQLite and scale up to cloud options as needed. This gives you flexibility and hands-on experience with real-world tools.