#### Prerequisites
* [Repository instantiation](Repository-instantiation)
* [Query](Query)

#### Contents
* [Query count](#query-count)
* [Query entities to list](#query-entities-to-list)
* [Query entities to array](#query-entities-to-array)
* [Query entities to map by field](#query-entities-to-map-by-field)
* [Query for first entity](#query-for-first-entity)
* [Query single field to list](#query-single-field-to-list)
* [Query single field to array](#query-single-field-to-list)
* [Query two fields to map](#query-two-fields-to-map)

#### Query count
```java
int productCount = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .prepare()
    .count();
```

#### Query entities to list
```java
List<ProductEntity> products = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .prepare()
    .toList();
```

#### Query entities to array
```java
// Option 1 - using query-where-prepare
ProductEntity[] products = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .prepare()
    .toArray();

// Option 2 - simplified, but less flexible
ProductEntity[] products = productRepository.products()
    .findWhere(ProductEntity.Name.in("Apple", "Sugar"));
```

#### Query entities to map by field
```java
Map<String, ProductEntity> productMap = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .selectToMap(ProductEntity.Name);
```

#### Query for first entity
```java
// Option 1 - using query-where-prepare-firstOrDefault
ProductEntity product = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .prepare()
    .firstOrDefault();

// Option 2 - simplified, but less flexible
ProductEntity product = productRepository.products()
    .findFirst(ProductEntity.Name.in("Apple", "Sugar"));
```

#### Query single field to list
```java
List<Integer> productIds = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .select(ProductEntity.ProductId)
    .toList();
```

#### Query single field to array
```java
String[] productNames = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .select(ProductEntity.Name)
    .toArray();
```

#### Query two fields to map
```java
Map<Integer, String> productMap = productRepository.products()
    .query()
    .where(ProductEntity.Name.in("Apple", "Sugar"))
    .selectToMap(ProductEntity.ProductId, ProductEntity.Name);
```

#### See also
* [Where conditions](Where-conditions)
* [Ordered queries](Ordered-queries)