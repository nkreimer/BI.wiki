A logical data model describes the data in as much detail as possible, without regard to how they will be physical implemented in the database. Features of a logical data model include: 

- Includes all entities and relationships among them. 
- All attributes for each entity are specified. 
- The primary key for each entity is specified. 
- Foreign keys (keys identifying the relationship between different entities) are specified. 
- Normalization occurs at this level. 

The steps for designing the logical data model are as follows: 

1. Specify primary keys for all entities. 
1. Find the relationships between different entities. 
1. Find all attributes for each entity. 
1. Resolve many-to-many relationships. 
1. Normalization. 


The figure below is an example of a logical data model. 

![Physical Data Model Image](https://github.com/nkreimer/BI/blob/master/img/physical-data-model.jpg)

Comparing the logical data model shown above with the conceptual data model diagram, we see the main differences between the two: 
-In a logical data model, primary keys are present, whereas in a conceptual data model, no primary key is present. 
-In a logical data model, all attributes are specified within an entity. No attributes are specified in a conceptual data model. 
-Relationships between entities are specified using primary keys and foreign keys in a logical data model. In a conceptual data model, the relationships are simply stated, not specified, so we simply know that two entities are related, but we do not specify what attributes are used for this relationship. 
