Following types can be used as field types:
* **Primitives:** `int`, `short`, `long`, `float`, `double`, `byte`
* **Standard classes:** `java.lang.String`, `java.util.Date`
* **Binary:** `byte[]`
* **Relational:** any class, annotated by `@GenerateEntity`

On Android/SQLite following `Parcelable` classes can be used as well:
* `Location`, `Address`, `Bitmap`, `Uri`, `Bundle`, `Gesture`, `Intent`

Any custom type can be added  

**See also:**
- [Custom field types](Custom-field-types)
- [Entity definition](Entity-definition)
- [Repository definition](Repository-definition)
