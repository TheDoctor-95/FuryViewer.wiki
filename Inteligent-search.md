Step by step guide for interring search implementation

1 - Will be to create the new entity with the intelligent search implemented

—> Open new terminal from IntelliJ 
—> Create new entity from Jhipster engine 

Yo jhipster:entity + new entity name

—> Will create the new json file in the .jhipster route 

—> Will guide you through the new entity making process which is to make it from 
scratch and with the original attributes
#generating fields
Add a new field to the entity - yes or not option-
Add name of the field - type name
Add type of the field - select data type
Do you want to add validation rules to your field? No (ask why…)

—> After creating all the entity attributes the next step is to create its relationships

Add relationship to another entity - yes or not option-
Select name of the other entity -type name, caps sensitive-
Select name of the relationship -type name, remember is a variable name so no caps
Select type of the relationship - many-to-one, one-to-one, many-to-many - 

? When you display this relationship with Angular, which field from 'Country' do you want to use? This field will be displayed as a String, so it cannot be a Blob name (ask why…)
? Do you want to add any validation rules to this relationship? No 


? Do you want to use a Data Transfer Object (DTO)? No, use the entity directly (new intelligent object already creates all the new parameters)
? Do you want to use separate service class for your business logic? Yes, generate a separate service class (Yes because the new metamodel class needs it ) 
? Do you want to add filtering? Dynamic filtering for the entities with JPA Static metamodel (yes because the whole purpose of this is to create the JPA metamodel)
? Do you want pagination on your entity? No (because the metamodel config demands it, you can see the config in the new json file on the .jhipster route)


—> Re run the project and if there is any compilation problems you’ll have to follow the next step

—> On the right panel select “Maven Projects” —> “spring-boot” —> “spring-boot.run” double click o execute it

That will solve any compilation problems and then you can re run the project.

—> The next step would be to select the new classes created and compare it with the original ones to check the changes that the JPA meta modeling generates and how it works

—> When refactoring the project and classes be careful because there are new classes that are needed and don’t have to be deleted (maybe change the name depending on the name of the new class), the entityCriteria, entityQueryService, the serviceClass are all needed.



 ——— EXTRA DOCUMENTATION ———

http://www.jhipster.tech/entities-filtering/   ——>  theory on how the filtering works

http://docs.jboss.org/hibernate/orm/current/topical/html_single/metamodelgen/MetamodelGenerator.html ——> theory on how the metamodel works