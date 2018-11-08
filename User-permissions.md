Each user on the system will belong to a **contributor group** which defines the actions/permissions each member can perform.

Permissions are defined within each _module_ in the _permissions.json_ configuration file.

### Permissions model
Check permissions to perform an action for a blog the current logged in user

`function userHasPermission(string $permissionName[, int $blogID = 0])`