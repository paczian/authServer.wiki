The permission management handles rights of scopes, where a scope can have one or more users. Each user has its personal scope. A right has a type, an item and booleans for edit, view and owner. A user is identified by their login.

A user may share a right if they are the owner. They can also share the ownership status, view or edit permissions. The sharing request is sent to an email address. If the email already is a registered user, the permission is shared immediately with an informational message sent to the recipient only.

If the user is not registered, the email will contain a token. This can be used to attach the permission to an existing user (in case the user has multiple email addresses and the registered one is not the one the sharing email was sent to). Otherwise the recipient can create a new account and claim the token with that account.

Owners of permissions can revoke them from any user that has them. A user can also be an administrator, in which case they can share and modify any permission in the system.

The API commands for the permission management are described on the [API page](API). A user interface for permission management is currently being developed.