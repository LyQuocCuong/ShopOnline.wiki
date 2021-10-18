# Migration
### 1) Init
- Use "a design-time factory" class to run
	+ Implement "IDesignTimeDbContextFactory" interface
	=> If a class implementing this interface is found in either the same project as the derived DbContext 
	or in the application's startup project, the tools bypass the other ways of creating the DbContext 
	and use the design-time factory instead.
- Install:
	+ Microsoft.Extensions.Configuration.FileExtensions 3.1.10
	+ Microsoft.Extensions.Configuration.Json 3.1.10

### 2) Commands
	1) Add-Migration <name_migration>   //create new migration
	2) Update-database [–Verbose]   //update db
	3) Update-database <name_migration_without_time>    //revert migration
	=> "Update-database 0" (REVERT AL migrations) 
	5) Script-Migration		//generate SQL for all migrations
	4) Script-Migration -From <name_migration_without_time> -To <name_migration_without_time>	
	//(from,to]: generate SQL from To_migration
	==>> When execute migration command, the OnModelCreating function in ShopOnlineDBContext will be run.

### 3) Machanism
	1) Run migration commands
	2) Create tables in "DbSet<Table>" list
	3) Apply configuration file in "OnModelCreating" (detail config)