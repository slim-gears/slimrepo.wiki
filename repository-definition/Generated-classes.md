* [Generated entities](#generated-entities)
* [Generated repository](#generated-repository)

### Generated entities:
For each class, annotated with `@GenerateEntity` entity class will be generated as shown below.
##### Input example:
```java
@GenerateEntity
public class AbstractProductEntity {
    int productId;
    String name;
}
```
##### Generated class:
```java
public class ProductEntity extends AbstractProuctEntity implements Entity<Integer> {
    public static class Builder {
        Builder productId(int productId) // {...}
        Builder name(String name) //  {...}
        ProductEntity build() // {...}
    }

    public ProductEntity setProductId(int productId) // {...}
    public int getProductId() // {...}
    public ProductEntity setName(String nme) // {...}
    public String getName() // {...}

    public static ProductEntity create() // {...}
    public static Builder builder() // {...}
}
```

### Generated repository
For each repository interface, annotated with `@GenerateRepository` following classes will be generated:
* Repository service interface
* Repository implementation class
* Repository service implementation class

##### Input example:
```java
@GenerateRepository
public interface ProductRepository extends Repository {
    EntitySet<ProductEntity> products();
}
```
##### Generated classes:
Repository service interface:
```java
public interface ProductRepositoryService extends RepositoryService<ProductRepository> {
    EntitySet<ProductEntity> products();
}
```
Repository implementation:
```java
public class GeneratedProductRepository extends AbstractRepository implements ProductRepository {
    public GeneratedProductRepository(SessionServiceProvider session) // {...}
    //...
}
```
Repository service implementation:
```java
public class GeneratedProductRepositoryService extends AbstractRepositoryService implements ProductRepositoryService {
    public GeneratedProductRepositoryService(OrmServiceProdiver orm) // {...}
    //...
}
```
