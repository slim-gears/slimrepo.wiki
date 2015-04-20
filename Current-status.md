Currently, **Slim Repo** is on it's proof-of-concept stage.

- [x] **Stage 0** - Defining desired usage syntax
- [x] **Stage 1** - Implementing end-to-end solution for *Android Sqlite*, without code generation (the code which should be generated, at this stage is hard-coded) 
	- [x] Full CRUD support on *Android Sqlite* for primitive field types (`int`/`long`/`float`/`double`/`String`)
	- [ ] `java.util.Date` support
	- [ ] Reference navigation fields and collection navigation properties.
	- [ ] `Enum` field type support
- [ ] **Stage 2** - Implementing code generation (annotation processing)
	- [ ] Publishing first usable release to `jCenter`