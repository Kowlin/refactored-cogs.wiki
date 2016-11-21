This page covers the setup for the cog Buyrole. 


***

# The setup
The setup is a simple process that takes less then 10 minutes to fully setup.

## Adding roles
To add a role for a user to buy you can run the command ``buyroleset add <rolename> <price>``.  
If your role has a space in it, use ``" "``, example: ``buyroleset add "A role" 50``

## Editing roles
To edit a role that already exists in the shop, simply use ``buyroleset edit <rolename> <price>``.

## Removing roles
To remove a role from the shop use ``buyroleset remove <rolename>``

## Disabling the shop
The shop can be disabled. This can be useful for other shops that make use of Buyrole for their own shops. To disable the shop you can use ``buyroleset toggle False``, to enable the shop again you use ``True`` instead of ``False``

## Setting a unique role group
Buyrole has the unique function to set roles in a unique group. This will only allow one of the roles of the unique group to be assigned to the user. This helps with roles that give a colour. To set a role in a unique group use ``buyroleset uniquerole <role> <id>``.