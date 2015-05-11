#### Prerequisites:
* [Repository instantiation](Repository-instantiation)

Let's add several products to our DB using several ways:

#### Way 1: Basic
This is the basic way of performing any CRUD operation. We open repository using `RepositoryService` and then perform all required operations. At the end we close the repository in order to close connection to underlying storage
```java
// instantiate ProductRepositoryService
// ...
ProductRepository productRepository = productRepositoryService.open();
try {
    productRepository.products().add(
        ProductEntity.create().setName("Sugar"),
        ProductEntity.create().setName("Salt"),
        ProductEntity.create().setName("Apple"));
    productRepository.saveChanges();
} finally {
    productRepository.close();
}
```
#### Way 2: More convenient
The following way is very similar to the previous one, but automatically performs the following steps:

1. Instantiates the repository
2. Invokes the provided update action
3. Saves the changes
4. Closes the repository

```java
productRepositoryService.update(new RepositoryService.UpdateAction<ProductRepository>() {
    @Override
    public void execute(ProductRepository repository) {
        repository.products().add(
            ProductEntity.create().setName("Sugar"),
            ProductEntity.create().setName("Salt"),
            ProductEntity.create().setName("Apple"));
    }
});
```
#### Way 3: Simplest ([see drawbacks](#drawbacks))
The following way is the most convenient for simple updates of DB. For each call to `products().add(...)` repository will be instantiated and closed.
##### Drawbacks:
> :exclamation: Do not use this for multiple updates or inside the loops. In case of multiple updates - use [Way 1](#way-1-basic) or [Way 2](#way-2-more-convenient)

```java
productRepositoryService.products().add(
    ProductEntity.create().setName("Sugar"),
    ProductEntity.create().setName("Salt"),
    ProductEntity.create().setName("Apple"));
})
```
