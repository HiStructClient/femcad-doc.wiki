FemCad has a possibility to define user roles. Each input item can have visibilityPolicy and editabilitPolicy defined.
The definition is done by string:

     "+admin,+gsi&+sales&-trial"

Comma in string means OR, & means AND. The user role definition is done at _xxx_.histruct.com/gsi/en/RolesAdmin. Its also possible to define negative definition for roles (-"role").
