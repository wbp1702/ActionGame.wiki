## Naming Rules

The naming rules specified by Microsoft were largely followed throughout the project with some deviations such as private instance members not containing underscores.

Serialized files of classes were split under two headers, Inscribed (defined at design time) or Dynamic (assigned at run time). Entity is also used as a header for classes that inherit from the Entity class but all the fields are dynamic.