#### Single entity repository
Define repository interface, extending `Repository` and containing `EntitySet` getter:

```java
@GenerateRepository(version = 1, name = "UserDb")
public interface UserRepository extends Repository {
    EntitySet<UserEntity> users();
}
```

#### Multiple entities repository
More than one `EntitySet` getters can be defined:
```java
@GenerateRepository(version = 1, name = "StoreDb")
public interface StoreRepository extends Repository {
    EntitySet<UserEntity> users();
    EntitySet<ProductEntity> products();
    EntitySet<OrderEntity> orders();
}
```
#### See also:
- [Entity definition](Entity-definition)
- [Supported field types](Supported-field-types)
- [Simple query](Simple-query)
- [Generated classes](Generated-classes)
