##### Prerequisites:
* [Repository instantiation](Repository-instantiation)

Let's query for products in our DB using several ways:

##### Way 1: Basic  
This is the basic way of performing any CRUD operation. We open repository using `RepositoryService` and then perform all required operations. At the end we close the repository in order to close connection to underlying storage
```java
// instantiate ProductRepositoryService
// ...
ProductRepository productRepository = productRepositoryService.open();
try {
    List<ProductEntity> myProducts = productRepository.products()
        .query()
        .where(ProductEntity.Name.in("Sugar", "Apple"))
        .prepare()
        .toList();
} finally {
    productRepository.close();
}
```
##### Way 2: More convenient

The following way is very similar to the previous one, but automatically performs the following steps:

1. Instantiates the repository
2. Invokes the provided update action
3. Closes the repository

```java
List<ProductEntity> products = productRepositoryService.query(new RepositoryService.QueryAction<ProductRepository, List<ProductEntity>>() {
    @Override
    public List<ProductEntity> execute(ProductRepository repository) {
        return repository.products()
            .query()
            .where(ProductEntity.Name.in("Sugar", "Apple"))
            .prepare()
            .toList();
    }
});
```
##### Way 3.1: Simplest ([see drawbacks](#drawbacks))
The following way is the most convenient for simple queries. For each call to `products().query(...)` repository will be instantiated and closed.
##### Drawbacks
> :exclamation: Do not use this for multiple queries or inside the loops. In case of multiple queries - use [Way 1](#way-1) or [Way 2](#way-2)

```java
productRepositoryService.products()
    .query()
    .where(ProductEntity.Name.in("Sugar", "Apple"))
    .prepare()
    .toList();
})
```
