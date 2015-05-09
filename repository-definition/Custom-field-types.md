Custom field types
---
Custom types support can be added. Let's assume we need to have field of the following class:
```java
public class CustomNumber {
    private final int number;

    public CustomNumber(int num) {
        number = num;
    }

    public int getNumber() {
        return number;
    }
}
```
**Step 1:** at entity level we need to define semantic behavior of `CustomNumber`. Following semantics are available:
- `@BlobSemantics` - `is null` or `is not null`
- `@ValueSemantics` - `is null`, `is not null`, `==`, `<>`
- `@ComparableSemantics` - `is null`, `is not null`, `==`, `<>`, `<`, `<=`, `>`, `>=`, `between`

```java
@GenerateEntity
@ComparableSemantics({CustomNumber.class})
public class AbstractCustomNumberEntity {
    int id;
    CustomNumber number;
}
```
**Step 2:** Define type conversion. The custom type should be converted to one of the storable types: `String`, `primitives`, `byte[]`. Converter of `CustomNumber` should implement `TypeConverter<CustomNumber>` interface. In our example we will convert `CustomNumber` to `Integer` and vice versa:
```java
class CustomNumberConverter extends AbstractTypeConverter<CustomNumber, Integer> {
    public CustomNumberConverter() {
        super(CustomNumber.class, Integer.class);
    }

    @Override
    protected CustomNumber fromInbound(Integer data) {
        return new CustomNumber(data);
    }

    @Override
    protected Integer toOutbound(CustomNumber value) {
        return value.getNumber();
    }
}
```
**Step 3:** Use defined converter with `@OrmProvider` annotation on repository:
```java
@GenerateRepository
@OrmProvider(value = SqliteOrmServiceProvider.class, typeMappings = {CustomNumberConverter.class})
public interface CustomNumberRepository extends Repository {
    EntitySet<CustomNumberEntity> entities();
}
```
