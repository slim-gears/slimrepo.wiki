| Term | Description |
|:-----|:------------|
| Entity | POJO, containing fields of data
| Primitive field | Field, containing primitive data (e.g. `int`, `double`, etc.)
| Text field | Field, containing text (`String`)
| Relational field | Field, containing reference to related `Entity`
| Repository | Encapsulates DB connection session and unit-of-work. Contains multiple `EntitySet<>` getters. Repository life time corresponds to DB session life time. It's recommended not to keep repository instance for a long time |
| EntitySet | Encapsulates CRUD operations on specific entity type. EntitySet life time is limited to lifetime of containing `Repository`. Contains cache of retrieved or added entities of the specific entity type |
| RepositoryService | Factory, allowing to create instance of repository. Repository service also exposes `update()` and `query()` operations allowing to perform scoped CRUD operations.
| OrmServiceProvider | Container of all facitities, required for operating underlying storage (e.g. `SQLite`/`MySQL`/External web service/etc.)

#### See also:
* [Entity definition](Entity-definition)
* [Repository definition](Repository-definition)
