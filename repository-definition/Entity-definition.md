#### Simple entity definition

1. Define plain entity base class with protected or package scope fields. Class name should start with `Abstract`.
2. Mark the class with `@GenerateEntity` attribute:

```java
@GenerateEntity
public class AbstractUserEntity {
    int userId;
    String firstName;
    String lastName;
}

@GenerateEntity
public class AbstractProductEntity {
    int productId;
    String description;
}
```
For each entity base class, annotation processor will generate entity class, deriving from the defined base class. For two base classes above, classes `UserEntity` and `ProductEntity` will be generated.

#### Entity with relational fields definition
Let's define entity, having relationships with two entities defined above:
```java
@GenerateEntity
public class AbstractOrderEntity {
    int orderId;
    AbstractUserEntity user;
    AbstractProductEntity product;
    Date orderDate;
}
```

#### See also:
- [Repository definition](Repository-definition)
- [Supported field types](Supported-field-types)
- [Generated classes](Generated-classes)
