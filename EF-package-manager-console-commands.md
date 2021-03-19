Heres a list of some commonly used commands for entity framework inside the package manager console when using the package Microsoft.EntityFrameworkCore.Tools

### Prerequisites
* Microsoft.EntityFrameworkCore.Tools nuget package
* Package Manager Console open
* Select the default project to be where the derived DbContext class exists in our case the name is RecipeContext and exists inside the .BL.DL project

### Commands
* `add-migration` : adds a new migration which is just a blueprint of how the database will look like after any changes made to the Dbcontext class/dbsets
* `add-migration -verbose` : same as the above except this one can be used in case you encounter an error as it will give you alot of useful information
* `remove-migration` : removes the most recent migration
* `update-database` : pushes the migrations/changes to the database
* `drop-database` : completely removes the db in case you might wanna get rid of the old data quick



