## Current status

Currently, **Slim Repo** is on it's proof-of-concept stage.

1.  *[Completed]* **Stage 0** - Defining desired usage syntax
2.  *[Partly done]* **Stage 1** - Implementing end-to-end solution for *Android Sqlite*, without code generation (the code which should be generated, at this stage is hard-coded) 
	* *[Completed]* Full CRUD support on *Android Sqlite* for primitive field types (`int`/`long`/`float`/`double`/`String`)
	* *[In progress]* `java.util.Date` support
	* *[Planned]* Reference navigation fields and collection navigation properties.
	* *[Planned]* `Enum` field type support
3.  *[In progress]* **Stage 2** - Implementing code generation (annotation processing)
	* *[Planned]* Publishing first usable release to `jCenter`