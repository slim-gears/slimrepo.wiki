#### Prerequisites:
* [Entity definition](Entity-definition)
* [Repository definition](Repository-definition)

Any operation on DB is performed using `Repository` instance. In order to get repository instance we need to use `RepositoryService`.

#### Repository definition example:
```java
@GenerateEntity
public class AbstractProductEntity {
    int productId;
    String name;
    double price;
}

@GenerateRepository
public interface ProductRepository extends Repository {
    EntitySet<ProductEntity> products();
}

```
For instantiating repository, defined above, perform the following steps:

**Step 1:** Create `OrmServiceProvider` instance. For Android SQLite, `SqliteOrmServiceProvider` implementation can be used:
```java
OrmServiceProvider ormProvider = new SqliteOrmServiceProvider(getApplicationContext());

```  
**Step 2:** Create `RepositoryService` instance:
```java
ProductRepositoryService repositoryService = new GeneratedRepositoryService(ormProvider);
```

**Step 3:** Open repository using `RepositoryService`
```java
ProductRepository productRepository = repositoryService.open();
try {
    // CRUD operations
    // ...
    productRepository.saveChanges();
} finally {
    productRepository.close();
}
```
#### See also:
* [Insert](Insert)
* [Query](Query)
* [Update](Update)
* [Delete](Delete)