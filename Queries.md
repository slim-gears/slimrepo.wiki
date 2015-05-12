Queries for specific entity are performed using corresponding `EntitySet<>`, which can be retrieved from repository instance:

```java
// Retrieve all products,
// whose name starts by "A",
// ordered by price in ascending order
ProductEntity[] products = productRepository.products();
    products.query()
        .where(ProductEntity.Name.startsWith("A"))
        .orderBy(ProductEntity.Price)
        .prepare()
        .toArray();
```

#### See also
* [Queries introduction](Queries-introduction)
* [Simple queries](Simple-queries)
* [Where conditions](Where-conditions)
* [Ordered queries](Ordered-queries)
